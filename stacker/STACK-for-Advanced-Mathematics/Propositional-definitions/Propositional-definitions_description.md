GOAL: (the authors' description, for now) Students are required to complete definitions relating to propositional operations.
Source: advanced-mathematics/top/STACK-for-Advanced-Mathematics/Propositional-definitions.xml (not stated)

DESCRIPTION: One part, with 5 dropdown boxes. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Single part (answer boxes: ans1, ans2, ans3, ans4, ans5)

RANDOMIZATION: - incorrect_ops_a: rand_selection([ ["true", false], ["false", false], ["indeterminable", false], ["both true and false", false], ["neither true nor false", false] ], 2)
- m_ans1: random_permutation(append( [["either true or false but not both", true]], [["either true or false", false]], incorrect_ops_a ))
- correct_ops_b_i: rand([[["if", true]], [["only if", true]]])
- incorrect_ops_b_i2: rand_selection([ ["if and only if", false], ["exactly when", false], ["depending on whether", false] ], 2)
- m_ans2: random_permutation(append( correct_ops_b_i, incorrect_ops_b_i1, incorrect_ops_b_i2 ))
- m_ans3: random_permutation([ ["true", true], ["false", false], ["indeterminable", false] ])
- incorrect_ops_c_i: rand_selection([ ["if", false], ["only if", false], ["depending on whether", false] ], 2)
- m_ans4: random_permutation(append( [["if and only if", true]], incorrect_ops_c_i ))
- m_ans5: random_permutation([ ["true", true], ["false", false], ["indeterminable", false] ])

ANSWER TESTS: Box ans1: dropdown answer box; counts as right: the right option
Box ans2: dropdown answer box; counts as right: the right option
Box ans3: dropdown answer box; counts as right: the right option
Box ans4: dropdown answer box; counts as right: the right option
Box ans5: dropdown answer box; counts as right: the right option

FEEDBACK: Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
