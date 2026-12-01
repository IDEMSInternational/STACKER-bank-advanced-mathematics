GOAL: (the authors' description, for now) Given a statement involving a type P implies Q, fill in the blanks in its proof and answer the comprehension questions.
Source: advanced-mathematics/top/STACK-for-Advanced-Mathematics/Proof-by-contrapositions-with-comprehensions.xml (not stated)

DESCRIPTION: 10 parts: (1) one dropdown box; (2) one boolean box; (3) one dropdown box; (4) one equiv box; (5) one algebraic box; (6) one boolean box; (7) one dropdown box; (8) one algebraic box; (9) one algebraic box; (10) one algebraic box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3) 
(4) 
(5) 
(6) 
(7) 
(8) 
(9) 
(10) 

RANDOMIZATION: - ta1: random_permutation([["y>x", true],["x>y", false],["y >= x", false]])
- ta2: random_permutation([["y - x > 0", true],["y - x<0", false],["y - x <= 0", false]])
- ta6: random_permutation([["Direct proof", false],["Proof by contraposition", true],["Proofs by contradiction", false]])

ANSWER TESTS: Part 1: dropdown answer box; counts as right: the right option
Part 2: boolean answer box; counts as right: the right option
Part 3: dropdown answer box; counts as right: the right option
Part 4: equiv answer box; counts as right: any equivalent form; right answer [y*x^2+y^3-x^3-x*y^2 > 0,y^3+y*x^2>x^3+x*y^2]
Part 5: algebraic answer box; counts as right: any equivalent form; right answer y^3 + y*x^2 > x^3 + x*y^2
Part 6: boolean answer box; counts as right: the right option
Part 7: dropdown answer box; counts as right: the right option
Part 8: algebraic answer box; counts as right: any equivalent form; right answer y > x
Part 9: algebraic answer box; counts as right: any equivalent form; right answer y^3 + yx^2 > x^3 + xy^2
Part 10: algebraic answer box; counts as right: any equivalent form; right answer y^3 + yx^2 <= x^3 + xy^2

FEEDBACK: Part 5: mistake `ans5 = false`, scores 0.5
Marking: penalty 0.1; partial credit for named mistakes
Solution and hints: worked solution shown after the attempt
