GOAL: The student negates "if x>2 then x^2>4" for real x as "x>2 and x^2<=4" and decides whether the statement and its negation are true.
DESCRIPTION: The student is given, for real x, "If x>2, then x^2>4". They pick its negation from a dropdown of four "... and ..." sentences combining x>2 or x<=2 with x^2>4 or x^2<=4, then choose true or false for the statement and for its negation. Three boxes: one dropdown and two true/false dropdowns.
STRUCTURE: Two marked parts shown together. `prt1` (weight 2) marks the negation in `ans1`. `prt2` (weight 2) marks `ans2` then `ans3`; `ans3` is only checked when `ans2` is right.
RANDOMIZATION: Only the order of the four dropdown options in `ta1` is shuffled; the statement and the answers are fixed.
ANSWER TESTS: `ans1`: "x>2 and x^2<=4." `ans2`: true. `ans3`: false. Exact match of the chosen option.
FEEDBACK: No mistake-specific feedback. `prt2` gives 0.5 for the statement's truth value plus 0.5 for the negation's; a wrong first value gives 0 and ends the marking. The worked solution recalls the negation of an implication and states the negation and both truth values, but writes the negation with the wrong inequality.
KEYWORDS: implication, negation of a conditional, conjunction, negating an inequality, truth value, negation, implication, conjunction, inequality, square, real numbers, truth value, logic

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
