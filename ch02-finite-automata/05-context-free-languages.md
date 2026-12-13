---
title: "2.5 Context-Free Languages"
---

-   In the previous sections, we studied regular languages and finite automata. However, as we saw in Section 4 (Nonregular Languages), finite automata have fundamental limitations due to their finite memory.

-   Regular languages cannot handle tasks that require unbounded counting or matching of nested structures.

-   For example, the language {0*ⁿ*1*ⁿ* \| *n* ≥ 0} is not regular because a finite automaton cannot count an arbitrary number of 0s and verify that the same number of 1s follows.

-   **Context-free languages** extend the class of regular languages by allowing grammars with more expressive production rules and automata with additional memory in the form of a stack.

-   This extra computational power enables recognition of important language patterns such as:

    -   Balanced parentheses and nested structures

    -   Arithmetic expressions with proper operator precedence

    -   Block structure in programming languages

    -   Many natural language constructs

-   In this section, we study **context-free grammars** (**CFGs**), which provide a natural way to describe hierarchical structures, and **pushdown automata** (**PDAs**), which extend finite automata with a stack.

-   **We will see that these two models are equivalent in computational power: a language is context-free if and only if some CFG generates it, if and only if some PDA recognizes it**.

## Context-Free Grammars

-   Formally, finite representations of languages are classified as:

-   ***Recognition systems*: are formal devices that allow us *to verify* whether a given *string* belongs to a given language or not. Examples: automata and Turing machines.**

-   ***Generating systems*: are formal devices equipped with mechanisms that allow the systematic *generation of strings* in a language**.

-   The main generative systems available are *grammars*, among which we can highlight *Chomsky's grammars*.

-   As discussed in the introduction, a language *L* is any set or subset of strings over an alphabet Σ\*, that is, *L* ⊆ Σ\*.

-   **The purpose of a grammar is to define the subset of Σ\* that forms (defines) a given language**.

![](../figures/image22.svg)

Figure 4: *L* ⊆ Σ\*.

-   A grammar defines a structure over an alphabet so that only certain combinations are valid.

-   A grammar performs the validation of strings in a language.

-   Informally we can define a grammar as being:

-   A language generating system.

-   A finite way of writing or representing a language.

-   A formal device used to specify finitely and precisely a potentially infinite language.

##  Definition:

-   A **context-free grammar** *G* can be described as a quadruple *G* = 〈*V,* Σ, *P,* *S*〉, where:

-   *V* is a finite set of *variables,* also called *syntactic categories* or *non-terminals*. Each variable represents a language, that is, a set of strings.

-   Σ is a finite set of symbols that form the strings of the language being defined. The set of these symbols, called *terminals,* forms the alphabet of the language.

-   *P* corresponds to the set of *rules* or *productions* that represent the recursive definition of the language. Each production consists of an *antecedent* and a *consequent* separated by the symbol " →" or "::=", that is, has a form *A* → α, where *A* ∈ *V* and α ∈ (*V* ∪ Σ)\*.

-   *S* is the *initial* or *start symbol*, sometimes called the *axiom,* which corresponds to the variable, *S* ∈ *V,* which represents the language being defined.

-   Example:

Let's consider a subset of the grammar of the Portuguese language:

〈phrase〉 → 〈subject〉 〈predicate〉

〈subject〉 → 〈noun〉

\| 〈article〉 〈noun〉

\| 〈article〉 〈adjective〉 〈noun〉

〈predicate〉 → 〈verb〉 〈object〉

〈noun〉 →John \| Mary \| dog \| book \| bread

〈article〉 →the \| the

〈adjective〉 →small \| good \| beautiful

〈verb〉 →bite \| read \| look

〈object〉 → 〈noun〉

\| 〈article〉 〈noun〉

\| 〈article〉 〈adjective〉 〈noun〉

Notation used:

〈\...〉 syntactic or grammatical category

→ defined by (implies)

\| or (alternative)

〈\...〉 → 〈\...〉 syntax rule or grammatical rule or production rule

-   Formally, the subset of the grammar of the Portuguese language is *G* = 〈*V,* Σ, *P,* *S*〉, such that:

-   *V* = {〈sentence〉, 〈subject〉, 〈predicate〉, 〈noun〉, 〈article〉, 〈adjective〉, 〈verb〉,\
    〈object〉}

-   Σ= {john, mary, dog, book, bread, the, small, good, beautiful, bite, read,\
    look}

-   *P* = set of grammatical rules presented

-   *S* = 〈sentence〉

## Derivations

-   If *u*, *v*, *w* ∈ (*V* ∪ Σ)\* and *A* → *w* is a production rule in *P*, we say that *uAv* **yields** *uwv*, written *uAv* ⇒ *uwv*.

-   We write *u* ⇒\* *v* if *u* = *v* or if a sequence *u*{sub}`1`, *u*{sub}`2`, \..., *u{sub}`k`* exists where *k* ≥ 0 and

*u* ⇒ *u*{sub}`1` ⇒ *u*{sub}`2` ⇒ \... ⇒ *u{sub}`k`* ⇒ *v*.

-   This sequence is called a **derivation** of *v* from *u*.

**Language of a Grammar**

-   The **language of a grammar** *G* is

*L*(*G*) = {*w* ∈ Σ\* \| *S* ⇒\* *w*}.

-   A language is **context-free** if some context-free grammar generates it.

**Example:**

-   Consider the grammar *G*{sub}`1` = 〈*V*, Σ, *P*, *S*〉, where:

*V* = {*S*}, Σ = {0,1}, *P* = {*S* → 0*S*1, *S* → ε}

-   This grammar generates the language *L*(*G*{sub}`1`) = {0*{sup}`n`*1*{sup}`n`* \| *n* ≥ 0}.

-   Using grammar *G*{sub}`1` derive the string 0011:

*S* ⇒ 0*S*1 ⇒ 00*S*11 ⇒ 0011.

**Leftmost and Rightmost Derivations:**

-   A *leftmost derivation* always replaces the leftmost variable in each step.

-   A *rightmost derivation* always replaces the rightmost variable in each step.

**Parse Trees**

-   A **parse tree** (or derivation tree) is a graphical representation of a derivation.

-   Each internal node is labeled with a variable, and each leaf is labeled with a terminal or ε.

![](../figures/image23.svg)

-   The root is labeled with the start symbol *S*.

-   Each internal node labeled *A* with children labeled *X*{sub}`1`, *X*{sub}`2`, \..., *X{sub}`k`* corresponds to a production *A* → *X*{sub}`1`*X*{sub}`2`\...*X{sub}`k`*.

-   The leaves, read left to right, form the yield of the tree.

**Chomsky Normal Form**

-   A CFG is in **Chomsky Normal Form** (CNF) if every rule is of the form:

*A* → *BC*

*A* → *a*

*S* → ε

-   where *A*, *B*, *C* ∈ *V*, *a* ∈ Σ, *B* and *C* are not the start symbol, and the rule *S* → ε is allowed only if *S* does not appear on the right side of any rule.

**EPC 05**: Develop a grammar that generates the following languages:

a\) *L*(*G*) = {*a{sup}`n`b{sup}`m`*\| *n* ≥ 0, *m* ≥ 1}

b\) *L*(*G*) = {*a{sup}`n`b*{sup}`2n`\| *n* ≥ 1}

##  Pushdown Automata (PDA)

-   A **pushdown automaton** (PDA) is like a nondeterministic finite automaton but with an extra component called a **stack**.

-   The stack provides additional memory beyond the finite amount available in the control allowing the PDA to recognize some nonregular languages.

-   PDAs are equivalent in power to context-free grammars.

-   Thus, we can prove a language is context-free by generating it with a CFG or recognizing it with a PDA.

**Informal Description**

-   A PDA can:

    -   Read input symbols from the input tape;

    -   Push symbols onto the stack;

    -   Pop symbols from the stack;

    -   Change state based on the current state, input symbol, and top stack symbol.

-   The stack allows the PDA to remember an unlimited amount of information, making it more powerful than finite automata.

![](../figures/image24.svg)

**Formal Definition of a Pushdown Automaton**

**Definition:** A pushdown automaton is a 6-tuple *M* = 〈*Q*, Σ, Γ, δ, *q*{sub}`0`, *F*〉, where:

-   *Q* is a finite set of states;

-   Σ is a finite input alphabet;

-   Γ is a finite stack alphabet;

-   δ : *Q* × Σ{sub}`ε` × Γ{sub}`ε` → P(*Q* × Γ{sub}`ε`) is the transition function;

-   *q*{sub}`0` ∈ *Q* is the start state;

-   *F* ⊆ *Q* is the set of accept states.

where Σ{sub}`ε` = Σ ∪ {ε} and Γ{sub}`ε` = Γ ∪ {ε}.

**Transition Function Interpretation:**

-   If δ(*q*, *a*, *x*) → (*r*, *y*), then when the PDA is in state *q*, reads symbol *a* from the input (or ε if no symbol is read), and has *x* on top of the stack (or ε if the stack is ignored), it may:

-   Enter state *r*;

-   Replace *x* on the stack with *y* (if *y* = ε, this pops *x*; if *x* = ε, this pushes *y*).

-   **Transitions in a PDA are of the form: *a*, *x* → *y*, which means that when the input symbol is *a* and the stack contains *x* on its top, then you replace *x* by *y***.

1)  **Replace**

![](../figures/image25.svg)

Before transition After transition

![](../figures/image26.svg) ![](../figures/image27.svg)

2)  **Push**

![](../figures/image28.svg)

Before transition After transition

![](../figures/image26.svg) ![](../figures/image29.svg)

3)  **Pop**

![](../figures/image30.svg)

Before transition After transition

![](../figures/image26.svg) ![](../figures/image31.svg)

4)  **No Change**

![](../figures/image32.svg)

Before transition After transition

![](../figures/image26.svg) ![](../figures/image33.svg)

-   In a PDA, the \$ symbol typically denotes the **bottom-of-stack** or **end-of-stack** marker, acting as a sentinel symbol to indicate when the stack is empty.

-   It is placed at the bottom initially and tells the automaton that no more meaningful data symbols are on the stack. 

-   Key aspects of the \$ symbol in PDAs:

    -   **Initial Marker:** PDAs often start with \$ already in the stack, allowing the automaton to identify the bottom.

    -   **Termination Signal:** When \$ is popped, it often signals the PDA to terminate.

**Example:** PDA for {0*{sup}`n`*1*{sup}`n`* \| *n* ≥ 0}

Design a PDA *M*{sub}`1` to recognize the language *L* = {0*{sup}`n`*1*{sup}`n`* \| *n* ≥ 0}.

**Solution:**

*M*{sub}`1` = 〈*Q*, Σ, Γ, δ, *q*{sub}`0`, *F*〉, where:

*Q* = {*q*{sub}`0`, *q*{sub}`1`, *q*{sub}`2`, *q*{sub}`3`}

Σ = {0, 1}

Γ = {0, \$}

*F* = {*q*{sub}`0`, *q*{sub}`3`}

and δ is defined by:

δ(*q*{sub}`0`, ε, ε) = {(*q*{sub}`1`, \$)} *// Initialize stack*

δ(*q*{sub}`1`, 0, ε) = {(*q*{sub}`1`, 0)} *// Push* 0 *for each* 0 *read*

δ(*q*{sub}`1`, 1, 0) = {(*q*{sub}`2`, ε)} *// Pop* 0 *for each* 1 *read*

δ(*q*{sub}`2`, 1, 0) = {(*q*{sub}`2`, ε)} *// Continue popping*

δ(*q*{sub}`2`, ε, \$) = {(*q*{sub}`3`, ε)} *// Accept if stack is empty*

| Input:    | 0   |     |              | 1             |     |     | ε   |               |                |
|--------|--------|------|---------|---------|--------|------|------|---------|---------|
| Stack:    | 0   | \$  | ε            | 0             | \$  | ε   | 0   | \$            | ε              |
| →\**q*{sub}`0` |     |     |              |               |     |     |     |               | {(*q*{sub}`1`, \$)} |
| *q*{sub}`1`    |     |     | {(*q*{sub}`1`,0)} | {(*q*{sub}`2`, ε)} |     |     |     |               |                |
| *q*{sub}`2`    |     |     |              | {(*q*{sub}`2`, ε)} |     |     |     | {(*q*{sub}`3`, ε)} |                |
| \**q*{sub}`3`  |     |     |              |               |     |     |     |               |                |

**Operation:**

-   Start in *q*{sub}`0`, push \$ (stack bottom marker).

-   In *q*{sub}`1`, read 0s and push them onto the stack.

-   When reading 1, transition to *q*{sub}`2` and pop one 0.

-   In *q*{sub}`2`, continue reading 1s and popping 0s.

-   Accept if the stack contains only \$ when input ends.

![](../figures/image34.svg)

**Equivalence of PDAs and CFGs**

**Theorem:**

-   A language is context-free if and only if some pushdown automaton recognizes it.

**Proof Idea:**

-   **If direction:** Given a CFG G, construct a PDA P that simulates leftmost derivations of G. The stack holds the current sentential form.

-   **Only if direction:** Given a PDA P, construct a CFG G whose derivations simulate the computations of P. Each variable generates strings that take P from one state to another with a particular stack effect. ◼

**Deterministic Pushdown Automata**

**Definition:**

-   A PDA is **deterministic** (DPDA) if for every configuration, there is at most one legal next move.

-   **Important Note:** Unlike finite automata, deterministic and nondeterministic pushdown automata are **not** equivalent in power. DPDAs recognize a proper subset of the context-free languages, called **deterministic context-free languages**.

-   **Example:** The language {*ww{sup}`R`* \| *w* ∈ {0,1}\*} is context-free but not deterministic context-free, where *w{sup}`R`* is the reverse of *w*.
