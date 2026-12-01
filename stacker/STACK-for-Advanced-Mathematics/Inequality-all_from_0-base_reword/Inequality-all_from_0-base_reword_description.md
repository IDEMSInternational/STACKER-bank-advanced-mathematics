GOAL: The student checks an induction proof that a linear expression is at most a power of 2 for all n ≥ 0, and spots the first flawed step.
DESCRIPTION: The student reads a statement such as "for all integers n ≥ 0, 4n + 1 ≤ 2^(n+1)" and a nine-step induction proof of it. The student chooses from a drop-down "Yes, the proof is correct" or "No, there is a mistake in step k" (k from 1 to 9), then writes a short note explaining the choice in a free-text box.
STRUCTURE: One marked part (the drop-down, `prt1`) and an unmarked note box, shown together.
RANDOMIZATION: One of 17 fixed pairs (linear expression, power of 2) is drawn with `rand`; the starting value is always 0. For every pair the base case holds at n = 0, but the increment of the linear expression (3 to 8) exceeds the power of 2 at n = 0, so step 7 is false in every variant.
ANSWER TESTS: The right choice is "No, there is a mistake in step 7" (value "7"), the claim that the increment is at most the power of 2 for all n ≥ 0. The note is not marked.
FEEDBACK: The right choice gets 1 and the message that the increment is not at most the power of 2 for all n ≥ 0. Any other choice gets 0 and the same message, which names the flaw. Two further nodes compare with `ALT1_ANS1` and `ALT2_ANS1`, which are never defined, so they never fire. There is no worked solution.
KEYWORDS: proof by induction; base case and inductive step; comparing a constant with a power of 2; locating a flawed step, induction, inequality, power of two, exponential, linear, flawed proof, find the error, proof checking, base case

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
