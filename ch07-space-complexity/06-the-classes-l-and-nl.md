---
title: "7.6 The Classes L and NL"
---

-   So far all space bounds were at least linear, *f*(*n*) ≥ *n*, because the machine has to read its whole input, which already occupies *n* cells.

-   To study machines that use **less memory than the size of their input**, we change the model slightly.

## The Two-Tape Model

-   The machine has two tapes:

    -   a **read-only input tape**, containing the input, which the machine can read but not modify; and
    -   a **read/write work tape**, which is the only tape whose use we count.

-   The head of the input tape must stay on the input. **Only the cells scanned on the work tape count toward the space complexity**.

-   This is the model of a program that reads a very large file (for example, a database or a graph) from disk and keeps only a few counters and pointers in memory.

:::{prf:definition} Definition 7
:nonumber: true
:label: ch7-definition-7

**L** is the class of languages decidable in logarithmic space on a deterministic Turing machine (with a read-only input tape):

> L = SPACE(log *n*).

**NL** is the class of languages decidable in logarithmic space on a nondeterministic Turing machine:

> NL = NSPACE(log *n*).
:::

-   **Why logarithmic space?** A work tape of *O*(log *n*) cells can store a constant number of **counters** and **pointers** into the input, because a number between 0 and *n* needs only log{sub}`2` *n* bits.

:::{prf:example} Example 5
:nonumber: true
:label: ch7-example-5

The language *A* = {0{sup}`k`1{sup}`k` | *k* ≥ 0} is in L.

In Chapter 5, machine *M*{sub}`1` decided *A* by crossing off 0s and 1s on its tape, which uses linear space. With a read-only input tape we cannot cross off symbols, but we can **count**:

> *M* = "On input *w*:
>
> 1.  Scan the input and *reject* if a 0 is found to the right of a 1.
>
> 2.  Count the number of 0s and the number of 1s, writing both counts in binary on the work tape.
>
> 3.  If the two counts are equal, *accept*; otherwise, *reject*."

The counters are at most *n*, so each takes *O*(log *n*) cells. Hence *A* ∈ SPACE(log *n*) = L.
:::

:::{prf:example} Example 6
:nonumber: true
:label: ch7-example-6

The problem PATH = {〈*G*, *s*, *t*〉 | *G* is a directed graph that has a directed path from *s* to *t*} of Chapter 5 (Example 11) is in NL.

In Chapter 5 we decided PATH in polynomial time by **labeling** nodes, which needs one mark per node (linear space). A nondeterministic machine can instead **guess the path one node at a time**:

> *N* = "On input 〈*G*, *s*, *t*〉, where *G* has *m* nodes:
>
> 1.  Let the current node be *s*; set a step counter to 0.
>
> 2.  Repeat until the counter reaches *m*:
>
> 3.  If the current node is *t*, *accept*.
>
> 4.  Nondeterministically select an edge leaving the current node, move to its endpoint, and increment the counter.
>
> 5.  *Reject*."

The work tape only stores the current node and the counter, each a number up to *m*, which takes *O*(log *n*) cells. Hence PATH ∈ NL.

It is **not known** whether PATH ∈ L. A deterministic log-space algorithm for PATH would show that L = NL.
:::

## NL-Completeness

-   To define the hardest problems in NL, polynomial-time reductions are too strong (every problem in NL is already in P). We use reductions computed in logarithmic space.

:::{prf:definition} Definition 8
:nonumber: true
:label: ch7-definition-8

A **log-space transducer** is a TM with a read-only input tape, a write-only output tape and a read/write work tape of *O*(log *n*) cells. A function computed by a log-space transducer is **log-space computable**.

Language *A* is **log-space reducible** to language *B*, written *A* ≤{sub}`L` *B*, if *A* is mapping reducible to *B* (Chapter 4) by a log-space computable function.

A language *B* is **NL-complete** if *B* ∈ NL and every *A* in NL is log-space reducible to *B*.
:::

:::{prf:theorem} Theorem 4
:nonumber: true
:label: ch7-theorem-4

PATH is NL-complete.
:::

:::{prf:proof}
*Proof idea*: PATH ∈ NL by Example 6. Let *A* be decided by a nondeterministic TM *M* in space *O*(log *n*). Given *w*, a log-space transducer writes down the **configuration graph** of *M* on *w* (Section 7.3): its nodes are the configurations of *M*, each of which takes *O*(log *n*) cells to describe (the input is not part of it, since the input tape is read-only), and its edges are the pairs *c*{sub}`1` → *c*{sub}`2` with *c*{sub}`1` ⊢{sub}`M` *c*{sub}`2`. Then *M* accepts *w* if and only if this graph has a path from the start configuration to an accepting one.
:::

:::{prf:corollary} Corollary 2
:nonumber: true
:label: ch7-corollary-2

NL ⊆ P.
:::

-   *Reason*: every language in NL is log-space reducible to PATH, a log-space reduction runs in polynomial time, and PATH ∈ P (Chapter 5).

-   Finally, we state without proof a surprising result proved independently by Immerman and Szelepcsényi in 1987, which has no known counterpart for time:

:::{prf:theorem} Theorem 5 (Immerman–Szelepcsényi)
:nonumber: true
:label: ch7-theorem-5

NL = coNL, that is, the complement of every language in NL is also in NL.
:::

-   In particular, the complement of PATH (the set of graphs with **no** path from *s* to *t*) is in NL. Compare with the open question of whether NP = coNP.

:::{exercise} EPC 9
:nonumber: true

Show that the language of balanced parentheses over {(, )} is in L. (*Hint*: one counter is enough.)
:::

:::{exercise} EPC 10
:nonumber: true

Execute machine *N* of Example 6, step by step, on the graph of Figure 13 of Chapter 5 (used in EPC 14 of Section 5.3). Show the contents of the work tape after each step of one accepting branch.
:::
