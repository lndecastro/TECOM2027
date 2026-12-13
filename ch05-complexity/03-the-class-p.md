---
title: "5.3 The Class P"
---

-   Theorems 1 and 2 illustrate important distinctions:

    -   ***Polynomial (quadratic)* difference between the time complexity of problems measured on single-tape and multi-tape deterministic TMs.**

    -   ***Exponential* difference between the time complexity of problems measured in deterministic and non-deterministic TM.**

-   **Polynomial differences in processing time are considered small, and exponential differences are considered large (Figure 11)**.

:::{prf:example} Example 9
:nonumber: true
:label: ch5-example-9

Consider the growth rate of a polynomial *n*{sup}`3` and an exponential 2*{sup}`n`*. Let *n* = 1000. In this case, *n*{sup}`3` = 1 × 10{sup}`9` and 2*{sup}`n`* is a number much larger than the number of atoms in the universe.
:::

-   Algorithms with exponential cost often arise when we solve problems through an *exhaustive search* of the solution space, called *brute force search.*

    -   The philosophy of an exhaustive search algorithm is to analyze all possible solutions to a given problem.

    -   Example: the component fixing problem presented.

:::{prf:example} Example 10
:nonumber: true
:label: ch5-example-10

A prime number is a number that is divisible only by itself and 1. Example: 2, 3, 5, 7, 11,\...

Any non-prime integer can be found by multiplying its prime factors. Example: 33 = 3 × 11.

One way to factor a number into its prime factors is to look for all the possible divisors of that number.

In this case the size of the search space is exponential.
:::

:::{exercise} EPC 13
:nonumber: true

Find the prime factors of the following numbers: 49, 129, 273, 1293.
:::

-   Brute force methods can often be avoided by having a deeper understanding of the problem or by using more efficient (*heuristic* or *informed*) techniques. In many cases, polynomial solution algorithms can be designed.

-   *Every reasonable computational model has polynomial complexity.*

:::{prf:definition} Definition 4
:nonumber: true
:label: ch5-definition-4-dup2

**P** is the class of languages decidable in polynomial time by a single-tape deterministic Turing machine:

P = ∪*{sub}`k`* TIME(*n{sup}`k`*).
:::

-   The class **P** plays a fundamental role in complexity theory and is important for two reasons:

    -   **P** is invariant for all models of computation that are polynomially equivalent to a single-tape deterministic TM; and

    -   **P** corresponds to the class of problems that are most easily solvable by a computer using traditional solution techniques.\*\*\*

##  Examples of Problems in P

-   Let us consider here some problems that can be represented by a graph.

:::{prf:example} Example 11
:nonumber: true
:label: ch5-example-11

Let PATH be the problem of determining whether there exists a path connecting nodes *s* and *t* of a directed graph:

PATH = {〈*G*, *s*, *t*〉\| *G* is a directed graph that has a direct path from *s* to *t*}.

![](../figures/image63.svg)

Figure 13: Example of a graph that has a path (PATH) from *s* to *t*.
:::

:::{prf:theorem} Theorem 3
:nonumber: true
:label: ch5-theorem-3

The PATH problem ∈ **P**.

*Proof Idea*: It is possible to prove this theorem by presenting an algorithm with polynomial cost that decides PATH.

To find a polynomial algorithm that decides PATH (solve the problem), we will employ a *graph search technique* called *breadth-first search*, which marks (labels) all nodes in a graph that are found by direct paths of length 1, 2,\..., *m* starting from *s*.

*Note*: An exhaustive search algorithm cannot solve this problem in polynomial time. If *m is* the number of nodes in the graph, then an exhaustive search algorithm requires *m*! steps to decide PATH and therefore has a factorial cost with respect to the number of nodes.

*Proof*: A polynomial algorithm *M* that solves PATH operates as follows:

*M* = Given input 〈*G*, *s*, *t*〉, where *G* is a directed graph with nodes *s* and *t*:

1.  Label the node *s*.

2.  Repeat the steps below until no more nodes are labeled:

a.  Read all edges from *G*. If an edge (*a*, *b*) is found going from a labeled node to an unlabeled node *b*, label the node *b*.

3.  If *t* is labeled, *accept*. Otherwise, *reject*.

*Analysis*:

Stages 1 and 3 of this algorithm are executed only once. Stage 2.a is executed at most *m.e* times, because each time the graph is read, except the last time, a node is labeled.

Therefore, the total complexity of the algorithm is *O*(1+1+ *m.e*) = *O*(*m.e*).
:::

:::{exercise} EPC 14
:nonumber: true

Execute, step by step, illustrating graphically, the algorithm above for the graph in Figure 13.
:::

:::{prf:example} Example 12
:nonumber: true
:label: ch5-example-12

Two numbers are *relatively prime* if 1 is the largest integer that divides both numbers:

RELPRIME = {〈*x*, *y*〉\| *x* and *y* are relatively prime}.

**Note**: Note that, for example, 10 and 21 are relatively prime, although neither of them is prime. However, 10 and 22 are not relatively prime.
:::

:::{prf:theorem} Theorem 4
:nonumber: true
:label: ch5-theorem-4

The RELPRIME problem ∈ **P**.

*Proof Idea*: This problem can be solved using an old procedure, called the *Euclidean algorithm*, which calculates the greatest common divisor of two numbers, that is, the largest integer that equally divides two numbers *x* and *y*.

Example: gcd(18,24) = 6.

*Proof*: Let *E be* the Euclidean algorithm:

*E* = Given an input 〈*x*, *y*〉, where *x* and *y* are natural numbers represented in binary:

1.  Repeat until *y* = 0.

a.  *x* ← *x* mod *y*.

b.  Replace *x* with *y*.

2.  Output *x.*

The *R algorithm* solves RELPRIME using *E* as a subroutine.

*R* = Given input 〈*x,* *y*〉, where *x* and *y* are natural numbers represented in binary:

1.  Perform *E* for 〈*x*, *y*〉.

2.  If the result is 1, *accept*. Otherwise, *reject*.

*Analysis:* In this case, it is only necessary to analyze *E*.

{u}`**See Sipser, p. 239**.`
:::

-   **Challenge**:

Prove: *Every context-free language is a member of* **P**.

-   **\
    Example 13**:

Let MST be the problem of determining the *minimum spanning tree* (*MST*) of a graph:

MST = {〈*G*, *w*〉\| *G* is a graph whose minimum spanning tree has weight *w*}.

A spanning *tree* is a subset of the edges of the graph *G* such that all nodes of *G* are connected by these edges and no cycles are formed.

A *minimum spanning tree* or *minimum cost spanning tree* is one that has the smallest total sum of weights among the spanning trees.

![](../figures/image64.svg)

Figure 14: Minimum spanning tree.

:::{prf:theorem} Theorem 5
:nonumber: true
:label: ch5-theorem-5

The MST problem∈ **P**.

*Proof*: It is possible to use a "greedy" algorithm, called Kruskal's algorithm, to find the MST:

1.  Keep for each node the *connected component* in which the node appears, using any of the selected edges of the tree. Initially no edge is selected, so every node is in a distinct connected component.

2.  Consider the edge with the smallest weight that has not yet been considered. If this edge connects two nodes that are on different connected components, then:

a.  Select this edge for the spanning tree; and

b.  Join the two connected components involved by changing the component number of all nodes in one of the two components so that the component number is the same.

If the selected edge connects two nodes of the same component, this edge does not belong to the spanning tree, as it would create a cycle.

3.  Continue considering edges until all edges have been considered, or the number of edges selected for the spanning tree is the number of nodes minus one. Note that in the latter case all nodes must be in a connected component.

In a graph with *m* nodes and *e* edges it is possible to implement this algorithm in *O*(*m* + *e* log *e*) time.

However, it is possible to implement this algorithm in a simpler way. Consider a table containing the current component of each node. Select the remaining edge with the smallest weight in *O*(*e*) time and find the components of the two nodes connected by this edge in *O*(*m*) time. If they are in different components, join all nodes with these numbers in *O*(*m*) time by reading the node table. The computational cost of this algorithm is *O*(*e*(*e* + *m*)). The cost of this algorithm is polynomial with respect to the size of the input, which can be taken as the sum of *e* plus *m*.
:::

:::{exercise} EPC 15
:nonumber: true

Execute, step by step, illustrating graphically, the algorithm above for the graph in Figure 14.
:::
