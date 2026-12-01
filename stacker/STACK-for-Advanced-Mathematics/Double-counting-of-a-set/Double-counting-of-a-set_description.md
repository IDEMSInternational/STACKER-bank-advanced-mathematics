GOAL: The student lists the power set of a small random set, counts the elements of the set and of its power set, and recognises the formula 2^n.
DESCRIPTION: A set X of a few numbers from 1 to 10 is shown. The student types the power set P(X) as a set of sets (the empty set is typed {}), says from a dropdown whether X is finite, types |X| and |P(X)|, types |P(X)| when |X| is a second given number from 6 to 9, and picks the general formula 2^n from three options (2^n, 2^n+1, n^2) by radio button. Six boxes.
STRUCTURE: All boxes are shown together; each has its own tree, and none is marked from another's answer.
RANDOMIZATION: Between 2 and 5 numbers are drawn from 1 to 10 with repeats allowed, and X is the set of them, so X has 1 to 5 elements. The second size `card` is one of 6, 7, 8, 9. Options are shuffled.
ANSWER TESTS: The power set is compared with STACK's PropLogic test against powerset(X). |X| and |P(X)| must be algebraically equivalent to the cardinality and to 2^|X| (so 2^3 is accepted for 8); the second count to 2^card. Dropdown and radio must match the right option.
FEEDBACK: Each part is all or nothing; penalty 0.1. No mistake is singled out. A worked solution gives P(X), |X|, |P(X)| and the formula for the drawn values.
KEYWORDS: sets, power set, cardinality, finite sets, the formula 2^n for the number of subsets, power set, subsets, cardinality, finite set, counting, 2^n

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
