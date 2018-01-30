# _**Factorial Function**_

```cpp
unsigned int factorial (unsigned int n){
        unsigned int final;
        if(n == 0 || n == 1){
        final = 1;
        }
        else{
        final = n * (factorial(n-1));
        } 
        return final;
}
```
Let n represent the value we are finding the factorial for.

Let T(n) represent the number of operations needed to find the n! using the code.

There are 6 operations in the function for a call.

T(n) = 6 + No. of operations needed to find (n-1)!

T(n) = 6+ T(n-1)

T(n) = 6 + 6 + T(n-2)

T(n) = 6 + 6 + 6 + T(n-3)

T(n) = 6 + 6 . . . + 6 + T(1)
	
T(n) = 6(n-1) + 3
	
T(n) = 6n - 3 

Therefore,

T(n) = 6n – 3

Thus, the dominating term is 6n.

**Therefore, T(n) is O(n).**

# _**Power Function**_

```cpp
double power (double base, unsigned int n){
        double final;
        if(n == 1){
        final = base;
        }
        else if(n == 0){
        final = 1;
        }
        else{
        final = base * power(base,n-1);
        }
        return final;
}
```
Let n represent the value of the power.

Let T(n) represent the number of operations needed to find the value of base power n.

There are 5 operations in the function for a call.

T(n) = 5 + No. of operations needed to find (n-1)

T(n) = 5+ T(n-1)

T(n) = 5 + 5 + T(n-2)

T(n) = 5 + 5 + 5 + T(n-3)

T(n) = 5 + 5 . . . + 5 + T(1)

T(n) = 5(n-1) + 3

T(n) = 5n - 2 

Therefore,

T(n) = 5n – 2

Thus, the dominating term is 5n.

**Therefore, T(n) is O(n).**