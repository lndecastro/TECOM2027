---
title: "4.1 Introduction"
---

-   This chapter aims to answer some central questions in computation theory:

-   What languages can be recognized by some type of automaton?

-   What is being computable?

-   What languages are computable?

-   Are there languages that are not computable? That is, are there problems that cannot be solved computationally, that is, that are ***undecidable***?

-   Are there universal machines, that is, machines that accept all computable languages?

##  Computability

-   **A problem is computable if there exists an algorithmic method of solving it, that is, a finite sequence of instructions that can be executed mechanically**.

-   **A computational algorithm may not halt for a certain input, producing an infinite sequence of objects or producing nothing at all**.

-   In studies of the foundations of Mathematics, initiated by David Hilbert at the beginning of the 20th century, the aim was to reduce Mathematics to the pure manipulation of symbols, and to find an algorithm that would determine the truth or falsity of any mathematical proposition.

-   Several formalisms have been proposed that have proven to be equivalent (in the sense of accepting the same languages):

-   Turing Machines (Alan Turing, 1936);

-   Partial recursive functions (Kurt Gödel, 1931);

-   λ-Calculus (Alonso Church, 1933);

-   Combinatorial logic (Haskell Curry, 1929);

-   Unrestricted or Type 0 grammars (Noam Chomsky, 1956).

-   **A problem corresponds to a language in an alphabet Σ. Solving it is determining whether a sentence belongs to that language**.

-   **The number of languages in a given alphabet is not countable**.

-   A machine (program) that solves it can also be seen as a word in a given alphabet. **But then there are only a countable number of machines.**

-   ***Conclusion*: There are more problems than programs**!

-   From which it is concluded that:

-   There must be undecidable problems;

-   But it can be difficult to demonstrate that a given problem is undecidable.

##  Motivation

-   In the previous topic the Turing Machine was presented as a general-purpose computer model.

-   The Church-Turing thesis was used to present a notion of algorithms and discuss the universality of Turing machines.

-   In this topic we begin to investigate the power of algorithms (computers) in solving problems.

-   Some problems {u}`can` be solved via algorithms and others {u}`cannot be solved`.

-   The goal is to explore the limits of algorithms (computers) in problem solving.

-   There are two **main motivations for studying which problems can be solved** and which cannot:

    -   **Knowing that a problem cannot be solved by an algorithm is useful because from there we can try to simplify it or change it so that it can be solved by an algorithm**.

    -   Even knowing that a problem can be solved, **knowing about unsolvable problems can stimulate the imagination and help us gain new insights into computing and problem-solving techniques**.

-   *The discussion will be presented by addressing the question of which languages can be recognized by a computing device (algorithm). This question is closely related to the potential of computers, since the recognition of a sentence by a language is a formal way of expressing any problem, and the ability to solve a problem is equivalent to studying what a computer can do*.

-   **The word *decidable* is a synonym for *recursive*, but languages are generally called recursive and problems are called decidable**.

    -   **If a language is not recursive, then the problem expressed by that language is not decidable**.

    -   In our approach we will use both terminologies to refer to languages.

-   Let us start this topic with an informal argument.

    -   Using a simple algorithm written in C programming language, we will present a specific example (problem) that cannot be solved using a computer.

-   Later we will develop a theory about undecidable problems.

##  Formal Definitions

-   The concepts of decidability and Turing-recognizability have been used informally throughout this chapter. The following definitions establish them precisely, providing the foundation for all results that follow.

-   **Turing-Recognizable Language**. A language *L* is Turing-recognizable (also called *recursively enumerable*) if there exists a Turing machine *M* such that:

    -   ***M* accepts every *w* ∈ *L*;**

    -   ***M* does not accept any *w* ∉ *L* (although *M* may loop indefinitely on such inputs).**

-   **Decidable Language**. A language *L* is decidable (also called *recursive*) if there exists a Turing machine *M*, called a decider for *L*, such that:

    -   ***M* accepts every *w* ∈ *L*;**

    -   ***M* rejects every *w* ∉ *L*.**

**In particular, *M* halts on every input.**

-   **Co-Turing-Recognizable Language**. A language *L* is co-Turing-recognizable if its complement Λ = Σ\* \\ *L* is Turing-recognizable.

    -   {u}`Observation`: every decidable language is Turing-recognizable, but the converse is false. ATM is Turing-recognizable but not decidable. Requiring the TM to halt on all inputs strictly restricts the class of languages it can recognize.

    -   The term {u}`decidable` is a synonym for {u}`recursive`. Both terminologies are used in these notes: recursive is typically applied to languages and decidable to problems.

:::{prf:theorem} Theorem 11
:nonumber: true
:label: ch4-theorem-11

A language *L* is decidable if and only if both *L* and its complement are Turing-recognizable.
:::

-   Proof (⇒): If *L* is decidable, a decider *M* for *L* exists. On any input *w*, *M* either accepts (*w* ∈ *L*) or rejects (*w* ∉ *L*). Swapping the accept and reject states of *M* yields a decider for the complement of *L*. Therefore, both *L* and its complement are decidable, hence Turing-recognizable.

-   Proof (⇐): Suppose *M*₁ recognizes *L* and *M*₂ recognizes its complement. Construct a TM *M* that simulates *M*₁ and *M*₂ in parallel (interleaving steps). Since every *w* belongs to either *L* or its complement, one of *M*₁ or *M*₂ must eventually accept. *M* accepts if *M*₁ accepts first; *M* rejects if *M*₂ accepts first. Therefore, *M* is a decider for *L*. ■

**Corollary**: The complement of ATM is not Turing-recognizable.

-   Proof: From Section 2.3, ATM is Turing-recognizable. If its complement were also Turing-recognizable, Theorem 11 would imply ATM is decidable, contradicting Theorem 1. ■

-   This corollary shows that the class of Turing-recognizable languages is not closed under complementation, in contrast to the regular and context-free languages, both of which are closed under complementation.
