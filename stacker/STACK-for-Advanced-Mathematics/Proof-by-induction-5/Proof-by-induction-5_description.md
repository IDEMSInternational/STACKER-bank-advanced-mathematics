GOAL: The student completes an induction proof that the sum of k^2 for k = 1 to n equals n(n+1)(2n+1)/6.
DESCRIPTION: The student fills six blanks. In the base case they enter the left side and the right side at n = 1 (both 1) and choose whether P(1) is true. In the induction step they enter the added term (n+1)^2 and then, in an equivalence-reasoning box, a chain from the hypothesis plus that term to (n+1)(n+2)(2(n+1)+1)/6. Finally they choose whether P(n+1) is true. The chain box's syntax hint lays out five lines with gaps, for example "(n+1)*(?*n^2+?*n+6)/6".
STRUCTURE: All blanks are shown together. `prt1`, `prt2`, `prt3` and `prt5` each mark one blank. `prt4` marks the added term `ans4` and the chain `ans5` together, each on its own.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `ans1` and `ans2`: 1, any equivalent form. `ans3` and `ans6`: true. `ans4`: (n+1)^2, any equivalent form. `ans5`: the Equiv answer test against the teacher's five-line chain n(n+1)(2n+1)/6 + (n+1)^2, (n+1)(n(2n+1)/6 + (n+1)), (n+1)(2n^2+7n+6)/6, (n+1)(n+2)(2n+3)/6, (n+1)(n+2)(2(n+1)+1)/6.
FEEDBACK: `prt4` gives 0.3 for the right added term and, independently, 0.7 for a valid chain. The other PRTs give 1 or 0. No mistake gets its own feedback text. The general feedback is a worked solution showing the full chain.
KEYWORDS: mathematical induction; sigma notation; sum of squares; factorising polynomials, induction, sum of squares, summation, sigma notation, closed form, base case, inductive step

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
