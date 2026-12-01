GOAL: Judge two claims about subsets of [0,1]: whether an open set and its closure always have the same measure, and whether equal measures of interior and closure force a set to be measurable.
DESCRIPTION: Two true/false dropdowns. (a) If A is an open subset of [0,1], then m(A) = m(Ā). (b) If A ⊂ [0,1] satisfies m(int(A)) = m(Ā), then A is measurable.
STRUCTURE: Two independent parts shown together, each with its own tree (`prt1`, `prt2`).
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: (a) false and (b) true, each all or nothing.
FEEDBACK: No feedback beyond right or wrong. A worked solution is shown after the attempt. For (a) the counterexample is the complement of a fat (modified) Cantor set, whose measure is below 1 while its closure is [0,1]. For (b) the boundary has measure m(Ā) − m(int A) = 0, and A is the union of int(A) and a subset of a null set, so it is measurable. Penalty 0.1.
KEYWORDS: Lebesgue measure; open sets, closure, interior and boundary; fat Cantor sets; null sets and measurability, Lebesgue measure, closure, interior, boundary, open set, Cantor set, measurable, true or false

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
