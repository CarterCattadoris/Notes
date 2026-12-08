Let A and B be sets. A binary relation from A to B is a subset A x B
A relation on A is a relation from A to A (aka a subset of A x A)

Consider the set {(1,3}, (5,5), (7,3), (9,2)}
Depending on our purpose, we can view S as any of the following:
- A relation from {1,5,7,9} to {3,5,2}
- A relation from {1,5,7,9,8} to {3,5,2,6,0}
Normally, we have particular sets in mind

#### Reflexivity
Let R be a relation on A (i.e R -c A x A) R is a reflexive provided that: for all x e A, (x, x) e R
Consider these relations on the set {1,3,5,7}
(all elements of a set must be in R)
R4 = {(1, 3), (3, 5), (1, 5)}  
R2 = {(3, 1), (5, 7), (7, 5), (5, 5), (7, 7)}
R5 = { }  
R3 = {(1, 1), (1, 3), (3, 1), (3, 3), (5, 5), (7, 7)} 
R6 = A × A
(R3 and R6 are reflexive)
#### Inreflexivity
Let R be a relation on A (i.e R -c A x A) R is  inreflexive provided that: for all x e A, (x, x) /e R

#### Symmetry
Let R be a relation on A (i.e R -c A x A). R is symmetric provided for all x, y e A, if (x,y) e R, then (y,x) e R
R1 = {(1, 1), (1, 3), (3, 5), (3, 1), (5, 3)} 
R4 = {(1, 3), (3, 5), (1, 5)}  
R2 = {(3, 1), (5, 7), (7, 5), (5, 5), (7, 7)} 
R5 = { }  
R3 = {(1, 1), (1, 3), (3, 1), (3, 3), (5, 5), (7, 7)} 
R6 = A × A
(1,3,5,6 are symmetric)

#### Anti-symmetric
Let R be a relation on A (i.e., R ⊆ A × A). R is antisymmetric provided that:  
for all x, y ∈ A, if (x, y ) ∈ R and (y , x) ∈ R, then x = y
R1 = {(1, 1), (1, 3), (3, 5), (3, 1), (5, 3)} 
R4 = {(1, 3), (3, 5), (1, 5)}  
R2 = {(3, 1), (5, 7), (7, 5), (5, 5), (7, 7)} \
R5 = { }  
R3 = {(1, 1), (1, 3), (3, 1), (3, 3), (5, 5), (7, 7)} 
R6 = A × A
(4,5 is Anti-symmetric)

{(1,1), (2,2), (3,3)} is both symmetric and anti-symmetric
#### Transitivity
Let R be a relation on A (i.e R -c A x A) R is transitive provided that: 
For all x,y,z e A, if (x,y) e R and (y, z) e R, then (x, z e ) R
R1 = {(1, 1), (1, 3), (3, 5), (3, 1), (5, 3)} 
R4 = {(1, 3), (3, 5), (1, 5)}  
R2 = {(3, 1), (5, 7), (7, 5), (5, 5), (7, 7)}
R5 = { }  
R3 = {(1, 1), (1, 3), (3, 1), (3, 3), (5, 5), (7, 7)} 
R6 = A × A
(2,3,4,5,6 are transitive)
{(2,2),(5,5),(7,7)} is also transitive