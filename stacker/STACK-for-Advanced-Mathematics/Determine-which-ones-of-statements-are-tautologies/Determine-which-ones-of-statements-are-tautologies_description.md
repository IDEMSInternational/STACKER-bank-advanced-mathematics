GOAL: The student picks out which of three compound propositions in p, q, r are tautologies.
DESCRIPTION: Three formulas are shown as checkbox options, plus "None of the above". The student ticks every tautology, or "None of the above". A hint suggests a truth table. The pool has ten formulas, such as (p implies q) or (p implies not q), (p and q) implies (p or q), ((p implies q) and (q implies r)) implies (p implies r), not p and not q, p or (q and r).
STRUCTURE: One part, one checkbox, one tree (`prt1`).
RANDOMIZATION: `choices` takes three of the ten formulas in `all_choices` at random, sorted by index, then adds a "None of the above" option meant to be correct when none of the three is a tautology. Four of the ten are tautologies; formulas 3 and 10 are the same, (p or q) and (p or r), so both can be drawn together.
ANSWER TESTS: Full marks only if the ticked set equals the set of tautologies drawn; 0 otherwise.
FEEDBACK: Only right or wrong; penalty 0.1. The worked solution shows, for each drawn formula, a full truth table with intermediate columns (built by `ex_truth_table`), then a sentence naming which ones are tautologies.
KEYWORDS: tautologies, truth tables, conjunction, disjunction, negation, implication, tautology, truth table, propositional logic, implication, conjunction, disjunction, compound proposition

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
