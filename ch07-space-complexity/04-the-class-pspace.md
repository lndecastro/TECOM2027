---
title: "7.4 The Class PSPACE"
---

-   By analogy with the class P of Chapter 5, we define the class of problems that can be solved with a **polynomial amount of memory**.

:::{prf:definition} Definition 3
:nonumber: true
:label: ch7-definition-3

**PSPACE** is the class of languages that are decidable in polynomial space on a deterministic single-tape Turing machine:

> PSPACE = ∪{sub}`k` SPACE(*n*{sup}`k`).

**NPSPACE** is the nondeterministic counterpart:

> NPSPACE = ∪{sub}`k` NSPACE(*n*{sup}`k`).
:::

-   **For time, we do not know whether P = NP. For space, the analogous question is solved**:

:::{prf:corollary} Corollary 1
:nonumber: true
:label: ch7-corollary-1

PSPACE = NPSPACE.
:::

:::{prf:proof}
Clearly PSPACE ⊆ NPSPACE, since a deterministic machine is a particular case of a nondeterministic one. For the other direction, by Savitch's theorem NSPACE(*n*{sup}`k`) ⊆ SPACE(*n*{sup}`2k`), and the square of a polynomial is a polynomial.
:::

## Relationship with P and NP

-   We need one more class, the exponential-time analogue of P:

:::{prf:definition} Definition 4
:nonumber: true
:label: ch7-definition-4

**EXPTIME** is the class of languages that are decidable in exponential time on a deterministic single-tape Turing machine:

> EXPTIME = ∪{sub}`k` TIME(2{sup}`n^k`).
:::

:::{prf:theorem} Theorem 2
:nonumber: true
:label: ch7-theorem-2

P ⊆ NP ⊆ PSPACE = NPSPACE ⊆ EXPTIME.
:::

:::{prf:proof}
*P ⊆ NP*: shown in Chapter 5.

*NP ⊆ PSPACE*: a nondeterministic machine that runs in polynomial time can use at most polynomial space (one new cell per step), so NP ⊆ NPSPACE = PSPACE. Alternatively: every problem in NP is reducible to SAT, and SAT ∈ SPACE(*n*) (Example 1).

*PSPACE ⊆ EXPTIME*: a decider that uses *f*(*n*) space has at most 2{sup}`O(f(n))` distinct configurations (Section 7.3). Since it halts, it cannot repeat a configuration, so it runs for at most 2{sup}`O(f(n))` steps. For a polynomial *f*, this is exponential time.
:::

![The relationships among P, NP, PSPACE and EXPTIME, assuming the inclusions are proper](../figures/ch7-classes.svg)

-   **At least one of the inclusions in Theorem 2 must be proper**, because it is known that P ≠ EXPTIME (time hierarchy theorem). Most researchers believe that **all** of them are proper, but none of P ≠ NP, NP ≠ PSPACE or PSPACE ≠ EXPTIME has been proved.

:::{exercise} EPC 5
:nonumber: true

Rank the following classes from smallest to largest and indicate which inclusions are known to be proper: EXPTIME, P, PSPACE, NP, NPSPACE.
:::

:::{exercise} EPC 6
:nonumber: true

Explain in your own words why NP ⊆ PSPACE, using SAT and Example 1.
:::
