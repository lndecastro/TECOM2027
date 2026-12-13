---
title: "Project 2: Turing Machine Design"
---

**Chapter 3 · Teams of 2 to 3 students · Research paper on Turing machines**

Choose **one** of the two problems below. Design the Turing machine using the 7-tuple notation of Chapter 3 and implement a simulator for it in the programming language of your choice.

## Option A: a calculator for adding integers

Design a Turing machine that adds two integers.

| Deliverable | Points |
| --- | --- |
| Theoretical proposal of the Turing machine | 3.0 |
| Manual simulation of the TM with different numbers to be added | 1.5 |
| Software and code | 2.0 |
| Presentation to the class | 2.0 |
| Report paper | 1.5 |

## Option B: an elevator controller

Design a Turing machine to control an elevator in a 4-story building.

| Deliverable | Points |
| --- | --- |
| Theoretical proposal of the Turing machine | 2.5 |
| Manual simulation of the TM with different initial settings | 1.5 |
| Software and code | 2.0 |
| Presentation to the class | 2.0 |
| Report paper | 2.0 |

## What a strong theoretical proposal contains

-   A complete formal definition *M* = 〈*Q*, Σ, Γ, δ, *q*{sub}`0`, *q*{sub}`accept`, *q*{sub}`reject`〉;
-   A transition table or diagram that is coherent and sufficient for the task;
-   A clear explanation of the algorithm and design logic; and
-   Consistency between the theoretical machine and its implementation.

Manual simulations use instantaneous configurations and the notation *C*{sub}`0` ⊢{sub}`M` *C*{sub}`1` ⊢{sub}`M` … (see Section 3.2). The simulator in [Section 3.8](../ch03-turing-machines/08-lab-tm-simulator.ipynb) is a useful starting point for the software.

See the [common guidelines](index.md) for the report format, presentations and the use of GenAI.
