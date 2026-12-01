GOAL: The student evaluates the predicate "x > 1 implies x/(x^2+1) < 1/3" at x = 2 and x = 3, then decides whether some real number satisfies it.
DESCRIPTION: Q(x) is "x > 1 => x/(x^2+1) < 1/3". In three true/false boxes the student gives the truth value "of the quantification when x = 2" (meaning Q(2)), the same for x = 3, and the truth value of "there exists x with Q(x)" over the reals.
STRUCTURE: One tree, `prt1`, checks the three boxes in turn: x = 2, then x = 3, then the existential statement.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: Q(2) false (2/5 > 1/3 with x > 1), Q(3) true (3/10 < 1/3), the existential statement true. The keys are correct.
FEEDBACK: A right x = 2 answer earns the full mark; the x = 3 box and the existential statement add 0, whatever is entered. A wrong x = 2 answer ends the marking at 0. Penalty 0.1. A worked solution computes 2/5 and 3/10.
KEYWORDS: truth value of an implication; evaluating a rational expression; comparing fractions; existential quantifier over the reals, existential quantifier, implication, conditional statement, truth value, rational function, inequality, there exists

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
