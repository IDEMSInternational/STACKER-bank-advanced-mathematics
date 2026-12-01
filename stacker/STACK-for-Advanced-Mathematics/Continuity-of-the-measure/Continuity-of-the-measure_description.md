GOAL: The student checks a proof of continuity of a measure from below and from above and finds the first flawed step, here step 5.
DESCRIPTION: The statement: for a measure space, an increasing sequence E_n has μ(∪E_n) = lim μ(E_n), and a decreasing sequence with μ(E_1) < ∞ has μ(∩E_n) = lim μ(E_n). A 13-step proof follows, with F_1 = E_1 and F_n = E_n ∩ E_{n−1}^c. Step 5 replaces Σ μ(F_j) by Σ μ(E_j). The student types 0 if the proof is correct, otherwise the number of the first flawed step (string box), then adds a short note in a text area that is not marked.
STRUCTURE: One marked part (`prt1`) and one unmarked note box.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: The string "5".
FEEDBACK: The right answer gets a message that starts "Incorrect." and explains that F_n ≠ E_n, giving the correct line μ(∪E_n) = lim μ(∪_{j≤n} E_j) = lim μ(E_n). A wrong answer gets only the text of step 6 repeated. Penalty 0.1. No worked solution.
KEYWORDS: measure spaces; countable additivity; disjointification of an increasing sequence; partial sums and limits; set differences and complements; De Morgan laws; finite measure for subtraction, continuity of measure, continuity from below, continuity from above, monotone sequence of sets, countable additivity, disjoint sets, find the error, flawed proof, measure theory

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
