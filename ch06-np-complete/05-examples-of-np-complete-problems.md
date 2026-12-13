---
title: "6.5 Examples of NP-Complete Problems"
---

-   In this section we will present additional theorems showing that several languages (problems) are NP-complete.

-   The process of discovering new NP-complete problems has two important effects:

    -   When we discover that a problem is NP-complete, it is implied that there is little chance of finding an efficient algorithm to solve it. In this case, we are encouraged to use heuristics, partial solutions, approximations, or other ways to avoid an exhaustive search.

    -   Each time a new problem *P* is added to the list of NP-complete problems, we further reinforce the idea that all NP-complete problems require exponential time to solve. The effort invested in trying to find a polynomial algorithm to solve *P* is also, even if unnoticed, invested in trying to verify that **P** = **NP**. The accumulation of all the failed attempts to show that **P** = **NP** contributes to the belief that these classes are different and, therefore, that all NP-complete problems require exponential time to solve.

-   The general idea to check whether a given problem is NP-complete is to perform a polynomial reduction of the 3SAT problem to the language in question, although in particular cases it is possible to reduce from other more convenient NP-complete languages.

-   The vast majority of NP-complete problems are of the combinatorial type.

-   During the polynomial reduction process, we will look for structures in the language that can simulate the variables and clauses in Boolean formulas. These structures are called *gadgets*.

:::{prf:example} Example 4
:nonumber: true
:label: ch6-example-4

In the reduction from 3SAT to CLIQUE presented in Theorem 2, single nodes were used to simulate variables and triples of nodes were used to simulate clauses.
:::

-   A node may or may not be a member of a clique, which corresponds to a variable that may or may not be true in a valid truth-value assignment.

-   Each clause must contain a truthy literal that corresponds to the form in which each triple must contain a node in the clique if the target size is to be achieved.

:::{prf:corollary} Corollary 1
:nonumber: true
:label: ch6-corollary-1

CLIQUE is NP-complete.
:::

## Independent Sets

-   Let *G be* an undirected graph. A subset *I* of nodes in *G* is an *independent set* (IS) if no pair of nodes in *I* is connected by an edge from *G*. An independent subset is *maximal* if it is the largest independent subset of nodes in this graph.

:::{prf:example} Example 5
:nonumber: true
:label: ch6-example-5

![](../figures/image69.svg)

Figure 18: The set formed by nodes 1 and 4, {1,4} is the maximum independent set of nodes in the illustrated graph.
:::

:::{prf:theorem} Theorem 6
:nonumber: true
:label: ch6-theorem-6

The IS problem is NP-complete.

*Proof Idea*: 1) Prove that IS∈ **NP**, 2) present a polynomial reduction of the 3SAT problem to IS and then 3) show that φit is satisfied if and only if *G* has an independent set of size *m*.

*Proof*:

1\) To prove that IS∈ **NP,** given a graph *G* and a boundary *k,* determine *k* nodes at random and check if they are independent.

2\) Polynomial reduction from 3SAT to IS:

-   Let φ = (*e*{sub}`1`) ∧ (*e*{sub}`2`) ∧\... ∧ (*e{sub}`m`*) be a 3CNF-formula.

-   Construct a graph *G* from φwith 3 *m* nodes (*i*, *j*), 1 ≤ *i* ≤ *m* and *j* = 1, 2, or 3. The node (*i*, *j*) represents the *j*-th literal in the clause *e{sub}`i`*.

See example in Figure 3:

φ= (*x*{sub}`1` ∨ *x*{sub}`2` ∨ *x*{sub}`3`) ∧ (¬*x*{sub}`1` ∨ *x*{sub}`2` ∨ *x*{sub}`4`) ∧ (¬*x*{sub}`2` ∨ *x*{sub}`3` ∨ *x*{sub}`5`) ∧ (¬*x*{sub}`3` ∨ ¬*x*{sub}`4` ∨ ¬*x*{sub}`5`)

![](../figures/image70.svg)

Figure 19: Construction of an independent set of nodes from a satisfiable 3-CNF Boolean expression.

The "trick" in constructing the graph *G* is to use edges to force any independent set with *m* nodes to represent a way to satisfy the formula φ.

The main ideas behind graph construction are:

-   Ensure that only one node corresponding to a given clause can be chosen. To do this, edges are placed between all pairs of nodes in a column.

-   Prevent nodes from the independent set from being chosen if they represent complementary literals. To do this, edges are placed between the complementary nodes.

The limit *k* for the constructed graph *G* is *m*.

The process of constructing the graph requires time proportional to the square of the length of φ.

3\) Now it remains to show that φit is satisfied if and only if *G* has an independent set of size *m*.

(Proof of the {u}`if` part): An independent set must not include two nodes from the same clause. Thus, if there is an independent set of size *m*, this set must include exactly one node from each clause.

Furthermore, an independent set must not include nodes that correspond to a variable and its complement, since pairs of these nodes have a connecting edge.

Thus, the independent set *I* of dimension *m* results in an assignment of truth values *T* for φ as follows.
:::

-   If a node corresponding to variable *x* is in *I*, let *T*(*x*) = 1; if a node corresponding to the complement of a variable ¬*x* is in *I*, let *T*(*x*) = 0. If there is a node in *I* that corresponds to either *x* or ¬*x*, choose *T*(*x*) arbitrarily.

In this case *T* satisfies φ, since each clause of φhas the node corresponding to one of its literals in *I*, and *T* is chosen such that the literal has truth value TRUE. Thus, when an independent set of size *m* exists, then φis satisfied.

(Proof of part {u}`only if`): Now suppose that φ is satisfied by some truth-value assignment *T*. Since *T* makes every clause φ TRUE, it is possible to identify a literal for each clause that *T* makes TRUE. If there is more than one possibility, choose one at random.

Construct a set of *m* nodes *I* by choosing the one corresponding to the literal selected from each clause.

*I* is an independent set!

##  Vertex Cover

-   If *G* is an undirected graph, a *vertex cover* (node cover) of *G* is a subset of nodes where every edge of *G* touches at least one of these nodes.

    -   The vertex cover problem asks for the size *k* of the smallest vertex cover, that is, the *minimum node cover*.

-   Let:

VERTEX-COVER = {〈*G*, *k*〉 \| *G* is an undirected graph that has a vertex cover with *k*-vertices}

![](../figures/image71.svg)

:::{prf:theorem} Theorem 7
:nonumber: true
:label: ch6-theorem-7

The VERTEX-COVER problem is NP-complete.

*Proof Idea*: Present a polynomial reduction of the 3SAT problem to VERTEX-COVER and, therefore, show that φ it is satisfied if and only if *G* has a vertex cover with *k* nodes.

*Proof*: The reduction maps a Boolean formula φ to a graph *G* and a value *k*.

Every edge in *G* must touch at least one node in the vertex cover, so that a natural gadget for a variable is a single edge.

Setting this variable to TRUE corresponds to selecting the node on the left to cover the vertex, and a value of FALSE corresponds to selecting the node on the right.

Clause gadgets are a bit more complex. Each clause gadget is a triple of nodes labeled with the three literals of the clause. These three nodes are connected to each other and to the gadget nodes of the variables that have identical labels.

Thus, the total number of nodes in *G* is 2*m* + 3*l*, where φ it has *m* variables and *l* clauses. Let *k* = *m* + 2*l*.

![](../figures/image72.svg)

Figure 20: Graph produced by the reduction of φ = (*x*{sub}`1` ∨ *x*{sub}`1` ∨ *x*{sub}`2`) ∧ (¬*x*{sub}`1` ∨ ¬*x*{sub}`2` ∨ ¬*x*{sub}`2`) ∧ (¬*x*{sub}`1` ∨ *x*{sub}`2` ∨ *x*{sub}`2`). *k* = 8.

To prove that this reduction works, we need to prove that φ it is satisfied if and only if *G* has a vertex cover with *k* nodes.

We start with a truth assignment that satisfies φ. Let's place the gadget nodes of the variables that correspond to the TRUE literals of the truth assignment in the vertex cover.

Next, we select a TRUE literal in each clause and put the remaining two gadget nodes of each clause into the vertex cover. We now have a total of *k* nodes. They cover all edges because the gadget edges of all variables are covered, all three gadget edges of each clause are covered, and all edges between the gadgets of variables and clauses are covered. Therefore, *G* has a vertex cover with *k* nodes.

Given that *G* has a vertex cover with *k* nodes, we show that φ is satisfied by constructing the truth-value assignment. Taking the nodes of the gadgets of the variables in the vertex cover as TRUE, we have a truth-value assignment that satisfies φ, since each of the three edges connecting the gadgets of the variables with the gadget of each clause is covered and only two nodes of the gadget of the clause are in the vertex cover. Therefore, one of the edges must be covered by a node of a gadget of a variable and thus this truth-value assignment satisfies the corresponding clause.
:::

-   Another way to prove Theorem 7 (Vertex Cover ∈ NP-complete) is through the use of independent sets.

-   The vertex cover problem is closely related to the independent sets problem.

    -   *The complement of an independent set is a node cover and vice versa.*

-   *Another Proof for Theorem 7*: Present a polynomial reduction from the IS problem to VERTEX-COVER and therefore show that *G* has an independent set of size *k* if and only if *G* has a node cover of size *n* − *k*.

Let a graph *G* with lower bound *k* be an example of the independent set problem. Let *G* have *n* nodes, construct a *G* with upper bound *n* − *k* as an example of the node coverage problem.

-   *G* has an independent set of size *k* if and only if *G* has a node cover of dimension *n* − *k.*

(Proof of {u}`if`) Let *N be* the set of nodes of *G* and let *C be* the cover of nodes of size *n* − *k*. *N* − *C* is an independent set. (Check by contradiction.)

(Proof of {u}`only if`) Assume that *I* is an independent set of *k* nodes. *N* − *I* is a nodes coverage of dimension *n* − *k*. (Proof by contradiction)
