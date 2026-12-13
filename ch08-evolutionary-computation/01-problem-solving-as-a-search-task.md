---
title: "8.1 Problem Solving as a Search Task"
---

-   **Evolutionary Computation** is a field of research that extracts ideas from evolutionary biology with the aim of developing search and optimization techniques for solving complex problems.

-   Main types of evolutionary algorithms:

    -   Genetic algorithms;
    -   Evolution strategies;
    -   Genetic programming;
    -   Classifier systems; and
    -   Evolutionary programming.

## What Is a Problem?

| What is a problem? | Examples | Solution |
| --- | --- | --- |
| A collection of information from which something (e.g. knowledge) will be extracted or inferred. | A numerical function to be maximized; the problem of assigning a number of classes to some set of students, known as a *scheduling problem*. | Perform actions, or sequences of actions, that lead to a desired performance or improve the relative performance of candidate solutions. |

-   This process of looking for a desired performance or improved performances is called **search**.

-   Main steps to solve a search problem:

    -   Problem formulation;
    -   Representation of candidate solutions;
    -   Defining an objective; and
    -   Choosing an evaluation function.

-   The **search space** is defined by the initial state (configuration) and the set of possible states (configurations) of the problem.

## Defining a Search Problem

-   Given the search space *S*, along with its feasible part *F*, *F* ⊆ *S*, find *x*{sup}`*` ∈ *F* such that:

    -   {u}`Global optimum`: *eval*(*x*{sup}`*`) ≤ *eval*(*x*), ∀*x* ∈ *F*.

    -   {u}`Local optimum`: *eval*(*x*) ≤ *eval*(*y*), ∀*y* ∈ *N*(*x*), *N*(*x*) = {*y* ∈ *F*: *dist*(*x*, *y*) ≤ ε}.

-   **The evaluation function defines a response surface, which can be called a *fitness surface* or *adaptive surface***.

![Local and global optima of a function to be minimized; neighborhood of radius ε](../figures/ch8/local-global-optima.png)

-   Recall the TSP brute-force algorithm of Chapter 5 (EPC 10 of the Chapter 5 list): for *n* cities the search space has (*n* − 1)!/2 routes. **For NP-complete problems the search space grows exponentially, and exhaustive search is not feasible**. Evolutionary algorithms explore this space with a population of candidate solutions, without visiting all of them.
