---
title: "6.1 Introduction"
---

-   A breakthrough in the **P** versus **NP** issue came in the 1970s, when S. Cook and L. Levin discovered some problems in **NP** whose complexity was related to that of the entire class.

-   If some polynomial algorithm existed for any of these problems, then all problems in NP would be solved in polynomial time.

-   These problems are called *NP-complete*.

    -   {u}`From a theoretical point of view`, trying to show that **P** is not equal to **NP** can be done through a study with an **NP-**complete problem. If any problem in **NP** requires more than polynomial time, an NP-complete problem also requires it. Furthermore, to show that **P** = **NP** it is enough to find a polynomial algorithm for an NP-complete problem.

    -   {u}`From a practical point of view`, the fact that a problem is NP-complete can result in savings in the search for a polynomial solution algorithm, since this does not exist.

-   **Problems solvable in polynomial time are said to be *tractable* and those solvable in exponential (non-polynomial) time are said to *be intractable***.

-   **To study intractable problems we will use the concept of *reduction***, but in a slightly different way from that presented during the study of decidability.

-   In the current context, it is no longer sufficient to have an algorithm to transform instances of one problem into instances of other problems.

    -   **The reduction algorithm itself must have polynomial cost**. Otherwise, the reduction does not allow us to conclude that the problem to be reduced is intractable, even when the *reducing problem* is intractable.

-   Another important distinction between decidability and tractability is that while decidability depends only on mathematics and a definition for the Turing machine, tractability assumes in principle that **P** ≠ **NP**.

    -   That is, we assume that the class of problems that can be solved by NDTM in polynomial time includes at least some problems that cannot be solved by a DTM in polynomial time.

    -   There are literally thousands of problems that *apparently* belong to this class, since they can be solved easily by a NDTM in polynomial time, but no DTM with polynomial time solution is known for them.

-   ***An important consequence of the NP-complete class is that either all problems in this class have deterministic solutions in polynomial time, or none of them do***.

-   This course topic is structured as follows: 1) show how to perform the polynomial reduction of two problems; 2) show that the problem of satisfying Boolean formulas cannot be solved in polynomial time (Cook-Levin Theorem); 3) show how to reduce this problem to several others.
