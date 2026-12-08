Rules: To prove LHS ⊆ RHS:
1. Consider arbitrary w e LHS
2. Show w e RHS

Proposition (Subset Transitivity) Let A,B,C be sets.
If A is a subset of B, and B is a subset of C, then A is a subset of C

Proof: (direct):
Suppose A is a subset if B and B is a subset of C.
[NTS: A is a subset of C]
Consider arbitrary element w in set A. [NTS: w is in set C]
Because w is in A, and A is a subset of B, w is in B as well.
Because w is in B, and B is a subset of C, w is in C as well. 
Because w was an arbitrary element of A, A is a subset of C.

---

Claim: Let A, B, C be sets.
Then (A-C) ∩ B -c (B-C) ∩ A
Proof: (direct)
Consider arbitrary w ∈ (A-C) ∩ B
[NTS: w ∈ (B-C) ^ A]
By the definition of intersection,
w ∈ (A-C) and w ∈ B
By definition of A-C, w ∈ A and w /∈ C
Because w ∈ B and w /∈ C, w ∈ B-C
Because w ∈ A, w ∈ (B-C) ^ A
Because w was an arbitrary element of (A-C) ^ B,
(A-c) ^ B -c (B-C) ^ A

---

Claim: Let A,B,C be sets.
If A -c B and C ⊆ B, Then A u C ⊆ B.
Proof: (direct)
Suppose A ⊆ B and C ⊆ B
[NTS: A u C ⊆ B]
Suppose an arbitrary w e A u C. [NTS: w e B]
By definition of A u C, at least one of the following cases is true:
3) W e A: Because A ⊆ B, w e B as well.
4) w e C: Because C ⊆ B, w e B.
Note that in both cases, w is in B. 
Because w was an arbitrary element of A u C, A u C ⊆ B.

---

Claim: Let A,B,C,D be sets if A ⊆ B and C ⊆ D, then AxC ⊆ BxD
Proof: (direct)
Suppose A ⊆ B and C ⊆ D.
[NTS: AxC ⊆  BxD]
Consider an arbitrary element y e AxC [NTS: y e BxD]
By the definition of AxC, there are (specific) elements a e A, c e C such that y = (a,c)
Because a e A and A ⊆ B, a e B.
Likewise, because c e C and C ⊆ D, c e D
Because a e B and c e D, we know y = (a,c) e BxD
Because y was an arbitrary element of AxC, and y e BxD, 
Therefore, AxC ⊆ BxD.

---

Claim: Let C and D be sets, if C ⊆ D, then 2^C ⊆ 2^D
Proof: direct
Suppose C ⊆ D.
[NTS: 2^C ⊆ 2^D]]
Consider an arbitrary element n e 2^C [NTS: w e 2^D]
By the definition of 2^C, w ⊆ C.
Because n is a subset of C and C ⊆ D, by subset Transitivity, w ⊆ D.
Therefore, w ⊆ 2^D because w was an arbitrary element of 2^C, 2^C
By the definition of subsets, n e D.
By definition of 2^D, there are (specific) elements a, b such that n = (a,b)

---

Claim: Let C and D be sets. If 2^C ⊆ 2^D, then C ⊆ D
Proof: (direct)
Suppose 2^C ⊆ 2^D [NTS: C ⊆ D]
Consider an arbitrary element x e C [NTS: x e D ]
Because {x} e 2^C and 2^C ⊆ 2^D, {x} ⊆ 2^D
By definition of 2^D, {x} ⊆ D, and hence x e D.
Because x was an arbitrary element of C, and X ⊆ D, C ⊆ D


