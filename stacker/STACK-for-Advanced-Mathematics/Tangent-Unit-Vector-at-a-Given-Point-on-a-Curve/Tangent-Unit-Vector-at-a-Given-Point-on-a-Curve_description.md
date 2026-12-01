GOAL: The student finds the unit tangent vector of a space curve at a given parameter value.
DESCRIPTION: The student is given r(t) = a t^3 i + b t j + c t log(t) k with integer coefficients and a value t = t0. They type the unit tangent vector T(t0) = r'(t0)/|r'(t0)| as one algebraic expression in i, j, k. One box.
STRUCTURE: A single part marked by `prt1`.
RANDOMIZATION: `tt` is an integer from 1 to 5 (not 0, because of log(t)); `aa` and `cc` are nonzero integers from -4 to 4; `bb` is a nonzero integer from -6 to 6.
ANSWER TESTS: The answer `ta` is (3 aa tt^2 i + bb j + cc (log(tt)+1) k) divided by the square root of the sum of the squared components, evaluated at `tt`; any algebraically equivalent expression is accepted.
FEEDBACK: No mistake-specific feedback: right gets 1, anything else 0. The worked solution defines T = v/|v|, computes v(t) = r'(t), its magnitude, the general T(t), and then T at the given t.
KEYWORDS: vector-valued functions, derivative of a curve, product rule, derivative of log, vector magnitude, unit tangent vector, unit tangent vector, space curve, velocity, derivative, magnitude, normalise, vector function, i j k, logarithm

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
