## Practice Deck — Lecture 6E: BCNF & Armstrong's Axioms

All 16 questions, homework checks, Armstrong derivations, and GATE PYQs from the lecture.

### Q1 · Highest Normal Form of `R(A, B, C, D, E, F)`
```quiz
q: Given R(A, B, C, D, E, F) representing {sno, sname, age, cno, cname, group} with FDs A → BC, C → F, D → E, what is the highest normal form of R?
*a | First normal form (1NF) | Correct! A → BC is a partial dependency on non-prime attributes.
b | Second normal form (2NF) | Fails 2NF because A is a proper subset of CK (AD) and A+ = {A, B, C, F}.
c | Third normal form (3NF) | Fails 3NF (and 2NF) because C → F has non-SK C and non-prime F.
d | Boyce-Codd normal form (BCNF) | Fails BCNF because A, C, and D are not superkeys.
explain: Step 1: Compute CK. Neither A nor D appears on any RHS, and (AD)+ = {A, D, B, C, E, F}. So AD is the unique Candidate Key.
- Prime attributes: {A, D}. Non-prime attributes: {B, C, E, F}.
- BCNF fails: C → F has non-superkey C.
- 3NF fails: C → F has non-superkey C and non-prime F.
- 2NF fails: A is a proper subset of CK (AD), and A+ = {A, B, C, F} determines non-prime attributes B, C, F.
- Therefore, R is only in 1NF.
trap: Do not stop at 3NF just because C → F is a transitive FD; always check 2NF partial dependencies from proper subsets of a composite key.
```

### Q2 · Homework: `R(A, B, C, D, E, F)` with `{A, B}` as PK
```quiz
q: Given R(A, B, C, D, E, F) with composite primary key {A, B} and FDs {A, B} → C, D, E, F; E → D; C → F, which statement is TRUE?
a | R is in 3NF | False! E → D and C → F violate 3NF (non-SK → non-prime).
*b | R is in 2NF (and 1NF), but not in 3NF | Correct! No proper subset of {A, B} determines any non-prime attribute, so it is in 2NF.
c | R is only in 1NF | False! Neither A+ = {A} nor B+ = {B} determines a non-prime attribute.
d | R is in 3NF but not in 2NF | Impossible! Every 3NF relation is automatically in 2NF.
explain: The unique Candidate Key is {A, B}. Prime: {A, B}. Non-prime: {C, D, E, F}.
- Check 2NF: Proper subsets are {A} and {B}. A+ = {A}, B+ = {B}. No partial FD exists, so R IS in 2NF.
- Check 3NF: E → D has non-superkey E and non-prime D (same for C → F). So R is NOT in 3NF.
- Hence R is in 1NF and 2NF, but not in 3NF.
```

### Q3 · GATE IT 2005 Q22 — Table with Fields `F₁..F₅`
```quiz
q: A table has fields F1, F2, F3, F4, F5 with FDs F1 → F3, F2 → F4, (F1, F2) → F5. In terms of normalization, this table is in:
*a | 1NF | Correct! F1 → F3 and F2 → F4 are partial dependencies to non-prime attributes.
b | 2NF | Fails 2NF due to partial dependencies.
c | 3NF | Fails 2NF, so cannot be in 3NF.
d | None of these | It satisfies 1NF (atomic values assumed by default).
explain: The unique Candidate Key is (F1, F2), since (F1, F2)+ = {F1, F2, F3, F4, F5}.
- Prime: {F1, F2}. Non-prime: {F3, F4, F5}.
- F1 is a proper subset of the CK and F1 → F3 determines non-prime F3 (partial dependency).
- Same for F2 → F4.
- Hence the table fails 2NF and is in 1NF.
```

### Q4 · GATE CSE 1987 Q2n — Coexisting Tuples Under `X → Y`
```quiz
q: True or False: A relation r with schema (X, Y) satisfies X → Y. The tuples (1, 2) and (2, 2) can both be in r simultaneously.
*a | TRUE | Correct! X → Y only constrains tuples with equal X-values.
b | FALSE | Incorrect! Different X-values are allowed to map to the same Y-value.
explain: The FD X → Y requires: if t1[X] = t2[X], then t1[Y] = t2[Y].
- For (1, 2) and (2, 2), t1[X] = 1 and t2[X] = 2 are different.
- Therefore, X → Y places no restriction on their Y-values; both tuples can coexist.
trap: Confusing X → Y (functional dependency) with a bijection / 1-to-1 mapping.
```

### Q5 · GATE CSE 1990 Q3-ii — Redundancy in 3NF
```quiz
q: A relational database which is in 3NF may still have undesirable data redundancy because there may exist: (note: original 1990 prompt said "in 2NF", where transitive FDs also cause redundancy)
a | Transitive functional dependencies involving non-prime attributes | False for 3NF! 3NF forbids those (only allowed in 2NF).
*b | Non-trivial functional dependencies involving prime attributes on the right-side (from non-superkeys) | Correct! Non-SK → Prime is allowed in 3NF and causes redundancy.
c | Non-trivial functional dependencies involving only superkeys on the left-side | False! Superkeys on LHS satisfy BCNF and do not cause this redundancy.
d | None of the above | Incorrect, option (b) is true.
explain: In 3NF, an FD X → A is allowed if X is a superkey OR A is a prime attribute.
- When X is not a superkey and A is a prime attribute, the relation stays in 3NF but fails BCNF, which creates redundancy (such as R(A,B,C,D) with AB ↔ CD, A → C repeating (Jaipur, Rajasthan) thousands of times).
trap: The original GATE 1990 prompt phrased the database as "in 2NF", where both (a) and (b) hold; tightening to "in 3NF" leaves (b) uniquely true.
```

### Q6 · GATE CSE 2007 Q62 — False Statement About BCNF & 3NF
```quiz
q: Which one of the following statements is FALSE?
a | Any relation with two attributes is in BCNF | True! All 4 FD combinations on R(A, B) satisfy BCNF.
b | A relation in which every key has only one attribute is in 2NF | True! No proper subset of a 1-attribute key exists to cause a partial FD.
c | A prime attribute can be transitively dependent on a key in a 3NF relation | True! Allowed because 3NF permits Non-SK → Prime.
*d | A prime attribute can be transitively dependent on a key in a BCNF relation | Correct! This statement is FALSE.
explain: Suppose CK → β → A is a transitive FD to a prime attribute A.
- By definition of transitive FD, β is NOT a superkey.
- By definition of BCNF, every non-trivial FD (including β → A) MUST have a superkey on the LHS.
- This is a direct contradiction, so no transitive FD can exist in BCNF.
```

### Q7 · GATE CSE 2012 Q2 — Relationship Between 3NF and BCNF
```quiz
q: Which of the following is TRUE?
a | Every relation in 3NF is also in BCNF | False! Counterexample: any relation with Non-SK → Prime.
b | A relation R is in 3NF if every non-prime attribute is fully functionally dependent on every key of R | False! That guarantees 2NF only (counterexample: AB → CD, C → D).
*c | Every relation in BCNF is also in 3NF | Correct! BCNF is strictly stronger than 3NF.
d | No relation can be in both BCNF and 3NF | False! All BCNF relations are in 3NF.
explain: BCNF requires every non-trivial FD X → A to have X as a superkey. Whenever X is a superkey, it automatically satisfies 3NF's condition (X is a superkey OR A is prime).
trap: Option (b) describes 2NF, not 3NF!
```

### Q8 · GATE CSE 2020 Q36 — In 3NF, Not in BCNF
```quiz
q: Consider a relational table R that is in 3NF, but not in BCNF. Which one of the following statements is TRUE?
*a | R has a nontrivial FD X → A, where X is not a superkey and A is a prime attribute. | Correct! This is the exact condition separating 3NF from BCNF.
b | R has a nontrivial FD X → A, where X is not a superkey, A is non-prime, and X is not a proper subset of any key. | False! That violates 3NF.
c | R has a nontrivial FD X → A, where X is not a superkey, A is non-prime, and X is a proper subset of some key. | False! That violates 2NF (and 3NF).
d | A cell in R holds a set instead of an atomic value. | False! That violates 1NF.
explain: A relation in 3NF satisfies (X is SK OR A is prime) for every non-trivial FD X → A. To fail BCNF, there must exist a non-trivial FD where X is NOT a superkey. Hence A MUST be a prime attribute.
```

### Q9 · Valid FDs on a 6-Row Relation State `R(A, B, C)`
```quiz
q: R(A, B, C) has 6 rows (SQL-style bag): (10, b1, c1), (10, b1, c2), (10, b1, c1), (12, b3, c4), (10, b1, c1), (12, b3, c4). Which subset of {(a) AB→C, (b) C→AB, (c) B→C, (d) AC→B, (e) BC→A} MAY hold?
a | (a), (b), (d), (e) | Wrong! AB → C fails on (10, b1, c1) vs (10, b1, c2).
*b | (b), (d), (e) only | Correct! Both AB → C and B → C are violated by (10, b1, c1) and (10, b1, c2).
c | (b) and (d) only | Incomplete — BC → A also holds (no two rows share BC with different A).
d | All five FDs hold | False — rows 1 and 2 violate both AB → C and B → C.
explain: Test every single FD against all 6 rows:
- (a) AB → C: **NO** — rows (10, b1, c1) and (10, b1, c2) agree on AB = (10, b1) but disagree on C (c1 ≠ c2).
- (b) C → AB: **YES** — c1 always gives (10, b1), c2 gives (10, b1), c4 gives (12, b3).
- (c) B → C: **NO** — rows (10, b1, c1) and (10, b1, c2) agree on B = b1 but disagree on C (c1 ≠ c2).
- (d) AC → B: **YES** — (10, c1)→b1, (10, c2)→b1, (12, c4)→b3.
- (e) BC → A: **YES** — (b1, c1)→10, (b1, c2)→10, (b3, c4)→12.
trap: Remember duplicate rows like (10, b1, c1) repeated three times do NOT violate any FD — only rows with the SAME LHS and DIFFERENT RHS break an FD!
```

### Q10 · Candidate Keys of `R(p, q, r, s, t, u, v)`
```quiz
q: For R(p, q, r, s, t, u, v) with FDs p → q, r → s,t, and s → t,u (printed choices: a. pr · b. pst · c. prst · d. pr and pst), what is the TRUE candidate key?
*a | prv (since v is essential and omitted from the printed choices!) | Correct! Essential attributes are p, r, and v; (prv)+ = {p, q, r, s, t, u, v}.
b | pr | Incomplete! Missing v, which cannot be derived from any FD.
c | prst | Incomplete! Still missing essential attribute v (and s, t are redundant).
d | pr and pst | Both miss v (and pst also misses r!).
explain: Check which attributes never appear on any RHS: p, r, and v.
- (pr)+ = {p, q, r, s, t, u}, which omits v.
- Including v gives (prv)+ = {p, q, r, s, t, u, v}.
trap: The original slide option list (pr, pst, prst, pr and pst) forgot isolated attribute v — strictly speaking, **prv** is the only candidate key of R(p, q, r, s, t, u, v)!
```

### Q11 · Candidate Keys of `EXAM(P, Q, R, S, T, W)`
```quiz
q: For EXAM(P, Q, R, S, T, W) with FDs P → Q, QR → S, T → R, S → P, which of the given checkbox options (PTW, STW, PTQ, None) are candidate keys?
*a | Both PTW and STW (note: QTW is also a valid 3rd CK!) | Correct! PTW+, STW+, and QTW+ all equal {P, Q, R, S, T, W}.
b | Only PTW | Incomplete! STW is also a candidate key.
c | Only STW | Incomplete! PTW is also a candidate key.
d | PTQ | Incomplete! PTQ cannot derive W (an essential attribute).
explain: T and W never appear on any RHS, so both are essential. (TW)+ = {T, W, R}.
- Adding P: (PTW)+ = {P, Q, T, W, R, S} = all attributes → **PTW is a CK**.
- Adding S: (STW)+ = {S, P, Q, T, W, R} = all attributes → **STW is a CK**.
- Bonus 3rd CK (not listed in checkboxes): (QTW)+ = {Q, T, W, R, S, P} = all attributes → **QTW is also a CK**.
- PTQ omits essential attribute W, so it cannot be a superkey.
trap: Always check every remaining attribute after computing the essential closure `(TW)+ = {T, W, R}` — here P, Q, and S each complete a CK!
```

### Q12 · GATE CSE 1988 Q12i — Three Core [[Armstrong's Axioms]]
```quiz
q: What are the three core axioms of functional dependency given by Armstrong?
*a | Reflexivity, Augmentation, and Transitivity | Correct! These three are sound and complete.
b | Union, Decomposition, and Transitivity | Union and Decomposition are derived rules, not core axioms.
c | Reflexivity, Pseudotransitivity, and Addition | Pseudotransitivity and Addition are derived rules.
d | Symmetry, Reflexivity, and Transitivity | Symmetry does not hold for functional dependencies.
explain: Armstrong's three core axioms are:
1. Reflexivity: if Y ⊆ X, then X → Y.
2. Augmentation: if X → Y, then XZ → YZ.
3. Transitivity: if X → Y and Y → Z, then X → Z.
```

### Q13 · FD Properties Following from Armstrong's Axioms
```quiz
q: Which of the following FD properties is INVALID (does NOT follow from Armstrong's axioms)?
a | If X → Y and Z → W, then XZ → YW | Valid (Addition rule).
b | If X → Y and WY → Z, then WX → Z | Valid (Pseudotransitivity rule).
c | If X → YZ, then X → Y and X → Z | Valid (Decomposition rule).
*d | If XZ → YZ, then X → Y | Correct! This cancellation rule is INVALID.
explain: The first three statements (Addition, Pseudotransitivity, Decomposition) are valid derived rules of Armstrong's axioms.
- Cancelling Z from both sides of XZ → YZ does NOT validly yield X → Y.
- Also invalid: (X → Y and W → Y) does NOT imply X → W.
```

### Q14 · GATE CSE 1988 Q12iia — Derive the Union Rule
```quiz
q: Derive {X → Y, X → Z} ⊨ X → YZ using Armstrong's axioms. Which axiom sequence is used?
*a | Augmentation twice, then Transitivity | Correct! Augment X → Y with X, augment X → Z with Y, then apply Transitivity.
b | Reflexivity only | Cannot combine two FDs.
c | Transitivity directly on X → Y and X → Z | Transitivity requires the RHS of the first FD to match the LHS of the second.
d | Decomposition | Decomposition splits an RHS rather than combining it.
explain: Step-by-step proof:
1. Given X → Y, augment with X: X → XY.
2. Given X → Z, augment with Y: XY → YZ.
3. Apply Transitivity to X → XY and XY → YZ: X → YZ.
```

### Q15 · GATE CSE 1988 Q12iib — Derive [[Pseudotransitivity]]
```quiz
q: Derive {X → Y, WY → Z} ⊨ XW → Z using Armstrong's axioms.
*a | Augment X → Y with W, then apply Transitivity with WY → Z | Correct!
b | Apply Reflexivity to WY → Z | Reflexivity does not derive XW → Z.
c | Apply Transitivity directly | X → Y and WY → Z do not chain directly without augmentation.
d | Decompose WY → Z | You cannot decompose the LHS of an FD.
explain: Step-by-step proof:
1. Given X → Y, augment both sides with W: XW → WY.
2. Given WY → Z, apply Transitivity to XW → WY and WY → Z: XW → Z.
```

### Q16 · GATE CSE 1988 Q12iic — Derive Subset Rule
```quiz
q: Derive {X → Y, Z ⊆ Y} ⊨ X → Z using Armstrong's axioms.
*a | Reflexivity to get Y → Z, then Transitivity with X → Y | Correct!
b | Augmentation of X → Y with Z | Gives XZ → YZ, not X → Z.
c | Union of X → Y and Z → Y | Wrong direction.
d | Cannot be derived | It is directly derivable in two steps.
explain: Step-by-step proof:
1. Since Z ⊆ Y, Reflexivity gives Y → Z.
2. Apply Transitivity to X → Y and Y → Z to get X → Z.
```
