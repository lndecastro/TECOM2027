---
title: "1.7 Definitions, Theorems and Proofs"
---

##  Basic Concepts

-   Definitions, theorems, and proofs are central to any mathematical field and to the theory of computation.

-   ***Definition*: describes the objects and concepts used**. It should be simple but precise.

-   After defining various objects and notions, *mathematical statements* or propositions are usually made about them. Typically, **a statement attributes properties to some object**.

-   Note: a statement is not always true.

-   ***Proof*: is a convincing logical and formal argument that a statement is true**.

-   ***Theorem*: is a true mathematical statement, that is provably true**.

-   Typically, a theorem is a true statement of particular interest.

-   Sometimes we prove that a certain statement is true because it facilitates the proof of another, more important statement. **The statement or proposition that facilitates the proof of another is known as *a lemma***.

-   Sometimes **we also use a theorem or its proof to easily conclude that other related propositions are also true. These propositions are called *corollaries***.

##  Types of Formal Evidence

-   The only way to determine whether a given statement is true is with a *mathematical proof*.

-   In some cases, a statement has multiple parts and all of them need to be proven for the proof to be complete.

-   A typical example is: *P* ↔ *Q.*

-   In this case, it needs to be proven that (IF) *P* → *Q* and (ONLY IF) *Q* → *P*.

-   There are several types of possible evidence. Three of these will be briefly presented:

-   Proof by construction;

-   Proof by contradiction; and

-   Proof by induction.

-   *Proof by construction*: A given object exists if it is possible to show how to construct it. Example:

-   Let a *k*-regular graph be one in which each node has degree *k*.

*Theorem*: For every even number *n* \> 2, ∃ a 3-regular graph with *n* nodes.

*Proof*: Let *n* be an even number greater than 2. Construct a graph *G* = 〈*V*, *E*〉 with *n* nodes in which the set of nodes of *G* is *V* = {0,1,\..., *n* −1}, and the set of edges of *G* is:

*E* = {(*i*, *i*+1) \| for 0 ≤ *i* ≤ *n*−2}∪{(*n*−1,0)}∪{(*i,* *i* + *n*/2) \| 0 ≤ *i* ≤ *n*/2−1}

![](../figures/image8.svg)

-   *Proof by contradiction*: A common way to prove a theorem is to assume that the argument is false and show that this results in a fallacy. Example:

*Theorem*: The ![](../figures/image9.svg)is an irrational number.

*Proof by contradiction*: Let us assume that ![](../figures/image9.svg)is a rational number. Then:

![](../figures/image10.svg), where both *n* and *m* are integers.

If *m* and *n* are divisible by the same integer greater than 1, then divide both by this integer; which does not change the value of the ratio. Thus, the ratio is in its *simplest form*, which implies that *n* and *m* cannot be even.

Some math\...

![](../figures/image11.svg); 2*n*{sup}`2` = *m*{sup}`2` ∴ *m* is even and we can write *m* = 2*k,* ∀*k* ∈ *Z*.

Therefore, 2*n*{sup}`2` = (2*k*){sup}`2` = 4*k*{sup}`2` ⇒ *n*{sup}`2` = 2*k*{sup}`2` and we conclude that *n* is also even.

This contradicts the hypothesis that both are odd and therefore we have proven that ![](../figures/image9.svg) is irrational.

-   *Proof by induction*: This is an advanced method to show that all elements of an infinite set have the property.

-   Examples: We can use proof by induction to show that a mathematical expression computes a given value for every specification of its variables, or to show that a given program works correctly at every step for every input.

-   Every proof by induction consists of two parts: a) A basis; and b) An inductive step.

-   Example: Consider the problem of showing the correctness of a formula used to calculate the monthly payment for a mortgage.

-   Let: *P* be the financing amount; *I* the annual interest rate; *Y* the monthly payment; and *P*(*t*) the remaining debt amount. Let us define a variable *M*, called the monthly multiplier, as follows: *M* = 1 + *I*/12.

-   Each month the loan amount increases due to interest and at the same time decreases due to payments being made: *P*(*t* +1) = *P*(*t*)*M* − *Y*.

*Theorem*: For each *t* ≥ 0,

![](../figures/image12.svg) (1)

*Proof:*

**Basis**: Prove that the formula is true for *t* = 0.

At *t* = 0,

![](../figures/image13.svg) ∴ *P* (0) = *P.*

**Inductive step**: For all *k* ≥ 0 show that Eq. (1) is true.

![](../figures/image14.svg); (2)

From the definition we have:

*P*(*k* +1) = *P*(*k*)*M* − *Y*. (3)

Substituting Eq. (3) into Eq. (2) and doing some algebra we derive Eq. (1).

**EPC 12**: Assuming that at the end of *t* months you will have paid off your financing, use Eq. (1) to find an expression for calculating the monthly payment for a real estate financing with the following characteristics:

*P* = R\$ 80,000.00

*I* = 12% per year

*t* = 120 months (ten years)

**EPC 13**: Compare the value of the installment determined by its mathematical expression with a simulation made in {u}`two` online banks (examples: BofA, Wells Fargo, HSBC, etc.). Discuss any differences in the values.

**EPC 14**: Find the error in the following test.

*Theorem*: 2 = 1.

*Proof*: Consider the equation *a* = *b* and the following sequence of operations:

*aa* = *b.* *a* ⇒ *a*{sup}`2` = *ab*{sup}`​`

*a*{sup}`2` − *b*{sup}`2` = *ab*{sup}`​` − *b*{sup}`2` ⇒ (*a* − *b*).(*a* + *b*) = *b* (*a* − *b*) ∴ *a* + *b* = *b*.

So, if *a* = *b* = 1, we have that 2 = 1!

**EPC 15**: Prove, using graphs, that the following statement is false: "At any party with 5 people there are necessarily 3 who know each other or 3 who do not know each other."

\
