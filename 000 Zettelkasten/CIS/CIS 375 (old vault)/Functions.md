### Definition:
- A relation f is a function provided that:
	- For all a,b,c if (a,b) e f and (a,c) e f, then b = c
- (That is, no object a appears as the first component of two different pairs)

### Examples:
f1 = {(1,2), (2,5), (4,5), (10,-37)} is a function
f2 = {(1,2, (2,5), (4,5), (2, -37)} is not a function (2 used twice)
g = {(Lee, B), (Jones, A), (Cook, D), (Blake, B)} is a function.  
h = {(x, x2) : x ∈ N} and k = {(x, x2) : x ∈ Z} are functions.  
j = {(x2, x) : x ∈ Z} is not a function. (1,1)

When f is a function and (a,b) e f
- We often write f(a) = b


### Domain and Images:
- Let f be a function. The domain of f and image of f are the sets:
	- dom f = {x : ∃y , (x, y ) ∈ f }  
	- img f = {y : ∃x, (x, y ) ∈ f }

### Examples:
- f1 = {(1, 2), (2, 5), (4, 5), (10, −37)}  
- g = {(Lee, B), (Jones, A), (Cook, D), (Blake, B)}  
- h = {(x, x2) : x ∈ N}  

- dom f1 = {1, 2, 4, 10} im f1 = {2, 5, −37}  
- dom g = {Lee, Jones, Cook, Blake} im g = {A, B, D}  
- dom h = N im h = {n2 : n ∈ N}

### Set to set functions
- Let f be a function, and let A and B be sets. Then f is a function from A to B (written f: A -> B) 
	- provided that dom f = A and im f -c B

### Examples
- h: N → {n2 : n ∈ N} 
- h :N → N 
- h :N → Z
- NOT CORRECT:
	- h : Z → Z, 
	- h : N → Z+

### What are domains and images of these functions?
- The function that maps each nonnegative integer to its rightmost decimal digit (e.g., it would assign to 16837 the digit 7)  
	- Domain: N Image: {0, 1, 2, 3, 4, 5, 6, 7, 8, 9}
- The function that maps each positive integer to its largest decimal digit (e.g., it would assign to 16837 the digit 8)  
	- Domain: Z+ Image: {1, 2, 3, 4, 5, 6, 7, 8, 9}

The relation {(3, 6), (6, 5), (2, 7), (9, 6), (4, 6)}
- Domain:  {3,6,2,9,4}
- Img: {6,5,7}

The relation {(2, 6), (8, 5), (2, 7), (5, 9), (1, 4)}
- It is not a function because 2 appears twice as the first of a set (2,6) and (2,7)

The relation {(2u, u) : u ∈ Z+}
- Domain: Set of even positive integers 
- Img: Z+

The relation {(m, q) ∈ P × P : m + q is odd}, where P = {2, 4, 7}
- (2,7), (4,7), (7,2) (7,4)
- Not a function because two pairs that start with 7 (7,2, 7,4)


### Injections (1-1 Functions) Second look
- A function f : A → B is injective (or one-to-one or 1-1) provided that  
	- for all x1, x2 ∈ A, if f (x1) = f (x2), then x1 = x2.

Alternatively,
- A function f : A → B is injective (or one-to-one or 1-1) provided that  
	- for all x1, x2 ∈ A, if x1 6 = x2, then f (x1) 6 = f (x2).
f1 is not injective: f1(2) = f1(4) = 5.  
g is not injective: g (Lee) = g (Blake) = B.  
h is injective: whenever h(x) = h(y ), x = y

Tips for determining whether or not a function is injective  
- To trigger your intuition, consider sketching it (or a portion thereof).  
- If you think it’s not injective, try to identify a specific counterexample.  
- If you think it is injective, try to prove it.  
- If you absolutely can’t decide, try proving it and see where you get.

###