GOAL: The student finds the first flawed step in a proof that the integral of a non-negative simple function splits over a union of two sets; here the sets are not assumed disjoint, yet additivity of the measure is used.
DESCRIPTION: For a measure space (X, M, μ), a non-negative simple function φ and c ≥ 0, the statement is: (a) ∫cφ dμ = c∫φ dμ; (b) for measurable A, B (disjointness left out), ∫_{A∪B} φ = ∫_A φ + ∫_B φ. A 13-step proof follows; step 11 splits μ((E_k ∩ A) ∪ (E_k ∩ B)) into a sum by finite additivity. The student enters 0 if the proof is correct, otherwise the number of the first flawed step, in a text box, and writes a short explanation in a note box.
STRUCTURE: One marked part (`prt1`) and an unmarked note box, shown together.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: The key is "11"; the text must match exactly. The note is not marked.
FEEDBACK: "11" gets 1 and "Correct. This requires A and B to be disjoint sets."; anything else gets 0 and the message that finite additivity needs disjoint sets, so the flaw is named. Two nodes compare with `ALT1_ANS1` and `ALT2_ANS1`, which are never defined, so they never fire. There is no worked solution.
KEYWORDS: simple functions in canonical form with non-negative coefficients; Lebesgue integral of a simple function; indicator of an intersection; additivity of a measure on disjoint sets, Lebesgue integral, simple function, canonical representation, indicator function, characteristic function, additivity, measure theory, proof checking, find the error

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
