
p r (p ^ r) (and)
TT T
TF F
FT F
FF F
**both**

p r (p v r) (inclusive or)
TT T
TF T
FT T
FF F
**one of them true**

p r (p -> r)
TT T
TF F
FT T
FF T
**false if consequent is false and the ascendant is true**

p r (p <-> r)
TT T
TF F
FT F
FF T
**true if both are the same value**

p q (p ^ q) (p <-> q) (p ^ q) -> (p <-> q)

taut if all t
contradiction if always f
contingency is a mix

![[Pasted image 20250116121930.png]]


(p->r) v ~q

| p   | q   | r   | p ->r | ~q  | (p->r) v ~q |
| --- | --- | --- | ----- | --- | ----------- |
| T   | T   | T   | T     | F   | T           |
| F   | T   | F   | F     | F   | F           |
| T   | F   | T   | T     | T   | T           |
| T   | F   | F   | F     | T   | T           |
| F   | T   | T   | T     | F   | T           |
| F   | T   | F   | T     | F   | T           |
| F   | F   | T   | T     | T   | T           |
| F   | F   | F   | T     | T   | T           |
	
Logical Equiv if
- For every possible interpretation of their variables, A and Bs are the same.
Logical Consequence
- B is a logical consequence of A (A -> B) provided B is true for every interpterion that makes A true
- To find out
	- Find all rows in truth table in which A1, A2, A3, ... are all true
	- Look at B only in the rows you found in step one
		- If any of those values of B are false, the answer is No
		- Otherwise the answer is Yes
	- If you found no rows in step one, the answer is still YES

Logical Equivalence can allow $A  equiv  B$ you can replace one with eachother
Logical Consequence can allowen if you youve already concluded A, you can conclude B
