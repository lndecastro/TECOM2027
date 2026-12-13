---
title: "3.4 Turing Machines and Classical Computers"
---

-   It is possible to compare Turing machines with conventional (home) computers known today.

-   While these models may seem very different, they can support exactly the same languages: recursively enumerable languages.

-   *While a TM looks nothing like a PC and would be grossly inefficient if any company decided to manufacture and sell one, it is admittedly an accurate model for what a physical computing device can do.*

-   Since the notion of what is a conventional computer is not very well defined mathematically, the discussion to be presented here will necessarily be {u}`informal`.

-   The demonstration of equivalence between a Turing machine and classical computers will be done in two ways:

    -   Showing that a common computer can simulate a TM; and

    -   Showing that an TM can simulate a computer.

##  Simulating a TM via a Computer

-   Given any TM *M* = 〈*Q*, ∑, Γ, δ, *q*{sub}`0`, *q*{sub}`accept`, *q*{sub}`reject`〉, it is possible to write a program that operates like *M*. An important feature of *M* is its finite control.

    -   Since there is a finite set of states and transition rules, the program can encode the states as strings of characters (sentences) and use a state transition table to determine each move.

    -   Similarly, the symbols on the tape can be encoded as strings of finite length.

-   Important question: given that the tape of *M* is infinite and the computer's memory is finite, how can the computer simulate the tape of *M*?

    -   The answer to this question is simple: by 'infinitely' overwriting the computer's memory. (As long as that is possible!)

    -   Therefore, it is possible to have a specific amount of memory to store the symbols on the right and left of the tape.

##  Simulating a Computer via a TM

-   In addition to checking whether a TM can simulate a computer, it is also important to compare the computational efficiency of these two models.

-   Initially, let's consider how a classical computer operates:

    -   Let us assume that a computer's storage consists of an infinitely long sequence of *words*, each with an *address*. As long as words have a given length (e.g. 32 or 64 bits), addresses will be assumed to be *integers*.

    -   The computer program will be stored in a few words of memory. These words represent *instructions*, as in an assembler language. *Direct addressing* will be assumed possible, i.e. one word can reference another word.

    -   Each instruction involves a limited (finite) number of words, and each instruction changes the value of at most one word.

    -   A typical computer has *registers*, which are words of memory with especially fast access.

-   The Turing machine to be used to simulate a computer has multiple tapes, but as discussed, it is equivalent to a single-tape machine.

![A multi-tape Turing machine simulating a computer: memory, instruction counter, memory address, input file and scratch tapes](../figures/ch3-tm-simulating-computer.svg)

-   The TM will simulate an instruction cycle as follows:

    -   Search memory (tape 1) for the first address that satisfies the instruction on tape 2.

    -   When the instruction address is found, examine its value. If a word is an instruction, then its first few bits represent the action to be taken, and the remaining addresses involved in the action.

    -   If the instruction requires the value of some address, then that address will be part of the instruction. Copy this address to the address memory (tape 3) and mark the position of the instruction. Now look for the memory address in the memory (tape 1) and copy its value to the address memory (tape 3).

    -   Execute the instruction or part of the instruction involving this value. (Note: we will not go into detail about what the instruction can do. Examples: copy, write, etc.)

    -   After executing the instruction, add 1 to the instruction counter on tape 2 and repeat the process.

-   Note: this description is clearly incomplete, but it illustrates the potential of a TM to simulate a conventional computer.
