---
title: "7.1 Introduction"
---

-   In Chapter 5 we measured the **time complexity** of a decider: the maximum number of steps it takes on inputs of length *n*.

-   Another resource that is equally important in practice is **memory**. In the Turing machine model, memory corresponds to the cells of the tape that the machine uses.

> *How much memory is needed to solve a given problem?*
>
> *Is a problem that needs little memory also solvable in little time, and vice versa?*

-   There is a fundamental difference between time and space:

    -   **Time cannot be reused**: once a step has been taken, it is gone.

    -   **Space can be reused**: a tape cell can be erased and written again many times during the computation.

-   Because of this difference, **space is a more powerful resource than time**. A machine that runs for *t*(*n*) steps can visit at most *t*(*n*) cells, so it uses at most *t*(*n*) space; the opposite does not hold.

-   Recall **Theorem 2** of Chapter 5: every nondeterministic single-tape TM that runs in time *t*(*n*) has an equivalent deterministic TM that runs in time 2{sup}`O(t(n))`. **It is not known whether this exponential blow-up is necessary**, and this is the heart of the P versus NP question.

-   In this chapter we will see that, for space, the answer is known: simulating nondeterminism costs at most a **square** of the space (Savitch's theorem).

-   Problems that are believed to require a lot of time, such as SAT, can be solved with very little space. Problems that require a lot of space are typically related to **games** and **planning**, where one must reason about all possible moves of an opponent.

-   The chapter follows Sipser, Chapter 8, adapted to the notation of this course.
