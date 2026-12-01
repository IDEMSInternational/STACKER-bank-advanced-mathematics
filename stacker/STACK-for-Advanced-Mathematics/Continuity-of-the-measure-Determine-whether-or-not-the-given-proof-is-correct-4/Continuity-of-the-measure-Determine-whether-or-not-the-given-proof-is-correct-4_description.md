GOAL: The student checks a proof of continuity of a measure and finds the first flawed step, here step 12, which writes a set difference with a union instead of an intersection.
DESCRIPTION: The same statement and 13-step proof as the other continuity questions, with F_n = E_n \ (E_1 ∪ … ∪ E_{n−1}). Step 12 writes E_1 \ E_n = E_1 ∪ E_n^c and carries the union through De Morgan. The student types 0 if the proof is correct, otherwise the number of the first flawed step (string box), and adds an unmarked note.
STRUCTURE: One marked part (`prt1`) and one unmarked note box.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: The string "12".
FEEDBACK: The right answer is told "Incorrect. This is an incorrect application of an operation on sets." Every wrong answer is told "This is an incorrect application of an operation on sets.", which hints at the kind of error before a retry. Penalty 0.1. No worked solution.
KEYWORDS: measure spaces; countable additivity; disjointification of an increasing sequence; set difference as intersection with a complement; De Morgan laws; limits of measures, continuity of measure, continuity from above, set difference, complement, De Morgan, union versus intersection, find the error, flawed proof, measure theory

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
