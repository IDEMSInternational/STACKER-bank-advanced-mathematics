GOAL: The student judges whether an induction proof that a linear expression is at most a power of 2 is correct, where the step adds the constant difference and bounds it by the power, and names the first flawed step if not.
DESCRIPTION: The student reads a statement such as 6n - 1 ≤ 2^(n+1) for n ≥ 4 and a nine-step proof: the base case with both values, then a_(n+1) = a_n + d ≤ p_n + d, then d ≤ p_n for n ≥ base because d ≤ p_base, and finally p_n + d ≤ 2p_n = p_(n+1). The student chooses from a dropdown "Yes, the proof is correct" or "No, there is a mistake in step k" (k = 1 to 9), and writes a short note (unmarked).
STRUCTURE: One marked dropdown and one unmarked notes box, shown together.
RANDOMIZATION: The statement is drawn from 17 triples (linear expression, power of 2, base).
ANSWER TESTS: The dropdown's right answer is "0", that the proof is correct.
FEEDBACK: "Yes, this proof is correct." for the right answer; any other choice gets "No, this proof in fact is correct." and 0. No worked solution. Penalty 0.1.
KEYWORDS: mathematical induction; base case; inductive step; linear versus exponential growth; inequalities, induction, proof checking, error spotting, inequality, exponential, linear, base case, inductive step

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
