---
title: "2.2 Non-Deterministic Finite Automaton (NFA)"
---

-   A **nondeterministic finite automaton (NFA)** is introduced as a formal model of computation that allows for multiple possible transitions from a given state and input symbol.

-   An NFA generalizes a deterministic finite automaton (DFA) by introducing **nondeterminism**, meaning it can "guess" which transition to take and accept if any sequence of choices leads to an accepting state.

## Formal Definition of an NFA

-   An NFA is a 5-tuple:

*M* = 〈*Q*,Σ,δ,q{sub}`0`,*F*〉

where:

*Q*: Finite set of states.

Σ: Finite input alphabet.

δ: **Transition function** δ: *Q* × Σ{sub}`ε` → *P*(*Q*), mapping a state and input symbol to a set of possible next states. *P*(*Q*) is the power set of *Q* and Σ{sub}`ε` = Σ ∪ {ε}.

*q*{sub}`0` ∈ *Q*: The start state.

*F* ⊆ *Q*: The set of accept states.

-   **The key difference from a DFA is that the transition function δ can return multiple states (or none), meaning that for a state *q* ∈ *Q* and input symbol *a* ∈ Σ, δ(*q*,*a*) is a subset of *Q*, that is, δ(*q*,*a*) ⊆ *Q***.

##  Language Acceptance

-   An NFA accepts a string *w* ∈ Σ\* if there exists a sequence of states *r*{sub}`0`, *r*{sub}`1`, ..., *r{sub}`n`* ​ such that:

*r*{sub}`0` = *q*{sub}`0` ​ (the computation starts in the initial state),

*r{sub}`i`*{sub}`+1` ∈ δ(*r{sub}`i`*,*w*\[*i*\]) for *i* = 0, 1, ..., *n*−1 (each transition follows the input string *w*), and

*r{sub}`n`* ∈ *F* (the final state is an accepting state).

-   Alternatively, ***w* is accepted if there exists at least one path through the state transition graph that consumes *w* and ends in an accept state**.

##  Properties of NFA

**Computational Power**:

-   NFAs and DFAs recognize exactly the same class of languages: **regular languages**.

**Epsilon Transitions (ϵ-NFA)**:

-   An NFA can include ϵ-transitions, which allow the automaton to move from one state to another without consuming any input symbol.

-   An ϵ-NFA can also be converted to an equivalent NFA or DFA.

**Example**

-   Consider the language *L* = {*w* ∈ {0,1}\* ∣ *w* ends with '01'}.

-   An NFA *N*{sub}`1` for this language can be constructed with the following states and transitions:

States: *Q* = {*q*{sub}`1`, *q*{sub}`2`, *q*{sub}`3`, *q*{sub}`4`},

Input alphabet: ∑ = {0,1},

Transition function:

<table>
<colgroup>
<col style="width: 26%" />
<col style="width: 73%" />
</colgroup>
<tbody>
<tr class="odd">
<td></td>
<td>0 1 ε</td>
</tr>
<tr class="even">
<td><p>→ <em>q</em><sub>1</sub></p>
<p><em>q</em><sub>2</sub></p>
<p><em>q</em><sub>3</sub></p>
<p>*<em>q</em><sub>4</sub></p></td>
<td><p>{<em>q</em><sub>1</sub>} {<em>q</em><sub>1</sub>,<em>q</em><sub>2</sub>} φ</p>
<p>{<em>q</em><sub>3</sub>} φ {<em>q</em><sub>3</sub>}</p>
<p>φ {<em>q</em><sub>4</sub>} φ</p>
<p>{<em>q</em><sub>4</sub>} {<em>q</em><sub>4</sub>} φ</p></td>
</tr>
</tbody>
</table>

Start state: *q*{sub}`1`,

Accept state: *F* = {*q*{sub}`4`}.

![](../figures/image18.svg)

To visualize what happens in the computation of *N*{sub}`1`, assume the following input string: 010110. The transition graph below shows the computation of *N*{sub}`1` on input 010110.

*L*(*N*{sub}`1`) = {*w* \| *w* contains 101 or 11 as a substring}

![](../figures/image19.svg)

**Figure:** Transition graph.

**EPC:** Draw the transition graph of *N*{sub}`2` below when the following input strings are presented to it: *w*{sub}`1` = 000100, *w*{sub}`2` = 0011. Describe the *language L*(*N*{sub}`2`).

![](../figures/image20.svg)

## Equivalence of NFAs and DFAs

**Theorem**: For every nondeterministic finite automaton *N*, there exists a deterministic finite automaton *D* such that *L*(*N*) = *L*(*D*). That is, every NFA has an equivalent DFA that recognizes the same language.

-   This equivalence is proven by the **subset construction algorithm**, where the DFA simulates all possible state transitions of the NFA simultaneously.

-   However, the DFA may have exponentially more states than the NFA.

**Proof: The Subset Construction**

**Proof Idea:** Given an NFA *N*, we construct a DFA *D* that simulates *N* by keeping track of the set of all states that *N* could possibly be in after reading each input symbol. Each state of *D* is a subset of the states of *N*. The DFA *D* accepts a string if and only if the set of states it reaches includes at least one accepting state of *N*.

**Proof**: Let *N* = 〈*Q*,Σ,δ,q{sub}`0`,*F*〉 be the NFA recognizing some language *A*. Build a DFA *M* = 〈*Q'*,Σ,δ',q{sub}`0`',*F'*〉 recognizing *A*.

1.  **States of *D***. *Q*' = *P*(*Q*), the power set of *Q*. That is, each state of *D* is a subset of the states of *N*. If *N* has *n* states, then *D* has at most 2*{sup}`n`* states.

2.  **Transition function of *D***. For each *R* ∈ *Q*' (*R* ⊆ *Q*) and each *a* ∈ ∑, let\
    δ′(*R*,*a*) = {*q* ∈ *Q* \| *q* ∈ δ(*r*,*a*) for some *r* ∈ *R*}:

δ′(*R*,*a*) = *E*(∪{sub}`r∈R` δ(*r*, *a*))

{u}`In words`: from the set *R* of current states, we compute all states reachable by reading symbol *a* from any state in *R*, then take the ε-closure. Notation ∪{sub}`r∈R` δ(*r*,*a*) means the union of the sets δ(*r*,*a*) for each *r* ∈ *R*.

3.  **Start state of *D***. *q*{sub}`0`′ = *E*(​{*q*{sub}`0`}), where *E*(*S*) denotes the ε-closure of a set *S* ⊆ *Q*, defined as the set of all states reachable from any state in *S* by following zero or more ε-transitions:

*E*(*S*) = {*q* ∈ *Q* \| *q* is reachable from some state in *S* via zero or more ε-transitions}.

4.  **Accept states of D:** *F*′ = {*R* ∈ *Q*′ \| *R* ∩ *F* ≠ ∅}.

A state *R* of *D* is an accept state if and only if *R* contains at least one accept state of *N*.

**Example**:

Let NFA *N* = 〈*Q*,∑,δ,*q*{sub}`0`,*F*〉, where *Q* = {*q*{sub}`1`, *q*{sub}`2`, *q*{sub}`3`}, ∑ = {*a*,*b*,ε}, *q*{sub}`0` = *q*{sub}`1`, and *F* = *q*{sub}`1`.

Transition function:

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 75%" />
</colgroup>
<tbody>
<tr class="odd">
<td></td>
<td><em>a</em> <em>b</em> ε</td>
</tr>
<tr class="even">
<td><p>→ *<em>q</em><sub>1</sub></p>
<p><em>q</em><sub>2</sub></p>
<p><em>q</em><sub>3</sub></p></td>
<td><p>φ {<em>q</em><sub>2</sub>} {<em>q</em><sub>3</sub>}</p>
<p>{<em>q</em><sub>2</sub>,<em>q</em><sub>3</sub>} {<em>q</em><sub>3</sub>} φ</p>
<p>{<em>q</em><sub>1</sub>,<em>q</em><sub>3</sub>} φ φ</p></td>
</tr>
</tbody>
</table>

![](../figures/image21.svg)

Application of the Subset Construction algorithm to find the equivalent DFA:

1.  **States of *D***. *P*(*Q*) = {φ,{*q*{sub}`1`},{*q*{sub}`2`},{*q*{sub}`3`},{*q*{sub}`1`,*q*{sub}`2`},{*q*{sub}`1`,*q*{sub}`3`},{*q*{sub}`2`,*q*{sub}`3`},{*q*{sub}`1`,*q*{sub}`2`,*q*{sub}`3`}}.

**Note**: *Q*' is going to be the subset of *P*(*Q*) with only the states that are reachable.

2.  **Transition function of *D***.

δ′(*R*, *a*) = *E*(∪{sub}`r∈R` δ(*r*, *a*))

|            | *a*             | *b*      | ε        |     |                        | *a*                    | *b*             |     |
|--------|--------|--------|--------|--------|----------|----------|--------|--------|
| → \**q*{sub}`1` | φ               | {*q*{sub}`2`} | {*q*{sub}`3`} |     | φ                      | φ                      | φ               |     |
| *q*{sub}`2`     | {*q*{sub}`2`,*q*{sub}`3`} | {*q*{sub}`3`} | φ        |     | {*q*{sub}`1`}               | φ                      | {*q*{sub}`2`}        |     |
| *q*{sub}`3`     | {*q*{sub}`1`,*q*{sub}`3`} | φ        | φ        |     | {*q*{sub}`2`}               | {*q*{sub}`2`,*q*{sub}`3`}        | {*q*{sub}`3`}        |     |
|            |                 |          |          |     | {*q*{sub}`3`}               | {*q*{sub}`1`,*q*{sub}`3`}        | φ               |     |
|            |                 |          |          |     | {*q*{sub}`1`,*q*{sub}`2`}        | {*q*{sub}`2`,*q*{sub}`3`}        | {*q*{sub}`2`,*q*{sub}`3`} |     |
|            |                 |          |          |     | →{*q*{sub}`1`,*q*{sub}`3`}       | {*q*{sub}`1`,*q*{sub}`3`}        | φ               |     |
|            |                 |          |          |     | {*q*{sub}`2`,*q*{sub}`3`}        | {*q*{sub}`1`,*q*{sub}`2`,*q*{sub}`3`} | {*q*{sub}`3`}        |     |
|            |                 |          |          |     | {*q*{sub}`1`,*q*{sub}`2`,*q*{sub}`3`} | {*q*{sub}`1`,*q*{sub}`2`,*q*{sub}`3`} | {*q*{sub}`2`,*q*{sub}`3`} |     |

3.  **Start state of *D***. *q*{sub}`0`′ = *E*(​{*q*{sub}`0`}) = {*q*{sub}`1`,*q*{sub}`3`}.

4.  **Accept states of D:** *F*′ = {*R* ∈ *Q*′ \| *R* ∩ *F* ≠ ∅} = {{*q*{sub}`1`},{*q*{sub}`1`,*q*{sub}`2`},{*q*{sub}`1`,*q*{sub}`3`},{*q*{sub}`1`,*q*{sub}`2`,*q*{sub}`3`}}.

**Note:** As states {*q*{sub}`1`} and {*q*{sub}`1`,*q*{sub}`2`} are not reachable, they can be eliminated from the resultant DFA.

**EX 8**: Apply the Subset Construction algorithm to find the DFA equivalent to the NFA below and determine the language *L*(*N*).

NFA *N* = 〈*Q*, Σ, δ, *q*{sub}`1`, *F*〉, where *Q* = {*q*{sub}`1`, *q*{sub}`2`, *q*{sub}`3`}, Σ = {*a*, *b*}, *q*{sub}`1` is the start state, and *F* = {*q*{sub}`3`}. The transition function is presented in the following table:

| **State** | *a*              | *b*      |
|-----------|------------------|----------|
| → *q*{sub}`1`  | {*q*{sub}`1`, *q*{sub}`2`} | {*q*{sub}`1`} |
| *q*{sub}`2`    | ∅                | {*q*{sub}`3`} |
| \**q*{sub}`3`  | {*q*{sub}`3`}         | ∅        |
