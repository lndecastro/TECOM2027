---
title: "3.3 Some Extensions of Turing Machines"
---

-   Turing Machines can perform computations of considerable complexity, but slowly and inefficiently.

-   To investigate the possibility of designing automata with greater computational power, the effect of extending the Turing Machine model in several ways is considered.

    -   However, **most extensions do not increase the class of computable functions or languages recognized by the TM**.

-   An additional benefit of these extensions is to allow more efficient design of TMs for specific applications.

-   The **main extensions of TMs** are:

    -   ***Infinite tape in both directions***: Allow the tape to have infinite length in both directions, not just to the right.

    -   ***Multi-tape Turing Machines***: allow the TM to have more than one tape;

    -   ***Multi-Head Turing Machines***: allow the TM to have more than one head;

    -   ***Multidimensional Tape***: Allow the TM to have a two-dimensional tape instead of one;

    -   ***Non-Deterministic Turing Machines***: allow one of a finite set of moves to be possible (chosen probabilistically).

##  Infinite Tape in Both Directions

-   In this case the tape has no distinction between the left and right ends.

-   An input sentence can be placed at any position on the tape and the head positioned at the leftmost symbol of the input.

-   A computation proceeds similarly to the case of infinite tape machines in one direction, except that now there are arbitrarily many cells available to both the right and the left.

-   Formally, these machines are identical to standard machines, the difference is that the notions of configuration and computation change a little.

![](../figures/image44.svg)

**Formal Definition**

-   A **two-way infinite tape TM** is

〈*Q*, ∑, Γ, δ, *q*{sub}`0`, *q*{sub}`accept`, *q*{sub}`reject`〉

where

δ: *Q* × Γ → *Q* × Γ ×{*L*, *R*, *N*}

-   The only structural change is in the tape model: the tape is indexed by ℤ (all integers, both positive and negative), rather than ℕ, so the head may move left indefinitely without any left boundary.

**Configuration**

-   Because the tape is infinite in both directions, a left-boundary exception no longer exists.

-   A configuration must capture content on **both sides** of the head.

-   Let:

    -   *u* ∈ Γ\* denote the significant content to the **left** of the current head position (from the leftmost non-# cell up to, but not including, the cell being read), written left-to-right;

    -   *v* ∈ Γ+ denote the content from the **current cell** rightward (up to the rightmost non-# cell).

-   A configuration is then:

C = (*u q v*), where *u* ∈ Γ\*, *v* ∈ Γ+, *q* ∈ Q.

-   Formally, C ∈ Γ\* × *Q* × Γ+.

-   The initial configuration for input *w* is *q*₀*w*, identical in form to the standard TM. The critical difference is that when the head moves left from a position where *u *= ε, a new blank cell is exposed and *u* acquires the symbol #.

**Computation Steps**

-   **Left move**, δ(*q*, *v*₀) = (*p*, *y*, *L*), with *u* = *x*₁...*xₖ*₋₁ and *v* = *v*₀*v*₁...*v*ₙ:

*x*₁...*x{sub}`k`*{sub}`-1` *q v*₀ *v*₁...*v*ₙ ⊢{sub}`M` *x*₁...*x{sub}`k`*{sub}`-2` *p* *x{sub}`k`*{sub}`-1` *y* *v*₁...*vₙ*

If *u* = ε (head is at or beyond the leftmost non-# cell), a blank is exposed to the left --- **no exception needed**, the rule is uniform:

*q* *v*₀ *v*₁...*v*ₙ ⊢{sub}`M` *p* \# *y v*₁...*vₙ*

-   **Right move**, δ(*q*, *v*₀) = (*p*, *y*, *R*) --- symmetric to the standard TM, with no right-boundary exception either since the tape is also infinite to the right.

**Computation:**

*C*₀ ⊢{sub}`M` *C*₁ ⊢{sub}`M` ... ⊢{sub}`M` *Cₙ*, of length *n* steps.

**Example**

**Task:** Move left from the start of the input, demonstrating that the head traverses freely past position 0.

Let *M* = ⟨{*q*₀, *q*₁, *q*{sub}`accept`}, {*a*}, {*a*, #}, δ, *q*₀, *q*{sub}`accept`, *q*{sub}`reject`⟩ with:

| *q*  | σ    | δ(*q*, σ, *D*)       |
|------|------|----------------------|
| *q*₀ | *a*  | (*q*₀, *a*, *L*)     |
| *q*₀ | *\#* | (*q*{sub}`accept`, #, *N*) |

**Initial configuration:** *q₀a* (head on the single *a*, *u* = ε).

*q*₀*a* ⊢{sub}`M` *q*₀#a (blank exposed to the left; no crash, no exception)

⊢{sub}`M` *q*{sub}`accept` \#*a* (blank read → halt and accept)

-   This 3-step computation is **impossible** on a standard right-infinite TM without artificial boundary tricks. The bi-infinite tape handles it uniformly.

:::{exercise} EPC 6
:nonumber: true

Formally define the configuration and computation of a TM with infinite tape in both directions.
:::

##  Multi-Tape Turing Machines

-   The main difference between this type of TM is the existence of more than one tape to store information. Each tape can be read or written using a different head.

-   Initially:

    -   The input, a finite sequence of input symbols, is placed on the first tape.

    -   All other cells on all other tapes are empty.

    -   The control system is in the initial state.

    -   The first tape head is in the first position to the left of the input.

    -   All other heads are in an arbitrary cell.

-   A multi-tape TM movement depends on the state and symbol read by each of the heads. In one movement (step), this machine does the following:

    -   The control enters a new state, which may be the same as the previous one;

    -   On each tape a new symbol is written in the read cell. Any of these symbols may be the same as the current symbol;

    -   Each of the heads moves independently of the others.

![](../figures/image45.svg)

Figure 7: Multi-tape Turing machine.

**Formal Definition**

-   A *k*-tape TM is

*M* = 〈*Q*, ∑, Γ, δ, *q*{sub}`0`, *q*{sub}`accept`, *q*{sub}`reject`, *k*〉

where

δ: *Q* × Γ*{sup}`k`* → *Q* × Γ*{sup}`k`* × {*L*, *R*, *N*}*{sup}`k`* and *k* is the number of tapes.

**Configuration**

-   A configuration must encode the shared control state **and** the instantaneous state of each of the *k* tapes. Extending the course notation:

*C* = *q* ; (*u*₁, *v*₁) ; (*u*₂, *v*₂) ; ... ; (*u*ₖ, *v*ₖ)

where *q* ∈ *Q* is the current state and, for each tape *i*: *uᵢ* ∈ Γ\* is the content to the left of head *i*, and *vᵢ* ∈ Γ+ begins at the cell being read by head *i*.

-   Formally, *C* ∈ *Q* × (Γ\* × Γ{sup}`+`)*ᵏ*.

**Example**

-   **Task:** Copy input from tape 1 to tape 2. Let *k* = 2, Σ = {*a*}, Γ = {*a*, #}, *Q* = {*q*₀, *q*{sub}`accept`, *q*{sub}`reject`}, and:

| *q*  | σ₁  | σ₂  | δ(*q*, σ₁, σ₂)                                                                         |
|-----|-----|-----|---------------------------------------------------------|
| *q*₀ | *a* | \#  | (*q*₀, (*a*, *R*), (*a*, *R*)) --- read *a* on tape 1, copy to tape 2, both move right |
| *q*₀ | \#  | \#  | (*q*{sub}`accept`, (#, *N*), (#, *N*)) --- blank on tape 1, halt                             |

**Initial configuration:** *C*₀ = *q*₀ ; (ε, *aa*) ; (ε, #)

*q*₀ ; (ε, ***a**a*) ; (ε, **\#**) ⊢{sub}`M` *q*₀ ; (*a, **a***) ; (*a*, **\#**)

⊢{sub}`M` *q*₀ ; (*aa*, **\#**) ; (*aa*, **\#**)

⊢{sub}`M` *q*{sub}`accept`; (*aa*, **\#**) ; (*aa*, **\#**)

Tape 2 now contains *aa* --- a perfect copy of the input on tape 1, accomplished in 3 steps.

![](../figures/image46.png)

**Source**: Sipser pg. 177 (Fig. 3.14)

##  Multi-Head Turing Machines

-   What will happen if we allow the same TM to have multiple heads to read and/or write to a single tape?

-   In one step, all heads will read the indicated symbols and move or write independently.

    -   Note: some convention must be adopted as to what happens when two heads are pointing at the same cell and attempt to write different symbols in that position. Some decision mechanism must be employed.

-   As with the use of multiple tapes, the use of multiple heads can greatly simplify the construction of a Turing machine.

**Formal Definition**

-   A *k*-head TM is

*M* = 〈*Q*, ∑, Γ, δ, *q*{sub}`0`, *q*{sub}`accept`, *q*{sub}`reject`, *k*〉

where

δ: *Q* × Γ*{sup}`k`* → *Q* × Γ*{sup}`k`* × {*L*, *R*, *N*}*{sup}`k`* and *k* is the number of heads.

so that δ(*q*, σ₁, ..., σ*ₖ*) = (*p*, (*y*₁, *D*₁), ..., (*yₖ*, *Dₖ*)), where σ*ᵢ* is what head *i* reads and (*yᵢ*, *Dᵢ*) is what head *i* writes and where it moves.

-   {u}`Convention`**:** If two heads occupy the same cell and attempt to write different symbols, a fixed priority rule (e.g., lowest-indexed head takes precedence) is adopted.

**Configuration**

-   Since all heads share one tape, a configuration encodes the tape contents together with the position of each of the *k* heads. Let the significant tape content be *x*₁...*xₘ* and let *hᵢ* ∈ {1, ..., *m*} be the cell index of head *i*.

-   Then:

*C* = (*q* ; *x*₁...*xₘ* ; *h*₁, *h*₂, ..., *hₖ*), where *q* ∈ *Q*, *xⱼ* ∈ Γ, *hᵢ* ∈ ℕ.

-   Alternatively, using an inline notation adapted from the course's single-head style, we annotate the tape string with multiple head markers. For two heads we write:

*C* = *x*₁ ... *xₕ*{sub}`1-1` \[q\]¹ *x{sub}`h`*{sub}`1` ... *xₕ*{sub}`2-1` \[·\]² *x{sub}`h`*{sub}`2` ... *xₘ*

where \[q\]¹ marks the cell read by head 1 (which also carries the current state), and **\[·\]²** marks the cell read by head 2. The initial configuration for input *w* places head 1 at the leftmost cell and all other heads at some designated initial cell:

*C*₀ = *q*₀ ; *w* ; (1, 1, ..., 1)

![](../figures/image47.png)

**Computation Steps**

-   Given δ(*q*, σ₁, ..., σ*ₖ*) = (*p*, (*y*₁, *D*₁), ..., (*yₖ*, *Dₖ*)), all *k* heads act **simultaneously** on the single tape, each independently applying the standard step rule at its own position *hᵢ*. After all writes and moves, the control transitions from *q* to *p*:

*C* = (*q* ; *x*₁...*xₘ* ; *h*₁,...,*hₖ*) ⊢{sub}`M` *C*' = (*p* ; *x*₁'...*xₘ*' ; *h*₁',...,*hₖ*')

**Computation:**

*C*₀ ⊢{sub}`M` *C*₁ ⊢{sub}`M` ... ⊢{sub}`M` *Cₙ*, of length *n* steps.

**Example**

-   **Task:** In one step, compare the **first** and **last** symbol of input *a b a*.

-   Let *k* = 2, Σ = {*a*, *b*}, Γ = {*a*, *b*, #}, *Q* = {*q*₀, *q*{sub}`accept`, *q*{sub}`reject`}.

-   Place head 1 at cell 1 (leftmost) and head 2 at cell 3 (rightmost).

**Initial configuration:** *C*₀ = (*q*₀ ; *a b a* ; 1, 3)

δ(*q*₀, *a*, *a*) = (*q*{sub}`accept`, (*a*, *N*), (*a*, *N*)) --- both heads read *a*; machine accepts in one step.

(*q*₀ ; *a b a* ; 1, 3) ⊢{sub}`M` (*q*{sub}`accept` ; *a b a* ; 1, 3)

-   A single-head TM would require multiple passes across the tape to achieve the same result --- the two-head machine does it in **one step**.

##  Multidimensional Tape

-   Another generalization of a Turing machine is to allow its tape to be a two-dimensional infinite grid.

    -   It is even possible to consider a larger space.

-   Two-dimensional tape Turing machines can be simulated by classical Turing machines.

**Formal Definition**

*M* = 〈*Q*, ∑, Γ, δ, *q*{sub}`0`, *q*{sub}`accept`, *q*{sub}`reject`, *k*〉

where *k* is the number of dimensions and

δ: *Q* × Γ → *Q* × Γ × {*L*, *R*, *U*, *D*, *N*}

where *L* = left (*i*, *j*−1), *R* = right (*i*, *j*+1), *U* = up (*i*−1, *j*), *D* = down (*i*+1, *j*), *N* = no move.

-   To illustrate for *k* = 2, the tape is now an infinite two-dimensional grid indexed by ℤ × ℤ. The head occupies a cell (*i*, *j*) ∈ ℤ². The movement set is extended to four cardinal directions.

![](../figures/image48.png)

**Configuration**

-   A configuration encodes the state, the current head position, and the finite significant content of the grid. Let *T* : ℤ × ℤ → Γ be the tape function (*T*(*r*, *c*) = \# for all but finitely many (*r*, *c*)):

*C* = (*q*, (*i*, *j*), *T*)

where *q* ∈ *Q* is the current state and (*i*, *j*) ∈ ℤ² is the head position.

-   Using an inline notation adapted from the course, the active row of the grid can be written with the state marker embedded at the head's column:

...*x*(*i*,*j*{sub}`-1`) *q x*(*i*,*j*) *x*(*i*,*j*+1)... (row *i*, head at column *j*)

-   The initial configuration for input *w* (placed on row 0 starting at column 0) is:

-   *C*₀ = (*q*₀, (0, 0), *T*₀), where *T*₀(0, *c*) = *wc* for *c* = 0,...,\|*w*\|−1 and *T*₀(*r*, *c*) = \# otherwise.

**Computation Steps**

-   Given δ(*q*, σ) = (*p*, *y*, *D*):

-   *C* = (*q*, (*i*, *j*), *T*) ⊢{sub}`M` *C*' = (*p*, (*i*', *j*'), *T*')

where *T*'(*i*, *j*) = *y* and *T*'(*r*, *c*) = *T*(*r*, *c*) for all (*r*, *c*) ≠ (*i*, *j*), and (*i*', *j*') is the new head position according to direction *D*.

**Computation:**

-   *C*₀ ⊢{sub}`M` *C*₁ ⊢{sub}`M` ... ⊢{sub}`M` *Cₙ*, of length *n* steps.

**Example**

-   **Task:** Write *a* to the right along row 0, then move down and write *b* directly below. Let Σ = {*a*, *b*}, Γ = {*a*, *b*, #}, *Q* = {*q*₀, *q*₁, *q*{sub}`accept`, *q*{sub}`reject`}, and:

| *q*  | σ   | δ(*q*, σ)                                                    |
|------|-----|--------------------------------------------------------------|
| *q*₀ | \#  | (*q*₁, *a*, *R*) --- write *a* at (0,0), move right          |
| *q*₁ | \#  | (*q*₁, *a*, *D*) --- write *a* at (0,1), move down           |
| *q*₁ | *b* | (*q*{sub}`accept`, *b*, *N*) --- overwrite with *b* at (1,1), halt |

**Computation** (head starts at (0, 0)):

*C*₀ = (*q*₀, (0,0), *T*₀)

⊢{sub}`M` (*q*₁, (0,1), *T*₁) \[wrote *a* at (0,0), moved right --- **R**\]

⊢{sub}`M` (*q*₁, (1,1), *T*₂) \[wrote *a* at (0,1), moved down --- **D**\]

⊢{sub}`M` (*q*{sub}`accept`, (1,1), *T*₃) \[wrote *b* at (1,1), no move --- **N**\]

-   The final tape has *a* at (0,0), *a* at (0,1), and *b* at (1,1) --- a pattern no single row of a standard 1D tape could encode without encoding tricks.

##  Non-Deterministic Turing Machines

-   Non-deterministic Turing machines (NDTMs) can have, given some combinations of states and read symbols, more than one possible behavior.

-   Formally, the only difference between a NDTM and a classic TM is in the transition function:

δ: *Q* × Γ → *P*​(*Q​* × Γ ×{*L*, *R*, *N*})

-   Another way to represent it is as follows. Given the current state *q*{sub}`0` and the read symbol *x*{sub}`0`, the transition function can assume any of the following triples:

{(*q*{sub}`1`, *x*{sub}`1`, *D*{sub}`1`), (*q*{sub}`2`, *x*{sub}`2`, *D*{sub}`2`),\..., (*q{sub}`k`*, *x{sub}`k`*, *D{sub}`k`*)}, where *k* is a finite integer that represents the number of possibilities for changing the configuration.
