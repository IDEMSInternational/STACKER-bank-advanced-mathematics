GOAL: The student completes a proof that A ⊆ B if and only if A ∩ B = A, and then analyses how the proof is built.
DESCRIPTION: The proof has steps a to h with ten dropdown blanks: membership and subset symbols (from ∈, ∉, ⊂, ⊄, ⊆, ⊇) and, once, the set A⋂B (against A⋃B and B⊆A). Comprehension questions follow: the type of proof; how many parts it has ("2 parts") and which steps form each part ("a, b, c, d" and "e, f, g"), all as dropdowns; checkboxes of the steps that justify A ∩ B = A ⇒ A ⊆ B (e, f, g), A ⊆ B ⇒ A ⊆ A ∩ B (a, d) and A ⊆ B ⇒ A ∩ B ⊆ A (a, b, c); and true/false for "A ∩ B = A ⇔ (A ∩ B ⊂ A) ∧ (A ∩ B ⊃ A)".
STRUCTURE: All inputs are shown together, in 14 PRTs: `prt1` and `prt3` mark two dropdowns each, `prt5` three, and the rest one each. The PRTs are weighted: most count 0.5, `prt1` and `prt3` 1, and `prt5` 1.5.
RANDOMIZATION: Only the order of the options in the dropdowns is shuffled. The checkbox options are in a fixed order.
ANSWER TESTS: Each dropdown is compared with the first of its correct options in the shuffled list (`mcq_correct(...)[1]`); each checkbox must be exactly its set of true options; the true/false question expects true.
FEEDBACK: Grouped PRTs share their mark among their blanks (0.5 + 0.5; 0.3 + 0.3 + 0.4), each awarded independently. The others give 1 or 0. No mistake gets its own feedback text. The general feedback is a worked solution with the comprehension answers.
KEYWORDS: subsets, intersection, element membership, set equality as two inclusions, biconditional proof, subset, intersection, set equality, membership, if and only if, biconditional, proof structure, proof comprehension

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
