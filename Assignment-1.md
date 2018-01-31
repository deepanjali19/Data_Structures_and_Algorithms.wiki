## Solve function
```cpp
Fraction Polynomial::solve(const Fraction& x) const{
	Fraction rc;
	auto it=poly_.begin();
	while(it!=poly_.end()){
		Term t=*it;
		//find x^exp
		Fraction curr(1,1);
		for(int i=0;i<t.exponent_;i++){
			curr=curr*x;
		}
		rc+=t.coefficient_*curr;
		it++;
	}
	return rc;
}
```

Let n represent the value of the biggest exponent.

Let T(n) represent the number of operations needed to find the fraction for n.

In the solve function, we perform 3 operations exactly 1 time.

There are 4 operations performed n times, i.e., in the for loop which is 4n.

There are 7 + 4n operations performed n+1 times, i.e., all operations inside the while loop.

Therefore,

T(n) = (n + 1)*(4n + 7) + 3
     = 4n<sup>2</sup> + 4n + 7n + 7 + 3
     = 4n<sup>2</sup> + 11n + 10

Hence, the dominating term is 4n<sup>2</sup>.

Therefore, **T(n) is O(n<sup>2</sup>)**.

_**Bonus: Code for solve() updated in poly.cpp**_
