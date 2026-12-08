Claim: For every natural number m, 11^n - 4^n  is divisible by 7
Proof: by mathematical induction
- Let p(n) be the statement 11^n -4 ^n is divisible by 7
- Basis: P(0) is true, because 11^0 - 4^0 = 1 - 1 = 0, which is divisible by 7
- Inductive step: Suppose k >= 0. For the inductive hypothesis, suppose that P(k) is true:
	- 11^k - 4^k is divisible by 7
	- [NTS: P(k+1) is true: 11^k+1 - 4^k+1 is divisible by 7 ]
	- By algebra we that
		- 11^k+1 - 4^k+1 = 
		- 11 * 11^k - 4 * 4^k
		- (7 + 4) * 11^k - 4 * 4^k
		- 7 * 11^k + 4 (11^k - 4^k)
	- By the IH, 11^k - 4^k is divisible by 7. So 4 * (11^k - 4^k) is divisable by 7, and 7 * 11^k is divisable by 7, so the sum 7 * 11^k + 4(11^k -4^k) is divisible by 7
	- Thus, for all k >= 0, the conditional, is true (p(k) -> p(k+1))
	- By the basis, inductive step and PMI, the claim is true. 