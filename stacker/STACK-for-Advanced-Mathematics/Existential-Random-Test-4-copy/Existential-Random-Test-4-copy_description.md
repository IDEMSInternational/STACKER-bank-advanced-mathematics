GOAL: The student evaluates the predicate "x > 1 implies x^2 > x" at x = 1 and x = -3, then decides whether some real number satisfies it.
DESCRIPTION: A copy of Existential-Quantifier-4, written as one paragraph. Q(x) is "x > 1 => x^2 > x". In three true/false boxes the student gives the truth value at x = 1, at x = -3, and of "there exists x with Q(x)" over the reals.
STRUCTURE: One tree, `prt1`, checks the three boxes in turn: x = 1, then x = -3, then the existential statement. A later box is checked only when the earlier ones are right.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: The keys are Q(1) false, Q(-3) true, and the existential statement true.
FEEDBACK: The x = 1 box earns 0.25, the x = -3 box 0.25, the existential statement 0.5; a wrong x = 1 answer ends the marking at 0. Penalty 0.1. The worked solution says an implication is false when its conclusion is false.
KEYWORDS: truth value of an implication evaluated at a point; existential quantifier over the reals, existential quantifier, implication, conditional statement, truth value, predicate, real numbers, there exists, copy

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
