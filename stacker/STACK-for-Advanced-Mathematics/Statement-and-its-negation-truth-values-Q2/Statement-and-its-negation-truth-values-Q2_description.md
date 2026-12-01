GOAL: The student negates "whenever n is odd, so is n^3" for natural n as "n odd and n^3 even" and decides whether the statement and its negation are true.
DESCRIPTION: The student is given, for n in the naturals, "Whenever n is odd, so is n^3". They pick its negation from a dropdown of four sentences about the parity of n and n^3, then choose true or false for the statement and for its negation. Three boxes: one dropdown and two true/false dropdowns.
STRUCTURE: Two marked parts shown together. `prt1` (weight 2) marks the negation in `ans1`. `prt2` (weight 2) marks `ans2` then `ans3`; `ans3` is only checked when `ans2` is right.
RANDOMIZATION: Only the order of the four dropdown options in `ta1` is shuffled; the statement and the answers are fixed.
ANSWER TESTS: `ans1`: "n is odd and n^3 is even." `ans2`: true. `ans3`: false. Exact match of the chosen option.
FEEDBACK: No mistake-specific feedback. `prt2` gives 0.5 for the statement's truth value plus 0.5 for the negation's; a wrong first value gives 0 and ends the marking. The worked solution recalls the form of the negation of an implication and gives the negation with both truth values.
KEYWORDS: implication, negation of a conditional, conjunction, parity of integers, truth value, negation, implication, conjunction, odd, even, cube, parity, natural numbers, truth value, logic

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
