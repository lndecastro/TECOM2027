---
title: "7.5 PSPACE-Completeness"
---

-   In Chapter 6 we defined the NP-complete problems as the hardest problems in NP. The same idea applies to PSPACE.

:::{prf:definition} Definition 5
:nonumber: true
:label: ch7-definition-5

A language *B* is **PSPACE-complete** if it satisfies two conditions:

1.  *B* ∈ PSPACE; and
2.  every *A* in PSPACE is polynomial-time reducible to *B* (*A* ≤{sub}`p` *B*).

If *B* satisfies only condition 2, it is **PSPACE-hard**.
:::

-   We use **polynomial-time** reductions, as in Chapter 6, and not polynomial-space reductions. The reduction must be easy compared with the problems in the class; otherwise every problem in PSPACE would trivially reduce to every other.

-   Consequence: if any PSPACE-complete problem were in P, then P = PSPACE; if any were in NP, then NP = PSPACE.

## Quantified Boolean Formulas

-   The Boolean formulas of Chapter 6 (SAT) use variables, the operators ∧, ∨ and ¬, and parentheses. We now add the **quantifiers** ∀ (for all) and ∃ (there exists), whose variables range over {0, 1}.

:::{prf:example} Example 4
:nonumber: true
:label: ch7-example-4

Consider the formulas:

> φ{sub}`1` = ∀*x* ∃*y* [(*x* ∨ *y*) ∧ (¬*x* ∨ ¬*y*)]
>
> φ{sub}`2` = ∃*y* ∀*x* [(*x* ∨ *y*) ∧ (¬*x* ∨ ¬*y*)]

The inner formula says that exactly one of *x* and *y* is 1, that is, *y* = ¬*x*.

-   φ{sub}`1` is **true**: for each value of *x*, we can choose *y* = ¬*x*.
-   φ{sub}`2` is **false**: no single value of *y* works for both *x* = 0 and *x* = 1.

The order of the quantifiers matters.
:::

-   A formula in which every variable is bound by a quantifier is **fully quantified**; it is either true or false. Its quantifiers are usually written first (*prenex normal form*).

:::{prf:definition} Definition 6
:nonumber: true
:label: ch7-definition-6

TQBF = {〈φ〉 | φ is a true fully quantified Boolean formula}.
:::

-   **SAT is a special case of TQBF**: a formula φ with variables *x*{sub}`1`, ..., *x*{sub}`m` is satisfiable if and only if ∃*x*{sub}`1` ... ∃*x*{sub}`m` φ is true. TQBF allows the quantifiers to **alternate**, and this is what makes it harder.

## TQBF is in PSPACE

-   The following recursive algorithm evaluates a fully quantified formula:

> *T* = "On input 〈φ〉, a fully quantified Boolean formula:
>
> 1.  If φ contains no quantifiers, then it contains only constants; evaluate φ and *accept* if it is true, *reject* otherwise.
>
> 2.  If φ = ∃*x* ψ, recursively call *T* on ψ with *x* = 0 and then with *x* = 1. *Accept* if either call accepts; *reject* otherwise.
>
> 3.  If φ = ∀*x* ψ, recursively call *T* on ψ with *x* = 0 and then with *x* = 1. *Accept* if both calls accept; *reject* otherwise."

-   *Analysis*: the depth of the recursion is the number of variables *m* ≤ *n*. Each level only needs to store the value of one variable, so the recursion uses *O*(*m*) space, plus *O*(*n*) space to evaluate the quantifier-free formula at the bottom. In total, *T* uses *O*(*n*) space (Sipser, Theorem 8.9). **The two recursive calls reuse the same space.** Hence TQBF ∈ PSPACE.

-   As with SAT in Example 1, *T* runs in exponential time, but its space is polynomial.

:::{prf:theorem} Theorem 3
:nonumber: true
:label: ch7-theorem-3

TQBF is PSPACE-complete.
:::

:::{prf:proof}
*Proof idea*: membership in PSPACE was shown above. For hardness, let *A* be decided by a TM *M* in space *n*{sup}`k`. Given *w*, we build in polynomial time a quantified formula φ that is true if and only if *M* accepts *w*. The formula expresses "*c*{sub}`start` can reach *c*{sub}`accept` in at most *t* steps", exactly as CANYIELD does in Savitch's theorem: it states that there **exists** a midpoint configuration *c*{sub}`m` such that, **for all** pairs (*c*{sub}`3`, *c*{sub}`4`) ∈ {(*c*{sub}`1`, *c*{sub}`m`), (*c*{sub}`m`, *c*{sub}`2`)}, *c*{sub}`3` reaches *c*{sub}`4` in *t*/2 steps. The universal quantifier lets the formula use a **single** sub-formula for both halves, so its size stays polynomial. Configurations are encoded with Boolean variables as in the proof of the Cook-Levin theorem (Chapter 6). See Sipser, Theorem 8.9, for the full proof.
:::

## Games

-   Alternating quantifiers have a natural interpretation as a **game** between two players:

    -   Player **E** chooses the values of the ∃ variables;
    -   Player **A** chooses the values of the ∀ variables;
    -   Players choose in the order of the quantifiers, and **E wins if the formula is true** at the end.

-   **φ is true if and only if player E has a winning strategy.** This game is called the **formula game**, and deciding who wins it is exactly TQBF.

-   Many board games, when generalized to an *n* × *n* board, are PSPACE-complete or harder, because deciding whether a player can force a win requires reasoning about **all** of the opponent's answers:

    -   *Generalized geography* (players alternately name cities that start with the last letter of the previous one) is PSPACE-complete;
    -   Generalized versions of *Othello*, *Hex* and *Go* (with certain rules) are PSPACE-hard; generalized *chess* and *checkers* are even EXPTIME-complete.

:::{exercise} EPC 7
:nonumber: true

Decide whether each formula is true, and justify your answer by describing a winning strategy for the appropriate player:

a) ∃*x* ∀*y* [*x* ∨ *y*]

b) ∀*x* ∃*y* ∀*z* [(*x* ∨ *y*) ∧ (¬*y* ∨ *z*)]

c) ∀*x* ∃*y* ∃*z* [(*x* ∨ *y* ∨ *z*) ∧ (¬*x* ∨ ¬*y*) ∧ (¬*x* ∨ ¬*z*)]
:::

:::{exercise} EPC 8
:nonumber: true

Explain why SAT ≤{sub}`p` TQBF. What does this tell us about the relationship between NP-completeness and PSPACE-completeness?
:::
