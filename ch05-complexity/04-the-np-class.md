---
title: "5.4 The NP Class"
---

-   As noted in the previous section, it is possible to avoid brute force solving many problems and obtain polynomial-time solutions that exploit the characteristics of the problem being addressed.

-   However, **there are several problems for which polynomial solution algorithms are not known.**

    -   ***The reason for this is unknown*!**

-   **Let the following concepts be considered:**

    -   ***Verification*: to verify whether a given algorithm has polynomial time, simply execute it.**

    -   ***Determination*: determination means finding a polynomial time algorithm for a given problem.**

-   *Verifying a given solution is generally simpler than determining a solution.*

:::{prf:definition} Definition 5
:nonumber: true
:label: ch5-definition-5

A *verifier* for a language *A* is an algorithm *V*, where

*A* = {*w* \| *V* accepts 〈*w*, *c*〉 for some string *c*}

A verifier uses additional information (*c*) to verify whether a string *w* is a member of *A*. This information is called a ***certificate*** or proof of membership in *A*.
:::

:::{prf:definition} Definition 6
:nonumber: true
:label: ch5-definition-6

**NP** is the class of languages that have polynomial verifiers.
:::

-   **NP** class is important because it contains several problems of practical interest.

-   The term **NP** comes from the expression *nondeterministic polynomial time*, and is derived from an alternative characterization that employs nondeterministic polynomial Turing machines.

##  Examples of Problems in NP

:::{prf:example} Example 14
:nonumber: true
:label: ch5-example-14

A *Hamiltonian path* in a directed graph *G* is a directed path that traverses each node only once.

Consider the problem of testing whether a given graph has a Hamiltonian path connecting two specified nodes. Let:

HAMPATH = {〈*G*, *s*, *t*〉 \| *G* is a directed graph that has a Hamiltonian path from *s* to *t*}.

![](../figures/image65.svg)

Figure 15: Hamiltonian path between nodes *s* and *t*.

As in the case of the PATH problem, **it is possible to obtain a brute force algorithm with exponential time for the HAMPATH problem, just check if the potential path is Hamiltonian.**

***It is not known whether the HAMPATH problem is solvable in polynomial time**.*
:::

:::{prf:theorem} Theorem 6
:nonumber: true
:label: ch5-theorem-6

The HAMPATH problem∈ **NP**.

*Proof Idea*: Find a non-deterministic Turing machine that solves the HAMPATH problem in non-deterministic polynomial time.

*Proof*: Given input 〈*G*, *s*, *t*〉, where *G* is a directed graph with nodes *s* and *t*:

1.  Write a list of *m* numbers, *p*{sub}`1`,\..., *p{sub}`m`*, where *m* is the number of nodes in the graph. Each number in the list is nondeterministically selected between 1 and *m*.

2.  Look for duplicates in the list. If any are found, *reject them*.

3.  Test whether *s* = *p*{sub}`1` and *t* = *p{sub}`m`*. If either of these fails, *reject*.

4.  For each *i* between 1 and *m* − 1, check whether (*p{sub}`i`*, *p{sub}`i`*{sub}`+1`) is an edge of *G*. If any is not, *reject*. Otherwise, *accept*.

*Analysis*:

In Stage 1 the nondeterministic selection runs in polynomial time. In Stages 2 and 3, each part simply corresponds to a check, so together they run in polynomial time. Stage 4 also runs in polynomial time.

Therefore, the algorithm runs in non-deterministically polynomial time.
:::

:::{prf:example} Example 15
:nonumber: true
:label: ch5-example-15

Consider the *composite number* problem: A natural number is a composite number if it is the product of two integers greater than 1 (i.e., a composite number is not a prime number):

COMPOSITE = {*x* \| *x* = *pq*, ∀integers *p*, *q* \> 1}.

This problem is verifiable in polynomial time.
:::

-   Although we do not know of a polynomial-time algorithm for solving this problem, it is possible to easily check whether a number is composite -- all that is needed is a divisor for that number.

Just as verifying the existence of a Hamiltonian path is easier than determining its existence, verifying whether a number is composite (just finding a divisor for this number) is easier than finding an algorithm that solves this problem.

:::{prf:example} Example 16
:nonumber: true
:label: ch5-example-16

Let NHAMPATH be the complement of the HAMPATH problem.

Even if we could somehow determine that a graph does not have a Hamiltonian path, there is no known way to verify its non-existence without employing the same exponential time algorithm to make the initial determination.

Some problems are not polynomially verifiable!
:::

:::{prf:definition} Definition 7
:nonumber: true
:label: ch5-definition-7

NTIME(*t*(*n*)) = {*L* \| *L* is a language decided by a nondeterministic Turing machine of order *O*(*t*(*n*))}.
:::

-   **Corollary**:

NP = ∪*{sub}`k`* NTIME(*n{sup}`k`*)

The **NP class** is insensitive to the choice of computational models since they are all polynomially equivalent.

-   **\
    Example 17:**

A *clique* in an undirected graph is a subgraph where each pair of nodes is connected by an *edge*. A *clique* *of size* *k* is a clique containing *k* nodes.

The clique problem consists of checking whether a graph has a clique of a certain size.

![](../figures/image66.svg)

Figure 16: Clique of a graph.

CLIQUE = {〈*G*, *k*〉 \| *G* is an undirected graph with a clique *k*}.

:::{prf:theorem} Theorem 7
:nonumber: true
:label: ch5-theorem-7

The CLICK problem ∈ **NP**.

*Test Idea*: The click is the certificate.

*Proof*: The following *V* is a verifier for CLIQUE.

*V* = Given input 〈〈*G*, *k*〉, *c*〉:

1.  Test whether *c* is a set of *k* nodes in *G*.

2.  Test whether *G* contains all edges connecting the nodes in *c*.

3.  If both are satisfied, *accept*; otherwise *reject*.

*Alternative Test*: The following *N* is a NDTM that decides the CLICK.

*N* = Given input 〈*G*, *k*〉, where *G* is a graph:

1.  Nondeterministically select a subset *c* of *k* nodes from *G*.

2.  Test whether *G* contains all edges connecting the nodes in *c*.

3.  If yes, *accept*; if not, *reject*.
:::

-   **\
    Example 18:**

Let the SUBSET-SUM problem be one in integer arithmetic. There is a collection of numbers *x*{sub}`1`,\..., *x{sub}`k`* and a target number *t*. The goal is to determine whether a set of numbers contains a subset whose sum is *t*:

SUBSET-SUM = {〈*S*, *t*〉 \| *S* = {*x*{sub}`1`,\..., *x{sub}`k`*} and for some {*y*{sub}`1`,\..., *y{sub}`l`*} ⊆{*x*{sub}`1`,\..., *x{sub}`k`*}, we have ∑*{sub}`i` y{sub}`i`*= *t*}.

E.g. 〈{2,3,4,5,9,11},8〉 ∈ SUBSET-SUM because 5 + 3 = 8.

:::{prf:theorem} Theorem 8
:nonumber: true
:label: ch5-theorem-8

The SUBSET-SUM problem ∈ **NP**.

*Proof Idea*: The subset is the certificate.

*Proof*: The following *V* is a verifier for SUBSET-SUM.

*V* = Given input 〈〈*S*, *t*〉, *c*〉:

1.  Test whether *c* is a collection of numbers that sum to *t*.

2.  Test whether *S* contains all numbers in *c*.

3.  If both are satisfied, *accept*; otherwise *reject*.

*Alternative Proof*: The following *N* is a MTND that decides the SUBSET-SUM.

*N* = Given input 〈*S*, *t*〉:

4.  Nondeterministically select a subset *c* of numbers in *S*.

5.  Test whether *c* is a collection of numbers that sum to *t*.

6.  If yes, *accept*; if not, *reject*.
:::

:::{exercise} EPC 16
:nonumber: true

In the *traveling salesman* problem (TSP), a salesperson needs to visit *n* cities exactly once using the minimum-cost route. Assume that it is possible to reach the others from any city. One way to solve this problem is to use a brute-force algorithm (exhaustive search) that operates as follows: find all possible routes; calculate the cost of each route; choose the lowest-cost route. How complex is this algorithm? Is it feasible to run it for instances with a large number of cities *n*?
:::
