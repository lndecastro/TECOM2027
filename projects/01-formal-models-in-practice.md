---
title: "Project 1: Formal Models in Practice"
---

**Chapter 2 · Teams of up to 2 students**

Apply one of the formal models studied in Chapter 2 (DFA, NFA, regular expression, context-free grammar or pushdown automaton) to a simple problem inspired by the real world. The focus is on formal reasoning, correctness and clarity, **not on programming**: code is not graded, although you may write some to validate your model.

## Deliverables

1.  **Formal model**: the complete mathematical specification in the course notation (for example, *M* = 〈*Q*, Σ, δ, *q*{sub}`0`, *F*〉), with a diagram and/or table.
2.  **Language description**: formal and informal description of *L*(*M*) or *L*(*G*), with examples and edge cases.
3.  **Test cases and traces**: at least 2 accepted and 2 rejected inputs, traced step by step (states, stack or derivation, as appropriate), showing where each rejected input fails.
4.  **Report** (maximum 6 pages IEEE or 8 pages LNCS) with this structure: title page; abstract; introduction (problem and motivation); formal model; performance evaluation (traces); discussion (limitations, edge cases, extensions); references; appendix with the AI Use Statement.
5.  **Presentation** of 10 to 12 minutes.

## Project options (one per team)

1.  Traffic light controller at a four-way intersection with pedestrian requests (DFA).
2.  Email address validator (NFA).
3.  Email address validator (regular expressions).
4.  L-system plant generator (context-free grammar).
5.  XML/HTML tag validator (PDA).
6.  Arithmetic expression validator (PDA or CFG).
7.  Lexer for a tiny programming language (DFA + NFA).
8.  Palindrome checker (PDA).
9.  Password policy checker (DFA/NFA).

The full specification of each option (alphabet, requirements and minimum test cases) is in the project sheet in Canvas.

## Grading (100 points)

| Category | Points | What excellent looks like |
| --- | --- | --- |
| Problem formulation and assumptions | 10 | Clear statement; explicit, reasonable assumptions; inputs and outputs well defined |
| Formal model correctness and completeness | 40 | Correct notation; complete δ or productions; correct acceptance condition; no missing cases |
| Language description | 20 | Formal set description plus plain-English explanation; examples and edge cases |
| Traces and simulations | 20 | Step-by-step, correct traces; rejection point explained |
| Report quality and communication | 10 | Well structured; labeled figures; consistent notation; references |
