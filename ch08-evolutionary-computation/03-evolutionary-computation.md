---
title: "8.3 Evolutionary Computation"
---

-   Iterative algorithms (search and optimization) developed with inspiration from the biological process of evolution are called **evolutionary algorithms (EAs)**.

-   Standard evolutionary algorithm:

    -   One or more individuals (population) that reproduce with inheritance;
    -   Genetic variation via crossing over and/or mutation; and
    -   Natural selection based on a fitness function.

## The Standard Evolutionary Algorithm

```text
procedure [P] = standard_EA(pc, pm)
   initialize P
   f ← eval(P)
   P ← select(P, f)
   t ← 1
   while not_stopping_criterion do,
      P ← reproduce(P, f, pc)
      P ← variate(P, pm)
      f ← eval(P)
      P ← select(P, f)
      t ← t + 1
   end while
end procedure
```

-   *pc* is the crossover (reproduction) probability and *pm* is the mutation probability.

## Genetic Algorithms

-   **Genetic algorithms (GAs) are those EAs that use a vocabulary borrowed from natural genetics**.

-   Data representation:

    -   Each chromosome **x**{sub}`i`, *i* = 1, …, *N*, corresponds to an encoded candidate solution.
    -   Each chromosome is assigned a reproduction probability, *p*{sub}`i`, *i* = 1, …, *N*.

![Chromosome in a GA: loci, genes and alleles {0, 1}](../figures/ch8/ga-chromosome.png)

### Standard Operators

-   **Single-point crossover**: a crossover point *r* is chosen at random, and the parents exchange the parts of their chromosomes after that point.

![Single-point crossover with crossover point r = 5](../figures/ch8/single-point-crossover.png)

-   **Point mutation**: each bit is flipped with a small probability *pm*.

![Single-point mutation](../figures/ch8/point-mutation.png)

-   **Roulette wheel selection**: each individual receives a slice of a roulette wheel proportional to its fitness, *p*{sub}`i` = *f*{sub}`i` / Σ{sub}`j` *f*{sub}`j`; the wheel is spun *N* times to choose the parents of the next generation.

![Roulette wheel selection for a population of four chromosomes](../figures/ch8/roulette-wheel.png)

-   One generation of a standard GA:

![One generation of a standard GA: selection, crossover and mutation](../figures/ch8/ga-generation.png)

-   Main features of the standard genetic algorithm:

    -   Binary representation of data structures;
    -   Fixed population size;
    -   Single-point crossover;
    -   Point mutation; and
    -   Roulette wheel selection.

## From Biology to Evolutionary Computing

| Biology (Genetics) | Evolutionary Algorithms |
| --- | --- |
| Chromosome | Data structure |
| Genotype | Encoding of a possible candidate solution to a problem (equivalent to a chromosome) |
| Phenotype | Decoded value of one or more chromosomes |
| Gene | Element occupying a certain position in a data structure |
| Locus | Position occupied by a gene in a data structure |
| Alleles | Variations of an element (gene) that can occupy a locus |
| Crossover | Exchanging parts between data structures |
| Mutation | Replacing a given gene with a different one |
| Fitness | Value that indicates the quality of an individual in relation to the problem to be solved |
| Selection | Process that allows the survival and reproduction of the fittest individuals at the expense of the less fit |

## Scope of Evolutionary Computation

-   Evolutionary algorithms have been applied in fields such as art and music composition, electronics, language, robotics, engineering, data mining and knowledge discovery, industry, signal processing, and many others.

-   Online demo: [Simple Genetic Algorithm (NetLogo)](https://ccl.northwestern.edu/netlogo/models/SimpleGeneticAlgorithm).
