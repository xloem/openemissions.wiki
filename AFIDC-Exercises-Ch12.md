https://www.afidc.ethz.ch/A_Foundation_in_Digital_Communication/Getting_the_Book.html

**Exercise 12.1 (Objects in a Basement)**

Let T_1, T_2, ... be a sequence of positive random variables, and let N_1, N_2, ... be a sequence of random variables taking values among the natural numbers. Define X(t) = Sum[j=1...∞, N_j I{t ≥ T_j}], t ∈ R. Draw some sample paths of (X(t), t ∈ R). Assume that at time zero a basement is empty and that N_j denotes the number of objects in the j-th box, which is brought down to the basement at time T_j. Explain why you can think of X(t) as the number of objects in the basement at time t.

Solution

X(t) explanation: I{t >= T_j} is the indicator function that evaluates to 1 or 0 depending on the truth of its expression.  So each N_j contributes to X(t) only if t >= its corresponding T_j.

Draw some sample paths of X(t): A sample path is a function x() where the outcome in the probability space is held constant, but t covers the domain.  Such functions will look like randomly increasing flat steps, as further N_j's contribute when t surpasses each of their corresponding T_j's.

Explain why you can think of X(t) as the number of objects in the basement at time t:   At time T_j, a box containing N_j items is brought into a basement.  The contribution of this box to the total count in the basement is represented by the use of the indicator function, such that N_j contributes to the sum only after T_j has passed.  The total number of items in a basement is the sum of the size of each group of items in it, so summing these N_j gives this total count of items.

**Exercise 12.2 (A Queue)**

Let S_1, S_2, ... be a sequence of positive random variables. A system is turned on at time zero. The first customer arrives at the system at time S_1 and the next at time S_1 + S_2. More generally, Customer η arrives Sη minutes after Customer (η − 1). The system serves one customer at a time. It takes the system one minute to serve each customer, and a customer leaves the system once it has been served. Let X(t) denote the number of customers in the system at time t. Express X(t) in terms of S_1, S_2, ... Is (X(t), t ∈ R) a stochastic process? If so, draw a few of its sample paths. Compute Pr[X(0.5) > 0]. Express your answer in terms of the distribution of S_1, S_2, ...

Solution

Express X(t) in terms of S_1, S_2, ...:

Each customer j arrives at time Sum[k=0...inf, S_k I{k <= j}]