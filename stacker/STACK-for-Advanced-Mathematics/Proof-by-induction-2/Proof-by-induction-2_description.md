GOAL: The student completes the blanks of an induction proof that 2^n < (n+2)! for all integers n >= 0.
DESCRIPTION: The student is given a proof template with eight blanks. In the base case they enter the value of 2^0 (1) and of (0+2)! (2), then choose whether P(0) is true. In the induction step they write (k+3)! as (k+3)*(k+2)!; write 2^(k+1) as 2*2^k and bound it above by (k+3)*(k+2)!; type the inequality that follows; and choose whether P(k+1) is true. Six boxes take algebraic expressions (one of them an inequality) and two are true/false choices. Syntax hints in the boxes show the expected shape, for example "(?)*(?)!" and "? < ?".
STRUCTURE: All blanks are shown together and each PRT marks its own blanks: `prt1` marks `ans1` and `ans2`, `prt3` marks `ans3`, `prt4` marks `ans4`, `prt4a` marks `ans5` and `ans5a`, `prt4b` marks `ans5b`, `prt5` marks `ans6`. No blank is marked from another blank's answer.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: All blanks use algebraic equivalence with the teacher's answer: `ans1` 1; `ans2` 2; `ans3` true; `ans4` (k+3)*(k+2)!; `ans5` 2*(2^k); `ans5a` (k+3)*(k+2)!; `ans5b` the inequality 2^(k+1) < (k+2)!; `ans6` true.
FEEDBACK: No mistake gets its own feedback text. `prt1` gives 0.5 for `ans1` and only then checks `ans2` for the other 0.5; if `ans1` is wrong it stops at 0. `prt4a` works the same way for `ans5` and `ans5a`. Every other PRT gives 1 or 0. A worked solution in the general feedback runs through the whole proof.
KEYWORDS: mathematical induction; factorials; powers of 2; chaining inequalities, induction, factorial, powers of two, inequality, base case, inductive step, proof

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
