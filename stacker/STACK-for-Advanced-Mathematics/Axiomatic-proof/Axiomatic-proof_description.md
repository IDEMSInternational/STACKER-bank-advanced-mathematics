GOAL: The student fills the gaps in an argument that the nested sets ∅, {∅}, {{∅}}, ..., built from the empty set with the singleton axiom, are all different sets.
DESCRIPTION: The axiom "for any set A, {A} is a set" is shown, with "∅ is a set" available. The student completes a gap-fill text. Dropdowns ask: what we have before the axiom (one set, and empty); whether the listed sets are all different; whether ∅ and {∅} are the same; the inequality already noted (∅ ≠ {∅}, shown as "{}≠{{}}"); what each set is (either empty or a singleton); and whether the element is a set. Algebraic boxes take sets typed in Maxima notation: the element of {∅} (`{}`), the only element of {∅} again, the only element of {{∅}} (`{{}}`), and the only element of {{{∅}}} (`{{{}}}`).
STRUCTURE: Ten blanks shown together, marked by seven trees worth 1 each. `prt2` marks two dropdowns together, `prt4` marks two set boxes, and `prt7` marks a set box with a dropdown. The others mark one blank each.
RANDOMIZATION: Only the order of the dropdown options is shuffled; the content is fixed.
ANSWER TESTS: Each dropdown must be the correct option. The set boxes are compared algebraically with {}, {} (as `set()`), {{}} and {{{}}}.
FEEDBACK: There are no messages. The general feedback writes out the whole completed argument.
KEYWORDS: axiomatic set theory, empty set, singleton sets, set elements, set equality, nested sets, set theory, axiom, empty set, singleton, nested sets, elements, set equality, proof

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
