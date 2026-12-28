---
title: "MonNom and IMT transitions"
date: 2026-12-17
tags: [gradual typing, types, performance, jit]
---

Typed code in a gradually typed language often calls methods on untyped objects. In MonNom, a record cast to an interface keeps that interface in its list of imposed interfaces for the rest of the run. We show how the runtime uses this monotonicity to compile faster code for interface method calls on records at run time, and how this code affects the speed of benchmarks.

## MonNom

MonNom is a **gradually typed** language: one program can mix typed and untyped code. It was designed by [Muehlboeck and Tate](https://doi.org/10.1145/3485504) (OOPSLA 2021). It extends Nom, their earlier language ([Muehlboeck and Tate](https://doi.org/10.1145/3133880), OOPSLA 2017), in which every object has a class and casts are cheap. MonNom adds untyped *structural* values: **records** and lambdas. They have no class, but they can still be passed to typed code that expects an interface:

```
interface IShape
{
  fun Area() : Int;
}

class Main
{
  public static fun Make(Int a, Int b) : dyn
  {
    return new (Int w = a, Int h = b)
    {
      fun Area() : Int { return w * h; }
    };
  }

  public static fun Main() : Void
  {
    IShape r1 = Main.Make(2, 5);
    IShape r2 = Main.Make(3, 4);
    Int sum = r1.Area() + r1.Area() + r2.Area();
    IShape r3 = Main.Make(4, 5);
    (sum + r3.Area()).ToString().Print();
  }
}
```

The **record literal** `new (...) { ... }` in `Make` creates an untyped (`dyn`) record. The line `IShape r1 = ...` casts the record to the interface, and `r1.Area()` is an **interface method call**: the static type of its **receiver** (the object before the dot) is an interface. The program prints 52.

MonNom's compiler, `nomc`, translates a program to bytecode. Its runtime, `nom`, loads the bytecode and compiles it to machine code with LLVM 12.

## Monotonic casts

Many **sound** gradual type systems, which guarantee at run time that a value has its declared type, implement a cast like `IShape r1 = ...` with a proxy: a new object that wraps the record and checks every later call. MonNom instead writes the interface into the record itself. In the semantics of Muehlboeck and Tate (Section 5.2, p. 127:16), every record and lambda has a list $$\iota$$ of **imposed** interfaces. The list starts empty and can only grow. Suppose the heap $$H$$ holds the record at location $$\ell$$, and no interface in $$\iota$$ is a subtype of $$I$$. Then a cast to $$I$$ adds $$I$$ to the list (Figure 15, p. 127:17, simplified):

$$
H[\ell \mapsto \{\ldots\}_{\iota}] \;\longrightarrow\;
H[\ell \mapsto \{\ldots\}_{\iota,\,I}]
$$

Otherwise the heap does not change. They call this rule "a form of monotonic casts" (Section 5.4, p. 127:16) and cite the monotonic references of [Siek et al.](https://doi.org/10.1007/978-3-662-46669-8_18) (ESOP 2015): a cast can only make the runtime's knowledge about a value more precise. A cast can impose only interfaces, never classes, so typed code can still use the fixed field offsets of its classes.

A record field can also hold a lambda, which can then be called like a method. Typed code assumes that methods do not change, so the runtime [**freezes**](https://github.com/haoyuwuuu/monnom/blob/HEAD/sourcecode/Runtime/IR/NomField.cpp) such a field at its first call through an interface, and a later write to the field stops the program with an error. The semantics of Muehlboeck and Tate has a different rule: a call through an interface requires that the field has never been overwritten (Section 5.6, p. 127:18).

## Interface method calls: IMTs and call tags

### Interface method tables

An interface method call goes through the **interface method table** (IMT) of the receiver. The header of each object points to a **descriptor**, a vtable that the object shares with other objects, such as all objects of its class. The descriptor contains the IMT, which has 13 slots by default. Each slot points to a small function, an **IMT entry**. A hash gives each interface method a fixed slot, and `IShape.Area` gets slot 5. The runtime compiles the call `r1.Area()` to two loads and one call, shown here in LLVM's intermediate representation (IR), with shortened names:

```llvm
%vt = load atomic %vtable*, %vtable** %hdr unordered, align 8
%slot = getelementptr %vtable, %vtable* %vt, i32 0, i32 3, i32 5
%IMTEntry = load i8* (i8*, i8*, i8*, i8*)*, i8* (i8*, i8*, i8*, i8*)** %slot, align 8
%"calling Area" = call fastcc i8* %IMTEntry(i8* @ICT_IShape.Area, i8* %r1, i8* null, i8* null)
```

The first argument, `@ICT_IShape.Area`, is the **call tag**. `Area` takes no arguments, so the last two arguments are `null`. Muehlboeck and Tate (Section 6.2, p. 127:20) introduce call tags as "an extension of interface-method tables" of [Alpern et al.](https://doi.org/10.1145/504282.504291) (OOPSLA 2001).

### Call tags

Interface method calls and untyped calls, whose receiver is `dyn`, use one function type: `i8* (i8* callTag, i8* receiver, i8* arg1, i8* arg2)`. The call tag tells the callee how the caller passed the arguments and, for an interface method call, which method the caller wants. For example, an interface method call passes an `Int` as a raw 64-bit integer, but an untyped call packs every value as a `dyn`. Each interface method has its own **interface call tag**, such as `@ICT_IShape.Area`.

The interfaces of a class are fixed when the class is declared, so the IMT entries of a class know which call tags can arrive. If several methods share a slot, the entry compares the incoming call tag with their call tags and calls the matching method. Casts impose interfaces on a record at run time, so its entries cannot know which call tags can arrive. Instead, the interface call tag is itself a function that can call its method on any receiver. In the words of Muehlboeck and Tate, "the method identifier—i.e. call tag—itself provides the code pointer to jump to when the call tag is not recognized" (Section 6.2, p. 127:21). [The initial entry of a record](https://github.com/haoyuwuuu/monnom/blob/HEAD/sourcecode/Runtime/IR/Data/NomRecord.cpp) recognizes no call tag and always jumps to the incoming call tag (we call this entry `R_5`, for slot 5 of our record):

```llvm
define fastcc i8* @R_5(i8* %0, i8* %1, i8* %2, i8* %3) {
  %5 = bitcast i8* %0 to i8* (i8*, i8*, i8*, i8*)*
  %6 = musttail call fastcc i8* %5(i8* %0, i8* %1, i8* %2, i8* %3)
  ret i8* %6
}
```

The [interface call tag](https://github.com/haoyuwuuu/monnom/blob/HEAD/sourcecode/Runtime/IR/CallTags/NomInterfaceCallTag.cpp) packs the arguments and calls the [**record tag**](https://github.com/haoyuwuuu/monnom/blob/HEAD/sourcecode/Runtime/IR/CallTags/NomRecordCallTag.cpp), a function for the method's name. The record tag finds the method in the **dynamic dispatch table** (DDT) of the record's descriptor, which untyped calls use too, and the method's DDT entry checks and casts the arguments:

```
r1.Area()               load slot 5, pass the interface call tag
└ R_5                   jump to the call tag
  └ interface call tag  pack the arguments as dyn values
    └ record tag        look "Area" up by name in the DDT
      └ DDT entry       check and cast the arguments
        └ Area          the record's method
      ← DDT entry       pack the result
  ← interface call tag  cast the result to Int
```

We call this slow path a **fallback**. If the lookup finds a lambda field instead of a method, the record tag also freezes the field. Without IMT transitions, every interface method call on a record takes the fallback: the runtime's statistics (`nom -s`) count four fallbacks for the four calls in the example.

## IMT transitions

A fallback repeats the whole slow path every time, even when the same record receives the same call tag again: in the example, `r1.Area()` falls back twice. **IMT transitions**, turned on by `nom --trans`, remove this repeated cost. During a fallback, the runtime builds (or reuses) an IMT entry that recognizes the call tag and calls the method that the lookup found. It then *moves* the record: the record's header now points to a copy of its descriptor that holds this entry, so the next call with the same call tag on the same record skips the fallback. The fields and methods of a record form its **structure**, and new records start on the **start descriptor** of their structure. When a record on the start descriptor gains an entry that calls a method (not a lambda field), the record's new descriptor becomes the start descriptor, so records created later do not take this fallback.

IMT transitions, the specialized result casts they use and the freeze rule above are our additions to MonNom's runtime. Apart from the freeze rule, they change only how fast a program runs.

### Why the lookup can be cached

Under monotonic semantics, the method that a call tag $$t$$ finds on a record never changes:

- The methods of a record are fixed when the record is created.
- The runtime freezes a lambda field that the lookup finds.
- A cast never wraps a record, so an interface method call always reaches the record's own descriptor.

So code that calls the method found for $$t$$ stays correct for all later calls with $$t$$ on that record.

### The bridge and the graph

With `nom --trans`, the record tag calls the **bridge**, [`CPP_NOM_GetIMTTransition`](https://github.com/haoyuwuuu/monnom/blob/HEAD/sourcecode/Runtime/Runtime/IMT/NomVMIMTInterface.cpp), after its lookup and before it calls the method.

All records that one record literal creates share a structure, and the compiler [merges identical literals](https://github.com/haoyuwuuu/monnom/blob/HEAD/sourcecode/Bytecode/CodeGenerator.cs) in the same class into one structure, unless they use type variables of the code around them. For each structure, a [`NomIMTGraph`](https://github.com/haoyuwuuu/monnom/blob/HEAD/sourcecode/Runtime/Runtime/IMT/NomIMTransition.h) records the states of its slots. A **node** is one state of one slot: an entry, and the set of call tags that the entry recognizes. An edge labelled $$t$$ goes to a node that also recognizes $$t$$. The root of a slot is its initial entry:

```
slot 5 of the record {w, h, Area}; J.M stands for a later call tag

R_5  {}  --IShape.Area-->  R_5_0  {IShape.Area}  --J.M-->  R_5_1  {IShape.Area, J.M}
```

For each slot, the receiver's descriptor holds the entry of one node. During a fallback, this node does not recognize the call tag, so there are two cases:

| Case | What the bridge does |
|---|---|
| Known transition: the node has an edge for the call tag | moves the record to a descriptor holding the edge's entry; compiles nothing |
| Miss: the node has no edge for the call tag | compiles an entry for the node's call tags plus this one, adds the node and its edges, and moves the record |

The new entry, built by [`BuildIMTEntryModule`](https://github.com/haoyuwuuu/monnom/blob/HEAD/sourcecode/Runtime/Runtime/IMT/NomIMTUtils.cpp), compares the incoming call tag with each call tag that it recognizes. If one matches, it calls the target method. Otherwise, it jumps to the call tag, as before. The entry for our example (cut; addresses replaced by the names of what they point to):

```llvm
define fastcc i8* @R_5_0(i8* %0, i8* %1, i8* %2, i8* %3) {
  %callTagMatch = icmp eq i8* %0, @ICT_IShape.Area
  br i1 %callTagMatch, label %Area, label %next, !prof !0

Area:
  %5 = bitcast i8* %1 to %RT_NOM_RefValueHeader*
  %STRUCT_15.Area = tail call fastcc i64 @STRUCT_15.Area(%RT_NOM_RefValueHeader* %5)
  ; ... pack and unpack the Int result, and return it

next:
  %8 = bitcast i8* %0 to i8* (i8*, i8*, i8*, i8*)*
  %9 = musttail call fastcc i8* %8(i8* %0, i8* %1, i8* %2, i8* %3)
  ret i8* %9
}
```

The entry calls the method directly, without using the DDT. `Area` returns `Int`, as `IShape.Area` does, so the result needs no cast.

For the example, `nom --trans -s` counts two fallbacks instead of four. The first call on `r1` is a miss and compiles `R_5_0`. The call on `r2`, which was created before that, is a known transition. The second call on `r1` runs `R_5_0`, and `r3` starts on the new start descriptor, so neither falls back.

### Specializing result casts

The record's method can declare a less precise result type than the interface method, such as `dyn` when the record is created in untyped code. Then the entry casts the result. If the interface method returns a type variable, the cast depends on the receiver: with `interface IBox<T> { fun Get() : T; }`, a record cast to `IBox<Int>` must return an `Int`, and a record of the same structure cast to `IBox<String>` a `String`. The general result cast of the interface call tag reads the receiver's imposed interfaces on every call to find the type for `T`.

The bridge has the receiver when it compiles an entry. If the receiver has exactly one imposed interface, such as `IBox<Int>`, [`GenerateBranchResultCast`](https://github.com/haoyuwuuu/monnom/blob/HEAD/sourcecode/Runtime/Runtime/IMT/NomIMTResultCast.cpp) can substitute its type arguments, and the entry's branch for this call tag casts the result to `Int`. Other records, such as one cast to `IBox<String>`, can reach the same entry. So the branch first checks that the receiver's only imposed interface is `IBox<Int>`, and otherwise uses the general cast.

### Compiling at run time

On a miss, the bridge compiles the new entry immediately ([`CompileIMTEntryFunction`](https://github.com/haoyuwuuu/monnom/blob/HEAD/sourcecode/Runtime/Runtime/IMT/NomIMTUtils.cpp)), and the program continues only when the entry is ready.

With `--trans`, the loads of the IMT slot and of the descriptor pointer must be **plain loads**, not marked as invariant. The mark tells LLVM that the value never changes. LLVM could then load the old entry once before a loop, and every iteration would take the fallback.

The runtime compiles each entry alone, and LLVM's JIT maps fresh memory pages for each compiled object. If each entry had its own page, all entries would start at the same page offset and evict each other from the instruction cache. So the runtime puts them into one shared block of memory, the [**arena**](https://github.com/haoyuwuuu/monnom/blob/HEAD/sourcecode/Runtime/Runtime/NomJIT.cpp).

## Performance

For each of six benchmarks, MonNom's generator [`nombench`](https://github.com/haoyuwuuu/monnom/tree/HEAD/sourcecode/BenchmarkGenerator) starts from the fully typed program and generates its **variations**: each interface is typed, untyped or removed, and each class is typed, untyped or replaced by records (or by lambdas, if its only method is `this`, the method that a call `o(x)` of an object `o` runs). We ran each variation in **base mode** (without `--trans`) and with `--trans`, on an Intel Core Ultra 7 265 with cores fixed at 2.4 GHz. Each time is the mean of 3 runs after 1 warm-up run; for sort, it is the mean of 10 runs after 3 warm-up runs. "x% faster" (or slower) means that the run with `--trans` takes x% less (or more) time:

| Benchmark | Variations | > 10% faster | > 3% slower | Best | Worst |
|---|--:|--:|--:|--:|--:|
| sort | 36 | 4 | 0 | 43.0% faster | 2.2% slower |
| splay | 54 | 6 | 0 | 50.3% faster | 2.5% slower |
| richards | 162 | 32 | 3 | 66.4% faster | 4.4% slower |
| fsm | 486 | 54 | 1 | 32.2% faster | 3.6% slower |
| quadT | 324 | 36 | 1 | 22.1% faster | 4.5% slower |
| suffixtree | 243 | 18 | 0 | 22.0% faster | 1.7% slower |
| Total | 1,305 | 150 | 5 | | |

Most variations, 869, stay within 1% of base mode. The speedup depends on how many interface method calls a variation makes on records. In one variation of sort, the list, node and iterator classes are replaced by records, and everything else is typed. Its 189,904,160 interface method calls on records all take the fallback in base mode. With `--trans`, only 11 do: one for each of the 7 compiled entries, plus four from records created before an entry existed. This variation runs 30.5% faster.

The slowdowns come mainly from the plain loads. In base mode, LLVM can load the descriptor pointer and the IMT slot of an object once and reuse them across calls. With `--trans`, every interface method call loads both again: the fully typed variation of sort, which has no records, executes 24% more loads. These extra loads alone cost little: the fully typed variations of the six benchmarks run between 1.4% slower (splay) and 2.5% faster (sort) with `--trans`. The other source is code placement, which the arena mostly fixes. The arena has 512 KB for code and 512 KB for data, and the variations that we checked use less than 6% of each half.

## Conclusion

- Under monotonic semantics, the method that a call tag finds on a record never changes. IMT transitions cache it in the record's descriptor, and the runtime never invalidates the cache.
- On 1,305 variations, 150 run more than 10% faster and 5 run more than 3% slower.
- Open questions: Muehlboeck and Tate prove the **dynamic gradual guarantee** for their semantics (Theorem 5.3, p. 127:19): removing types from a program that runs without errors does not change its result. We have not proved it with our freeze rule. If a record has several imposed interfaces, results whose type has type variables still use the general cast. Nothing limits the size of a graph.

## References

- Fabian Muehlboeck and Ross Tate. [Transitioning from structural to nominal code with efficient gradual typing](https://doi.org/10.1145/3485504). PACMPL 5 (OOPSLA), 2021.
- Fabian Muehlboeck and Ross Tate. [Sound gradual typing is nominally alive and well](https://doi.org/10.1145/3133880). PACMPL 1 (OOPSLA), 2017.
- Jeremy G. Siek, Michael M. Vitousek, Matteo Cimini, Sam Tobin-Hochstadt and Ronald Garcia. [Monotonic references for efficient gradual typing](https://doi.org/10.1007/978-3-662-46669-8_18). ESOP, 2015.
- Bowen Alpern, Anthony Cocchi, Stephen Fink and David Grove. [Efficient implementation of Java interfaces: invokeinterface considered harmless](https://doi.org/10.1145/504282.504291). OOPSLA, 2001.
