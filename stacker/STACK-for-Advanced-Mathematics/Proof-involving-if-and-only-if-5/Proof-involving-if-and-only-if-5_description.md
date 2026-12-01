GOAL: The student completes a proof that f(A ∩ B) = f(A) ∩ f(B) for all subsets A, B of X if and only if f is injective.
DESCRIPTION: The student fills 13 blanks in a written proof, each from a dropdown. In the forward direction, with A = {x1} and B = {x2} where f(x1) = f(x2), they pick the symbol "∈" (from ∈, ∉, ⊂, ⊄, ⊆, ⊇) three times, then "x = x1 and x = x2", "x1 = x2" and "injective". In the backward direction they show both inclusions: y "∈ f(A⋂B)", there is "x ∈ A⋂B with f(x) = y", so "y ∈ f(A) ⋂ f(B)"; and for the reverse inclusion, "x1 ∈ A with f(x1)=y", "x2 ∈ B with f(x2)=y", then by injectivity "x1 = x2" and so "x1 ∈ B".
STRUCTURE: All dropdowns are shown together, grouped into seven PRTs by sentence: `prt2` marks four blanks, `prt4`, `prt6` and `prt7` two each, and `prt1`, `prt3` and `prt5` one each. No blank is marked from another one.
RANDOMIZATION: Only the order of the options in each dropdown is shuffled (`random_permutation`).
ANSWER TESTS: Each dropdown is compared with its single correct option (`mcq_correct`).
FEEDBACK: The grouped PRTs share the mark among their blanks: `prt2` gives 0.3, 0.2, 0.2 and 0.3, and `prt4`, `prt6` and `prt7` give 0.5 and 0.5, each awarded independently. The single-blank PRTs give 1 or 0. No mistake gets its own feedback text. The general feedback repeats the proof with every blank filled in.
KEYWORDS: image of a set under a function, injective functions, intersection of sets, proving set equality by double inclusion, biconditional proof, injective, one-to-one, image, intersection, function, if and only if, biconditional, set inclusion, proof

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
