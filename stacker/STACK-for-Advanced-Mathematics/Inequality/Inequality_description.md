GOAL: It appears to be meant for proving by induction that a linear expression in n is at most a power of 2 for all integers from a starting value, but as built it asks nothing that is checked.
DESCRIPTION: The student is asked to show that, for example, 4n + 1 ≤ 2^(n+1) for all integers n ≥ 3. One algebraic box follows. Directly below the box, the question text prints the whole induction proof: base case, induction step, the bound of the constant increment by the power of 2, and the conclusion.
STRUCTURE: One box and one tree (`prt1`), with no dependence.
RANDOMIZATION: One of 17 fixed triples (linear expression, power of 2, starting value from 3 to 10) is drawn with `rand`; each triple makes the statement true from its starting value.
ANSWER TESTS: The model answer is 0, and `prt1` compares 0 with 0, so whatever the student types scores full marks.
FEEDBACK: None: no feedback text and an empty general feedback. The full proof is already shown in the question text.
KEYWORDS: proof by induction; base case and inductive step; growth of powers of 2 against linear expressions, induction, mathematical induction, inequality, exponential, linear, power of two, proof, base case, inductive step

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
