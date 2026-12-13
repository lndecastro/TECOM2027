---
title: "4.2 Examples of Undecidable Problems"
---

-   This section presents four undecidable problems: 1) a simple problem, known as "Hello World"; 2) a partially computable problem; 3) a fundamental problem in computation theory, known as the Halting Problem; and 4) a simple problem that does not involve languages.

##  "Hello, world"

-   The particular problem we're going to discuss here is whether the first thing a C program prints is "hello, world".

-   Although we are tempted to think that we can simply simulate a program to see what it does, there are problems that can take an infinite amount of time before providing an output.

-   However, formally proving that there is no program capable of performing a given task is difficult and some formal mechanisms need to be developed.

-   A first program implemented by C language students using Ritchie's classic book[^1] prints the sentence "hello, world" on the computer screen.

Main()

{

printf("hello, world\\n");

}

-   There are other programs that also print "hello, world" that are not as obvious as this one.

-   For example, consider the program below that receives an input *n* and searches for positive integers that are solutions to the following equation:

*x{sup}`n`*+ *y{sup}`n`*= *z{sup}`n`*

-   If the algorithm finds a triple (*x*, *y*, *z*) that satisfies the above equation, then it prints "hello, world". Otherwise it continues searching forever and never prints "hello, world".

-   If the value read for *n* is 2 for example, *n* = 2, then the program will eventually find *x* = 3, *y* = 4 and *z* = 5 which satisfies the equation.

-   For integer values *n* \> 2, the program will never find a triple (*x*, *y*, *z*) that satisfies *x{sup}`n`*+ *y{sup}`n`*= *z{sup}`n`* and, therefore, will not print "hello, world".

-   The interesting fact is that until a few years ago it was not known whether or not this program would print "hello, world" for some large integer *n*.

int exp(int i, n)

/\* calculates i raised to the n \*/

{

int ans, j;

ans = 1;

for (j=1; j\<=n; j++) ans \*= i;

return(ans);

}

main()

{

int n, total, x, y, z;

scanf("%d", &n);

total = 3;

while (1) {

for (x=1; x\<=total-2; x++)

for (y=1; y\<=total-x-1; y++) {

z = total -- x -- y;

if (exp(x,n)+exp(y,n)==exp(z,n))

printf("hello, world\\n");

}

total++;

}

}

##  A Partially Computable Problem

-   Intuitively, a function is said to be computable if it is possible to calculate its value, given any element of its domain.

-   Is every well-defined function computable?

read x;

while x ≠ 10 do

x:= x + 1;

print x;

end;

-   Note that the above program does not halt if *x* \> 10.

-   **A function is partially computable if it is possible to compute its value for only some elements of its domain of definition**.

-   The above example is partially computable.

##  The Halting Problem

-   Computers have such great problem-solving capabilities that we can sometimes imagine that any problem can be solved by a computer.

-   However, through an important example it is possible to show that computers are limited in a fundamental way.

-   In this section we will discuss one of the most philosophically important theorems in computation theory:

    -   *There is a specific problem that cannot be solved by an algorithm.*

-   In an unsolvable problem type, one has a computer program and a precise specification of what this program should do (e.g. sort a list of numbers).

    -   It is necessary to verify that this program behaves as specified, that is, that it is correct.

-   Since both the program and the specification are precise mathematical objects, it is intuitive that the verification process can be automated given the program and the specification as inputs to a computer.

    -   *However, **the generic problem of verifying whether software behaves as desired is not solvable by a computer**.*

-   **An important problem that demonstrates the non-decidability of a specific language is the problem of testing whether a Turing machine accepts a given input sentence, that is, if given an input sentence the TM will halt.**

    -   **This problem is known as *the halting problem****.*

-   It is:

A{sub}`TM` = {〈*M*, *w*〉 \| *M* is a TM that accepts *w*}.

:::{prf:theorem} Theorem 12
:nonumber: true
:label: ch4-theorem-12

The A{sub}`TM` is not decidable.
:::

-   Before proving Theorem 1, note that A{sub}`TM` is Turing-recognizable.

    -   *This theorem therefore shows that recognizers are more powerful than deciders*.

    -   Requiring the TM to stop for all inputs restricts the types of languages it can recognize.

-   The following TM recognizes A{sub}`TM:`

Given input 〈*M*, *w*〉, where *M* is a TM and *w* is a string

1.  Simulate *M* for input *w*.

2.  If *M* enters an accepted state, *accept*; if *M* enters a rejected state, *reject*.

-   Note 1: This machine loops for input 〈*M*, *w*〉 if *M* loops for *w*, which is why this machine does not decide *A*{sub}`TM`.

-   Note 2: If the algorithm had some way of determining that *M* would not halt given *w*, it could *reject*.

    -   ***No algorithm can determine whether a machine will stop executing it***!

*Proof*: Let us assume that *A*{sub}`TM` is decidable and obtain a contradiction. Suppose *H* is a decider for *A*{sub}`TM`. Given input 〈*M*, *w*〉, *H* halts and accepts if *M* accepts *w*. Furthermore, *H* halts and rejects if *M* does not accept *w*. In other words, we assume that *H* is a TM, where

![](../figures/image49.png)

Now let us construct a new TM *D* with *H* as a subroutine. This new TM calls *H* to determine what *M* does when the input to *M* is its own description 〈*M* 〉. Once *D* has determined this information, it does the opposite; that is, it rejects if *M* accepts, and accepts if *M* rejects:

*D* = "For input 〈*M* 〉, where *M* is a TM:

Execute *H* for input 〈*M,* 〈*M* 〉〉.

Output the opposite of *H's output*; that is, if *H* accepts, *reject*, and if *H* rejects, *accept*."

In summary:

![](../figures/image50.png)

When running *D* with its own description 〈*D*〉 in the input:

![](../figures/image51.png)![](../figures/image51.png).

-   No matter what *D* does, it is always forced to do the opposite, which is obviously a contradiction. Therefore, neither *D* nor *H* can exist.

**Note**: Running a machine on its own description is similar to running a program with itself as input. For example, a compiler is a program that 'translates' other programs.

##  The Post-Correspondence Problem

-   The Post-Correspondence Problem (*PCP*) can be described as a game of dominoes.

-   Consider a set of dominoes, each containing two sentences, one on each side:

![](../figures/image52.svg)

-   The task consists of making a list of these dominoes (repetitions are allowed) so that the sentence obtained by reading the symbols on the top is the same as the sentence obtained by reading the symbols on the bottom.

    -   This list is called a *match*.

Example:

![](../figures/image53.svg)

-   For some domino collections it may not be possible to find a match.

Example:

![](../figures/image54.svg)

The above collection cannot contain a match, because all the sentences at the top are longer than the sentences at the bottom.

-   The PCP problem consists of determining whether a collection of dominoes has a matching.

    -   This problem cannot be solved by an algorithm.

-   Before discussing the idea of the proof, let us describe the problem precisely and express it as a language.

-   An instance of the PCP problem is a collection *P* of dominoes:

![](../figures/image55.svg),

and a match is a sequence *i*{sub}`1`, *i*{sub}`2`,\..., *i{sub}`l`,* where *t{sub}`i`*{sub}`1`, *t{sub}`i`*{sub}`2`,\..., *t{sub}`il`*= *b{sub}`i`*{sub}`1`, *b{sub}`i`*{sub}`2`,\..., *b{sub}`il`*.

-   The problem is to determine whether *P* has a match. Let:

*PCP* = { 〈*P* 〉\| *P* is an instance of the Post correspondence problem with a match}

:::{prf:theorem} Theorem 13
:nonumber: true
:label: ch4-theorem-13

*PCP* is undecidable.

*Proof Idea*: Conceptually the proof is simple, although it presents several technical details.

The main technique is a *reduction of the A*{sub}`TM` language through the acceptance of computing histories.

It is possible to show that from any TM *M* and an input *w*, we can construct an instance *P* where a match is a history of a computation that results in an accepted state for *M* given *w*.

If it is possible to show whether the instance has a match, then it is possible to determine whether *M* accepts *w*.
:::

##  Mapping Reducibility

-   The undecidability proofs in Sections 2.3 and 2.4 share a common structure: assuming a decider for a target problem exists, one is constructed for ATM, reaching a contradiction via Theorem 11. This technique is called {u}`reduction`. Formalizing it yields mapping reducibility, the principal tool for establishing undecidability results.

-   Intuitively, problem *A* reduces to problem *B* if an algorithm for *B* can be used to solve *A*. If *A* reduces to *B* and *B* is solvable, then *A* is solvable. Equivalently (by contrapositive), if *A* is unsolvable, then *B* must also be unsolvable.

-   **Computable Function**. A function *f *: Σ\* → Σ\* is computable if some Turing machine *M*, on every input *w*, halts with only *f*(*w*) on its tape.

-   **Mapping Reducibility**. Language *A* is mapping reducible to language *B*, written *A* ≤*{sub}`m`* *B*, if there exists a computable function *f* : Σ\* → Σ\* such that, for every *w* ∈ Σ\*:

*w* ∈ *A* ⟺ *f*(*w*) ∈ *B*.

-   The function *f* is called a mapping reduction from *A* to *B*.

-   The direction of the inequality *A* ≤*{sub}`m`* *B* is critical: it says that *A* is no harder than *B*. To prove *B* undecidable via Theorem 13 below, one must reduce the known undecidable language (e.g., A{sub}`TM`) to the target *B*, not the other way around.

:::{prf:theorem} Theorem 12
:nonumber: true
:label: ch4-theorem-12-dup2

If *A* ≤*{sub}`m`* *B* and *B* is decidable, then *A* is decidable.

**Proof**: Let *M* be a decider for *B* and *f* a mapping reduction from *A* to *B*. Define a TM *N* that on input *w*:

\(1\) computes *f*(*w*);

\(2\) runs *M* on *f*(*w*);

\(3\) accepts if *M* accepts, rejects if *M* rejects.

Since *f*(*w*) ∈ *B* ⟺ *w* ∈ *A*, *N* correctly decides *A*. ■
:::

:::{prf:theorem} Theorem 13
:nonumber: true
:label: ch4-theorem-13-dup2

If *A* ≤*{sub}`m`* *B* and *A* is undecidable, then *B* is undecidable.

**Proof**: Contrapositive of Theorem 12. ■
:::

:::{prf:theorem} Theorem 14
:nonumber: true
:label: ch4-theorem-14

If *A* ≤*{sub}`m`* *B* and *B* is Turing-recognizable, then *A* is Turing-recognizable.

**Proof**: Let *M* recognize *B* and *f* be a mapping reduction from *A* to *B*. A TM *N* on input w:

\(1\) computes *f*(*w*);

\(2\) simulates *M* on *f*(*w*);

\(3\) accepts if *M* accepts.

If *w* ∈ *A* then *f*(*w*) ∈ *B*, so *M* accepts and *N* accepts. ■
:::

:::{prf:theorem} Theorem 15
:nonumber: true
:label: ch4-theorem-15

If *A* ≤*{sub}`m`* *B* and *A* is not Turing-recognizable, then *B* is not Turing-recognizable.

**Proof**: Contrapositive of Theorem 14. ■
:::

##  More Undecidable Problems

-   Using mapping reductions from A{sub}`TM`, we now show the undecidability of two further important languages. Each construction follows the same blueprint: given ⟨M, *w*⟩, build a TM that encodes the question "does M accept *w*?" into the target language's membership criterion.

**The Halting Problem**

-   The halting problem asks whether a given TM halts on a given input. This is distinct from A{sub}`TM`: halting requires only that the machine stops (accepts or rejects), not that it accepts.

HALT{sub}`TM` = { ⟨M, *w*⟩ \| *M* is a TM and *M* halts on input *w* }

-   **Theorem 16: HALT{sub}`TM` is undecidable**

**Proof:** We show A{sub}`TM` ≤*{sub}`m`* HALT{sub}`TM`. Define *f*(⟨*M*, *w*⟩) = ⟨*M*', *w*⟩, where *M*' is obtained from *M* by replacing every transition to *q*{sub}`reject` with a loop. Then *M*' halts on *w* if and only if *M* accepts *w*, so:

⟨M, *w*⟩ ∈ A{sub}`TM` ⟺ ⟨*M*', *w*⟩ ∈ HALT{sub}`TM`

Since *f* is computable and A{sub}`TM` is undecidable, Theorem 13 implies HALT{sub}`TM` is undecidable. ■

**The Empty Language Problem**

-   The empty language problem asks whether a given TM recognizes the empty language.

E{sub}`TM` = { ⟨*M*⟩ \| *M* is a TM and *L*(*M*) = ∅ }

:::{prf:theorem} Theorem 17
:nonumber: true
:label: ch4-theorem-17

ETM is undecidable

**Proof:** Assume for contradiction that ETM is decidable with decider *R*. We construct a decider for ATM. Given ⟨M, *w*⟩, construct a TM *M{sub}`w`* that on input *x*:

-   If *x* ≠ *w*, reject.

-   If *x* = *w*, simulate *M* on *w* and accept if and only if *M* accepts.

Therefore *L*(*M{sub}`w`*) = {*w*} if *M* accepts *w*, and *L*(*M{sub}`w`*) = ∅ if *M* does not accept *w*. Now decide A{sub}`TM` as follows: given ⟨*M*, *w*⟩, compute ⟨*M{sub}`w`*⟩ and run *R* on it. If *R* accepts (*L*(*M{sub}`w`*) = ∅), reject ⟨*M*, *w*⟩; if *R* rejects (*L*(*M{sub}`w`*) ≠ ∅), accept ⟨*M*, *w*⟩. This correctly decides A{sub}`TM`, contradicting Theorem 11. ■
:::

##  Rice's Theorem

-   The results of Section 2.6 are all instances of a single general principle: any non-trivial question about the language recognized by a TM is undecidable. This is formalized by Rice's Theorem (Henry Gordon Rice, 1953), one of the most powerful results in computability theory.

-   Property of Turing-Recognizable Languages. A property of Turing-recognizable languages is a set P of Turing-recognizable languages. A TM M has property P if L(M) ∈ P.

-   Trivial and Non-Trivial Properties. A property P is trivial if P = ∅ (no TM has P) or P equals the set of all Turing-recognizable languages (every TM has P). Otherwise P is non-trivial.

-   Non-trivial properties hold for some TMs but not all. Examples include:

    -   "*L*(*M*) = ∅" --- the defining property of ETM.

    -   "*L*(*M*) is a regular language" --- the defining property of REGULAR{sub}`TM`.

    -   "*L*(*M*) = Σ\*" (*M* accepts every input).

    -   "ε ∈ *L*(*M*)" (M accepts the empty string).

    -   "*L*(*M*) is a context-free language."

:::{prf:theorem} Theorem 19
:nonumber: true
:label: ch4-theorem-19

(Rice's Theorem.) Let *P* be any non-trivial property of Turing-recognizable languages. Then the language *LP* = { ⟨*M*⟩ \| *L*(*M*) ∈ *P* } is undecidable.

**Proof Idea:** Assume without loss of generality that ∅ ∉ *P* (if ∅ ∈ *P*, apply the argument to the complement of *P*, which is also non-trivial). Since *P* is non-trivial, some Turing-recognizable language *A* belongs to *P*; let *T* be a TM with *L*(*T*) = *A*.

Given ⟨*M*, *w*⟩, construct a TM *M{sub}`w`* that on input *x*: (1) simulates *M* on *w*; (2) if *M* accepts, simulates *T* on *x* and accepts if *T* accepts. Then:

-   If *M* accepts *w*: *L*(*M{sub}`w`*) = *L*(*T*) = *A* ∈ *P*, so ⟨*M{sub}`w`*⟩ ∈ *L{sub}`P`*.

-   If *M* does not accept *w*: *L*(*M{sub}`w`*) = ∅ ∉ *P*, so ⟨*M{sub}`w`*⟩ ∉ *L{sub}`P`*.

Therefore ⟨*M*, *w*⟩ ∈ A{sub}`TM` ⟺ ⟨*M{sub}`w`*⟩ ∈ *L{sub}`P`*. A decider for *L{sub}`P`* would decide A{sub}`TM`, contradicting Theorem 1. ■
:::

-   Rice's Theorem unifies all undecidability results for TM language properties: to conclude that a language of the form "⟨*M*⟩ \| *L*(*M*) satisfies *P*" is undecidable, it suffices to verify that *P* is non-trivial and semantic.

-   Important caveat: Rice's Theorem applies only to semantic properties (those that depend on *L*(*M*)). Syntactic properties of the TM description (e.g., "*M* has exactly 7 states") are not covered by Rice's Theorem and may be decidable.
