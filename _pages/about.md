---
permalink: /
title: "Haoyu's Homepage"
layout: home
redirect_from:
  - /about/
  - /about.html
# shown at the top of the page, under the name and beside the photo (Markdown)
intro: >-
  I'm a second-year PhD student in the School of Computing at the Australian National University, advised by [Fabian Muehlboeck](https://users.cecs.anu.edu.au/~fabian.muehlboeck/#about), [Alex Potanin](https://potanin.github.io/), and [Antony Hosking](https://hosking.github.io/). I work on programming languages, mainly on gradual typing.
---

My research is on gradual typing, which lets typed and untyped code be mixed in one program. To keep the types sound, the runtime has to check untyped values when they reach typed code, and these checks can make programs much slower. I study what these checks cost and how to make them cheap through language semantics design and implementation.

Before coming to ANU, I received my bachelor's degree in Computer Science from Northeastern University (China) in 2023. For my thesis, supervised by Prof. Daling Wang and Dr. Shuai Hou, I built [a compiler for a subset of C](https://github.com/haoyuwuuu/c2rvcompiler). I then spent a year at Fudan University doing research on operating systems and profiling tools.

## Publications

{% comment %}
  Newest first. Each entry: the title in bold, the authors, then the venue in italics with the links after it. "{: .publications}" right under the list gives it this form (styles in _sass/_home.scss).

  To add a paper, copy this to the top of the list and fill it in. Use as many links as you need, or none; for a paper not yet out, write e.g. *Under review* in place of the venue.

- **Title of the Paper**<br>
  First Author, **Haoyu Wu**, Third Author<br>
  *PLDI 2027* [[Paper]](https://doi.org/...) [[Artifact]](https://zenodo.org/...) [[Slides]](/files/slides.pdf)

  Keep these two rules, or the list loses its form:
  - no blank line between entries: one would wrap every entry in a paragraph and space them further apart;
  - "{: .publications}" directly under the last entry, with no blank line before it: with one, the list shows its bullets again and the style goes to the next heading.
{% endcomment %}

- **Type-Safe Monotonic Object Evolution**<br>
  Alexandra Mirrlees-Black, **Haoyu Wu**, Gregor Richards, Fabian Muehlboeck<br>
  *OOPSLA 2026* [[Paper]](https://dl.acm.org/doi/pdf/10.1145/3798252)
{: .publications}

## Projects

{% comment %}
  Newest first. Each entry: the name in bold, what the project is in at most three lines on the page (about 300 characters), then the links. "{: .projects}" right under the list styles it like the publications (_sass/_home.scss).

  To add a project, copy this to the top of the list and fill it in. Write the text on one line, indented by two spaces. Link a post on this site by its path, as the MonNom entry does.

- **Name of the Project**<br>
  One or two sentences on what it is.<br>
  [[Code]](https://github.com/haoyuwuuu/...)

  The same two rules as for the publications: no blank line between entries, and "{: .projects}" directly under the last one. A line of only spaces counts as blank.
{% endcomment %}

- **MonNom**<br>
  A gradually typed object-oriented language by  [Muehlboeck and Tate](https://doi.org/10.1145/3485504) (OOPSLA 2021), for moving code from untyped records and lambdas to typed classes and interfaces. It is sound, and its casts are cheap because a cast writes the interface into the untyped value, which keeps it for the rest of the run.<br>
  [[Code]](https://github.com/haoyuwuuu/monnom) [[Blog]](/MonNom-and-IMT-transitions/)
{: .projects}

<!--
## Talks

## Others

## Personal
-->
