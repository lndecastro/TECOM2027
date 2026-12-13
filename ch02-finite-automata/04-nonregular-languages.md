---
title: "2.4 Nonregular Languages"
---

-   In the previous sections, we studied finite automata and regular expressions as mechanisms for recognizing regular languages. A natural question arises:

*Are all languages regular?*

-   The answer is no. There exist languages that cannot be recognized by any finite automaton, no matter how cleverly designed. These are called **nonregular languages**.

-   Understanding which languages are nonregular is crucial because:

    -   It helps us understand the fundamental limitations of finite automata.

    -   It motivates the study of more powerful computational models.

    -   It provides insight into what types of problems require different computational resources.

##  The Pumping Lemma for Regular Languages

-   The primary tool for proving that a language is not regular is the **Pumping Lemma**.

-   This lemma states a property that all regular languages must satisfy.

-   If we can show that a language does not satisfy this property, then we can conclude that the language is not regular. (Proof by contradiction)

**Theorem (Pumping Lemma for Regular Languages):**

-   If *A* is a regular language, then there is a number *p* (the **pumping length**) where if *s* is any string in *A* of length at least *p*, then *s* may be divided into three pieces,\
    *s* = *xyz*, satisfying the following conditions:

**1.** For each *i* ≥ 0, *xy{sup}`i`z* ∈ *A*,

**2.** \|*y*\| \> 0, and

**3.** \|*xy*\| ≤ *p*.

**Proof Idea:**

-   Let *M* be a DFA recognizing *A* and let *p* be the number of states in *M*. Consider any string *s* ∈ *A* with \|*s*\| ≥ *p*. As *M* processes *s*, it must visit at least *p* + 1 states (including the initial state).

-   The **pigeonhole principle** states that if you distribute *n* items into *m* containers where *n* \> *m*, then at least one container must contain more than one item.

-   By the pigeonhole principle, *M* must visit some state twice.

-   Let *x* be the portion of *s* processed before entering this repeated state for the first time, let *y* be the portion processed between the first and second times the state is entered, and let *z* be the remaining portion.

-   Since *y* represents a loop in the state diagram, it can be repeated any number of times, giving *xy{sup}`i`z* ∈ *A* for any *i* ≥ 0. ◼

##  Using the Pumping Lemma

To use the Pumping Lemma to prove that a language *B* is not regular, we use proof by contradiction:

**1.** Assume, for the sake of contradiction, that *B* is regular.

**2.** According to the Pumping Lemma, there exists a pumping length *p*.

**3.** Choose a string *s* ∈ *B* where \|*s*\| ≥ *p* (this choice is crucial and often requires creativity).

**4.** Consider all possible ways to divide *s* into *x*, *y*, *z* satisfying \|*xy*\| ≤ *p* and \|*y*\| \> 0.

**5.** For each division, show that there exists some *i* ≥ 0 such that *xy{sup}`i`z* ∉ *B*, contradicting condition 1 of the Pumping Lemma.

**6.** This contradiction shows that our assumption was wrong, so *B* is not regular. ◼

##  Examples of Nonregular Languages

:::{prf:example} Example 1
:nonumber: true
:label: ch2-example-1

Let *B* = {0*{sup}`n`*1*{sup}`n`* \| *n* ≥ 0}. Prove that *B* is not regular.

**Proof:**

Assume *B* is regular. Let *p* be the pumping length. Choose *s* = 0*{sup}`p`*1*{sup}`p`*. Clearly *s* ∈ *B* and \|*s*\| = 2*p* ≥ *p*.

According to the Pumping Lemma, s can be divided into three pieces, *s* = *xyz*, where:

-   *xy{sup}`i`z* ∈ *B* for each *i* ≥ 0,

-   \|*y*\| \> 0, and

-   \|*xy*\| ≤ *p*.

Since \|*xy*\| ≤ *p* and *s* starts with *p* consecutive 0s, both *x* and *y* consist only of 0s. Therefore, *y* = 0*{sup}`k`* for some *k* \> 0.

Now consider the string *xy*{sup}`2`*z*. This string has *p* + *k* zeros (since we have repeated *y* once) and *p* ones. Since *k* \> 0, we have *p* + *k* \> *p*, so *xy*{sup}`2`*z* has unequal numbers of 0s and 1s. Therefore, *xy*{sup}`2`*z* ∉ *B*, contradicting the Pumping Lemma.

This contradiction shows that *B* is not regular. ◼
:::

:::{prf:example} Example 2
:nonumber: true
:label: ch2-example-2

Let *C* = {*w* \| *w* has an equal number of 0s and 1s}. Prove that *C* is not regular.

**Proof:**

Assume *C* is regular. Let *p* be the pumping length. Choose *s* = 0*{sup}`p`*1*{sup}`p`*. Note that *s* ∈ *C* because it has *p* zeros and *p* ones.

By the Pumping Lemma, *s* = *xyz* where \|*xy*\| ≤ *p*, \|*y*\| \> 0, and *xy{sup}`i`z* ∈ *C* for all *i* ≥ 0.

Since \|*xy*\| ≤ *p*, the substring *xy* consists only of 0s. Therefore, *y* contains only 0s, say *y* = 0*{sup}`k`* where *k* \> 0.

Consider *xy*{sup}`0`*z* = *xz*. This string has *p* − *k* zeros and *p* ones. Since *k* \> 0, the number of zeros is less than the number of ones, so *xz* ∉ *C*. This contradicts the Pumping Lemma.

Therefore, *C* is not regular. ◼
:::
