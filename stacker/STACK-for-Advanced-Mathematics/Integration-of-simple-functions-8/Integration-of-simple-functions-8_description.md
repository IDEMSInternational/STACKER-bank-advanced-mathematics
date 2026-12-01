GOAL: Find the first flawed step in a proof that the integral of a non-negative simple function scales with a constant and adds over a union A ∪ B, where A and B are not assumed disjoint.
DESCRIPTION: The student reads a statement about a non-negative simple function φ on a measure space: (a) ∫cφ dμ = c∫φ dμ for c ≥ 0, and (b) ∫_{A∪B}φ dμ = ∫_Aφ dμ + ∫_Bφ dμ for any measurable A and B. A 13-step proof follows. In a short text box (`ans1`) they type the number of the first step with a flawed argument, or 0 if the proof is correct. In a notes box (`ans2`) they write a short explanation, which is not marked.
STRUCTURE: Both boxes are shown together. Only `ans1` is marked, by `prt1`. The note in `ans2` appears to be for the teacher to read.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `ans1` is a string compared with "11". Step 11 applies finite additivity to (E_k∩A) ∪ (E_k∩B), but those sets need not be disjoint. `ans2` has no right answer.
FEEDBACK: The right answer gets full marks and the remark that the step needs A and B to be disjoint. Every other answer gets 0 and the message that finite additivity needs disjoint sets. Nodes 1 and 2 test unfilled template placeholders (`ALT1_ANS1`, `ALT2_ANS1`, with feedback `FEEDBACK_ALT1`, `FEEDBACK_ALT2`) and score 0, so they recognise no particular mistake. There is no worked solution. Penalty 0.1 per wrong try.
KEYWORDS: simple functions and their canonical form; Lebesgue integral of a simple function; characteristic functions; finite additivity of a measure; disjoint sets, simple function, Lebesgue integral, finite additivity, disjoint sets, measure, faulty proof, first wrong step, characteristic function

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
