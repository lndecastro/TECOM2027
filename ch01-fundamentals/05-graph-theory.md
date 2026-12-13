---
title: "1.5 Graph Theory"
---

-   *Graph theory* is used to study *graphs* and constitutes a powerful tool in computer theory and also has several practical applications, such as in *combinatorial optimization*.

-   Consider the map shown in the figure below illustrating several Brazilian cities and their possible air connections.

-   Each city in this figure corresponds to a *vertex*, *point* or *node*, and each link connecting the nodes is called a *link* or *edge*.

-   This type of object or graphical representation is called a *graph* and represents a set of nodes possibly connected by edges.

-   A graph *G* can therefore be defined as being a set *V* of vertices (nodes) and a set *E* of edges connecting pairs of vertices of *V*: *G* = 〈*V*, *E*〉.

-   Put another way, a graph is a 2-tuple given by *G* = 〈*V*, *E*〉.

-   Therefore, *V* = {*v*{sub}`0`, *v*{sub}`1`,..., *v{sub}`N`*} is the set of nodes of *G*, and *E* = {(*v{sub}`i`,* *v{sub}`j`*): *i* ≠ *j*} is the set of edges of *G*.

-   A *path* in a graph *G* corresponds to an alternating sequence of vertices and edges.

-   When there is no ambiguity, a path can be denoted by its sequence of vertices (*v*{sub}`0`, *v*{sub}`1`,..., *v{sub}`N`*).

-   A path is said to be *closed* if *v*{sub}`0` = *v{sub}`N`*.

-   A graph is said to be *connected* when there is at least one edge connecting each of its nodes, that is, when there is a path between any two vertices.

![](../figures/image4.svg)

Figure 2: Map of Brazil with some cities represented as *nodes* in a graph and some *edges* corresponding to the main airlines between the cities.

-   A graph is said to be *directed* when there is a predefined direction of travel in the graph, that is, when the edges have a specific direction.

-   A graph is said to be *weighed* if for each edge *e* ∈ *E* a non-negative number called the *weight* or *length* of *e*, *w*(*e*) ≥ 0, is specified.

-   For an *unweighted* graph, the *length* of a path is given by the number of edges in the path.

-   For weighted graphs, the length or weight of a path is determined by the sum of the weights of the edges in the path.

-   Two nodes *v{sub}`i`* and *v{sub}`j`* are said to be *adjacent* if there is an edge *e* ∈ *G* connecting them, i.e., *e* = {*v{sub}`i`*, *v{sub}`j`*}.

-   A *cycle* is a closed path of length 3 or more in which all vertices are distinct except *v*{sub}`0` and *v{sub}`N`*.

-   The *degree* of a node is the number of edges incident on the node.

-   Figure 3 illustrates some important concepts in graph theory. For graph *G*{sub}`1`, the sets *V*{sub}`1` and *E*{sub}`1` are, respectively, *V*{sub}`1` = {A, B, C, D, E} and *E*{sub}`1 =` {(A,B), (A,C)*,* (C,E), (E,D)}, and for graph *G*{sub}`2` the sets *V*{sub}`2` and *E*{sub}`2` are, respectively, *V*{sub}`2` = {A,B,C} and *E*{sub}`2` = {(A,B), (B,C)}. Graphs *G*{sub}`1` and *G*{sub}`2` are, respectively, unweighted and undirected, while graph *G*{sub}`3` is directed and unweighted, and *G*{sub}`4` is directed and weighted. Only graph *G*{sub}`3` is unconnected. The weight (length) of the path (D, E, B, F, C) of *G*{sub}`4` is 10.

-   If a graph *G* is weighed, it can be represented by *G* = 〈*V*, *E*, *w*〉, where *w*(*e*) is the weight of the edge *e*, also represented by *w*(*i*, *j*): the weight of the edge (*i*, *j*) connecting nodes *i* and *j*. For graph *G*{sub}`4` of Figure 3, *w*(D, E) = 5, *w*(E, B) = 2, etc.

![](../figures/image5.svg)

Figure 3: Examples of graphs. *G*{sub}`1`: connected, undirected and unweighted. G{sub}`2`: connected, undirected and weighted. *G*{sub}`3`: unconnected, directed and unweighted. G{sub}`4`: connected, directed and weighted.

##  Examples of Combinatorial Problems with Graph Representation

-   *Traveling Salesman Problem*: Given a set of cities, a city of origin and the cost matrix of traveling from one city to another, the traveling salesman problem aims to find the minimum cost route so that the salesman leaves the city of origin, passes through all the other cities and then returns to the city of origin.

![](../figures/image6.svg)

Figure 4: Instance of the traveling salesman.

-   *Hamiltonian Path Problem*: A path between two nodes (e.g., cities) is said to be Hamiltonian if, given a starting node *v{sub}`in`* and an ending node *v{sub}`out`*, there exists a sequence of directed edges *e*{sub}`1`, *e*{sub}`2`, ... *e{sub}`z`*(i.e., a path) starting at *v{sub}`in`*, ending at *v{sub}`out`*, and passing through each node exactly once.

![](../figures/image7.svg)

Figure 5: Instance of the Hamiltonian path.

**EPC 7**: Given the following undirected graph *G* = 〈*V,* *E*〉, *V* = {1,2,3,4,5,6} and *E* = {(1,2),(1,3),(1,5),(2,4),(2,5),(3,4),(3,6),(4,6),(5,6)}, do:

a)  Construct the graph.

b)  Determine the degree of each node.

**EPC 8**: Determine the number of possible routes for the graphs in Figures 4 and 5. Assume fully connected and undirected graphs.
