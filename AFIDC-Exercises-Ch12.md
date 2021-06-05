**Exercise 12.1 (Objects in a Basement)**

Let T_1, T_2, ... be a sequence of positive random variables, and let N_1, N_2, ... be a sequence of random variables taking values among the natural numbers. Define X(t) = Sum[j=1...∞, N_j I{t ≥ T_j}], t ∈ R. Draw some sample paths of (X(t), t ∈ R). Assume that at time zero a basement is empty and that N_j denotes the number of objects in the j-th box, which is brought down to the basement at time T_j. Explain why you can think of X(t) as the number of objects in the basement at time t.

X(t) explanation: I{t >= T_j} is the indicator function that evaluates to 1 or 0 depending on the truth of its expression.  So each N_j contributes to X(t) only if t >= its corresponding T_j.

Draw some sample paths of X(t): A sample path is a function x(t) where the outcome in the probability space is held constant, but t covers the domain.  Such functions will look like randomly increasing flat steps, as further N_j's contribute when t surpasses each of their corresponding T_j's.