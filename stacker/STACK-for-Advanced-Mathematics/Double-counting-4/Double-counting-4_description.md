GOAL: The student proves that the binomial coefficients of n add up to 2^n in two ways, then counts subsets of {1, ..., 6} with given properties.
DESCRIPTION: The proof part is the same as in Double-counting-2 and -3: type the binomial expansion of (x + y)^n, 2^n subsets, 2^n = (1+1)^n, the chain with 1^(n-k)*1^k in an equivalence-reasoning box, pick the subset sizes, type the last term binomial(n, n) and the full sum, pick what the sum counts. Applications on S = {1, 2, 3, 4, 5, 6}: type the number of all subsets (64), of subsets containing {2, 3, 5} (8), of subsets with at least one odd number (56) and with exactly one even number (24). Twelve boxes.
STRUCTURE: All boxes are shown together. `prt5` marks the last term and the full sum together; each other box has its own tree. Nothing is marked from an earlier answer.
RANDOMIZATION: None: the values are fixed (two dropdowns have their options shuffled).
ANSWER TESTS: Typed answers are compared by algebraic equivalence (so 2^6 is accepted for 64), the proof-1 chain by equivalence reasoning. The key for the binomial theorem is sum(binomial(n,k),k,0,n)*x^(n-k)*y^k, with the powers outside the sum. The counts 64, 8, 56, 24 are correct.
FEEDBACK: In `prt5` the last term and the full sum earn 0.5 each, independently. Other parts are all or nothing; penalty 0.1. A worked solution gives both proofs and explains each count (2^6, 2^3 for the free elements, 2^6 - 2^3 by complement, 3*2^3).
KEYWORDS: binomial theorem, binomial coefficients, number of subsets 2^n, combinatorial proof, complement counting, product rule, binomial theorem, combinatorial proof, double counting, subsets, power set, complement, counting

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
