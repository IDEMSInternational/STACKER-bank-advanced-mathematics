GOAL: Find the first flawed step in a proof about integrals of a non-negative simple function, where the constant c may be negative, so cφ is no longer a non-negative simple function.
DESCRIPTION: The statement is about a non-negative simple function φ and any real c: (a) ∫cφ dμ = c∫φ dμ, and (b) the integral adds over a union of disjoint measurable sets A and B. A 13-step proof follows. In a short text box (`ans1`) the student types the number of the first flawed step, or 0 if the proof is correct. In a notes box (`ans2`) they explain, without marks.
STRUCTURE: Both boxes are shown together. Only `ans1` is marked, by `prt1`. The note is not marked.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `ans1` is a string compared with "4". Step 4 takes any c ≠ 0 and writes ∫cφ dμ = Σ c a_k μ(E_k). For negative c the coefficients c·a_k are negative, so the definition of the integral does not apply.
FEEDBACK: Right and wrong answers get the same explanation: the canonical form needs c·a_k ≥ 0, which fails for negative c. The placeholder nodes `ALT1_ANS1` and `ALT2_ANS1` score 0 and recognise no particular mistake. There is no worked solution. Penalty 0.1.
KEYWORDS: simple functions with non-negative coefficients; canonical representation; Lebesgue integral of a simple function; scalar multiples; additivity of a measure on disjoint sets, simple function, scalar multiple, negative constant, canonical representation, Lebesgue integral, faulty proof, first wrong step

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
