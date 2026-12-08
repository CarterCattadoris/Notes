### Logical consequence

To show the statement is false:

Give (and show) a specific case that makes A true and B false. This specific case serves as a counterexample

Claim: If x and y are integers that x|y, then x <= y.
Claim is false: Let x=2 and y=-6
Claim is true: whenever A is true, B is also true.
- Suppose A is true
- Then show that B is also true

### Formatting:
- Explicitly specify the claim you're trying to prove.
- Label the start of the proof and indicate the method (direct, indirect, etc)
- Explicitly state any initial assumptions/constraints
- Explicitly state what you need to show, unwrapping the stopping condition as necessary 
- Fill in the gaps between steps 3 and 4 with heart of the proof
- Explicitly wrap up the proof. 

![[Pasted image 20250123111932.png]]


### Examples:

Claim: If x and y are even integers, then x+y is even.
Proof: (direct)
Suppose x and y are even integers
[NTS: x + y is even, which means there is some integer k such that x plus y  = 2k] 
Because x and y are even there exists integers a and b such that x=2a and y=2b
By algebra, x + y = 2a + 2b = 2(a+b)
Because a and b are integers, so is a + b.
Thus, there is an integer k (i.e a+b) such that x+y=2k.
Thus, x+y is even integers.

(scratch work):
*What we know*
x and y are both even integers
y is an even integer 
There exists integers a,b such that x=2a, y=2b
x + y = 2a + 2b
	 = 2(a + b)

*What we need*
x + y is even -> there exists an integer k that states x+y=2k


---

Claim: 
Let a,b,c, be integers. If a|b and b|c, then a|c
Proof: (Direct)
Suppose a|b and b|c.
[NTS: a|c, which means there is some integer d such that a * d = c]
Because a|b and b|c, there are integers f and n sich that a * f = b and b * = c
By algebra, 
	c = b * n
	= (a * f) * n (because b = a * f)
	= a (f * n)
Because f and n are integers, so is f * n. Thus, there is an integer d (namely f * n) such that a * d = c.
Thus, a|c

(scratch work):
*What we know*
a|b
b|c
There exists an integer f such that a * f = b
There exists an integer f such that b * n = b
c = b * n 
= (a * f) * n
= a * (f * n)

*What we need*
a|c -> there exists an integer d such that a * d = c.

---

Claim: Let n be an integer
If n is even, then 4/n^2 

Proof: (direct proof)

Suppose n is even. 
[Needs to show] 4/n^2 which means that there is an integer c such that 4c = n^2] 
Because n is even, there is an integer k such that n=2k. 
By algebra, n^2 = (2k)^2 = 4k^2
Because k is an integer, so is k^2
Therefore there is an int c (namely k^2)
Such that 4c = n^2
Thus, 4/^2

(scratch work):
*what we know*:
n is even
there ecists int k such that n=2k
n^2 = (2k)^2 = 4k^2


*what we need*:
4/n^2 
There exists int c 4c=n^2

---
Claim: Let m and p be integers. If m and p are both odd, then their product m · p is odd. 
Proof: (direct) 

Suppose that m and p are odd
[need to show: m*p is odd, which means there is an integer k such that m * p = 2k + 1]
Because m and p are odd, there are integers a and b such that
	m = 2a+1, p=2b+1
By algebra m * p = (2a + 1)(2b+1)
		= 4ab + 2b + 2a + 1
		= 2(2ab + b + a) + 1
Because a  nd b are integers, so is 2ab + b + a
Hence, there is an integer k (i.e 2ab+b+a) such that m * p = 2k+1
therefore, mp is odd
		
We have:
n and p are odd

We want:
m*p = 2k +1

---
An integer n is cordial provided there is an integers k such that n = 6k + 1
An integer n is glib provided there is an integer k such that n = 5k -1
The sum of any two integers is an integer
The product of any two integers is an integers

Let c and a be integers. If c is cordial and g is glib, then 5c and 6g is glib

Proof (direct)
Suppose c is cordial and g is glib
[NTS: 5c + 6g is glib, which means there is integer k such that 5c + 6g = 5k + 1
Because c is cordial and g is glib, there are integers n and b such that
	c=6n+1 
	$g = 5b-1$
By algebra,
	5c + 6g = 5(6n + 1) + 6(5b -1)
		= $30n + 5 + 30b -6$
			= $30n + 30b -1$
			= $5(6n +6b) -1$
Because n and b are integers, so is 6b + 6b, and thus there is an integer k that 5c + 6g = 5k-1
Thus 5c + 6g is glib.


			
			