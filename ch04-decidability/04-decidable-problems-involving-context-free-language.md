---
title: "4.4 Decidable Problems Involving Context-Free Languages"
---

-   In this section we will describe algorithms for testing whether a context-free grammar (CFG) generates a particular sentence and whether a language of a CFG is empty.

-   Let:

A{sub}`GLC` = { 〈*G*, *w*〉 \| *G* is a CFG that generates *w*}.

:::{prf:theorem} Theorem 8
:nonumber: true
:label: ch4-theorem-8

A{sub}`GLC` is a decidable language.

*Proof Idea*: For the CFG *G* and the sentence *w* we want to test whether *G* generates *w*. One idea is to use *G* to iterate through all the derivations to determine whether any of them is a derivation of *w*. This idea does not work because infinitely many derivations may have to be tested. If *G* does not generate *w*, then this algorithm will never halt. This idea makes the TM a recognizer, but not a decider, of the language A{sub}`GLC`.

To make this TM a decision maker, we need to ensure that the algorithm will only test a finite number of derivations. We have already seen that if *G* is in Chomsky normal form, any derivation of *w* has 2*n* −1 steps, where *n* is the length of *w*. In this case, checking only derivations with 2*n* −1 steps to determine whether *G* generates *w* would be sufficient. Only a finite number of such derivations exist. It is possible to convert *G* to Chomsky normal form.

*Proof*: The MT *S* for A{sub}`GLC` is:

*S* = "given an input 〈*G*, *w*〉, *G* is a CFG and *w* is a sentence:

-   Convert *G* to its equivalent grammar in Chomsky normal form;

-   List all derivations with 2*n* -- 1 steps, where *n* is the length of *w*; except if *n* = 0, in which case all one-step derivations are listed;

-   If any of these derivations yields *w*, *accept*; otherwise, *reject*.

-   Let us now consider the problem of testing whether a language of a CFG is empty.

-   As done for a DFA, it is possible to show that the problem of testing whether a CFG generates any sentence is decidable.

-   Let:

A{sub}`GLC` = { 〈*G*〉 \| *G* is a CFG and *L*(*G*) = ∅}.
:::

:::{prf:theorem} Theorem 9
:nonumber: true
:label: ch4-theorem-9

A{sub}`GLC` is a decidable language.

*Test Idea*: To test whether a language grammar is empty, we need to test whether the initial variable can generate a terminal sentence. The algorithm does this by solving an even more general problem. It determines *for each variable* whether that variable is capable of generating a terminal sentence. When the algorithm has determined that a variable can generate some terminal sentence, the algorithm keeps this information by marking that variable.

First the algorithm marks all terminal symbols of the grammar. Then it reads all the rules of the grammar. If it finds a rule that allows some variable to be replaced by some already marked sentence of symbols, the algorithm knows that this variable can also be marked. The algorithm proceeds in this way until it can no longer mark any additional variables. TM *R* implements this algorithm.

*Proof:*

*R* = "given an input 〈*G*〉, where *G* is a CFG:

-   Mark all terminal symbols of *G*;

-   Repeat until no new variables can be marked:

-   Mark any variable *A* where *G* has a rule *A* → *U*{sub}`1` *U*{sub}`2.`.. *U{sub}`k`* and each symbol *U*{sub}`1`,\..., *U{sub}`k`* has already been marked.

-   If the start symbol is not marked, *accept*; otherwise, *reject*.

-   Finally, let us consider the case of testing whether two context-free grammars generate the same language.

-   Let:

EQ{sub}`GLC` = {〈*G*, *H*〉\| *G* and *H* are GLCs and *L*(*G*) = *L*(*H*)}.
:::

:::{prf:theorem} Theorem 10
:nonumber: true
:label: ch4-theorem-10

Every context-free language (CFL) is decidable.

*Proof*: Let *G* be a CFG for *A* and design a TM *M{sub}`G`* that decides *A*. Construct a copy of *G* in *M{sub}`G`*. It works as follows:

*M{sub}`G`*= "for input *w:*
:::

-   Turn the MT *S* to input 〈*G*, *w*〉

-   If this MT accepts, *accept*; if not, *reject*."

-   Theorem 8 provides the final link between the four main classes of languages: regular, context-free, decidable, and Turing-recognizable.

![](../figures/image57.svg)

Figure 9: Relationship between language classes.
