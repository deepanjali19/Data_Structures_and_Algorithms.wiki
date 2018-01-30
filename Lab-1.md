# Factorial Function

Let n represent the value we are finding the factorial for.

Let T(n) represent number of operations needed to find the n! using the code.

Number of times loop runs is n.

1 time operations – 3

* final = 1
* i = n
* return final

Operations running each time with loop – 3
* i > 0
* i--
* final *= i

Therefore, 

T(n) = 3n – 3

Thus the dominating term is 3n.

**Therefore, T(n) is O(n).**

# Power Function

Let n represent the value of the power.

Let T(n) represent number of operations needed to find the value of base power n.

Number of times loop runs is n.

1 time operations – 4
* final = 1
* n > 0
* i = 0
* return final

Operations running each time with loop – 3
* i < n
* i++
* final *= base

Therefore, 

T(n) = 4n – 3

Thus the dominating term is 4n.

**Therefore, T(n) is O(n).**

# Fibonacci Function

Let n represent the value we are finding the Fibonacci value for.

Let T(n) represent number of operations needed to find the f(n) using the code.

Number of times loop runs is n.

1 time operations – 9
* n == 0
* ||
* n == 1
* return n
* f0 = 0
* f1 = 1
* unsigned int next
* int i = 1
* return next

Operations running each time with loop – 6
* i < n
* i++
* next = f0
* f0 + f1
* f0 = f1
* f1 = next

Therefore, 

T(n) = 9n – 6

Thus the dominating term is 9n.

**Therefore, T(n) is O(n).**