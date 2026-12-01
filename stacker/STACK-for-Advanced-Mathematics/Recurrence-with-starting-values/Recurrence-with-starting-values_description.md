GOAL: The student writes the induction step for a second-order linear recurrence with polynomial terms, ending in the explicit formula at n+1.
DESCRIPTION: The sequence is given by a_0, a_1 and a_{n+1} = r1·a_n + r2·a_{n−1} + p1·n + p0, with the claimed formula a_n = e1·s1^n + e2·s2^n + c2·n^2 + c1·n + c0. The whole proof is displayed, base cases and the chain of equalities included. Below it is a single equivalence-reasoning box with no instruction saying what to enter.
STRUCTURE: One box, one tree.
RANDOMIZATION: s1 from {−2, −1, 1, 2, 3}; s2 an integer from −2 to 3 other than 0, s1 and −s1; e1 and e2 from {−3, ..., 4} without 0; c1 and c0 from {−1, 1, 2}; c2 from {−1, 1, 2} only when one base is 1, otherwise 0. The recurrence coefficients are computed so the formula satisfies the recurrence.
ANSWER TESTS: The last line must be algebraically equivalent to the formula at n+1, and at least two lines are expected.
FEEDBACK: A wrong last line gets 0 and the example chain. A correct one-line answer loses 0.5 with "missing intermediate steps" and the example chain. No worked solution.
KEYWORDS: mathematical induction with two earlier terms, linear recurrences, exponential and polynomial closed forms, algebraic simplification, recurrence, second order, sequence, induction, explicit formula, starting values, inductive step

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
