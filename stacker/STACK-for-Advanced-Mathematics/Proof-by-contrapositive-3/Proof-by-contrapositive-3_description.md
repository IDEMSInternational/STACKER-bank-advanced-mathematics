GOAL: The student proves by contraposition that n is even whenever a·n^2 is even (a odd), then answers questions on the proof.
DESCRIPTION: The statement shows, for example, "if 5n^2 is even then n is even". The student picks "odd" for the assumption on n and "∃" for n = 2k1 + 1 (dropdowns); writes the chain = a(2k1+1)^2, = expanded, = 2*(...)+1 (equivalence box); types k2 (algebraic) and picks "∈" (dropdown); picks the form 2*k2+1 and "odd" (dropdowns). Comprehension: whether the statement is ∀n, P(n) ⇒ Q(n) (true/false); every integer even or odd and not both (true/false); type of proof, hypothesis, where it is used, the definition used and the steps that use it (dropdowns).
STRUCTURE: Fourteen inputs shown together. `prt4` marks `ans4` and `ans5`; `prt5` marks `ans6` and `ans7`, half each; the others have one tree each.
RANDOMIZATION: `a` is drawn from the odd numbers 3 to 31; dropdown options are shuffled.
ANSWER TESTS: `ans3`: the chain a*(2*k1+1)^2, its expansion, 2*q+1 by the equivalence test; `ans4`: q = 2a*k1^2 + 2a*k1 + (a-1)/2, any equivalent form; dropdowns: "odd", "∃", "∈", "2*k_{2}+1", "odd", "Proof by contraposition", "Assume that n is odd", "1", the definition of an odd integer, and "2, 3 and 5" for `ans14`; `ans8`, `ans9`: true.
FEEDBACK: No specific feedback, only right or wrong. Penalty 0.1. The worked solution gives the proof and the comprehension answers, but answers the last question with "2, 3, 4".
KEYWORDS: even and odd integers; contrapositive; existential quantifier; expanding squares; definition of an odd integer, contrapositive, contraposition, parity, odd, even, integer, square, definition, hypothesis

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
