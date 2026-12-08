### Contrapositive
- The contrapositive of a conditional q -> r is the conditional ~r -> ~q

Example:
- Suppose ~C is true
- Show that ~(H1 ^ H2) is true
	- (That is, at least one premise must be false whenever C is false)

Problem:
- Let m and n be ints, If the product mn is odd, then both n and m are odd
- Proof (by contraposition)
- It suffices to prove the contrapositive
	- If its not the case that both m and n are odd, then mn is not odd
- Suppose it's not the case that are both m and n are odd [NTS: mn is not odd]

Problem Two: 
- Let R be an equivalence relation on set A, and let w , z ∈ A.  
- If (w , z) 6 ∈ R, then [w ]R ∩ [z]R = ∅
- Proof (by contraposition)
- It suffices to prove the contrapositive
	- If [w ]R ∩ [z]R /= ∅ then (w,z) e R
- Suppose [w]R ∩ [z]R /= ∅
- Because [w]R ∩ [z]R /= ∅, then is some c e A such that c e [W]R and c e [z]R, which means that (w,c) e R and (z,c) e R. Because R is an equivalence relation, R is symmetric and transitive, and hence (c,z) e R by symmetry. 
- Because (w,c) e R and (c,z) e R, (w,z) e R by Transitivity,
- Having proved the contrapositive, the original claim is true.

### Contradictions
- A contradiction is a statement that is always false (i.e r ^ ~r)
- For every Proposition p: 
	- ~p -> False Tilda P
- A special case:
	- (h ∧ ¬c) → False ≡ ¬(h ∧ ¬c) ≡ ¬h ∨ c ≡ h → c

Example:
- To show H1 ^ H2 -> C
- It (H1 ^ H2 ^ ~C) -> false

Problem One:
- Claim: let m and n be ints, if the product mn is odd, then both, m and n are odd.
- Proof (by contradiction)
- Suppose that mn is odd and that it’s not the case that both m and n are odd. [NTS: a contradiction.]  
- Because n is even, there exists an int k such that n = 2k
- Because it's not case that n is not odd, n must be odd
- and hence there is an int l such that n =2l + 1
- Therefore, 2k = 2l + 1, which by algebra (means that 2k - 2l = 1, and hence k - l = 1/2
- However, k and l cannot both be ints where k - l = 1/2, contradicting earlier statements that they are integers
- Because negating the desired conclusion leads to a contradiction, the original claim must be true.


### Practice

Consider the following claim:  
Let x, y, z be integers. If x is brazen and (y ⊕ z) is not claibic, then x filters zy.  
Note: I am not asking you to prove this claim, so you do not need to worry about the  
definitions of brazen, claibic, ⊕, or filters.  

1. Suppose you decide to prove this claim via a direct proof.  
	(a) What would you need to suppose? 
	- Suppose x is brazen and (y ⊕ z) is not claibic
	(b) What would you need to show?  
	- NTS: x filters zy
2. Suppose you wanted to prove this claim via a proof by contraposition.  
	(a) What would you need to suppose?  
	-  then it is not the case that x filters zy
	(b) What would you need to show?
	- Suppose that x is not brazen and  (y ⊕ z) iz claibic
3. Suppose you wanted to prove this claim via a proof by contradiction.  
	(a) What would you need to suppose?  
	- Suppose x is brazen and (y ⊕ z) is not claibic and it is not the case that x filters zy
	(b) What would you need to show?
	- CONTRAICTION 