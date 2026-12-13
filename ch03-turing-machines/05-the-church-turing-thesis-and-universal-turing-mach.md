---
title: "3.5 The Church-Turing Thesis and Universal Turing Machines"
---

-   The main purpose of the Theory of Computation is to present a formal mathematical perspective on what computation is and how to compute.

-   To do so, many abstract machine models, such as finite automata and now Turing machines have been presented.

    -   Basically, these are devices with a finite number of distinguishable internal states that operate on a chain of symbols (strings) according to a finite set of rules.

-   TMs were designed to support 'complicated' languages and also to calculate non-trivial mathematical functions.

-   The fact that adding some features to TMs does not increase their computational power demonstrates part of their potential and also suggests that a natural upper limit has been reached for the type of computation a machine is designed to perform.

    -   The issue of efficiency will be addressed later, in the chapter on Computational Complexity.

-   **Since TMs can perform any computation achievable by a similar automaton, and since these automata seem to capture the essential characteristics of a computer, a** **TM is taken as a precise formal equivalent of the intuitive notion of *algorithm:* nothing can be considered an algorithm if it cannot be performed (computed) by a Turing machine**.

-   **Simply put, an *algorithm* is a collection of instructions designed to perform a task. They are also called *procedures* or *recipes****.*

-   ***The principle that TMs are formal versions of algorithms and that no computational procedure will be considered an algorithm unless it can be presented as a TM is known as the Church--Turing thesis*.**

***Intuitive notion of algorithm = Turing Machine Algorithms***

-   Of course, the Church-Turing Thesis may be superseded someday, when someone proposes a new computational model capable of performing computations that cannot be performed by a TM.

-   Turing machines are an example of a **Universal Turing Machine (UTM)**, originally proposed by Turing.

-   **The word *universal* is due to its ability to simulate any other TM based on the description of the machine that you want to simulate**.
