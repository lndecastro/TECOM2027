---
title: "2.3 Regular Expressions"
---

-   **Regular expressions provide an algebraic description of languages rather than the mechanical (machine) description studied via finite automata.**

-   **Regular expressions can define** exactly the same languages that the various types of automata describe: the **regular languages**.

-   However, **regular expressions offer a declarative way to express the statements that need to be accepted or not**.

-   Therefore, regular expressions serve as input language for various systems that process sentences. Examples:

-   Search commands such as grep or equivalent Unix commands. These systems use a notation similar to regular expressions to describe patterns that the user wants to find in a file. Different search systems convert the regular expression into a DFA or an NFA and simulate the automaton on the file being searched.

-   Lexical analysis generators, such as Lex and Flex. The lexical analyzer is the component of the compiler that breaks the source program into logical units (*tokens*) of one or more characters that have a shared meaning. Lexical analyzers accept descriptions in the form of tokens, which are essentially regular expressions, and produce a DFA that recognizes which token appears in the input sequence.

##  Operations with Regular Expressions

-   **Regular expressions denote languages**. Example:

-   The regular expression 01\*∪10\* denotes the language consisting of all sentences composed of either a single 0 followed by any number of 1s or a single 1 followed by any number of 0s.

-   Let the languages be *L* = {001, 10, 111} and *M* = {ε, 001}. There are three operators on languages that represent the operators of regular expressions:

-   *Union* (*L* ∪ *M*): *L* ∪ *M* = {*x* \| *x* ∈ *L* or *x* ∈ *M*}

*L* ∪ *M* is the set of strings that are in both languages *L* and *M*. Example: *L* ∪ *M* = {ε, 10, 001, 111}.

-   *Concatenation* (*L* ○ *M* = *L.M* = *LM)*: *L* ○ *M* = {*xy* \| *x* ∈ *L* and *y* ∈ *M*}

*LM* is the set of strings that can be formed by taking any string in *L* and concatenating it with any string in *M*. Example: *LM* = {10, 001, 111, 001001, 10001, 111001}

-   *Closure* (*L*\*): *L*\* = {*x*{sub}`1` *x*{sub}`2.`.. *x{sub}`k`*\| *k* ≥ 0 and each *x{sub}`i`* ∈ *L*}

*L*\* represents the set of strings that can be formed by taking any number of strings from *L*, possibly with repetitions, and concatenating them. That is, *L*\* is the infinite union ∪{sub}`i≥0` *L{sup}`i`*, where *L*{sup}`0` = {ε}, *L*{sup}`1` = *L*, and *L{sup}`i`*, ∀*i* \> 1 is *LL.*.. *L* (concatenation of *i* copies of *L*).

-   Examples:

-   Let *L* = {0, 11}. Determine *L*{sup}`3.`

*L*{sup}`0` {sup}`=` {ε}

*L*{sup}`1` = {0,11}

*L*{sup}`2` = {00,011,110,1111}

*L*{sup}`3` = *LL*{sup}`2` = {000,0011,0110,01111,1100,11011,11110111111}

-   Let Σ be the alphabet with 26 letters {*a*, *b*,\..., *z*}. If *L* = {good, bad} and *M* = {boy, girl}, then:

*L* ∪ *M* = {good,bad,boy,girl}

*L* ○ *M* = {goodboy,goodgirl,badboy,badgirl}

*L*\* = {ε,good,bad,goodgood,goodbad,badgood,badbad,goodgoodgood,\...}

## Formal Definition of a Regular Expression

-   *R* is a **regular expression** if it is:

-   *a* for some *a* in the alphabet ∑

-   ε (empty string)

-   φ (empty language)

-   (*L* ∪ *M*), where *L* and *M* are regular expressions

-   (*L* ○ *M*), where *L* and *M* are regular expressions

-   *L*\*, where *L* is a regular expression.

**EPC 03**: Describe the languages corresponding to the following regular expressions (Assume Σ = {0,1}):

(0∪1)0\* (0∪1)\*

(0Σ\*)∪(Σ\*1) 0\*10\*

Σ\*0\*1 10∪01

010\* Σ\*1 (1∪ε)0\*

(ΣΣ)\* ∅\*

**EPC 04**: Let *L be* the set of all 1s strings. Compute *L*\*.
