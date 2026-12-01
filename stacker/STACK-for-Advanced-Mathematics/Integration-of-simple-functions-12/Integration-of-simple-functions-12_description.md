GOAL: The student judges a proof that the integral of a non-negative simple function scales by a constant and splits over a disjoint union, and says whether it is correct or where it first goes wrong.
DESCRIPTION: For a measurable space (X, M) with a measure μ, a non-negative simple function φ and c ≥ 0, the statement is: (a) ∫cφ dμ = c∫φ dμ; (b) for disjoint measurable A, B, ∫_{A∪B} φ = ∫_A φ + ∫_B φ. A 13-step proof follows, using the canonical representation of φ and finite additivity of the measure. The student enters 0 if the proof is correct, otherwise the number of the first flawed step, in a text box, and writes a short explanation in a note box.
STRUCTURE: One marked part (`prt1`) and an unmarked note box, shown together.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: The key is "0" (proof correct); the text must match exactly. The note is not marked.
FEEDBACK: "0" gets 1 and "Yes, this proof is correct."; anything else gets 0 and "No, this proof in fact is correct." Two nodes compare with `ALT1_ANS1` and `ALT2_ANS1`, which are never defined, so they never fire. There is no worked solution.
KEYWORDS: simple functions in canonical form with non-negative coefficients; Lebesgue integral of a simple function; indicator of an intersection; additivity of a measure on disjoint sets, Lebesgue integral, simple function, canonical representation, indicator function, characteristic function, additivity, measure theory, proof checking, find the error

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
