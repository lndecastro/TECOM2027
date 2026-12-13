---
title: "3.7 In-Class Group Exercises"
---

These exercises are worked in groups in class. Examples 8 and 9 in [Section 3.2](02-formal-definition-of-turing-machines.md) show the expected level of detail for the first two languages.

For each exercise, each group must:

1.  Formally define the Turing machine *M* = 〈*Q*, Σ, Γ, δ, *q*{sub}`0`, *q*{sub}`accept`, *q*{sub}`reject`〉;
2.  Describe the TM behavior;
3.  Draw the transition diagram; and
4.  Present at least one accepting and one rejecting computation using instantaneous configurations and the notation *C*{sub}`0` ⊢{sub}`M` *C*{sub}`1` ⊢{sub}`M` ... ⊢{sub}`M` *C*{sub}`k`.

:::{exercise} Group Exercise 1: Even Number of a's
:nonumber: true

Design a TM that decides *L* = {*w* ∈ {*a*, *b*}{sup}`*` | *w* contains an even number of *a*'s}.

**Hint:** Use two states to represent **parity** (even vs. odd number of *a*'s seen so far). Scan the tape once from left to right and toggle the state every time you read an *a*. Decide when you reach #.
:::

:::{exercise} Group Exercise 2: Language a{sup}`n`b{sup}`n`
:nonumber: true

Design a TM that decides *L* = {*a*{sup}`n`*b*{sup}`n` | *n* ≥ 0}. The machine must verify equal numbers of *a*'s followed by *b*'s.

**Hint:** Use a **marking strategy**. Repeatedly:

1.  Mark the leftmost unmarked *a*.
2.  Move right to find a matching unmarked *b*.
3.  Mark it.
4.  Return to the left side and repeat.

Be careful to reject if a *b* appears before an unmatched *a*, or if there are leftover symbols when matching is complete.
:::

:::{exercise} Group Exercise 3: Palindromes over {a, b}
:nonumber: true

Design a TM that decides *L* = {*w* ∈ {*a*, *b*}{sup}`*` | *w* is a palindrome}.

**Hint:** Compare the **first and last** unmarked symbols:

1.  Mark the leftmost unmarked symbol.
2.  Move to the right end.
3.  Compare with the rightmost unmarked symbol.
4.  If they match, mark it and return to the left.
5.  Repeat until no unmarked symbols remain.

Reject immediately on a mismatch.
:::

:::{exercise} Group Exercise 4: At Least One b
:nonumber: true

Design a TM that decides *L* = {*w* ∈ {*a*, *b*}{sup}`*` | *w* contains at least one *b*}.

**Hint:** A single left-to-right scan is enough. As soon as you see a *b*, you may accept. If you reach # without seeing any *b*, reject.
:::

:::{exercise} Group Exercise 5: Twice as Many a's as b's
:nonumber: true

Design a TM that decides *L* = {*w* ∈ {*a*, *b*}{sup}`*` | number of *a*'s = 2 × number of *b*'s}.

**Hint:** For each *b*, you must match **two** *a*'s:

1.  Find an unmarked *b* and mark it.
2.  Find the first unmarked *a* and mark it.
3.  Find the second unmarked *a* and mark it.
4.  Return to the left and repeat.
5.  When no unmarked *b* remains, check that no unmarked *a* remains.

Reject if you cannot find two *a*'s for a *b*, or if extra *a*'s remain at the end.
:::

You can check your machines with the simulator in [Section 3.8](08-lab-tm-simulator.ipynb) before presenting them.
