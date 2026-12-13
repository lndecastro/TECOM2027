---
title: "Project 4: Complexity Analysis"
---

**Chapter 5 · Teams of 2 to 3 students · Research work on complexity**

The language *A* = {0{sup}`k`1{sup}`k` | *k* ≥ 0} is decidable, and Section 5.2 presents three Turing machines that decide it. Implement the three machines in the programming language of your choice, generate inputs of different lengths (including strings that are not in *A*), and check that:

1.  each TM decides *A* correctly; and
2.  the practical running time of each TM is consistent with its theoretical time complexity.

Plot the theoretical and practical curves and analyze them.

**Machine *M*{sub}`1`** (single tape):

> 1.  Read the tape and reject if a 0 is found to the right of a 1.
> 2.  Repeat while both 0s and 1s remain on the tape: read the tape, crossing off a single 0 and a single 1.
> 3.  If any 0s remain after all 1s are crossed off, or any 1s remain after all 0s are crossed off, reject. Otherwise, accept.

**Machine *M*{sub}`2`** (single tape):

> 1.  Read the tape and reject if a 0 is found to the right of a 1.
> 2.  Repeat while any 0 or 1 remains on the tape:
>     a. Read the tape and check whether the total number of 0s and 1s remaining is even or odd. If it is odd, reject.
>     b. Read the tape again, crossing off every other 0 starting with the first 0, and then every other 1 starting with the first 1.
> 3.  If no 0s or 1s remain on the tape, accept. Otherwise, reject.

**Machine *M*{sub}`3`** (two tapes):

> 1.  Read tape 1 and reject if a 0 is found to the right of a 1.
> 2.  Read the 0s on tape 1 until the first 1, copying them to tape 2.
> 3.  Read the 1s on tape 1 until the end of the input. For each 1, cross off a 0 on tape 2. If all 0s are crossed off before all 1s are read, reject.
> 4.  If all 0s have been crossed off, accept. If any 0s remain, reject.

| Deliverable | Points |
| --- | --- |
| Theoretical analysis of the three Turing machines | 3.0 |
| Manual simulation of the TMs on short inputs, in and out of *A* | 1.5 |
| Software and code, with the experiments and plots | 2.0 |
| Presentation to the class | 2.0 |
| Report paper | 1.5 |

See the [common guidelines](index.md) for the report format, presentations and the use of GenAI.
