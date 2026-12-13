---
title: "5.5 Distinction P×NP"
---

-   **P** is the class of languages (problems) whose membership can be quickly *decided*.

-   **NP** is the class of languages (problems) whose membership can be quickly *verified*.

-   The power of polynomial verifiability appears to be much higher than that of polynomial decidability, but **P** may be equal to **NP**.

    -   We are not able to *prove* the existence of a language in **NP** that is not in **P**.

-   The question of whether **P** = **NP** is one of the biggest open problems in the theory of computation and mathematics.

-   A first observation is that, since a DTM is an NDTM that always makes the same choice of movements, **P** ⊆ **NP**.

    -   However, it seems that **NP** contains many problems that are not in **P**.

    -   The intuitive reason is that an NDTM running in polynomial time can "guess" an exponential number of possible solutions to a given problem and check each of them in polynomial time in parallel.

-   If these classes are equal, any polynomially verifiable problem will be polynomially decidable.

    -   In other words, any computation that can be performed in polynomial time by an NDTM can also be performed in polynomial time by a DTM, perhaps with a polynomial of higher degree.

-   Researchers have tried unsuccessfully to obtain polynomial algorithms for problems in **NP** and also to demonstrate that the classes are not equal, both unsuccessful efforts.

-   There is a \$1,000,000.00 prize for whoever solves this paradox:

<http://www.claymath.org/millenium-problems/p-vs-np-problem>
