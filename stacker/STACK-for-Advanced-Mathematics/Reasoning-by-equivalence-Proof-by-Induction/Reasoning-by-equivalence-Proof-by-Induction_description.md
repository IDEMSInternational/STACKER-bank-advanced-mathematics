GOAL: The student completes an induction proof that the sum of (k−1)k for k = 1 to n equals (n−1)n(n+1)/3.
DESCRIPTION: The proof is laid out with blanks. Base case: the value of (1−1)·1 and of (1−1)·1·(1+1)/3 (both 0), typed as algebraic answers. Inductive step: the sum is split into the sum up to n plus the next term (typed, with the syntax hint "sum((k-1)*k,k,1,n)+?"), then a line-by-line chain of equalities in an equivalence-reasoning box, prefilled with the first line (n−1)n(n+1)/3 + n(n+1) and expected to end at n(n+1)(n+2)/3. Four boxes.
STRUCTURE: Four boxes in one proof, shown together, each marked by its own tree; none depends on another's answer.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: Boxes 1 and 2: 0 by algebraic equivalence. Box 3: compared by algebraic equivalence with the model answer, which is stored as a quoted string "sum((k-1)*k,k,1,n)+n*(n-1)". Box 4: STACK's EquivFirst test against the chain (n−1)n(n+1)/3 + n(n+1) = ((n−1)n(n+1) + 3n(n+1))/3 = n(n+1)(n+2)/3; the first line must match.
FEEDBACK: Right or wrong only, no messages. No worked solution.
KEYWORDS: mathematical induction, base case, sigma notation, adding the next term, factorising polynomials, induction, sum, summation, closed form, base case, inductive step, reasoning by equivalence

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
