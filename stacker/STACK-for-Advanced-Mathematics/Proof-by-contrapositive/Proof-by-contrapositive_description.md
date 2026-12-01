GOAL: The student completes a contrapositive proof that if 2^n - 1 is prime then n is prime, using the factorisation of x^n - 1.
DESCRIPTION: The student confirms the identity x^n - 1 = (x - 1)(x^(n-1) + ... + 1) (true/false), then, for n = ab with 1 < a, b < n, picks the factorisation of 2^n - 1 (dropdown), picks 2^a - 1 > 1 and a second inequality (dropdowns), says 2^n - 1 is "not prime" (dropdown) and the original implication is true (true/false). Comprehension: the type of proof, the hypothesis used and the formula used (dropdowns).
STRUCTURE: Nine inputs shown together. `prt3` marks `ans3` and `ans4`; `prt4` marks `ans5` and `ans6`, half each; the other trees mark one input each, some worth half a mark.
RANDOMIZATION: None: the values are fixed (dropdown options shuffled for `ta2` to `ta7`; `ta8` and `ta9` are in fixed order).
ANSWER TESTS: `ans1`: true; `ans2`: (2^a - 1)((2^a)^(b-1) + ... + 2^a + 1); `ans3`: 2^a-1 > 1; `ans4`: "(2^a - 1)((2^a)^(b-1) + ... + 2^a + 1) > 1"; `ans5`: "not prime"; `ans6`: true; `ans7`: "Proof by contraposition"; `ans8`: "n is a positive integer that is not a prime"; `ans9`: the identity for x^n - 1.
FEEDBACK: No specific feedback, only right or wrong. Penalty 0.1. The worked solution gives the full proof and states that the second factor is greater than 1.
KEYWORDS: prime and composite numbers; factorising x^n - 1; geometric sums; contrapositive, contrapositive, prime, Mersenne number, composite, factorisation, 2^n-1, geometric series, proof

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
