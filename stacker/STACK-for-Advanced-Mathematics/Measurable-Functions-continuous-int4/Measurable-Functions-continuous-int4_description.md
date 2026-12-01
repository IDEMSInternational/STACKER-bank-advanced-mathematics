GOAL: Find the first flawed step in a proof that "f is continuous" is equivalent to measurability of the sets where f is ≥, < or ≤ α. The planted error is a wrong intersection for the set where f ≤ α.
DESCRIPTION: The statement: on a measurable space (X, M), with E ∈ M and f : E → R, four conditions are claimed equivalent. They are (1) f is continuous, and (2) to (4) each set {f ≥ α}, {f < α}, {f ≤ α} is measurable for every α. A 7-step proof follows. In a text box (`ans1`) the student types the first flawed step, or 0. In a notes box (`ans2`) they explain, without marks.
STRUCTURE: Both boxes are shown together. Only `ans1` is marked, by `prt1`.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `ans1` is a string compared with "6". Step 6 writes {f ≤ α} = ∩{f < α − 1/n}, where α + 1/n is needed.
FEEDBACK: The right answer gets full marks and the remark that the two sets are not equal. A wrong answer gets 0 and the correct identity {f ≤ α} = ∩{f < α + 1/n}. The placeholder nodes `ALT1_ANS1` and `ALT2_ANS1` score 0. There is no worked solution. Penalty 0.1.
KEYWORDS: measurable functions; continuity; superlevel and sublevel sets; sigma-algebra closed under complements and countable intersections, measurable function, continuous function, level sets, sigma-algebra, countable intersection, complement, faulty proof, first wrong step

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
