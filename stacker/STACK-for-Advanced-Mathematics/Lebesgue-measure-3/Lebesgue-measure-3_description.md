GOAL: Decide whether a subset E of R^n has empty interior exactly when its outer measure is zero, and complete the argument that only one direction holds.
DESCRIPTION: The statement is: int(E) = ∅ if and only if μ*(E) = 0. The student clicks True or False. Clicking False reveals a sentence with three blanks. "If μ*(E) = 0 then [`ans1`], so int(E) is empty" takes an algebraic box prefilled with "m(E)=?", expecting m(E)=0. "But the converse is [`ans2`]" takes a dropdown, not true or true. "The set of points with irrational coordinates has infinite measure and [`ans3`]" takes a dropdown, empty or non-empty interior.
STRUCTURE: The buttons write into the hidden box `ans_yn1` through JavaScript, marked by `prtyn1`. The follow-up appears only after False is clicked and is marked by `prtA`.
RANDOMIZATION: Only the order of the dropdown options is shuffled.
ANSWER TESTS: `ans_yn1` must be true, which is what the False button stores. `ans1` must be algebraically equivalent to m(E)=0. Each dropdown must be its right option ("not true", "empty interior.").
FEEDBACK: No written feedback. `prtA` gives 1 when `ans1` is right and adds 1 for each later right dropdown. A wrong `ans1` ends the tree at 0. A worked solution is shown after the attempt: outer measure zero gives measure zero, so the interior is empty; the irrational points have empty interior and infinite measure, so the statement is false. Penalty 0.1.
KEYWORDS: outer measure; interior points; sets of measure zero; points with irrational coordinates; converse of an implication, outer measure, interior, empty interior, measure zero, irrational coordinates, counterexample, converse, true or false

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
