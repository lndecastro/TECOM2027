---
title: "3.2 Formal Definition of Turing Machines"
---

-   A Turing Machine can be defined as a 7-tuple 〈*Q*, ∑, Γ, δ, *q*{sub}`0`, *q*{sub}`accept`, *q*{sub}`reject`〉 where:

    -   *Q* is the set of *states*, including the *halt state* (*h*), the accept state (*q*{sub}`accept`), and the reject state (*q*{sub}`reject`);

    -   ∑ is the input alphabet not containing the *empty symbol* \# and not containing the movement symbols *L*, *R* and *N*;

    -   Γ is the tape alphabet, where \# ∈ Γ and ∑ ⊆ Γ;

    -   δ is a state transition function δ: *Q* × Γ → *Q* × Γ ×{*L*, *R*, *N*}, where {*L*, *R*, *N*} indicates head movement to the left (*L*), right (*R*), or no movement (*N*);

    -   *q*{sub}`0` ∈ *Q* is the initial or start state;

    -   *q*{sub}`accept` ∈ *Q* is the accept state; and

    -   *q*{sub}`reject` ∈ *Q* is the reject state, where *q*{sub}`accept` ≠ *q*{sub}`reject`.

-   A move of the Turing machine is a function of its current state and the symbol read from the tape. In a move *M* can:

    -   Change state. The next state may be the same as the current state.

    -   Write a symbol into the read cell. The new symbol may be the same as the current one.

    -   Move the head to the right, left or stay in the same position.

-   The initial configuration of a machine *M* for input *w* is the configuration *q*{sub}`0`*w,* which indicates that *M* is in the initial state *q*{sub}`0` with the head at the leftmost position on the tape. In a stopped configuration the machine is in *q*{sub}`accept` or *q*{sub}`reject` state, both considered a halt state *h.*

-   A Turing machine *M* accepts input *w* if a sequence of configurations *C*{sub}`1`, *C*{sub}`2`,*.*.., *C{sub}`k`* exists such that:

    -   *C*{sub}`1` is the initial configuration of *M*;

    -   Each *C{sub}`i`* leads to *C{sub}`i`*{sub}`+1`; and

    -   *C{sub}`k`* is an accepted configuration.

-   **The collection of strings that *M* accepts is the language of *M*, denoted by *L*(*M*)**.

:::{prf:definition} Definition 1
:nonumber: true
:label: ch3-definition-1

A language is *Turing-recognizable*, or *recursively enumerable*, if some Turing machine recognizes it.
:::

:::{prf:definition} Definition 2
:nonumber: true
:label: ch3-definition-2

A language is *Turing-decidable*, *decidable* or *recursive*, if some Turing machine decides it.
:::

-   Every decidable language is recursively enumerable, but some recursively enumerable languages are not decidable.

:::{prf:example} Example 1
:nonumber: true
:label: ch3-example-1

Given *M* = 〈*Q*, ∑, Γ, δ, *q*{sub}`0`, *q*{sub}`accept`, *q*{sub}`reject`〉. If *q* ∈ *Q*, *a* ∈ Γ, and δ(*q*, *a*) = (*p*, *b*, *L*), then *M* while in state *q* and reading the symbol *a*, will enter state *p*, write the symbol *b* in place of *a* and move the head to the left.

Given *M* = 〈*Q*, ∑, Γ, δ, *q*{sub}`0`, *q*{sub}`accept`, *q*{sub}`reject`〉. If *q* ∈ *Q,* *a* ∈ Γ, and δ(*q*, *a*) = (*p*, *b*), then *M* while in state *q* and reading the symbol *a*, will enter state *p* and will be able to perform one of the two operations below:

- If *b* ∈ ∑, replace *a* with *b*

- If *b* ∈{*L*, *R*, *N*}, then move the head according to the symbol *b*.

**Note**: δ is a function that determines exactly what the next TM configuration will be and, therefore, this TM is called *deterministic*.
:::

##  Pictorial Representations of a TM

-   The Turing machine formally described above can be represented in a number of different ways, for example:

![](../figures/image35.svg)

Figure 5: Pictorial representation of a Turing machine *M* in state *q*, reading the symbol *x*{sub}`2` (blanks correspond to #).

-   The same Turing machine illustrated above can be represented as below:

![](../figures/image36.svg)![](../figures/image37.svg)

\(a\) (b)

Figure 6: (a) Another pictorial representation of a Turing machine *M* in state *q*, reading the symbol *x*{sub}`2`. This figure shows other possible states of *M*: *q*{sub}`1` and *h* (blanks correspond to #). (b) *M* is in the halting state *h* reading the symbol *x*{sub}`3`.

##  Setting Up a TM

-   To specify the status of a TM computation, you must specify the machine state, tape contents, and head position.

-   Since only a finite portion of the machine will contain the \# symbol, the contents of the tape can be represented by a *string*.

-   Just like the formal definition of a Turing machine, the representation of a configuration also has variants. Below is one of them:

    -   Each *computation* (*step* or *stage*) of a Turing machine can be represented by a sequence of *instantaneous configurations* of the machine, where each configuration *C* = (*x*{sub}`1` ... *x{sub}`k`*{sub}`−1` *qx{sub}`k` x{sub}`k`*{sub}`+1` ... *x{sub}`m`*), *x{sub}`i`* ∈ Γ and *q* ∈ *Q*, encodes a single *step of the computation*. The string *x*{sub}`1` ... *x{sub}`m`* is the portion of the tape between the leftmost and rightmost non-# symbols.

Formally, the configuration of *M* is a member of:

Γ × *Q* × Γ × Γ

:::{prf:example} Example 2
:nonumber: true
:label: ch3-example-2

![](../figures/image35.svg)

In the case of the example in the figure above, we have: *C* = (*x*{sub}`1` *q x*{sub}`2` *x*{sub}`3` *x*{sub}`4`).
:::

-   The sentence representing the TM configuration can be broken into three parts:

1\) the first (which may be empty) part to the left of the position being read;

2\) the single symbol being read; and

3\) the part to the right of the position being read.

-   Furthermore, to avoid redundancy in the possible triples generated, the last sub-sentence must not end with a \# symbol (any symbol to the right of the last one are assumed to contain #).

:::{prf:example} Example 3
:nonumber: true
:label: ch3-example-3

![](../figures/image38.svg)

*C* = (*qx*{sub}`1`*x*{sub}`2`*x*{sub}`3`*x*{sub}`4`), where *x{sub}`i`* ∈ Γ and *q* ∈ *Q*. (Similar to above.)
:::

:::{exercise} EPC 1
:nonumber: true

Present the instantaneous configuration of the Turing machines illustrated below:

![](../figures/image39.svg) ![](../figures/image40.svg)

\(a\) (b)

![](../figures/image41.svg)

\(c\)
:::

:::{exercise} EPC 2
:nonumber: true

For the TM given below, determine whether it comes to a halting state when the string *a#a#* is presented. Explain.

*Q* = {*q*{sub}`0`, *q*{sub}`1`, *h*}; Γ = {*a,* #}

and δ is given by the table below:

| *q*    | σ    | δ(*q*, σ)    |
|--------|------|--------------|
| *q*{sub}`0` | *a*  | (*q*{sub}`1`,#)   |
| *q*{sub}`0` | *\#* | (*h*,#)      |
| *q*{sub}`1` | *a*  | (*q*{sub}`0`,*a*) |
| *q*{sub}`1` | \#   | (*q*{sub}`0`,*R*) |
:::

##  Computing with Turing Machines

-   It is usual to describe moves of a Turing machine *M* = 〈*Q*, ∑, Γ, δ, *q*{sub}`0`, *q*{sub}`accept`, *q*{sub}`reject`〉 using the notation $\vdash_M$.

:::{prf:example} Example 4
:nonumber: true
:label: ch3-example-4

Assume the following transition function δ(*q*, *x{sub}`i`*) = (*p*, *y*, *L*). Then the description of a movement (step) can be given by:

$$
x_1 \ldots x_{k-1}\, q\, x_k\, x_{k+1} \ldots x_m \;\vdash_M\; x_1 \ldots x_{k-2}\, p\, x_{k-1}\, y\, x_{k+1} \ldots x_m
$$
:::

-   This movement reflects the change to state *p*, the writing of *y* at position *x{sub}`k`,* and the fact that the head is now positioned at cell *i* −1 (*k* −1).

-   There are two exceptions to this representation:

    -   If *i* = 1, then *M* moves to the void to the left of *x*{sub}`1`:

$$
q\,x_1 \ldots x_m \;\vdash_M\; p\,\#\,y\,x_2 \ldots x_m
$$

-   If *i* = *m* and *y* = #, then the symbol \# is written over *x{sub}`m`* and does not appear in the configuration:

$$
x_1 \ldots q\,x_m \;\vdash_M\; x_1 \ldots p\,x_{m-1}
$$

:::{prf:example} Example 5
:nonumber: true
:label: ch3-example-5

Now assume the following transition function with movement to the right δ(*q*, *x{sub}`i`*) = (*p*, *y*, *R*)*.* In this case, the description of a movement (step) can be given by:

$$
x_1 \ldots x_{k-1}\, q\, x_k\, x_{k+1} \ldots x_m \;\vdash_M\; x_1 \ldots x_{k-1}\, y\, p\, x_{k+1} \ldots x_m
$$
:::

-   This movement reflects the change to state *p*, the writing of *y* at position *x{sub}`i`*, and the fact that the head is now positioned at cell *i*+1 (*k*+1).

-   There are also two exceptions to this representation:

    -   If *i* = *m,* then cell *i* + 1 has the empty state:

$$
x_1 \ldots x_{m-1}\, q\, x_m \;\vdash_M\; x_1 \ldots x_{m-1}\, y\, p\, \#
$$

-   If *i* = 1 and *y* = #, then the symbol \# is written over *x* {sub}`1` and does not appear in the new configuration:

$$
q\,x_1 \ldots x_m \;\vdash_M\; p\,x_2 \ldots x_m
$$

-   A computation performed by *M* is a sequence of configurations *C*{sub}`0`, *C*{sub}`1`,\..., *C{sub}`n`*, *n* ≥ 0, such that:

$$
C_0 \vdash_M C_1 \vdash_M C_2 \vdash_M \cdots \vdash_M C_n
$$

-   In this case the computation is said to have **length** *n*, or *n* **steps**.

:::{prf:example} Example 6
:nonumber: true
:label: ch3-example-6

Consider the following TM: *M* = 〈*Q*, ∑, Γ, δ, *q*{sub}`0`, *h*〉, where:

*Q* = {*q*{sub}`0`, *q*{sub}`1`, *h*}; Γ = {*a,*#}

and δ is given by the table below:

| *q*    | σ    | δ(*q*, σ)    |
|--------|------|--------------|
| *q*{sub}`0` | *a*  | (*q*{sub}`1`,#)   |
| *q*{sub}`0` | *\#* | (*h*,#)      |
| *q*{sub}`1` | *a*  | (*q*{sub}`0`,*a*) |
| *q*{sub}`1` | \#   | (*q*{sub}`0`,*R*) |

Describe the computation performed by *M* assuming that *M* has the following sequence of symbols written on the tape (initial configuration): *aaaa*#.

```{math}
\begin{aligned}
q_0\,aaaa\# &\vdash_M q_1\,\#aaa && \text{(step 1)}\\
&\vdash_M \#\,q_0\,aaa\\
&\vdash_M \#\,q_1\,\#aa && \text{(step 3)}\\
&\vdash_M \#\#\,q_0\,aa\\
&\vdash_M \#\#\,q_1\,\#a && \text{(step 5)}\\
&\vdash_M \#\#\#\,q_0\,a\\
&\vdash_M \#\#\#\,q_1\,\# && \text{(step 7)}\\
&\vdash_M \#\#\#\#\,q_0\,\#\\
&\vdash_M \#\#\#\#\,h && \text{(step 9)}
\end{aligned}
```
:::

:::{exercise} EPC 3
:nonumber: true

Consider the following MT: *M* = 〈*Q*, ∑, Γ, δ, *q*{sub}`0`, *h*〉, where:

*Q* = {*q*{sub}`0`,*h*}; ∑ = {*a,*#}

and δ is given by the table below:

| *q*    | σ    | δ(*q,* σ)     |
|--------|------|---------------|
| *q*{sub}`0` | *a*  | (*q*{sub}`0`, *L*) |
| *q*{sub}`0` | *\#* | (*h*, #)      |

Explain informally what *M* does and describe the computation performed by *M* assuming that *M* has the following initial configuration: *aaq*{sub}`0`*a*.
:::

:::{exercise} EPC 4
:nonumber: true

Consider the following MT: *M* = 〈*Q*, ∑, Γ, δ, *q*{sub}`0`, *h*〉, where:

*Q* = {*q*{sub}`0`, *q*{sub}`1`, *q*{sub}`2`, *h*}; ∑ = {*a*, *b*, #}

and δ is given by the table below:

| *q*    | σ    | δ(*q*,σ)     |
|--------|------|--------------|
| *q*{sub}`0` | *a*  | (*q*{sub}`1`,*L*) |
| *q*{sub}`0` | *b*  | (*q*{sub}`1`,*L*) |
| *q*{sub}`0` | *\#* | (*q*{sub}`1`,*L*) |
| *q*{sub}`1` | *a*  | (*q*{sub}`0`,*b*) |
| *q*{sub}`1` | *b*  | (*q*{sub}`0`,*a*) |
| *q*{sub}`1` | *\#* | (*q*{sub}`2`,*R*) |
| *q*{sub}`2` | *a*  | (*q*{sub}`2`,*R*) |
| *q*{sub}`2` | *b*  | (*q*{sub}`2`,*R*) |
| *q*{sub}`2` | \#   | (*h*, #)     |

Explain informally what *M* does and describe the computation performed by *M* assuming that *M* has the following initial configuration: \#*aabq*{sub}`0`#.
:::

##  Transition Diagrams for Turing Machines

-   It is possible to represent the state transitions of a Turing machine pictorially, as is done for finite automata.

-   A *transition* (state) diagram consists of a set of *nodes* corresponding to the states of the Turing machine. An *edge* connecting a state *q* to a state *p* is named by one or more items of the form *x*/*yD*, where *x*, *y* ∈ Γ (symbols) and *D* ∈{*R*, *L*, *N*} is a direction of movement. When the direction does not appear in the diagram, it means that the machine does not change the reading and writing position on the tape.

:::{prf:example} Example 7
:nonumber: true
:label: ch3-example-7

State transition diagram of the Turing machine from Example 6.

![State transition diagram of the TM of Example 6](../figures/ch3-example7-diagram.svg)
:::

:::{exercise} EPC 5
:nonumber: true

Draw the transition diagrams of the EPC 3 and EPC 4 Turing machines.
:::

:::{prf:example} Example 8
:nonumber: true
:label: ch3-example-8

Design a TM that decides *L* = {*w* ∈ {*a*,*b*}\* \| *w* contains an even number of *a*'s}.

**Hint:** Use two states to represent **parity** (even vs. odd number of a's seen so far).

Scan the tape once from left to right and toggle the state every time you read an a.

Decide when you reach #.

Machine *L* (decider):

*L* = ⟨*Q*, Σ, Γ, δ, *q*{sub}`0`, *q*{sub}`accept`, *q*{sub}`reject`⟩

*Q* = {*q*{sub}`0`, *q*{sub}`1`, *q*{sub}`accept`, *q*{sub}`reject`}

Σ = {*a*, *b*}

Γ = {*a*, *b*, #}

Transition function δ:

| *q*    | σ   | δ(*q*,σ)              |
|--------|-----|-----------------------|
| *q*{sub}`0` | *a* | (*q*{sub}`1`, *a*, *R*)    |
| *q*{sub}`0` | *b* | (*q*{sub}`0`, *b*, *R*)    |
| *q*{sub}`0` | \#  | (*q*{sub}`accept`, #, *N*) |
| *q*{sub}`1` | *a* | (*q*{sub}`0`, *a*, *R*)    |
| *q*{sub}`1` | *b* | (*q*{sub}`1`, *b*, *R*)    |
| *q*{sub}`1` | \#  | (*q*{sub}`reject`, #, *N*) |

![](../figures/image42.svg)

Accept trace on input *w* = *aa*:

```{math}
\begin{aligned}
q_0\,aa &\vdash_M a\,q_1\,a\\
&\vdash_M aa\,q_0\,\#\\
&\vdash_M aa\,q_{accept}\,\#
\end{aligned}
```

Reject trace on input *w* = *a*:

```{math}
\begin{aligned}
q_0\,a &\vdash_M a\,q_1\,\#\\
&\vdash_M a\,q_{reject}\,\#
\end{aligned}
```
:::

:::{prf:example} Example 9
:nonumber: true
:label: ch3-example-9

Design a TM that decides *M* = {*aⁿbⁿ* \| *n* ≥ 0}.

**Hint:** Use a **marking strategy**.

Repeatedly:

1.  Mark the leftmost unmarked *a*.

2.  Move right to find a matching unmarked *b*.

3.  Mark it.

4.  Return to the left side and repeat.

Be careful to reject if:

-   A *b* appears before an unmatched *a*

-   There are leftover symbols when matching is complete

Machine *M* (decider): mark-and-match (*X* for *a*, *Y* for *b*).

*M* = ⟨*Q*, Σ, Γ, δ, *q*{sub}`0`, *q*{sub}`accept`, *q*{sub}`reject`⟩

*Q* = {*q*{sub}`0`, *q*{sub}`1`, *q*{sub}`2`, *q*{sub}`3`, *q*{sub}`accept`, *q*{sub}`reject`}

Σ = {*a*, *b*}

Γ = {*a*, *b*, *X*, *Y*, #}

**Informal behavior**:

Repeat: find leftmost unmarked *a* and mark it *X*; then scan right to find the leftmost unmarked *b* and mark it *Y*; return to the left end and repeat. If a *b*-order is violated or *a*/*b* counts mismatch, reject. If only *X*, *Y*, \# remain, accept.

Transition function δ:

| *q*    | σ    | δ(*q*,σ)                |
|--------|------|-------------------------|
| *q*{sub}`0` | *X*  | (*q*{sub}`0`, *X*, *R*)      |
| *q*{sub}`0` | *a*  | (*q*{sub}`1`, *X*, *R*)      |
| *q*{sub}`0` | *Y*  | (*q*{sub}`0`, *Y*, *R*)      |
| *q*{sub}`0` | *b*  | (*q*{sub}`reject`, *b*, *N*) |
| *q*{sub}`0` | \#   | (*q*{sub}`accept`, #, *N*)   |
| *q*{sub}`1` | *a*  | (*q*{sub}`1`, *a*, *R*)      |
| *q*{sub}`1` | *X*  | (*q*{sub}`1`, *X*, *R*)      |
| *q*{sub}`1` | *Y*  | (*q*{sub}`1`, *Y*, *R*)      |
| *q*{sub}`1` | *b*  | (*q*{sub}`2`, *Y*, *L*)      |
| *q*{sub}`1` | \#   | (*q*{sub}`reject`, #, *N*)   |
| *q*{sub}`2` | *a*  | (*q*{sub}`2`, *a*, *L*)      |
| *q*{sub}`2` | *b*  | (*q*{sub}`2`, *b*, *L*)      |
| *q*{sub}`2` | *X*  | (*q*{sub}`2`, *X*, *L*)      |
| *q*{sub}`2` | *Y*  | (*q*{sub}`2`, *Y*, *L*)      |
| *q*{sub}`2` | *\#* | (*q*{sub}`3`, #, *R*)        |
| *q*{sub}`3` | *X*  | (*q*{sub}`3`, *X*, *R*)      |
| *q*{sub}`3` | *Y*  | (*q*{sub}`3`, *Y*, *R*)      |
| *q*{sub}`3` | *a*  | (*q*{sub}`0`, *a*)           |
| *q*{sub}`3` | *b*  | (*q*{sub}`0`, *b*)           |
| *q*{sub}`3` | \#   | (*q*{sub}`accept`, #)        |

Accept trace on input *w* = *ab*:

```{math}
\begin{aligned}
q_0\,ab &\vdash_M X\,q_1\,b\\
&\vdash_M q_2\,XY\\
&\vdash_M q_2\,\#XY\\
&\vdash_M q_3\,XY\\
&\vdash_M X\,q_3\,Y\\
&\vdash_M XY\,q_3\,\#\\
&\vdash_M XY\,q_{accept}\,\#
\end{aligned}
```

![](../figures/image43.svg)

Reject trace on input *w* = *aab*:

```{math}
\begin{aligned}
q_0\,aab &\vdash_M X\,q_1\,ab\\
&\vdash_M Xa\,q_1\,b\\
&\vdash_M X\,q_2\,aY\\
&\vdash_M q_2\,XaY\\
&\vdash_M q_2\,\#XaY\\
&\vdash_M \#\,q_3\,XaY\\
&\vdash_M \#X\,q_3\,aY\\
&\vdash_M \#X\,q_0\,aY\\
&\vdash_M \#XX\,q_1\,Y\\
&\vdash_M \#XXY\,q_1\,\#\\
&\vdash_M \#XXY\,q_{reject}\,\#
\end{aligned}
```
:::
