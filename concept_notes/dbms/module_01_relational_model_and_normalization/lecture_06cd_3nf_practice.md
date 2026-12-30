## Practice Deck — Lecture 6CD: Third Normal Form (3NF)

Every question, T/F check, MCQ, MSQ, worked example, and homework diagram from the lecture.

### Q1 · Non-Prime Determining Non-Prime
```quiz
q: Can a functional dependency A → B (where A and B are distinct non-prime attributes) exist in a relation that is in 3NF?
a | Yes, provided A is not part of any candidate key | Wrong. Not being in any CK guarantees A is NOT a superkey, which directly violates 3NF.
*b | No, it always violates 3NF | Correct! A non-prime attribute cannot be a superkey, and B is non-prime with B ≠ A.
c | Yes, as long as the relation is already in 2NF | Wrong. 2NF passes if A is not a subset of a CK, yet A → B still breaks 3NF via a transitive dependency.
d | Only if B appears on the LHS of another FD | Wrong. B's appearance on another LHS does not make A a superkey or B prime.
explain: Proof in two independent ways:
- Master Test: Since A is non-prime, no CK is contained in {A}, so A is NOT a superkey. Since B is non-prime and B ≠ A (non-trivial), A → B violates 3NF directly.
- Transitive Form: Take any CK K. We have K → A, A ↛ K (since A is not a superkey), and A → B (with B ∉ K, B ≠ A). Thus K → A → B is a transitive dependency of non-prime B on K.
trap: Only the trivial FD A → A is exempt when both sides are the same non-prime attribute.
```

### Q2 · Non-Prime Determining Prime
```quiz
q: Is a functional dependency A → B (where A is a non-prime attribute and B is a prime attribute) a violation of 3NF?
a | Yes, because A is not a superkey | Wrong. The 3NF test is an OR condition: X is a superkey OR B is prime.
b | Yes, because it introduces a transitive dependency CK → A → B | Wrong. 3NF bans transitive dependencies only of non-prime attributes, not prime ones.
*c | No, it can never violate 3NF | Correct! Since B is a prime attribute, the FD automatically satisfies 3NF.
d | Impossible — a non-prime attribute can never determine a prime attribute | Wrong. Such FDs do exist (e.g., D → B in R(A,B,C,D) with A → BCD, BC → AD, D → B); they simply do not violate 3NF.
explain: By the general definition of [[Third Normal Form]], a non-trivial FD X → A violates 3NF only if X is not a [[Superkey]] AND A is a [[Non-Prime Attribute]].
- Here the RHS B is a [[Prime Attribute]], so the OR condition (X is SK OR B is prime) is satisfied automatically.
- Clarifying the slide note "Never possible": it means never possible to violate 3NF, not that the FD itself cannot exist!
trap: Do not confuse "never violates 3NF" with "never exists in a schema" — non-prime → prime violates [[Boyce-Codd Normal Form]], not 3NF.
```

### Q3 · Identifying 3NF Relations — Set 1 (MSQ)
```quiz
q: Which of the following relations on R(A, B, C, D) is/are in 3NF? (a) A→C, B→A, A→D, AD→C  (b) C→D, CD→A, AB→C, BD→A  (c) A→D, C→A, D→B, AC→B  (d) BD→C, AB→D, AC→B, BD→A
a | Only (a) | Wrong. In (a), CK = B, so A → C, A → D, and AD → C all violate 3NF.
b | Only (b) | Incomplete! Option (b) is in 3NF, but check option (d) as well.
c | Only (c) | Wrong. In (c), CK = C, so A → D and D → B both violate 3NF.
d | Only (d) | Incomplete! Option (d) is in 3NF, but check option (b) as well.
*e | Both (b) and (d) | Correct! Both (b) and (d) have zero non-prime attributes, so every attribute is prime and both pass 3NF.
explain: Check all four options independently (note: original slide prompt permits two valid choices, b and d):
- (a) A→C; B→A; A→D; AD→C: Essential = {B}. B+ = {B, A, C, D} → unique CK = B. Prime = {B}, Non-prime = {A, C, D}. In 2NF (CK size 1), NOT in 3NF because A → C, A → D, AD → C all have non-superkey LHS and non-prime RHS (transitive B → A → C, B → A → D).
- (b) C→D; CD→A; AB→C; BD→A: Essential = {B}. B+ = {B}. (AB)+ = ABCD, (BC)+ = ABCD, (BD)+ = ABCD → CKs = {AB, BC, BD}. Prime = {A, B, C, D}, Non-prime = ∅ → IN 3NF!
- (c) A→D; C→A; D→B; AC→B: Essential = {C}. C+ = {C, A, D, B} → unique CK = C. Prime = {C}, Non-prime = {A, B, D}. In 2NF (CK size 1), NOT in 3NF because A → D and D → B have non-superkey LHS and non-prime RHS (transitive C → A → D, C → D → B).
- (d) BD→C; AB→D; AC→B; BD→A: No essential attributes. Size-1 closures fail. (AB)+ = ABCD, (AC)+ = ABCD, (BD)+ = ABCD; AD+, BC+, CD+ fail → CKs = {AB, AC, BD}. Prime = {A, B, C, D}, Non-prime = ∅ → IN 3NF (and even BCNF!).
trap: On option (d), missing BD → A or AC → B leads to miscounting CKs. Always test every 2-attribute combination when there are no essential attributes.
```

### Q4 · Transitive Dependency in 3NF
```quiz
q: In a relation that is in 3NF, can there exist a transitive functional dependency?
*a | Yes | Correct! A transitive dependency whose determined attribute is prime is permitted in 3NF.
b | No | Wrong. 3NF only forbids transitive dependencies whose determined attribute is non-prime.
explain: The definition of 3NF forbids only transitive dependencies of **non-prime** attributes on candidate keys.
- A non-trivial transitive chain K → X → A (with X ↛ K, A ∉ K, A ∉ X) where A is a **prime** attribute passes 3NF completely.
- Example: R(A, B, C, D) with {A → BCD, BC → AD, D → B} (CKs = {A, BC}, Prime = {A, B, C}, Non-prime = {D}) is in 3NF and has the strictly non-trivial transitive FD A → D → B.
- Another all-prime example: R(A, B, C, D) with {AB → C, C → D, D → B} (CKs = {AB, AC, AD}) has AB → C → D.
trap: In the slides' quick sketch AB → C → A (with CK AB), A is already inside AB (trivial w.r.t. AB); use A → D → B or AB → C → D when proving the non-trivial case rigorously.
```

### Q5 · T/F — Non-Prime Transitively Determined by CK
```quiz
q: True or False: In 3NF, a non-prime attribute can be transitively determined by a candidate key.
a | True | Wrong. Prohibiting this exact situation is the defining requirement of 3NF.
*b | False | Correct! By definition, no non-prime attribute can be transitively dependent on any candidate key in 3NF.
explain: A relation R is in 3NF if it is in 2NF and no non-prime attribute is transitively dependent on any candidate key. Allowing K → X → A (with X ↛ K and A non-prime) creates update/delete/insert anomalies through X.
trap: Remember this applies to EVERY candidate key, not just the chosen primary key.
```

### Q6 · T/F — Prime Transitively Determined by CK
```quiz
q: True or False: In 3NF, a prime attribute can be transitively determined by a candidate key.
*a | True | Correct! 3NF places no restriction on functional dependencies whose RHS is a prime attribute.
b | False | Wrong. Only non-prime targets of transitive dependencies are disallowed in 3NF.
explain: Under the master test, every non-trivial FD X → A passes 3NF as long as A is prime—even if X is not a superkey and K → X → A forms a transitive chain.
- Concrete witness: R(A, B, C, D) with {A → BCD, BC → AD, D → B} is in 3NF with A → D → B targeting prime attribute B.
trap: Confusing 3NF rules with BCNF rules causes students to mark this False.
```

### Q7 · T/F — Non-Prime Determined by Another Non-Prime
```quiz
q: True or False: In 3NF, a non-prime attribute can be determined by another (distinct) non-prime attribute.
a | True | Wrong. A distinct non-prime determinant X is never a superkey, so X → Y (non-prime Y ≠ X) directly breaks 3NF.
*b | False | Correct! A non-prime attribute cannot contain any CK, so determining another non-prime attribute always violates 3NF.
explain: Suppose X and Y are distinct non-prime attributes and X → Y holds.
- Since X is non-prime, X contains no candidate key → X is NOT a superkey.
- Since Y is non-prime and Y ∉ X, X → Y fails both conditions of the 3NF master test.
trap: If X and Y are allowed to be the *same* attribute, X → X is trivially true in every relation.
```

### Q8 · Defining Statement Check
```quiz
q: True or False: In 3NF, no non-prime attribute can be transitively determined by any candidate key.
*a | True | Correct! This is the exact textbook negative formulation of 3NF.
b | False | Wrong. This statement holds unconditionally for every 3NF relation.
explain: This statement directly captures the transitive-dependency requirement of [[Third Normal Form]] across all candidate keys (together with 2NF, which forbids partial dependencies on proper subsets of any candidate key).
```

### Q9 · Identifying 3NF Relations — Set 2 (Slide Q6)
```quiz
q: Which of the following relations on R(A, B, C, D) is in Third Normal Form (3NF)?
a | B→C; AC→D; ABD→C; BCD→A | Wrong. CKs are AB and BD, non-prime is C; B → C is a partial dependency breaking 2NF and 3NF.
b | AB→C; ABD→C; ABC→D; AC→D | Wrong. Sole CK is AB, non-prime are C, D; AC → D has non-superkey LHS AC and non-prime RHS D.
c | ABD→C; A→B; AB→C; B→A | Wrong. CKs are AD and BD, non-prime is C; AB → C fails 3NF (and derived A → C, B → C fail 2NF).
*d | ACD→B; AC→D; D→C; AC→B | Correct! CKs are AC and AD, non-prime is B; every FD has either a superkey LHS or a prime RHS (D → C has prime C).
explain: Verify every option systematically:
- (a) Essential = {B}. B+ = {B, C}. (AB)+ = ABCD and (BD)+ = ABCD → CKs = {AB, BD}. Prime = {A, B, D}, Non-prime = {C}. FD B → C has proper subset B ⊂ AB determining non-prime C → fails 2NF and 3NF.
- (b) Essential = {A, B}. (AB)+ = ABCD → sole CK = AB. Prime = {A, B}, Non-prime = {C, D}. Proper subsets A+ = {A}, B+ = {B} (passes 2NF). FD AC → D has (AC)+ = {A, C, D} (not a SK) and non-prime D → fails 3NF (mixed prime+non-prime LHS; transitive AB → AC → D).
- (c) Essential = {D}. (AD)+ = ABCD and (BD)+ = ABCD → CKs = {AD, BD}. Prime = {A, B, D}, Non-prime = {C}. A+ = {A, B, C} (using A → B then AB → C!) and B+ = {A, B, C} expose derived partial dependencies A → C and B → C → fails 2NF and 3NF. Also AB → C fails 3NF directly ((AB)+ = {A, B, C}).
- (d) Essential = {A}. A+ = {A}. (AC)+ = ABCD and (AD)+ = ABCD → CKs = {AC, AD}. Prime = {A, C, D}, Non-prime = {B}. Check all FDs: ACD → B (SK), AC → D (SK), D → C (C is prime!), AC → B (SK). Passes 2NF (A+ = A, C+ = C, D+ = DC) and passes 3NF!
trap: In (a), calling BD → B → C "transitive" is imprecise because B ⊂ BD makes B → C a **partial** dependency; also don't drop AB when recording CKs {AB, BD}. In (d), don't reject D → C just because D isn't a superkey—C is prime!
```

### Q10 · Worked Example R(A, B, C, D)
```quiz
q: Consider R(A, B, C, D) with FDs {A → BCD, BC → AD, D → B}. What is the highest normal form satisfied (among 1NF, 2NF, 3NF, BCNF; assume atomic domains)?
a | 1NF only | Wrong. No proper subset of any CK determines non-prime D.
b | 2NF only (not 3NF) | Wrong. Although D is not a superkey, B in D → B is a prime attribute.
*c | 3NF (not BCNF) | Correct! CKs are A and BC, prime = {A, B, C}, non-prime = {D}; D → B passes 3NF because B is prime, while failing BCNF because D is not a superkey.
d | BCNF | Wrong. D → B is non-trivial and D+ = {D, B} is not a superkey, so BCNF fails.
explain: Step-by-step check:
- Candidate keys: A+ = {A, B, C, D} (CK = A); (BC)+ = {A, B, C, D} (CK = BC). No other single attribute covers A, and (BD)+ = {B, D}, (CD)+ = {B, C, D} miss A.
- Prime = {A, B, C}; Non-prime = {D}.
- A → BCD: A is a superkey (passes 3NF & BCNF).
- BC → AD: BC is a superkey (passes 3NF & BCNF).
- D → B: D is NOT a superkey, BUT B is prime (in CK BC) → passes 3NF, fails BCNF!
- Bonus observation: A → D → B is a non-trivial transitive FD of prime attribute B on CK A.
trap: Remember not to stop after noting "D is not a key" in D → B — always finish checking the RHS: prime B saves 3NF!
```

### Q11 · Homework 1 — R(C1, C2, C3, C4, C5)
```quiz
q: In R(C1, C2, C3, C4, C5) with FDs {C1, C3} → {C2, C4, C5}, C1 → C2, and C4 → C5 (atomic domains), what is the highest normal form satisfied?
*a | 1NF only (fails both 2NF and 3NF) | Correct! C1 → C2 breaks 2NF (and 3NF), and C4 → C5 additionally breaks 3NF via a transitive dependency.
b | 2NF (fails 3NF) | Wrong. C1 is a proper subset of CK {C1, C3} and determines non-prime C2, so 2NF already fails.
c | 3NF | Wrong. Both C1 → C2 and C4 → C5 have non-superkey LHS and non-prime RHS.
d | BCNF | Wrong. It does not even satisfy 2NF or 3NF.
explain: Step-by-step analysis from the arrow diagram:
- Essential attributes (no incoming arrows): {C1, C3}. (C1, C3)+ = {C1, C2, C3, C4, C5} → unique CK = {C1, C3}.
- Prime = {C1, C3}; Non-prime = {C2, C4, C5}.
- Check C1 → C2: C1 ⊂ {C1, C3} (proper subset of CK, not a superkey) and C2 is non-prime → partial dependency (violates 2NF and 3NF).
- Check C4 → C5: C4 is non-prime (not a superkey) and C5 is non-prime → transitive dependency {C1, C3} → C4 → C5 (violates 3NF).
- Clean 3NF/BCNF decomposition: R1(C1, C2), R2(C4, C5), R3(C1, C3, C4) (lossless and dependency-preserving).
trap: Spotting only the transitive arrow C4 → C5 causes students to wrongly answer "2NF only"—always check the partial arrow C1 → C2 too!
```

### Q12 · Homework 2 — R(A, B, C, D, E)
```quiz
q: In R(A, B, C, D, E) with dependency arrows AB → D (top), C → B (bottom inner), and E → A (bottom outer) under atomic domains, what is the highest normal form satisfied?
*a | 1NF only (fails both 2NF and 3NF) | Correct! Unique CK is CE; C → B and E → A are partial dependencies, and AB → D is a transitive dependency (CE → AB → D).
b | 2NF (fails 3NF) | Wrong. Both C and E are proper subsets of CK CE determining non-prime attributes B and A, so 2NF already fails.
c | 3NF | Wrong. All three FDs have non-superkey LHS and non-prime RHS.
d | BCNF | Wrong. It fails 2NF and 3NF immediately.
explain: Step-by-step analysis (all three arrows: AB → D, C → B, E → A):
- Essential attributes (no incoming arrows): {C, E} — notice D IS on the RHS of the top arrow AB → D, so D is NOT essential!
- (CE)+ = {C, E} → (C→B, E→A) {C, E, B, A} → (AB→D) {A, B, C, D, E} → unique CK = {C, E}.
- Prime = {C, E}; Non-prime = {A, B, D}.
- Check C → B: C ⊂ CE and B is non-prime → partial dependency (fails 2NF and 3NF).
- Check E → A: E ⊂ CE and A is non-prime → partial dependency (fails 2NF and 3NF).
- Check AB → D: AB is non-prime (not a superkey) and D is non-prime → transitive dependency CE → AB → D (fails 3NF).
- Clean 3NF/BCNF decomposition: R1(C, B), R2(E, A), R3(A, B, D), R4(C, E) (lossless and dependency-preserving).
trap: Missing the thin top-bar arrow AB → D wrongly makes D look isolated, yielding the wrong CK {C, D, E} and wrong non-prime set {A, B}!
```
