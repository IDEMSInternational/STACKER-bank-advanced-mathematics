GOAL: The student writes "sin(x)=x has exactly one real solution" with a quantifier and then writes its negation.
DESCRIPTION: The statement P is "the equation sin(x)=x has one and only one solution on R". Part 1: the student picks a quantifier from a dropdown ("exists !", "exists", "forall") in front of "x in R," and types the condition as an algebraic expression. Part 2: the same layout for the negation of P. Four boxes: two dropdowns and two algebraic boxes.
STRUCTURE: Two parts shown together. `prt1` checks the quantifier `ans1u` first and only then the condition `ans1`; a wrong quantifier ends the marking with 0. `prt2` checks the quantifier `ans2e`; its second node on `ans2` adds nothing either way.
RANDOMIZATION: Only the order of the dropdown options in `ta1u` and `ta2e` is shuffled; everything else is fixed.
ANSWER TESTS: Part 1: quantifier "exists !" and condition sin(x) = x, by algebraic equivalence (equivalent forms of the equation appear to be accepted). Part 2: keyed quantifier "forall" and keyed condition sin(x) # x (not equal), but only the quantifier is actually marked.
FEEDBACK: No feedback text. `prt1`: 0.5 for the right quantifier plus 0.5 for the right equation; 0 for a wrong quantifier whatever the equation. `prt2`: 1 for "forall", 0 otherwise, the inequation never counts. The worked solution writes P with the unique-existence quantifier and claims the negation is "for all x in R, sin(x) is not x".
KEYWORDS: existential, universal and unique-existence quantifiers, negating quantified statements, equations and inequations, quantifier, exists unique, for all, negation, sine, equation, unique solution, predicate logic

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
