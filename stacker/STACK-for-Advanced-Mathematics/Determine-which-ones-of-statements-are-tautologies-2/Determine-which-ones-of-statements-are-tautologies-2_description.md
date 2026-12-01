GOAL: The student selects the tautologies among three randomly chosen compound propositions in p, q and r.
DESCRIPTION: Three formulas written in words (for example "(p implies q) or (p implies not(q))", "(p and q) implies (p or q)", "p or (q and r)") are shown as checkbox options with "None of the above". The student ticks every tautology, or "None of the above". A hint suggests a truth table.
STRUCTURE: One part, one checkbox, one tree (`prt1`).
RANDOMIZATION: `choices` takes three of the nine formulas in `all_choices` at random (four tautologies, five not), then adds "None of the above", flagged correct when none of the three is a tautology.
ANSWER TESTS: Full marks only if the ticked set equals the keyed set (the drawn tautologies, or "None of the above"); 0 otherwise.
FEEDBACK: Only right or wrong; penalty 0.1. The worked solution shows the truth table of each drawn formula and lists the tautologies.
KEYWORDS: tautologies, truth tables, conjunction, disjunction, negation, implication, tautology, truth table, propositional logic, implication, compound proposition, logic

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
