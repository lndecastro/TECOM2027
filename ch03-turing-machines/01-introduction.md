---
title: "3.1 Introduction"
---

-   In this topic we will see which languages can be defined by any computing device.

-   This question is central to verifying the potential of computers, since recognizing the sentence of a language is the formal way of expressing any problem, and the problem-solving capacity allows us to verify the potential of computers.

-   In the discipline Formal Languages and Automata, several models of computational devices are presented, such as finite automata. It is shown that even some very simple problems are beyond the capacity of these models and, therefore, they are too restricted to serve as models of *general-purpose computers*.

-   Turing Machines (TM) are named after their inventor, *Alan Turing* (1912-1954).

-   **TMs are similar to finite automata, but have unlimited and unrestricted memory, and constitute a much more accurate general-purpose computer model**.

-   **Although Turing machines can do everything a 'real' computer can do, there are some classes of problems that they cannot solve. More specifically, these problems are beyond the theoretical limits of computation**.

-   A Turing machine is made up of four parts:

    -   *Tape*: responsible for storing information (memory). It is divided into discrete positions or cells and has an infinite size;

    -   *Tape head*: responsible for reading and writing symbols on the tape and for moving the tape;

    -   *State register*: responsible for storing the machine state;

    -   *Instruction table or program*: responsible for controlling the machine, i.e., indicating which symbol to write, how to move the head and what the new state is.

-   The formal definition of a TM and its operation follow the same mathematical pattern as the definition of finite automata.

-   However, **it is possible to demonstrate that attempts to obtain gains in terms of computational power through improvements or combinations of TMs result in systems with computational power that is no greater than that of a basic TM**.

    -   This can be shown through simulation: **it is possible to convert any 'improved TM' into a basic machine that works in an analogous way**.

-   **It is possible to go further and show that TMs are equivalent in power to completely different ways of performing computation that are not based on automata with states and tapes**.

    -   **It is also possible to show the *universality* of new computing paradigms based on the principles of the universality of Turing machines**.

-   TMs are designed to simultaneously satisfy three criteria:

    -   Its construction and operation follow the general principle of automatons;

    -   They should be simple to describe and define formally;

    -   They must be generic in terms of the computations they can perform.

-   Summary of differences between finite automata and TM:

    -   A TM can write and read the tape;

    -   The head of a Turing machine can move left or right;

    -   The tape is infinite;

    -   The special states for *rejecting* and *accepting* have direct effect.

-   A special state called the {u}`halt state` (*h*) which is used to signal the end of a computation.
