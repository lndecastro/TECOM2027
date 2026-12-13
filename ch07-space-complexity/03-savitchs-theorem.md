---
title: "7.3 Savitch's Theorem"
---

-   In Chapter 5 we saw that simulating a nondeterministic TM with a deterministic one may multiply the **time** exponentially (Theorem 2 of Chapter 5).

-   A naive simulation would suggest the same for space: a nondeterministic machine that uses *f*(*n*) space may have 2{sup}`O(f(n))` branches, and trying them one by one seems to require remembering which branches were already explored.

-   *Walter Savitch* (1970) showed that this is not the case: **space is much more robust than time**.

:::{prf:theorem} Theorem 1 (Savitch's Theorem)
:nonumber: true
:label: ch7-theorem-1

For any function *f*: ℕ → ℕ, where *f*(*n*) ≥ *n*,

> NSPACE(*f*(*n*)) ⊆ SPACE(*f*{sup}`2`(*n*)).
:::

## Configuration Graphs

-   The proof uses the notion of **configuration**, introduced in Chapter 3. Recall that a configuration *C* = *u q v* records the state, the tape contents and the head position of a TM at one moment.

-   If *M* uses *f*(*n*) cells, the number of different configurations of *M* on an input of length *n* is at most

> |*Q*| · *f*(*n*) · |Γ|{sup}`f(n)` = 2{sup}`O(f(n))`

(number of states × head positions × tape contents).

-   The **configuration graph** of *M* on input *w* has one node per configuration and an edge *C*{sub}`1` → *C*{sub}`2` whenever *C*{sub}`1` ⊢{sub}`M` *C*{sub}`2`.

-   **Deciding whether *M* accepts *w* is the same as deciding whether there is a path from the start configuration to an accepting configuration in this graph**. This connects space complexity with the PATH problem of Chapter 5 (Example 11).

## The Proof Idea: CANYIELD

-   We want to decide, deterministically and using little space, whether configuration *c*{sub}`1` can reach configuration *c*{sub}`2` in at most *t* steps.

-   *Key idea*: if *c*{sub}`1` reaches *c*{sub}`2` in at most *t* steps, then there is a **midpoint** configuration *c*{sub}`m` such that *c*{sub}`1` reaches *c*{sub}`m` in at most *t*/2 steps and *c*{sub}`m` reaches *c*{sub}`2` in at most *t*/2 steps.

-   We do not know *c*{sub}`m`, but we can **try every candidate**, one at a time, **reusing the same space** for each try (as in Example 1).

> CANYIELD = "On input *c*{sub}`1`, *c*{sub}`2` and *t*:
>
> 1.  If *t* = 1, test directly whether *c*{sub}`1` = *c*{sub}`2` or *c*{sub}`1` ⊢{sub}`M` *c*{sub}`2`. *Accept* if either test succeeds; *reject* otherwise.
>
> 2.  If *t* > 1, then for each configuration *c*{sub}`m` of *M* that uses at most *f*(*n*) space:
>
> 3.  Run CANYIELD(*c*{sub}`1`, *c*{sub}`m`, *t*/2).
>
> 4.  Run CANYIELD(*c*{sub}`m`, *c*{sub}`2`, *t*/2).
>
> 5.  If steps 3 and 4 both accept, *accept*.
>
> 6.  If no *c*{sub}`m` made both calls accept, *reject*."

:::{prf:proof}
*Proof idea of Theorem 1*: Let *N* be a nondeterministic TM that decides *A* in space *f*(*n*). We may assume *N* erases its tape and moves its head to the left end before accepting, so that there is a single accepting configuration *c*{sub}`accept`. Let *c*{sub}`start` be the start configuration of *N* on *w*, and choose *d* so that *N* has at most 2{sup}`d·f(n)` configurations. Then *N* accepts *w* if and only if *c*{sub}`start` can reach *c*{sub}`accept` in at most *t* = 2{sup}`d·f(n)` steps. The deterministic machine is:

> *M* = "On input *w*: output the result of CANYIELD(*c*{sub}`start`, *c*{sub}`accept`, 2{sup}`d·f(n)`)."

*Analysis*: each recursive call halves *t*, so the depth of the recursion is log{sub}`2` 2{sup}`d·f(n)` = *O*(*f*(*n*)). Each level of the recursion stores *c*{sub}`1`, *c*{sub}`2`, *c*{sub}`m` and *t*, which takes *O*(*f*(*n*)) space. Therefore *M* uses *O*(*f*(*n*)) × *O*(*f*(*n*)) = *O*(*f*{sup}`2`(*n*)) space.
:::

-   Compare the costs of removing nondeterminism:

| Resource | Nondeterministic bound | Deterministic simulation | Gap |
| --- | --- | --- | --- |
| Time (Chapter 5, Theorem 2) | *t*(*n*) | 2{sup}`O(t(n))` | Exponential (best known) |
| Space (Savitch) | *f*(*n*) | *O*(*f*{sup}`2`(*n*)) | Quadratic |

-   **CANYIELD is slow** (it re-computes the same sub-problems many times), but it is **frugal with memory**. This is a typical trade-off between time and space.

:::{prf:example} Example 3
:nonumber: true
:label: ch7-example-3

Consider a configuration graph with 8 configurations, *c*{sub}`0`, ..., *c*{sub}`7`, where *c*{sub}`0` is the start configuration and *c*{sub}`7` the accepting one, and the edges form the path *c*{sub}`0` → *c*{sub}`3` → *c*{sub}`5` → *c*{sub}`7`.

CANYIELD(*c*{sub}`0`, *c*{sub}`7`, 8) looks for a midpoint *c*{sub}`m` that splits the path into two halves of at most 4 steps each. One such midpoint is *c*{sub}`3`: CANYIELD(*c*{sub}`0`, *c*{sub}`3`, 4) succeeds because *c*{sub}`0` → *c*{sub}`3` is a single step, and CANYIELD(*c*{sub}`3`, *c*{sub}`7`, 4) succeeds through the midpoint *c*{sub}`5`. (Since every configuration may also "stay" where it is, a midpoint equal to *c*{sub}`1` or *c*{sub}`2` also works whenever the remaining half fits in the step budget.)

The recursion depth is log{sub}`2` 8 = 3, and at any moment only one branch of the recursion is stored: at most 3 frames of (*c*{sub}`1`, *c*{sub}`2`, *c*{sub}`m`, *t*). A breadth-first search would instead mark all reachable configurations at once. The lab in Section 7.8 compares the two methods.
:::

:::{exercise} EPC 3
:nonumber: true

For the graph of Example 3, write the full tree of calls made by CANYIELD(*c*{sub}`0`, *c*{sub}`7`, 8), stopping each branch as soon as it is decided. What is the maximum number of calls stored at the same time?
:::

:::{exercise} EPC 4
:nonumber: true

Why does the proof of Savitch's theorem fail if we try to apply the same idea to **time**? In other words, why does CANYIELD not show that NTIME(*t*(*n*)) ⊆ TIME(*t*{sup}`2`(*n*))?
:::
