---
title: "8.4 Examples of Applications"
---

-   Three case studies illustrate how to design an evolutionary algorithm:

    -   Case Study 1: Continuous function optimization;
    -   Case Study 2: Pattern recognition;
    -   Case Study 3: Discrete function optimization (logistics).

## Case Study 1: Function Optimization in Continuous Environments

-   {u}`Objective`: max *g*(*x*), *x* ∈ [0, 1], where

$$
g(x) = 2^{-2\left(\frac{x-0.1}{0.9}\right)^2}\,\left(\sin(5\pi x)\right)^6
$$

![The function g(x) on [0, 1]: five peaks of decreasing height, with the global maximum at x = 0.1](../figures/ch8/case1-function.png)

-   Binary representation **m** = (*m*{sub}`l`, …, *m*{sub}`2`, *m*{sub}`1`) of length *l* = 22, corresponding to a precision of six decimal places.

### Binary-Real Conversion

-   Mapping a binary string into a real number can be done in two steps:

    1.  Convert the binary string **m** = (*m*{sub}`l`, …, *m*{sub}`2`, *m*{sub}`1`) from base 2 to base 10:

$$
(m_l, \ldots, m_2, m_1)_2 = \left(\sum_{i=0}^{l-1} m_{i+1}\, 2^i\right)_{10} = x'
$$

    2.  Find the corresponding real value for *x*:

$$
x = x_{min} + x' \cdot \frac{x_{max} - x_{min}}{2^l - 1}
$$

where *x*{sub}`min` = 0 and *x*{sub}`max` = 1, *x* ∈ [*x*{sub}`min`, *x*{sub}`max`] (domain of the variable).

### Genetic Algorithm Design

-   Representation: binary chromosome of length *l* = 22.
-   Evaluation function: *eval*(*g*(*x*)) = *g*(*x*).
-   Genetic operators: simple (single-point) crossover and point mutation.
-   Selection: roulette wheel.
-   Initial population: random, with 50 individuals (constant size).
-   Parameters: crossover probability *pc* = 0.5 and mutation probability *pm* = 0.01.

## Case Study 2: Pattern Recognition

-   {u}`Objective`: evolve a population of individuals until at least one of them is equal to the target.

![The target pattern: a 4 × 3 binary image with a vertical bar in the middle column](../figures/ch8/case2-target.png)

-   Each individual is a string of *l* = 12 bits, the 4 × 3 image read row by row.

-   Fitness: *f* = *l* − *h*, where *h* is the Hamming distance between the individual and the target. An individual equal to the target has *f* = 12. Objective: max *f*(**x**).

-   Initial population of 8 individuals, with Hamming distances **h** = [6, 7, 9, 5, 5, 4, 6, 7] and fitness **f** = [6, 5, 3, 7, 7, 8, 6, 5]:

![The initial population as a binary matrix P and as images](../figures/ch8/case2-initial-population.png)

![Evolution over generations of the (inverse) fitness of the best (dashed) and average (solid) individual](../figures/ch8/case2-evolution.png)

## Case Study 3: Optimization in Discrete Environments (Logistics)

-   The **Traveling Salesman Problem (TSP)** is combinatorial in nature and appears in diverse applications, from integrated circuit design to fast food delivery.

-   In its simplest form, the salesman must visit each city in a given territory only once, and then return to the city of origin.

-   Given the cost of travel between each city, which route results in the minimum total cost?

-   Recall from Chapter 6 and PRJ 4 that the decision version of TSP is **NP-complete**.

![An instance with 12 cities](../figures/ch8/tsp-cities.png)

### Evolutionary Algorithm Design

-   {u}`Coding`: permutation of integers, for example (1, 3, 4, 5, 6, 8, 9, 12, 11, 10, 7, 2).

-   {u}`Fitness function`: sum of the movement costs between each pair of consecutive cities.

-   {u}`Crossover operator`: Order Crossover (OX). A segment of one parent is copied into the offspring, and the remaining positions are filled with the missing cities in the order in which they appear in the other parent.

![Order crossover (OX)](../figures/ch8/order-crossover.png)

-   {u}`Mutation`: inversive mutation, which reverses (Type 1) or exchanges (Type 2) cities of the route, always producing a valid permutation.

![Inversive mutation, types 1 and 2](../figures/ch8/inversive-mutation.png)

:::{exercise} EPC 1
:nonumber: true

For Case Study 1, compute the real value *x* represented by the 22-bit string 1000101110110101000111, and evaluate *g*(*x*).
:::

:::{exercise} EPC 2
:nonumber: true

For the roulette wheel of Section 8.3 (fitness values 16, 4, 2 and 2), compute the selection probability of each chromosome and the expected number of copies of each one in a new population of size 4.
:::

:::{exercise} EPC 3
:nonumber: true

Apply order crossover to the parents (1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12) and (7, 3, 1, 11, 4, 12, 5, 2, 10, 9, 6, 8), copying positions 4 to 7 from the first parent. Check your answer against the figure above.
:::

:::{exercise} EPC 4
:nonumber: true

Explain why single-point crossover and point mutation cannot be used directly for the TSP permutation encoding, and why OX and inversive mutation can.
:::
