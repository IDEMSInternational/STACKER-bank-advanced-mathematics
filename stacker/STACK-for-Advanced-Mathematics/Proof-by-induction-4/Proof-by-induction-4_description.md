GOAL: The student completes an induction proof that the sum of (k-1)k for k = 1 to n equals (n-1)n(n+1)/3.
DESCRIPTION: The student fills six blanks. In the base case they enter the left side and the right side at n = 1 (both 0) and choose whether P(1) is true. In the induction step they enter the term added for k = n+1, n(n+1), and then, in an equivalence-reasoning box, a chain of lines from the hypothesis plus that term to n(n+1)(n+2)/3. Finally they choose whether P(n+1) is true. The chain box has the syntax hint "[?/3+?,=(?+3*?)/3,=n*(?)*(?)/3]".
STRUCTURE: All blanks are shown together. `prt1`, `prt2`, `prt3` and `prt5` each mark one blank. `prt4` marks the added term `ans4` and the chain `ans5` together, each on its own.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `ans1` and `ans2`: 0, any equivalent form. `ans3` and `ans6`: true. `ans4`: n(n+1) (the teacher's answer is the sum evaluated at k = n+1), any equivalent form. `ans5`: the Equiv answer test against the teacher's chain (n-1)n(n+1)/3 + n(n+1) = ((n-1)n(n+1) + 3n(n+1))/3 = n(n+1)(n+2)/3, which checks the student's lines step by step.
FEEDBACK: `prt4` gives 0.3 for the right added term and, whether that is right or not, 0.7 more for a valid chain. The other PRTs give 1 or 0. No mistake gets its own feedback text. The general feedback repeats the proof with every blank filled in, as a worked solution.
KEYWORDS: mathematical induction; sigma notation; adding the next term; factorising polynomials, induction, summation, sigma notation, closed form, series, base case, inductive step, factorise

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
