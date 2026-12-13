---
title: "6.4 NP-Hard Problems"
---

-   Some problems are so difficult to solve that although it is possible to prove the second condition of the formal definition of NP-complete problems (every language in **NP** is reducible in polynomial time), it is not possible to prove the first condition (*L* ∈ **NP**).

-   In this case, the language (problem) *L* is said to be NP-hard.

-   Problems that apparently require exponential time are said to be *intractable.*

-   This terminology is also used as a synonym for NP-hard, although in principle there are problems that require exponential time even though they are not NP-hard in the formal sense.

-   Proving that *L* is NP-hard is enough to show that *L* will likely take exponential time, or worse.

-   However, if *L* ∉ **NP**, then its apparent difficulty does not support the argument that all NP-complete problems are hard, i.e., even if **P** = **NP**, *L* may require exponential time.
