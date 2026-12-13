---
title: "4.3 Decidable Problems Involving Regular Languages"
---

-   In this section we will present examples of languages that are decidable by algorithms.

-   Initially we will present algorithms to test:

-   *If a finite automaton accepts a sentence;*

-   *If a language of a finite automaton is empty; and*

-   *If two automata are equivalent*.

-   For convenience we will use languages to represent various computational problems, since we have already defined a terminology for dealing with languages.

    -   For example, the *acceptance problem* for deterministic finite automata (DFA), which tests whether a given DFA accepts a given sentence, can be expressed as a language {sub}`ADF.`

    -   This language contains the encoding of all DFAs along with the sentences they accept.

    -   It is:

A{sub}`DFA` = {〈*B*, *w*〉\| *B* is a DFA that accepts the input sentence *w*}.

The problem of testing whether a DFA *B* accepts a sentence *w* is equivalent to testing whether 〈*B*, *w*〉is a member of the language A{sub}`DFA`.

-   Similarly, it is possible to formulate other computational problems as problems of language membership.

-   *Showing that a language is decidable is equivalent to showing that a computational problem is decidable, that is, it is solvable by an algorithm.*

:::{prf:theorem} Theorem 20
:nonumber: true
:label: ch4-theorem-20

-   DFA is a decidable language.

*Proof idea*: present a Turing machine that decides A{sub}`DFA`.

*M* = "given an input 〈*B*, *w*〉, where *B* is a DFA and *w* a sentence:

1.  Simulate *B* for input *w*."

2.  If the simulation ends in an accepted state (*q*{sub}`accept`), *accept*.

3.  If it ends in an unaccepted state, *reject it*."

*Proof*: Let us mention just a few implementation details of this proof. First, examine the input 〈*B*, *w*〉. It is the representation of a DFA *B* and an input *w*. A reasonable representation of *B* is simply a list of its five components: *Q*, ∑, δ, *q*{sub}`0`, and *F*. When *M* receives its input, it first checks whether the input properly represents a DFA *B* and an input *w*. If not, *reject*.

Next, *M* simulates the DFA *B* directly. It keeps track of the current state of *B* and the position of the input *w*, writing this information to the tape. Initially the state of *B* is *q*{sub}`0` and the input position is the leftmost symbol of *w*. The states and position are updated according to a specific transition function δ. When *M* has finished processing the last symbol of *w*, *M* *accepts* the input if *B is in an* {u}`accepted` state; *M* *rejects* the input if *B* is in a {u}`rejected` state.
:::

-   It is possible to prove a similar theorem for a non-deterministic finite automaton NFA.

-   Let:

A{sub}`NFA` = {〈*B*, *w* 〉 \| *B* is an NFA that accepts the input sentence *w*}.

:::{prf:theorem} Theorem 21
:nonumber: true
:label: ch4-theorem-21

-   NFA is a decidable language.

*Proof*: Let us present a Turing machine *N* that decides A{sub}`NFA.`
:::

-   It is possible to design *N* to operate like *M*, simulating an NFA instead of an DFA. Instead, let us have *N* use *M* as a subroutine.

-   Since *M* is designed to operate with AFDs, *N* first converts the NFA received as input into an DFA before passing it to *M*.

*N* = "given an input 〈*B*, *w*〉, where *B* is an NFA and *w* a sentence:

1.  Convert NFA *B* to its equivalent DFA *C* using a conversion procedure.

2.  Run the TM *M* from Theorem 1 for the input 〈*C*, *w*〉.

3.  If *M* *accepts*, accept; otherwise *reject*."

-   Running MT *M* in the above procedure means incorporating *M* into the design of *N* as a sub procedure.

-   Similarly, it is possible to test whether a *regular expression* generates a given sentence.

-   Let:

A{sub}`ER` = {〈*R*, *w*〉 \| *R* is a regular expression that generates the sentence *w*}.

:::{prf:theorem} Theorem 22
:nonumber: true
:label: ch4-theorem-22

-   A{sub}`ER` is a decidable language.

*Proof*: The following Turing machine *P* decides A{sub}`ER`.

*P* = "given an input 〈*R*, *w*〉, where *R* is an ER and *w* a sentence:

1.  Convert the regular expression *R* to the equivalent DFA *A* using the conversion procedure given earlier.

2.  Turn the TM *M* to input 〈*A*, *w*〉.

3.  If *M* accepts, *accept*; if *M* rejects, *reject*.
:::

-   Theorems 3, 4 and 5 illustrate that, for decidability purposes, presenting a Turing machine with a DFA, an NFA or an ER is always equivalent, since the TM is capable of converting one form of coding to another.

-   Let us now study another type of problem in relation to finite automata: the problem of *testing whether a language of a finite automaton is empty*.

-   In the previous theorems it was necessary to test whether a finite automaton accepts a given sentence. In the next proof we will test whether a finite automaton accepts at least one sentence.

-   Let:

A{sub}`DFA` = {〈*A*〉\| *A* is an DFA and *L* (*A)* = ∅}.

:::{prf:theorem} Theorem 23
:nonumber: true
:label: ch4-theorem-23

A{sub}`DFA` is a decidable language.

*Proof*: A DFA accepts some sentence if and only if it is possible to reach an accepted state from the initial state by following the arrows of the DFA.

To test this condition it is possible to design a TM *T* that uses a marking algorithm.

*T* = "given an input 〈*A*〉, where *A* is an DFA:

1.  Mark the initial state *A*;

2.  Repeat until no new states are marked:

a.  Mark any state that has a transition coming into it from any state that is already marked.

3.  If no accepted state is marked, *accept*; otherwise, *reject*.
:::

-   Finally, we will check the decidability of equivalent DFAs, that is, *whether two automata are equivalent*.

-   The next theorem shows that testing whether two DFAs recognize the same language is a decidable problem.

-   Let:

EQ{sub}`DFA` = { 〈*A*, *B*〉 \| *A* and *B* are DFAs and *L*(*A*) = *L*(*B*)}.

:::{prf:theorem} Theorem 24
:nonumber: true
:label: ch4-theorem-24

EQ{sub}`DFA` is a decidable language.

*Proof*: To prove this theorem we will use Theorem 6.

Construct a new DFA *C* from *A* and *B*, where *C* accepts only those sentences that are accepted by either *A* or *B*, but not by both. Thus, if *A* and *B* recognize the same language, *C* will accept nothing.

The *C* language is:

![](../figures/image56.svg)

This expression is known as *the symmetric difference* of *L*(*A*) and *L*(*B*).

```{figure} ../figures/ch4-symmetric-difference.svg
:width: 60%
:alt: Two overlapping circles L(A) and L(B); only the non-overlapping parts are shaded.

Figure 8: Symmetrical difference between *L*(*A*) and *L*(*B*).
```
:::

-   The symmetric difference is useful here, since *L* (*C*) = ∅ if and only if *L*(*A*) = *L*(*B*).

-   It is possible to construct *C* from *A* and *B* with the constructions to prove the class of regular languages closed under complement, union, and intersection.

    -   These constructions are algorithms that can be executed by a TM.

    -   Once *C* has been constructed it is possible to use Theorem 4 to test whether *L* (*C*) is empty. If it is, then *L*(*A*) = *L*(*B*).

*F* = "given an input 〈*A*, *B*〉, where *A* and *B* are DFAs:

1.  Construct an DFA *C* as described;

2.  Run the TM *T* from Theorem 4 for input 〈*C*〉;

3.  If *T* accepts, *accept*; if not, *reject*."
