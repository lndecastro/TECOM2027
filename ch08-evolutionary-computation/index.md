---
title: "Chapter 8: Evolutionary Computation"
---


**Evolutionary Computation (EC)** is a family of problem-solving techniques inspired by the principles of natural evolution and genetics. It belongs to a broader class of *nature-inspired algorithms* that aim to tackle complex optimization and search problems by simulating the processes observed in biological evolution.

At its core, EC operates on the principle of **survival of the fittest**---solutions to a problem are treated as individuals in a population, which evolve over time through processes like **selection, mutation, crossover (recombination), and reproduction**. These methods are particularly powerful when dealing with problems that are too complex for traditional analytical or numerical approaches.

### Biological Inspiration

The foundational idea is simple: just as nature improves species over generations through reproduction with inheritance, genetic variation, and natural selection, EC improves potential solutions by evolving a population across many generations. Key biological concepts used in EC include:

-   **Genes and chromosomes** → Representation of candidate solutions

-   **Fitness** → A measure of how good a solution is

-   **Mutation** → Random alterations to maintain diversity

-   **Crossover** → Combining parts of two solutions to create new ones

-   **Selection** → Favoring better solutions to pass their characteristics to the next generation

### Key Techniques in Evolutionary Computation

EC includes several well-known subfields:

-   **Genetic Algorithms (GAs)**: The most widely used form, based on Darwinian selection and genetic operators.

-   **Evolution Strategies (ES)**: Focus on self-adaptive parameters, often used in continuous optimization.

-   **Genetic Programming (GP)**: Evolves entire computer programs or symbolic expressions instead of fixed-length strings.

-   **Differential Evolution (DE)**: Specializes in optimizing real-valued functions using population differences.

-   **Evolutionary Programming (EP)**: Emphasizes the evolution of behavioral strategies.

### Why Use Evolutionary Computation?

-   **Flexibility**: EC methods can be applied to a wide range of domains, from engineering and finance to artificial intelligence and robotics.

-   **Robustness**: They perform well even in noisy, high-dimensional, or poorly understood search spaces.

-   **Exploration vs. Exploitation**: EC naturally balances exploring new solutions and exploiting known good ones.

### Applications

Evolutionary computation has been used in:

-   Automatic design of circuits and machines

-   Scheduling and routing problems

-   Game strategy development

-   AI for autonomous agents

-   Hyperparameter tuning in machine learning

-   Drug discovery and protein folding

## Why this chapter closes the course

Chapters 6 and 7 showed that many important problems are NP-complete or PSPACE-complete, so we should not expect efficient exact algorithms for them. As discussed in Chapter 1, knowing that a problem is hard justifies accepting suboptimal solutions and using alternative techniques, such as heuristics and bioinspired computing. Evolutionary algorithms are one of the most widely used of these techniques, and the final project (PRJ 5) applies them to an NP-complete problem of your choice.

This chapter is based on Chapter 3 of de Castro, *Fundamentals of Natural Computing* (CRC Press, 2006).
