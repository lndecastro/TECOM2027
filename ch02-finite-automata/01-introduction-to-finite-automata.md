---
title: "2.1 Introduction to Finite Automata"
---

***What is a computer*? *Computational model (idealized computer)***

-   A **finite automaton (FA)** or **finite state machine (FSM)** is a mathematical model of computation used to design and analyze the behavior of systems that have a finite number of states. It is one of the simplest forms of automata and plays a foundational role in the theory of computation.

-   Automata are simplified computational models with limited memory.

-   Finite automata are at the heart of *ubiquitous computing*.

-   They are present in several applications in our daily lives, such as simple controllers, pattern recognition systems and other electromechanical devices.

##  Importance

-   {u}`Modeling simple systems`: FA are used to model systems like vending machines, traffic lights, and lexical analyzers in compilers.

-   {u}`Foundations for languages`: They are used to describe and recognize regular languages.

-   {u}`Efficiency`: They provide efficient mechanisms for pattern matching and text searching.

## Key Components

-   **States**: The different configurations of the system.

-   **Alphabet**: A finite set of symbols the automaton recognizes.

-   **Transitions**: Rules that dictate how the automaton moves from one state to another based on input.

-   **Start State**: The state where computation begins.

-   **Accept States**: States where the automaton halts and accepts the input.

##  Application Example: Controller

-   Suppose our goal is to design a simple controller for automatic doors in supermarkets, shopping malls, etc.

-   This controller should work as follows:

-   Sensors will be placed on the inside and outside of the door.

-   Whenever there is a person on either side of the door, the controller must send a signal to open the door.

-   Otherwise, the door must close or remain closed.

-   To implement this controller, we will use a *deterministic* *finite automaton* (DFA).

-   The controller behavior can be described in two ways:

-   Through a transition diagram; or

-   Through a transition table.

![](../figures/image15.svg)

Figure 1: Example of a control problem to be implemented using a finite automaton.

-   Finite automaton to control the door:

![](../figures/image16.svg)

Figure 2: Transition diagram from a DFA to control the door.

*Q* = {*q*{sub}`1`, *q*{sub}`2`}, where *q*{sub}`1` is the open state and *q*{sub}`2` is the closed state

∑= {A,E,I,N}, *Q*{sub}`1`, *F* = *Q*{sub}`2`

Transition table δ:

<table>
<colgroup>
<col style="width: 19%" />
<col style="width: 80%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>State</strong></td>
<td><p><strong>Input signal</strong></p>
<p><strong>None External Internal Both</strong></p></td>
</tr>
<tr class="even">
<td><p><strong>Open</strong></p>
<p><strong>Closed</strong></p></td>
<td><p>Close Open Open Open</p>
<p>Close Open Open Open</p></td>
</tr>
</tbody>
</table>

{smallcaps}`**EPC 01:**` Design an elevator controller for a 3-story building (plus the ground floor) using a finite automaton. In this case, the state of the controller corresponds to the floor it is on, and the input signals are received from the passenger.

##  Basic Concepts

-   Automata can be classified as deterministic or non-deterministic.

-   They receive events in sequence as input values.

-   The result is reflected in a change of state from an initial state.

-   **Input values can be abstractly interpreted as sentences or phrases of a language**.

-   **Therefore, automata operate as *recognizers* of certain languages**.

-   For illustrative purposes, consider the automaton shown in Figure 3.

![](../figures/image17.svg)

Figure 3: Finite automaton *M*{sub}`1` with three states.

-   This figure is called the *state diagram* of *M*{sub}`1`.

-   *States*: *q*{sub}`1`, *q*{sub}`2` and *q*{sub}`3`.

-   *Start state*: *q*{sub}`1` (indicated by the arrow entering the node).

-   *Accept state*: *q*{sub}`2` (indicated by the double circle).

-   *Arrows*: indicate state transition.

-   Note that in the example in Figure 3 the automaton accepts several sentences, such as 1, 01, 1111, 100, 00100, etc.

**EPC 02:** Describe the *language* consisting of all sentences accepted by *M*{sub}`1`.

##  Formal Definition of a Finite Automaton

-   A *finite automaton* *M* is a 5-tuple, *M* = 〈*Q*, Σ, δ, *q*{sub}`0`, *F*〉, where

-   *Q* is a finite set called *states*;

-   Σ is a finite set called the *alphabet*;

-   δ: *Q* × Σ → *Q* is the transition function;

-   *q*{sub}`0` ∈ *Q* is the initial state; and

-   *F* ⊆ *Q* is the set of accepted states.

-   The transition function δ(*q*,*a*) = *p*, such that *p*, *q* ∈ *Q* and *a* ∈ Σ, can be interpreted as follows:

-   **If control of *M* is in state *q* and the next input symbol is *a*, then *a* must be recognized and control passes to state *p***.

-   **Logically, a state is a particular situation in the process of recognizing a word**.

-   **A word *w* is accepted by an automaton *M* = 〈*Q*, Σ, δ, *q*{sub}`0`, *F*〉 if, starting from the state *q*{sub}`0`, at the end of the processing of *w,* the automaton has reached a final or accepted state.**

-   Example:

-   In the case of the automaton illustrated in Figure 3, it can be formally described as: *M*{sub}`1` = 〈*Q,* Σ, δ, *q*{sub}`0`, *F*〉, where *Q* = {*q*{sub}`1`, *q*{sub}`2`, *q*{sub}`3`}, Σ= {0,1}, *q*{sub}`1` is the initial state, *F* = {*q*{sub}`2`} and the transition function is summarized in the matrix below:

<table>
<colgroup>
<col style="width: 44%" />
<col style="width: 55%" />
</colgroup>
<tbody>
<tr class="odd">
<td></td>
<td>0 1</td>
</tr>
<tr class="even">
<td><p>→<em>q</em><sub>1</sub></p>
<p>* <em>q</em><sub>2</sub></p>
<p><em>q</em><sub>3</sub></p></td>
<td><p><em>q</em><sub>1</sub> <em>q</em><sub>2</sub></p>
<p><em>q</em><sub>3</sub> <em>q</em><sub>2</sub></p>
<p><em>q</em><sub>2</sub> <em>q</em><sub>2</sub></p></td>
</tr>
</tbody>
</table>

In other words:

δ(*q*{sub}`1`,0) = *q*{sub}`1` δ(*q*{sub}`1`,1) = *q*{sub}`2`

δ(*q*{sub}`2`,0) = *q*{sub}`3` δ(*q*{sub}`2`,1) = *q*{sub}`1`

δ(*q*{sub}`3`,0) = *q*{sub}`2` δ(*q*{sub}`3`,1) = *q*{sub}`2`

-   If *A* is the set of all words that machine *M* accepts, then we say that *A* is the ***language*** of *M:* *L*(*M*) = *A*.

-   We say that ***M* *recognizes* *A ***or that ***M* *accepts* *A***.

-   [**Note**]{.mark}: *a machine can accept several words but recognizes a single language*.

-   [**Note**]{.mark}: the term *accept* has different meanings when we refer to machines accepting words and machine accepting languages, so we will use the term *recognize* for languages.

-   If the machine does not accept any word, it still recognizes a language, the empty language ∅.

##  Formal Definition of Computation 

-   Let *M* = 〈*Q,* Σ, δ, *q*{sub}`0`, *F*〉 be a finite automaton and let *w* = *w*{sub}`1`*w*{sub}`2` ...*w{sub}`n`*, be a word where each *w{sub}`i`* is a member of the alphabet ∑. Then *M* accepts *w* if a sequence of states *r*{sub}`0`, *r*{sub}`1`, ..., *r{sub}`n`* in *Q* exists with three conditions:

1.  *r*{sub}`0` = *q*{sub}`0`,

2.  δ(*r{sub}`i`*,*w{sub}`i`*{sub}`+1`) = *r{sub}`i`*{sub}`+1`, for *i* = 0, 1, ..., *n* -- 1, and

3.  *r{sub}`n`* ∈ *F*.

-   Condition 1 says that the machine starts in the start state; condition 2 says the machine goes from state to state following the transition function; and condition 3 says that the machine accepts its input if it ends up in an accept state.

-   **We say that *M* *recognizes* language *A* if *A* = {*w* \| *M* accepts *w*}**.

-   A language is called a **regular language** if some finite automaton recognizes it.
