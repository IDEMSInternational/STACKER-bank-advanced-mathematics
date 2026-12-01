GOAL: The student writes "every real number is either positive or non-positive" with a quantifier and a logical connective, negates it with De Morgan's law, and picks the true statement.
DESCRIPTION: Part 1: P is "[quantifier] x ∈ R [formula]", with a ∃/∀ dropdown and a typed logical formula in x (key x<=0 or x>=0). Part 2: ¬P is "[quantifier] x ∈ R, [formula]", a dropdown and a typed formula (key x>0 and x<0). Part 3: a dropdown asks which of P and ¬P is correct.
STRUCTURE: Three parts shown together, each with its own tree; in parts 1 and 2 the quantifier is checked first and the formula only if it is right.
RANDOMIZATION: None: the values are fixed. Only the dropdown option order is shuffled.
ANSWER TESTS: Part 1: ∀ (half), then the formula against x<=0 or x>=0 (half). Part 2: ∃ (half), then the formula against x>0 and x<0 (half). Part 3: P. The quantifier nodes use STACK's PropLogic test on the dropdown strings; the formula nodes use the default algebraic equivalence.
FEEDBACK: No written feedback messages. A worked solution writes ∀x ∈ R, (x ≥ 0 ∨ x ≤ 0), negates it through De Morgan to ∃x ∈ R, (x < 0) ∧ (x > 0), and states that P is true.
KEYWORDS: universal and existential quantifiers, logical or and and, De Morgan laws, negating inequalities, quantifiers, disjunction, conjunction, De Morgan, negation, real numbers, positive, logic

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
