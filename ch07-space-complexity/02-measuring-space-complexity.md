---
title: "7.2 Measuring Space Complexity"
---

-   We measure space in the same way we measured time in Chapter 5: as a function of the length *n* of the input, considering the **worst case** among all inputs of length *n*.

:::{prf:definition} Definition 1
:nonumber: true
:label: ch7-definition-1

Let *M* be a deterministic Turing machine that halts on all inputs (a decider). The **space complexity** of *M* is the function *f*: ℕ → ℕ, where *f*(*n*) is the maximum number of tape cells that *M* scans on any input of length *n*.

If *M* is a nondeterministic Turing machine all of whose branches halt on all inputs, its space complexity *f*(*n*) is the maximum number of tape cells that *M* scans on **any branch** of its computation, for any input of length *n*.
:::

-   As with time, we say that *M* **runs in space** *f*(*n*), and we usually estimate *f*(*n*) using Big-*O* notation.

:::{prf:definition} Definition 2
:nonumber: true
:label: ch7-definition-2

Let *f*: ℕ → ℕ be a function. The **space complexity classes** SPACE(*f*(*n*)) and NSPACE(*f*(*n*)) are defined as:

SPACE(*f*(*n*)) = {*L* | *L* is a language decided by an *O*(*f*(*n*)) space deterministic Turing machine};

NSPACE(*f*(*n*)) = {*L* | *L* is a language decided by an *O*(*f*(*n*)) space nondeterministic Turing machine}.
:::

-   **Every time bound is also a space bound**: a TM that runs in time *t*(*n*) can scan at most one new cell per step, so

> TIME(*t*(*n*)) ⊆ SPACE(*t*(*n*)) and NTIME(*t*(*n*)) ⊆ NSPACE(*t*(*n*)).

-   The converse is false in general: a machine can run for a very long time inside a small amount of space (for example, a binary counter of *n* bits counts up to 2{sup}`n` using only *n* cells).

## Examples

:::{prf:example} Example 1
:nonumber: true
:label: ch7-example-1

**SAT can be solved in linear space.**

Recall from Chapter 6 that SAT = {〈φ〉 | φ is a satisfiable Boolean formula}, and that no polynomial-time algorithm is known for SAT. However, the following machine decides SAT using only linear space:

> *M*{sub}`1` = "On input 〈φ〉, where φ is a Boolean formula:
>
> 1.  For each truth assignment to the variables *x*{sub}`1`, ..., *x*{sub}`m` of φ:
>
> 2.  Evaluate φ on that truth assignment.
>
> 3.  If φ ever evaluated to 1, *accept*; if not, *reject*."

*Analysis*: *M*{sub}`1` runs in exponential time, because there are 2{sup}`m` assignments. But each iteration **reuses the same portion of the tape**: it only needs to store the current assignment (*m* ≤ *n* cells) and the work space to evaluate φ (*O*(*n*) cells). Therefore *M*{sub}`1` runs in space *O*(*n*), and

> SAT ∈ SPACE(*n*).
:::

-   Example 1 illustrates the key idea of this chapter: **exhaustive search is expensive in time but cheap in space**, because the space used to test one candidate solution can be erased and reused for the next one.

:::{prf:example} Example 2
:nonumber: true
:label: ch7-example-2

**A problem about NFAs in nondeterministic linear space.**

Let ALL{sub}`NFA` = {〈*A*〉 | *A* is an NFA and *L*(*A*) = Σ{sup}`*`}. We show that its complement, the set of NFAs that **reject at least one string**, is in NSPACE(*n*).

The idea is to **guess** a string that *A* rejects, one symbol at a time, while keeping track of the set of states *A* could be in (as in the subset construction of Chapter 2):

> *N* = "On input 〈*A*〉, where *A* is an NFA with *q* states:
>
> 1.  Place a marker on the start state of *A* (and on every state reachable from it by ε-transitions).
>
> 2.  Repeat 2{sup}`q` times:
>
> 3.  If no marker is on an accept state of *A*, *accept*.
>
> 4.  Nondeterministically select an input symbol and move the markers to simulate *A* reading that symbol.
>
> 5.  *Reject*."

*Analysis*: if *A* rejects some string, it rejects one of length at most 2{sup}`q`, because there are only 2{sup}`q` possible sets of markers (Chapter 2, subset construction). *N* only needs to store the current set of markers (*q* cells) and a counter up to 2{sup}`q` (*O*(*q*) cells in binary). Hence *N* uses *O*(*n*) space.

Notice that *N* never writes the guessed string down: **it would not fit in linear space**. It only remembers where *A* could be.
:::

:::{exercise} EPC 1
:nonumber: true

Show that the language {0{sup}`k`1{sup}`k` | *k* ≥ 0} is in SPACE(*n*), and describe a decider for it whose running time is *O*(*n*{sup}`2`). Which resource bound is tighter for this machine, time or space? (Recall machine *M*{sub}`1` of Section 5.2.)
:::

:::{exercise} EPC 2
:nonumber: true

Explain why TIME(*t*(*n*)) ⊆ SPACE(*t*(*n*)). Give an example of a machine that runs in space *O*(*n*) but needs time exponential in *n*.
:::
