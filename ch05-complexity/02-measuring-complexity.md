---
title: "5.2 Measuring Complexity"
---

:::{prf:example} Example 1
:nonumber: true
:label: ch5-example-1

-   {u}`Decidable` language *A* = {0*{sup}`k`*1*{sup}`k`* \| *k* ≥ 0}, how long does a simple (single-tape) TM need to decide this language?

-   Let *M*{sub}`1` be a TM for *A*. Let us describe *M*{sub}`1` at a low level so that we can count the number of steps that *M*{sub}`1` takes when it is executed.

*M*{sub}`1` = Given the input string *w*:

1.  Read the tape and reject if a 0 is found to the right of a 1.

2.  Repeat the step below if both 0s and 1s remain on the tape.

a.  Read the tape, 'cutting' a single 0 and a single 1.

3.  If any 0s remain after all 1s are trimmed, or if any 1s remain after all 0s are trimmed, *reject*. Otherwise, if no 0s or 1s remain on the tape, *accept*.
:::

-   Let's *analyze* how long it takes the TM algorithm *M*{sub}`1` to decide *A*.

-   The number of steps an algorithm takes for a given input can depend on several parameters. For example, if the input is a graph, then the number of steps may depend on the number of nodes, the number of edges, or some combination of these and other factors.

-   For simplicity, it is usual to calculate the computational time of an algorithm based on the length of its *input string* or *problem instance*.

-   In the *worst-case analysis* adopted here, the longest possible time is considered for all inputs of a given length.

-   In *average case analysis*, the average of all execution times of inputs of a given length is considered.

:::{prf:definition} Definition 1
:nonumber: true
:label: ch5-definition-1

Let *M be* a deterministic Turing machine that halts given any input. The *running time* or *time complexity* of *M* is the function *f*: *N* → *N*, where *f*(*n*) is the maximum number of steps that *M* takes for any input of length *n* or for any instance of size *n* of a given problem. If *f*(*n*) is the running time of *M, then M* is said to execute (run) in time *f*(*n*) and *M is said* to be a TM of time *f*(*n*).
:::

##  Big*-O* Notation

-   Since the exact running time of an algorithm is usually a complex expression, its value is usually only estimated.

-   In a convenient form of estimation, called *asymptotic analysis*, an estimate is made of the running time of the algorithm when it is run on large inputs.

-   *In this case, only the highest-order term of the expression that determines the algorithm's execution time is considered, disregarding both the coefficient of this term and the lower-order terms. This is done because the highest-order term dominates the others for large input values.*

:::{prf:example} Example 2
:nonumber: true
:label: ch5-example-2

The function *f*(*n*) = 6*n*{sup}`3` + 2*n*{sup}`2` + 20*n* + 45 has four terms, and the highest-order term is 6*n*{sup}`3`.

Disregarding the coefficient 6, it is said that *f* is asymptotically at most *n*{sup}`3`.

The asymptotic notation or Big-*O notation* to describe this relationship is *f*(*n*) = *O*(*n*{sup}`3`).

![](../figures/image58.svg)

Figure 10: Asymptotic behavior of the function in Example 2.
:::

:::{prf:definition} Definition 2
:nonumber: true
:label: ch5-definition-2

Let *f* and *g* be two functions *f*, *g*: *N* → ℜ{sup}`+`, where ℜ{sup}`+` is the set of real numbers greater than zero. We say that *f*(*n*) = *O*(*g*(*n*)) if there exist positive integers *c* and *n*{sub}`0` such that for each integer *n* ≥ *n*{sub}`0`

*f*(*n*) ≤ *cg*(*n*).

When *f*(*n*) = *O*(*g*(*n*)) we say that *g*(*n*) is an *upper bound* for *f*(*n*), or more precisely, that *g*(*n*) is an *asymptotic upper bound* for *f*(*n*), thus emphasizing that constant factors are being suppressed.
:::

:::{prf:example} Example 3
:nonumber: true
:label: ch5-example-3

Let *f*{sub}`1`(*n*) = 5*n*{sup}`3` + 2*n*{sup}`2` + 25*n* + 6.

Selecting the highest order term, 5*n*{sup}`3`, and disregarding its coefficient, we have *f*{sub}`1`(*n*) = *O*(*n*{sup}`3`).

{u}`Formal proof`:

Let *c* = 6 and *n*{sub}`0` = 10.

Then 5*n*{sup}`3` + 2*n*{sup}`2` + 22*n* + 6 ≤ 6*n*{sup}`3`,∀ *n* ≥ 10.

Furthermore, one can say that *f*{sub}`1`(*n*) = *O*(*n*{sup}`4`) since *n*{sup}`4` \> *n*{sup}`3` and hence it is still an upper bound for *f*{sub}`1`. The {u}`smallest upper bound` of *f*{sub}`1` is *O*(*n*{sup}`3`).

However, *f*{sub}`1`(*n*) ≠ *O*(*n*{sup}`2`), since regardless of the values specified for *c* and *n*{sub}`0` the definition remains unsatisfied.
:::

-   *O* notation interacts with *logarithms* in a very particular way.

-   Generally when using logarithms we must specify the base:

*x* = log{sub}`2` *n* → 2*{sup}`x`* = *n*.

-   Changing the base *b* changes the value of the logarithm by a constant factor log{sub}`2`*b*:

log*{sub}`b` n* = log{sub}`2` *n*/log{sub}`2` *b*.

-   Thus, when we write *f*(*n*) = *O*(log *n*), we specify that the basis is no longer needed, since a constant factor is being suppressed.

:::{prf:example} Example 4
:nonumber: true
:label: ch5-example-4

Let *f*{sub}`2`(*n*) = 3*n.*log{sub}`2` *n* + 5*n* log{sub}`2` log{sub}`2` *n* + 2.

In this case we have: *f*{sub}`2`(*n*) = *O*(*n* log~ {sub}`n), since log` {sub}`n dominates log` {sub}`log` ~*n*.
:::

-   *O* notation also appears in arithmetic expressions such as *f*(*n*) = *O*(*n*{sup}`2`) + *O*(*n*).

-   In this case, each occurrence of the symbol *O* represents a different suppressed constant.

-   The *O*(*n*{sup}`2`) term dominates the *O*(*n*) term, then the expression illustrated above is equivalent to *f*(*n*) = *O*(*n*{sup}`2`).

-   It is common to derive upper limits of the form *n{sup}`c`*, *c* \> 0. These limits are called *polynomial limits*. Limits of the form *c{sup}`n`*, *c* \> 1, are called *exponential limits*.

![](../figures/image59.svg)![](../figures/image60.svg)

\(a\) (b)

Figure 11: (a) Exponential and polynomial growth. (b) Logarithmic growth.

:::{exercise} EPC 7
:nonumber: true

An algorithm needs 0.5ms to execute for an input of size 100. How much time will it take for an input of size 500 if its execution time is:

a\) Linear. b) *O*(*n* log *n*). c) Quadratic. d) Cubic.
:::

:::{exercise} EPC 8
:nonumber: true

Sort (in ascending order) the following functions by growth rate: *n*, *n*{sup}`1/2`, (*n*){sup}`1.5`, *n*{sup}`2`, *n* log *n*, *n* log log *n*, *n* log{sup}`2` *n*, *n* log (*n*{sup}`2`), 2/*n*, 2*{sup}`n`*, 2{sup}`n /2`, 37, *n*{sup}`3`, *n*{sup}`2` log *n*.
:::

:::{exercise} EPC 9
:nonumber: true

Determine the order of complexity, in big-*O* notation, of each of the functions below:

a\) 5*n*{sup}`4` + 3*n*{sup}`3` + 2*n*{sup}`2` + 4*n* + 1. b) 5*n*{sup}`2` + 3.*n.*log *n* + 2*n* + 5.

c\) 20.*n*{sup}`3` + 10.*n.*log *n* + 5. d) 2 + 3 log *n*.

e\) 2{sup}`n+2`. f) 2*n* *+* 100.*log n*.
:::

##  Algorithm Analysis

-   To describe an algorithm it is necessary to follow some conventions so that they can be analyzed.

-   Algorithms are usually described by *stages*, analogous to the *steps* of an TM.

-   To analyze an algorithm you need to do two things:

    -   Provide an upper limit, usually expressed using the Big-*O* notation, for the number of stages the algorithm uses when run for an input or instance of size *n*.

    -   Determine the computational cost of each individual stage of the algorithm description.

-   You also need to consider the encoding for the problem. For example, a *graph* can be encoded as a list of nodes and branches.

:::{prf:example} Example 5
:nonumber: true
:label: ch5-example-5

Let us analyze the given algorithm for the language *A* = {0*{sup}`k`*1*{sup}`k`* \| *k* ≥ 0}:

-   *M*{sub}`1` be a TM for *A*. Let us describe *M*{sub}`1` at a low level so that we can count the number of steps that *M*{sub}`1` takes when it is executed.

*M*{sub}`1` = Given the input sentence *w*:

1.  Read the tape and reject if a 0 is found to the right of a 1.

2.  Repeat the step below if both 0s and 1s remain on the tape.

a.  Read the tape, 'cutting' a single 0 and a single 1.

3.  If any 0s remain after all 1s are trimmed, or if any 1s remain after all 0s are trimmed, *reject*. Otherwise, if no 0s or 1s remain on the tape, *accept*.
:::

-   To analyze *M*{sub}`1` we will consider each of its three stages separately.

-   Stage 1: 2*n* steps (move the head to the right and then to the left). Cost: *O*(*n*).

-   Stage 2: *n*/2 steps to read all pairs of 0s and 1s plus *O*(*n*) cost for each read from the tape. Cost: (*n*/2) *O*(*n*) = *O*(*n*{sup}`2`).

-   Stage 3: A read of the tape is done to decide whether the TM accepts or rejects. Cost: *O*(*n*).

-   Total cost: *O*(*n*) + O(*n*{sup}`2`) + *O*(*n*).

-   Therefore, Cost = *O*(*n*{sup}`2`).

:::{prf:definition} Definition 3
:nonumber: true
:label: ch5-definition-3

Let *t*: *N* → *N* be a function. The *time complexity class*, TIME(*t*(*n*)), is defined to be:

TIME(*t*(*n*)) = {*L* \| *L* is a language decidable by a TM with cost *O*(*t*(*n*))}.
:::

:::{prf:example} Example 6
:nonumber: true
:label: ch5-example-6

For language *A* = {0*{sup}`k`*1*{sup}`k`* \| *k* ≥0} the above analysis shows that *A* ∈TIME(*n*{sup}`2`) since *M*{sub}`1` decides *A* in *O*(*n*{sup}`2`) time and TIME(*n*{sup}`2`) contains all languages that can be decided in *O*(*n*{sup}`2`) time.
:::

-   We will now see that it is possible to design more efficient algorithms from the point of view of processing time (complexity).

-   For the given example, we will study an algorithm capable of reducing the computational effort required to decide *A*.

:::{prf:example} Example 7
:nonumber: true
:label: ch5-example-7

-   Let *M*{sub}`2` be a TM for *A*.

*M*{sub}`2` = Given the input sentence *w*:

1.  Read the tape and reject if a 0 is found to the right of a 1.

2.  Repeat the step below as long as any 0 or 1 remains on the tape.

a.  Read the tape, and check whether the total number of 0s and 1s remaining on the tape is even or odd. If it is odd, *reject*.

b.  Read the tape again, cutting out half of the 0s that begin with the first 0 and then cutting out half of the 1s that begin with the first 1.

3.  If no 0s or 1s remain on the tape, *accept*. Otherwise, *reject*.

When analyzing the computational cost of *M*{sub}`2`, we find that each stage requires *O*(*n*) time.

Next you need to determine how many times each stage is executed.
:::

-   Stages 1 and 3 are executed only once, taking a total of *O*(*n*) time.

-   Stage 2.a (parity check) has cost *O*(*n*).

-   Stage 2.b (halving step) cuts off half of the 0s and 1s each time it runs and has cost *O*(*n*).

-   Stage 2 (logarithmic loop): Thus, at most log{sub}`2` *n* iterations occur before all are cut off.

Thus, the total time is *O*(*n*) + (log{sub}`2` *n*) *O*(*n*) or *O*(*n.*log *n*).

Therefore, the cost of *M*{sub}`2` is *O*(*n* log *n*).

Therefore, it is possible to show that *A* ∈ TIME(*n* log *n*).

-   Although the above result cannot be improved for a single-tape Turing machine, it is possible to improve it using a two-tape TM.

-   In this case it is possible to decide the language *A* in *O*(*n*) time, also called *linear time*.

:::{prf:example} Example 8
:nonumber: true
:label: ch5-example-8

-   Let there be a TM *M*{sub}`3` with two tapes for *A*.

*M*{sub}`3` = Given the input sentence *w*:

1.  Read the tape and *reject* if a 0 is found to the right of a 1.

2.  Read all the 0s from Tape 1 until you find the first 1. At the same time copy the 0s to Tape 2.

3.  Read all 1s from Tape 1 to the end of the input. For each 1 read from Tape 1, cross off a 0 from Tape 2. If all 0s on Tape 2 are crossed off before all 1s are read, *reject*.

4.  If all 0s have been crossed off, *accept*. If any 0s remain, *reject*.
:::

-   Analyzing this algorithm, it is easy to see that each of its four stages uses *O*(*n*) steps, so the total execution time is *O*(*n*) and, therefore, linear.

-   Note that this is the best possible time, as it is the minimum needed to read all entries.

-   In complexity theory one of the objectives is to classify computational problems according to the time required to find a solution to them.

-   However, as we have seen, the computational cost depends on the solution model used.

:::{exercise} EPC 10
:nonumber: true

For each of the programs below do: a) Provide the complexity analysis; b) Implement the code and run it for different values of *n*; c) Compare your theoretical analysis with the actual execution times.

for (int i = 0; i \< n; i++) (a)\
sum++;\
 

for (int i = 0; i \< n; i++) (b)\
for (int j = 0; j \< n; j++)\
sum++;\
 

for (int i = 0; i \< n; i++) (c)\
sum++;

for (int j = 0; j \< n; j++)\
sum++;\
 

for (int i = 0; i \< n; i++) (d)\
for (int j = 0; j \< n \* n; j++)\
sum++;\
 

for (int i = 0; i \< n; i++) (e)\
for (int j = 0; j \< i; j++)\
sum++;\
 

for (int i = 0; i \< n; i++) (f)\
for (int j = 0; j \< n \* n; j++)

for (int k = 0; k \< j; k++)\
sum++;\
:::

:::{exercise} EPC 11
:nonumber: true

Consider the problem of calculating the *pre-fixed averages* of a sequence of numbers, that is, having an array *X* storing *n* numbers, you want to compose an array *A* such that *A*\[*i*\] is the average of the elements *X*\[0\],\..., *X*\[*i*\] for *i* = 0,\..., *n* = 1:

![](../figures/image61.svg)

Algorithms (a) and (b) below can be used to solve this problem. Analyze the time complexity of each of them and compare.

**\
Algorithm** (a)

Algorithm prefixAverages1(*X*)

**Input**: an array *X* with *n* elements

**Output**: an array *A* with *n* elements such that *A*\[*i*\] is the mean of *X*\[0\],\..., *X*\[*i*\].

*A* be an arrangement of *n* numbers

**to** *i* ← 0 to *n* − 1 **do**

*the* ← 0

**for** *j* ← 0 to *i* **do**

*a* ← *a* + *X* \[*j*\]

*A*\[*i*\]←​*​* *a*/(*i* +1)

**Return** *A*

**Algorithm** (b)

Algorithm prefixAverages2(*X*)

**Input**: an array *X* with *n* elements

**Output**: an array *A* with *n* elements such that *A*\[*i*\] is the mean of *X* \[0\],\..., *X* \[*i*\].

*A* be an arrangement of *n* numbers

*s* ← 0

**to** *i* ← 0 to *n* −1 **do**

*s* ← *s* + *X*\[*i*\]

*A*\[*i*\]←​*​* *s*/(*i* +1)

**Return** *A*
:::

:::{exercise} EPC 12
:nonumber: true

A classic problem in computing consists of sorting a set of numbers. Assuming an increasing ordering, the two algorithms below can be used for this task (*Bubble sort* and *Quick sort*). For these algorithms do: a) Provide the complexity analysis; b) Implement the code and run it for several random sets of different sizes (*n*); c) Compare your theoretical analysis with the real execution times.

**Algorithm (a)**

Bubblesort(**x**) algorithm

**Input**: a vector **x** with *n* elements to be sorted

**Output**: the ordered vector **x**

Determine the length *n* of the vector

**to** *k* ← 0 to *n* −1 **do**

**for** *j* ← 0 to *n* − *k* **do**

**if** **x**(*j*) \> **x**(*j* + 1) **then**

swap **x**(*j*) and **x**(*j* + 1)

**Return** **x**

**Algorithm (b)**

The *Quick Sort algorithm,* to be presented below, is a recursive algorithm that operates as follows:

1.  Select an element **x**(*p*) from **x**

2.  Divide **x** into two parts **x**{sub}`1` and **x**{sub}`2` so that all the elements of **x**{sub}`1` ≤ **x**(*p*) and all elements of **x**{sub}`2` ≥ **x** (*p*). Finally, order **x**{sub}`1` and **x**{sub}`2`.

3.  Apply steps 1 and 2 to each **x**{sub}`1` and **x**{sub}`2` using new subdivisions.

4.  Repeat these steps recursively until the sets to be sorted have no more elements.
:::

##  Complexity Relations between Models

-   In this section we will investigate how the choice of computational model can affect the complexity of languages.

-   Let us consider three models:

-   Single-tape Turing machines

-   Multi-tape Turing machines

-   Non-deterministic Turing machines

:::{prf:theorem} Theorem 1
:nonumber: true
:label: ch5-theorem-1

Let *t*(*n*) be a function, where *t*(*n*) ≥ *n*. Every multi-tape TM with time *t*(*n*) has an equivalent single-tape TM with cost *O*(*t*{sup}`2`(*n*)).

*Proof Idea*: To prove this theorem it is necessary to show how to simulate a multi-tape TM using a single-tape TM and analyze this simulation.

*Proof*: Let *M* be a *k*-tape TM that runs in *t*(*n*) steps. Let us construct a single-tape TM *S* that runs in *O*(*t*{sup}`2`(*n*)) time.

*Simulating M with S*.

*S* uses a single tape to represent the contents of all *k* tapes in *M*. The tapes are stored consecutively, with the positions of the heads in *M* marked in appropriate cells. Initially *S* sets its tape to the format that represents all the tapes in *M* and then executes the steps of *M*. To simulate a step, *S* reads all the information stored on its tape to determine the symbols on the head of *M.* Then *S* makes another pass over its tape to update the tape contents and head positions.

*Analysis*:

For each step of *M*, *S* makes two passes over the active portion of its tape. The first obtains the information needed to determine the next step, and the second executes the information. A read of the active portion of *S's* tape takes *O*(*t*(*n*)) steps. To simulate each step of *M,* *S* makes two reads and possibly up to *k* moves to the right. Each has a cost of *O*(*t*(*n*)), so the total time for *S* to simulate one of *M's* steps is *O*(*t*(*n*)).

The initial stage of appropriately placing *S*'s tape takes *O*(*n*) steps. Then *S* simulates each of the *t*(*n*) steps of *M*, using *O*(*t*(*n*)) steps. Thus, this part of the simulation takes *t*(*n*) O(*t*(*n*)) = *O*(*t*{sup}`2`(*n*)) steps.

Therefore, the entire simulation requires *O*(*n*) + *O*(*t*{sup}`2`(*n*)) = *O*(*t*{sup}`2`(*n*)) steps.
:::

:::{prf:definition} Definition 4
:nonumber: true
:label: ch5-definition-4

Let *ND* be a nondeterministic TM that is a decision maker. The running time of *ND* is the function *f*: *N* → *N*, where *f*(*n*) is the maximum number of steps that *ND* uses in any branch of its computation for any input of length *n*.

![](../figures/image62.svg)

Figure 12: Measuring deterministic and non-deterministic time.
:::

:::{prf:theorem} Theorem 2
:nonumber: true
:label: ch5-theorem-2

Let *t*(*n*) be a function, where *t*(*n*) ≥ *n*. Every nondeterministic single-tape TM has an equivalent deterministic single-tape TM with cost 2{sup}`O(t(n))`.

***Proof:* see Sipser, pp. 233-234.**
:::
