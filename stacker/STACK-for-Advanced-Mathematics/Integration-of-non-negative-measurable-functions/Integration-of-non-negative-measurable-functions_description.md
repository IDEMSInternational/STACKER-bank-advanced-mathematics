GOAL: The student judges a proof of three properties of the Lebesgue integral of non-negative measurable functions and says whether it is correct or where it first goes wrong.
DESCRIPTION: For a measure space (X, M, μ), non-negative measurable f, g and c ≥ 0, the statement is: (a) ∫cf dμ = c∫f dμ; (b) if f ≤ g then ∫f ≤ ∫g; (c) if A ⊆ B are measurable then ∫_A f ≤ ∫_B f. A 12-step proof follows, from the definition of the integral as a supremum over simple functions below f. The student enters 0 if the proof is correct, otherwise the number of the first flawed step, in a text box, and writes a short explanation in a note box.
STRUCTURE: One marked part (`prt1`) and an unmarked note box, shown together.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: The key is "0" (the proof is correct), compared with StringSloppy, so case and spaces are ignored. The note is not marked.
FEEDBACK: "0" gets 1 and "Yes, this proof is correct."; anything else gets 0 and "No, this proof in fact is correct." Two nodes compare with `ALT1_ANS1` and `ALT2_ANS1`, which are never defined, so they never fire. There is no worked solution.
KEYWORDS: Lebesgue integral as a supremum over simple functions below f; scalar multiples; monotonicity; indicator functions; integral over a measurable subset, Lebesgue integral, measurable function, non-negative function, simple function, monotonicity, supremum, indicator function, proof checking, measure theory

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
