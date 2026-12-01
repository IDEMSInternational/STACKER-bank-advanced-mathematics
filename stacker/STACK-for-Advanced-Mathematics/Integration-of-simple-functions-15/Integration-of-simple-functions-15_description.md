GOAL: The student finds the first flawed step in a proof that the integral of a non-negative simple function scales by a constant and splits over a disjoint union; here the constant c may be any real number.
DESCRIPTION: For a measurable space (X, M) with a measure μ, a non-negative simple function φ and a real number c, the statement is: (a) ∫cφ dμ = c∫φ dμ; (b) for disjoint measurable A, B, ∫_{A∪B} φ = ∫_A φ + ∫_B φ. A 13-step proof follows; step 4 treats every c ≠ 0 and writes ∫cφ dμ = Σ c a_k μ(E_k), and step 11 cites the finite additive property of the measure. The student enters 0 if the proof is correct, otherwise the number of the first flawed step, in a text box, and writes a short explanation in a note box.
STRUCTURE: One marked part (`prt1`) and an unmarked note box, shown together.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: The key is "4"; the text must match exactly. The note is not marked.
FEEDBACK: "4" gets 1 and the explanation that the canonical form needs c·a_k ≥ 0 for all k, which fails for negative c; anything else gets 0 and the same explanation, so the flaw is named. Two nodes compare with `ALT1_ANS1` and `ALT2_ANS1`, which are never defined, so they never fire. There is no worked solution.
KEYWORDS: simple functions in canonical form with non-negative coefficients; Lebesgue integral of a simple function; indicator of an intersection; additivity of a measure on disjoint sets, Lebesgue integral, simple function, canonical representation, indicator function, characteristic function, additivity, measure theory, proof checking, find the error

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
