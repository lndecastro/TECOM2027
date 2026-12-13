---
title: "6.3 Formal Definition of NP-Complete Problems"
---

-   *L* is said to be NP-complete if:

    -   *L* ∈ **NP**.

    -   For every language *L*' ∈ **NP** there is a polynomial reduction from *L*' to *L*.

:::{prf:theorem} Theorem 3
:nonumber: true
:label: ch6-theorem-3

If *B* is NP-complete and *B* ∈ **P**, then **P** = **NP**.
:::

:::{prf:theorem} Theorem 4
:nonumber: true
:label: ch6-theorem-4

If *B* is NP-complete and *B* ≤{sub}`P` *C*, *C* ∈ **NP,** then *C* is NP-complete.
:::

-   **Exercise 1**:

Prove Theorems 3 and 4.

##  The Cook-Levin Theorem

-   The Cook-Levin Theorem implies that the problem of satisfying Boolean formulas cannot be solved in polynomial time.

-   Having shown that this problem cannot be solved in polynomial time, we will show that it can be reduced to several other problems that are therefore also intractable.

-   Given an NP-complete problem, it is possible to obtain other NP-complete problems by performing a polynomial reduction of this one.

-   However, defining the first NP-complete problem is more difficult.

-   Let us do this by proving that the SAT problem is NP-complete.

:::{prf:theorem} Theorem 5
:nonumber: true
:label: ch6-theorem-5

SAT is NP-complete.

*Proof Idea*: Two things must be shown:

-   First it is necessary to show that the SAT problem ∈ **NP**, that is, it is necessary to design a non-deterministic polynomial TM that finds an assignment of truth values for a given formula φ and accepts it if this assignment of truth values satisfies φ.

-   Next, it is necessary to show that SAT is NP-complete, that is, that any language in NP is reducible in polynomial time to the SAT problem.

To show that SAT is NP-complete, perform a polynomial-time reduction of each language *A* ∈ **NP** to SAT. The reduction to *A* takes a sentence *w* and produces a Boolean formula φ that simulates the **NP machine** for *A*, given input *w*. If the machine accepts, φ has a truth-value assignment that results in a true formula corresponding to a computation that results in an accept state. If the machine does not accept, then no truth-value assignment satisfies φ.
:::

-   **Note**: A Boolean formula can contain the Boolean operations AND, OR, and NOT, and these operations form the basis of the circuits used in electronic computers.

    -   *Therefore, it is possible to design a Boolean formula to simulate a Turing machine.*
