GOAL: Locate the first wrong step in a proof of monotonicity and countable subadditivity of Lebesgue outer measure, where the final inequality is turned into an equality.
DESCRIPTION: A paragraph shows m*(∅) = 0. A 13-step proof of monotonicity and of countable subadditivity (by the ε/2^n argument) follows. In a short text box (`ans1`) the student types the number of the first flawed step, or 0 if the proof is correct. In a notes box (`ans2`) they explain, without marks.
STRUCTURE: Both boxes are shown together. Only `ans1` is marked, by `prt1`.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `ans1` is a string compared with "12". Step 12 concludes m*(∪A_n) = Σ m*(A_n), where only ≤ follows.
FEEDBACK: The right answer gets full marks with the bare text "Correct:". Any other answer gets 0 and the hint that an inequality is needed there, not an equality. The placeholder nodes `ALT1_ANS1` and `ALT2_ANS1` score 0 and recognise nothing. There is no worked solution. Penalty 0.1.
KEYWORDS: Lebesgue outer measure; monotonicity; countable subadditivity; epsilon over 2^n argument; infimum, outer measure, monotonicity, countable subadditivity, epsilon argument, inequality, equality, faulty proof, first wrong step

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
