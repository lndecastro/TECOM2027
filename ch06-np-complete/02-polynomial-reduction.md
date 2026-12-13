---
title: "6.2 Polynomial Reduction"
---

-   **A *reduction* is a way of converting a problem *A* into another problem *B* such that the solution to the second problem, *B*, can be used to solve the first problem, *A***.

    -   Everyday example: The problem of finding an address in the New York city can be reduced to the problem of obtaining a map of the city.

-   The main methodology to prove that a given problem *B* cannot be solved in polynomial time (*B* ∉ **P**) is the reduction of a problem *A* (*A* ∉ **P**) to *B*.

![](../figures/image67.svg)

-   Suppose the goal is to prove the statement "if *B* ∈ **P**, then *A* ∈ **P**".

    -   As we propose that *A* ∉ **P**, we could also propose that *B* ∉ **P**.

    -   However, the existence of the algorithm called "Build" in the figure above is not enough to prove this statement.

-   *When a problem A can be efficiently reduced to a problem B, an efficient solution of B can be used to solve A efficiently.*

:::{prf:definition} Definition 1
:nonumber: true
:label: ch6-definition-1

A function *f*: ∑\*→ ∑\* is a *function computable in polynomial time if some* polynomial-time Turing machine *M exists and halts with only f*(*w*) in its tape, when started with *w*.
:::

:::{prf:definition} Definition 2
:nonumber: true
:label: ch6-definition-2

A language *A* is reducible in polynomial time to language *B*, written *A* ≤{sub}`P` *B*, if a polynomial-time computable function *f:* ∑\*→ ∑\* exists, where for each *w*,

*w* ∈ *A* ↔ *f*(*w*) ∈ *B*.

The function *f* is called the *polynomial-time reduction* of *A* to *B*.
:::

-   If a language is polynomially reducible to another language that has a polynomial solution, then it is possible to obtain a polynomial solution for the first language according to the following theorem:

:::{prf:theorem} Theorem 1
:nonumber: true
:label: ch6-theorem-1

If *A* ≤{sub}`P` *B* and *B* ∈ **P**, then *A* ∈ **P**.

*Proof*: Let *M* be a polynomial algorithm that decides *B* and *f* be a polynomial reduction of *A* to *B.* It is possible to describe a polynomial algorithm *N* that decides *A:*

*N* = Given input *w*:

1.  Calculate *f*(*w*).

2.  Execute *M* for input *f*(*w*) and read the output of *M*.

If *w* ∈ *A*, then *f*(*w*) ∈ *B* because *f* is a reduction of *A* to *B*.
:::

##  Example: Satisfiability Problem

-   The satisfiability problem (SAT) tests whether a Boolean expression is satisfied.

-   This problem can be shown to be NP-complete by explicitly reducing the language of any polynomial NDTM to the satisfiability problem.

:::{prf:example} Example 1
:nonumber: true
:label: ch6-example-1

Consider the following Boolean expression:

*E* = *x* ∨ (*x* ∧ ¬*y*)

The *truth values* *T*(*x*) = 1 and *T*(*y*) = 0 result in a value *E*(*T*) = 1 for the Boolean expression, i.e., the expression is said to be satisfied.

A Boolean expression is said *to be satisfied* if there exists at least one truth value *T* that satisfies the expression.

Other truth values that satisfy the expression *E* above are: *T*(*x*) = 1 and *T*(*y*) = 1, since even though the second term is 0 (FALSE), the first term is 1 (TRUE).
:::

:::{prf:example} Example 2
:nonumber: true
:label: ch6-example-2

The Boolean expression below cannot be satisfied:

*E* = *x* ∧ (¬*x* ∨ *y*) ∧ ¬*y.*
:::

-   Check it out!

-   After introducing the SAT problem, we will consider a particular case of it, called 3SAT, to illustrate reducibility.

-   Let a *literal* be a Boolean variable or its negation (*x* or ¬*x*), and a *clause* be a set of literals linked by the connective ∨.

    -   A Boolean formula is said to be in *conjunctive normal form* (CNF), called a CNF-formula, if it is composed of several clauses connected with ∧.

    -   The formula is said to be a 3CNF-formula if all clauses have three literals, as exemplified below:

(*x*{sub}`1` ∨ *x*{sub}`2` ∨ ¬*x*{sub}`3`) ∧ (¬*x*{sub}`1` ∨ *x*{sub}`2` ∨ *x*{sub}`3`)

:::{prf:example} Example 3
:nonumber: true
:label: ch6-example-3

Let 3SAT = {〈φ〉\| φ is a 3CNF-formula that can be satisfied}.

In a satisfiable CNF formula, each clause must contain at least one literal with specified value 1.

The theorem below presents a polynomial reduction of the 3SAT problem to the CLIQUE problem studied in the previous Chapter.
:::

:::{prf:theorem} Theorem 2
:nonumber: true
:label: ch6-theorem-2

3SAT is polynomially reducible to the CLIQUE problem.

*Proof Idea*: The polynomial reduction of the 3SAT problem to the CLIQUE problem reduces formulas to graphs. In the constructed graphs, cliques of specific size correspond to specifications that satisfy the formula. The graph structures are designed to mimic the behavior of variables and clauses.

*Proof:* Let φ be a formula with *k* clauses such that

φ = (*a*{sub}`1` ∨ *b*{sub}`1` ∨ *c*{sub}`1`) ∧ (*a*{sub}`2` ∨ *b*{sub}`2` ∨ *c*{sub}`2`) ∧ \... ∧ (*a{sub}`k`* ∨ *b{sub}`k`* ∨ *c{sub}`k`*)

The reduction of *f* generates the string 〈*G*, *k*〉, where *G* is an undirected graph as defined below:

-   The nodes of *G* are organized into *k* groups of three nodes each called *triples*, *t*{sub}`1`,\..., *t{sub}`k`*.

-   Each triple corresponds to one of the clauses in φ, and each node in a triple corresponds to a literal in the associated clause.

-   Label each node in *G* with its literal counterpart in φ.

-   The edges of *G* connect all but two types of pairs of nodes in *G*:

1.  no edge is present between nodes in the same triple; and

2.  no edge is present between complementary nodes.

![](../figures/image68.svg)

Figure 17: Graph produced by the reduction of φ= (*x*{sub}`1` ∨ *x*{sub}`1` ∨ *x*{sub}`2`) ∧ (¬*x*{sub}`1` ∨ ¬*x*{sub}`2` ∨ ¬*x*{sub}`2`) ∧ (¬*x*{sub}`1` ∨ *x*{sub}`2` ∨ *x*{sub}`2`)

φ is satisfied if and only if *G* has a clique *k*.
:::

-   Assume there is a truth-value assignment that satisfies φ.

-   In this truth-value assignment, at least one literal is true in each clause.

-   In each triple of *G,* we select a node corresponding to a literal with True value (1) in the truth-value assignment.

-   The selected nodes form a *k-clique*.

-   Theorems 1 and 2 state that if CLIQUE can be solved in polynomial time, then so can 3SAT.

-   At first glance, the connection between these two problems seems unintuitive, as superficially they are quite different.

-   However, polynomial reduction allows us to link their complexities.
