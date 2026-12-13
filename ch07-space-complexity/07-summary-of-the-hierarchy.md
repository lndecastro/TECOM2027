---
title: "7.7 Summary: The Complexity Hierarchy"
---

-   Putting together the results of Chapters 5, 6 and 7, we obtain the following chain of inclusions:

> L ⊆ NL ⊆ P ⊆ NP ⊆ PSPACE = NPSPACE ⊆ EXPTIME.

![The complexity classes studied in the course, assuming every inclusion is proper](../figures/ch7-hierarchy.svg)

| Class | Resource | Model | Typical complete problem | Where |
| --- | --- | --- | --- | --- |
| L | *O*(log *n*) space | Deterministic | (not studied) | Section 7.6 |
| NL | *O*(log *n*) space | Nondeterministic | PATH | Section 7.6 |
| P | Polynomial time | Deterministic | (not studied) | Chapter 5 |
| NP | Polynomial time | Nondeterministic | SAT, 3SAT, CLIQUE, VERTEX-COVER | Chapters 5 and 6 |
| PSPACE = NPSPACE | Polynomial space | Either | TQBF, generalized geography | Sections 7.4 and 7.5 |
| EXPTIME | Exponential time | Deterministic | Generalized chess | Section 7.4 |

-   **What is known**:

    -   NL ⊊ PSPACE and P ⊊ EXPTIME (by the *hierarchy theorems*, which state that more space, or more time, lets a machine decide strictly more languages);
    -   therefore, at least one inclusion between NL and PSPACE is proper, and at least one between P and EXPTIME is proper;
    -   NSPACE(*f*(*n*)) ⊆ SPACE(*f*{sup}`2`(*n*)) (Savitch) and NL = coNL (Immerman–Szelepcsényi).

-   **What is open**: whether L = NL, NL = P, P = NP, NP = PSPACE, or PSPACE = EXPTIME. Most researchers believe all of these inclusions are proper.

-   **Practical message**: if a problem is shown to be NP-complete (Chapter 6) or PSPACE-complete (this chapter), we should not expect an efficient exact algorithm. As discussed in Chapter 1, this justifies accepting suboptimal solutions and using alternative techniques such as **heuristics and bioinspired computing**, which is the subject of Chapter 8.

:::{exercise} EPC 11
:nonumber: true

For each problem below, give the smallest class in the table above that is known to contain it, and justify your answer: (a) deciding whether a DFA accepts a string *w*; (b) PATH; (c) SAT; (d) the formula game; (e) deciding whether a graph has a clique of size *k*.
:::

:::{exercise} EPC 12
:nonumber: true

Suppose someone proves that TQBF ∈ NP. What would follow for the classes NP, coNP and PSPACE? Justify your answer using the definition of PSPACE-completeness.
:::
