GOAL: The student fills in an induction proof that n < 2^n for every n ≥ 0.
DESCRIPTION: Base case: the student types n = 0 and 2^n = 1 (algebraic) and says P(0) is true (true/false). Induction step: from k < 2^k, types k + 1 < 2^k + 1 (algebraic); then, since 1 ≤ 2^k, types 2^k + 2^k and the equation 2*(2^k) = 2^(k+1) in "2^k + 1 < [ ] < [ ]" (algebraic); types k+1 < 2^(k+1) (algebraic); and says P(k+1) is true (true/false).
STRUCTURE: Nine inputs shown together. `prt1` marks `ans1` and `ans2`; `prt4a` marks `ans5` and `ans5a`, half each; the others have one tree each. No dependence between parts.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: By algebraic equivalence: `ans1` 0; `ans2` 1; `ans4` 2^k + 1; `ans5` 2^k + 2^k; `ans5a` the equation 2*(2^k) = 2^(k+1); `ans5b` k+1 < 2^(k+1). `ans3`, `ans6`: true.
FEEDBACK: No specific feedback, only right or wrong. Penalty 0.1. The worked solution gives the full proof.
KEYWORDS: mathematical induction; base case; inductive step; powers of 2; chaining inequalities, induction, proof by induction, inequality, powers of two, exponential, base case, inductive step

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
