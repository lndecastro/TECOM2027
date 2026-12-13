---
title: "Chapter 7: Space Complexity"
---

Chapter 5 measured the cost of solving a problem by the **time** a Turing machine needs. This chapter measures it by the **space** (memory) the machine uses. Space behaves differently from time: a cell of the tape can be reused many times, while a step of the computation can never be reused. As a result, some questions that are open for time have clear answers for space.

The chapter begins by **measuring space complexity** and defining the classes **SPACE(*f*(*n*))** and **NSPACE(*f*(*n*))**, using SAT from Chapter 6 and the NFAs of Chapter 2 as first examples. It then presents **Savitch's theorem**, which shows that nondeterminism costs at most a square in space, in sharp contrast with the exponential gap between deterministic and nondeterministic time seen in Chapter 5.

Savitch's theorem leads to the class **PSPACE**, the equality **PSPACE = NPSPACE**, and the chain P ⊆ NP ⊆ PSPACE ⊆ EXPTIME. The chapter then introduces **PSPACE-completeness** and its first complete problem, **TQBF**, the problem of deciding quantified Boolean formulas, together with its interpretation as a two-player game.

Finally, the chapter studies machines that use less memory than the size of their input: the classes **L** and **NL**, log-space reductions, and the **PATH** problem of Chapter 5, which turns out to be complete for NL. The chapter closes with a map of all the complexity classes studied in the course.
