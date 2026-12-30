### Q1 · Selection Condition Scope (Single-Tuple Evaluation)
```quiz
q: On Student(sid, marks) = {(a, 2), (b, 3), (c, 4)}, can the query "Find the rows with maximum marks" be expressed using only a single Selection operator σ?
a | Yes, using σ_{marks ≥ ∀ marks}(Student) | Invalid! Selection cannot compare across multiple rows.
*b | No, because σ evaluates its condition independently on one tuple at a time | Correct!
c | Yes, using σ_{marks = MAX(marks)}(Student) | Aggregate functions like MAX are not part of basic σ predicates.
d | Yes, using σ_{marks ≥ 4}(Student) | Hardcoding 4 does not work for general instances.
explain: The Selection operator σ evaluates its predicate independently on each individual tuple t in R. It can only inspect attributes of that single tuple and constants — it cannot compare t against other tuples in the relation.
trap: Do not confuse basic RA Selection with SQL subqueries or aggregation.
```

### Q2 · Cardinality Preservation Under Projection
```quiz
q: To ensure that the cardinality of a projected relation π_L(r) is necessarily the same as the input relation r for ALL valid instances, what must be true about the attribute list L?
a | L must contain at least one prime attribute | A single prime attribute may not be a superkey.
b | L must contain all non-prime attributes | Non-prime attributes do not uniquely identify tuples.
*c | L must be a superkey of R | Correct! Containing a candidate key prevents duplicate tuples.
d | L must be empty | An empty attribute list cannot uniquely identify tuples.
explain: Projection eliminates duplicate tuples because relations are sets. For |π_L(r)| = |r| to hold for every valid instance r, no two distinct tuples may agree on all attributes in L — which is the exact definition of L being a Superkey.
trap: "Same cardinality for one specific instance" is weaker than "necessarily same for ALL instances."
```

### Q3 · Guaranteed Same Tuple Count (R(a, b, c))
```quiz
q: Let R(a, b, c) be an RDBMS relation with FD set F = {a → b, bc → a}. Which of the following queries are guaranteed to return the same number of tuples as in relation instance r? (1) π_a(r)  (2) π_b(r)  (3) π_c(r)  (4) π_{ac}(r)  (5) π_{a,b}(r)  (6) π_{a,b,c}(r)
a | (1), (4), and (6) only | π_a(r) is not a superkey (a+ = {a, b}).
b | (4) and (5) only | π_{a,b}(r) is not a superkey ({a, b}+ = {a, b}).
*c | (4) and (6) only | Correct! Only ac and abc are superkeys of R.
d | (1), (2), (3), and (6) only | Single attributes a, b, c are not superkeys.
explain: Compute candidate keys for R(a, b, c) with F = {a → b, bc → a}. Attribute c never appears on any RHS, so c is essential (must be in every CK).
- (ac)+ = {a, b, c} → ac is a candidate key.
- (bc)+ = {a, b, c} → bc is a candidate key.
- Checking the 6 projections: (1) a — not SK; (2) b — not SK; (3) c — not SK; (4) ac — CK/SK (guaranteed); (5) ab — not SK; (6) abc — SK (guaranteed).
trap: Always check essential attributes (those absent from all RHS) first when finding candidate keys.
```

### Q4 · Commutativity of Selection and Projection
```quiz
q: Can we always commute Selection (σ) and Projection (π), i.e., π_A(σ_C(R)) ≡ σ_C(π_A(R))?
a | Yes, for all relations R, attribute lists A, and conditions C | Fails when C references an attribute not in A.
*b | No, it holds only if condition C uses only attributes in A | Correct!
c | Yes, because both σ and π are unary operators | Being unary does not imply commutativity.
d | No, they can never commute under any condition | They do commute when all attributes of C are in A.
explain: On R(a, b) with tuples (1, 2) and (2, 3), π_a(σ_{b>2}(R)) is valid and returns (2), whereas σ_{b>2}(π_a(R)) is invalid because attribute b was discarded by π_a(R). They are equivalent iff every attribute mentioned in C is included in A.
```

### Q5 · GATE CSE 1998 | Question 2.19
```quiz
q: Which of the following query transformations (i.e., replacing the l.h.s. expression by the r.h.s expression) is incorrect? R1 and R2 are relations, C1 and C2 are selection conditions and A1 and A2 are attributes of R1.
a | σ_{C₁}(σ_{C₂}(R₁)) → σ_{C₂}(σ_{C₁}(R₁)) | Correct transformation — selection is commutative.
b | σ_{C₁}(π_{A₁}(R₁)) → π_{A₁}(σ_{C₁}(R₁)) | Correct transformation — valid LHS implies C1 uses only A1.
c | σ_{C₁}(R₁ ∪ R₂) → σ_{C₁}(R₁) ∪ σ_{C₁}(R₂) | Correct transformation — selection distributes over union.
*d | π_{A₁}(σ_{C₁}(R₁)) → σ_{C₁}(π_{A₁}(R₁)) | Correct! This transformation is incorrect.
explain: Check each transformation:
- (A) Selection is commutative, so swapping σ_{C₁} and σ_{C₂} is always equivalent.
- (B) If σ_{C₁}(π_{A₁}(R₁)) is a valid expression, C1 can only use attribute A1. Pushing σ_{C₁} inside π_{A₁} is therefore always valid and equivalent.
- (C) Selection distributes over union.
- (D) Incorrect because C1 may reference attributes of R1 other than A1 (such as A2). Performing π_{A₁}(R₁) first eliminates those attributes, making the outer σ_{C₁} invalid.
trap: In transformation questions, assume the LHS is already a valid expression! That is why (B) is valid while (D) is not.
```

### Q6 · Intersection of Union-Compatible Accounts
```quiz
q: Given Checking-account(c-num, c-owner, c-balance) with rows (101, J. Smith, 1000.00), (102, W. Wei, 2000.00), (104, M. Jones, 1000.00), (105, H. Martin, 10,000.00) and Savings-account(s-num, s-owner, s-balance) with row (103, J. Smith, 5000.00), what is the result of Checking-account ∩ Savings-account?
a | Error — attribute names do not match | Union compatibility checks degree and domains, not column names.
b | {(101, J. Smith, 1000.00), (103, J. Smith, 5000.00)} | The tuples differ on account number and balance.
*c | An empty relation with schema (c-num, c-owner, c-balance) | Correct! No tuple matches across all 3 columns.
d | {(J. Smith)} | Intersection returns full tuples, not just matching names.
explain: Both relations have degree 3 and matching domains (str, str, real), so they are union-compatible. The output schema is taken from the left operand (c-num, c-owner, c-balance). Because no tuple in Checking-account equals (103, J. Smith, 5000.00), the result has 0 tuples (empty relation).
```


### Q7 · `Checking ∩ Savings` vs. Projected Owners
```quiz
q: Checking-Account has {(101, J.Smith, 1000), (102, W.Wei, 2000), (104, M.Jones, 1000), (105, H.Martin, 10000)}. Savings-Account has {(103, J.Smith, 5000)}. Compare (A) Checking ∩ Savings and (B) π_{c-owner}(Checking) ∩ π_{s-owner}(Savings).
a | (A) {(103, J.Smith, 5000)} · (B) {J. Smith} | Account 103 is NOT in Checking-Account!
*b | (A) ∅ · (B) {J. Smith} (column name: c-owner) | Correct! No entire tuple matches across tables, yet J. Smith appears in both projected owner sets!
c | Both are ∅ | Projecting to owner names makes J. Smith match across both!
explain: Whole-tuple intersection checks all 3 columns (`num, owner, balance`), finding zero matches (`∅`). Projecting first (`π_{c-owner}` and `π_{s-owner}`) compares only names, yielding `{J. Smith}` — with column header taken from the **left** operand (`c-owner`).
trap: Remember the left operand dictates output attribute names on `∪`, `∩`, and `−`!
```

### Q8 · `Union Compatibility` on `Student ∪ Professor`
```quiz
q: Given Student(Name, Country, GPA) and Professor(Name, Rank), how do you list all people in the department?
a | Student ∪ Professor | Invalid! Degrees (3 vs 2) and column domains differ — NOT union-compatible!
b | π_{Name}(Student ∪ Professor) | Still invalid — the inner union fails before π runs!
*c | π_{Name}(Student) ∪ π_{Name}(Professor) | Correct! Both inputs have degree 1 and domain String (union-compatible!).
explain: Set operators `∪, ∩, −` require **same degree AND matching domains** at every column position. Projecting `Name` first yields two degree-1 String relations, making `∪` valid (output column named `Name`).
trap: You must project **before** taking the union, never after!
```

### Q9 · Expressing `R ∩ S` Using Only `∪` and `−` (Venn Trap!)
```quiz
q: Which expression is NOT equal to R ∩ S? (Use Venn regions: 1 = R−S, 2 = R∩S, 3 = S−R.)
a | R − (R − S) | Valid! {1,2} − {1} = {2} = R ∩ S.
b | (R ∪ S) − ((R − S) ∪ (S − R)) | Valid! {1,2,3} − {1,3} = {2} = R ∩ S.
c | [(R ∪ S) − (R − S)] − (S − R) | Valid! {2,3} − {3} = {2} = R ∩ S.
*d | (R ∪ S) − ((R − S) − (S − R)) | Correct! NOT equal to R ∩ S — evaluates to {2, 3} = S!
explain: Test option (d) with regions `1 = R−S`, `2 = R∩S`, `3 = S−R`:
- Because `(R − S)` (`{1}`) and `(S − R)` (`{3}`) are disjoint, `(R − S) − (S − R) = {1}`!
- Therefore `(R ∪ S) − {1} = {2, 3} = S` (WRONG — includes `S − R`!).
- Also watch the Navathe typo `((R ∪ S) − (S − R)) − (S − R)`, which leaves `{1, 2} = R`!
trap: Dropping parentheses around `(R − S) − (S − R)` changes the result completely — always plug in `{1, 2, 3}`!
```

### Q10 · Set Difference Query (`RegisteredFor`)
```quiz
q: On RegisteredFor(Name, Topic), which expression finds students registered in 'DBMS' but NOT in 'Algo'?
a | σ_{Topic='DBMS' ∧ Topic≠'Algo'}(R) | Wrong! Every 'DBMS' row trivially has Topic≠'Algo', so students taking BOTH still appear!
*b | π_{Name}(σ_{Topic='DBMS'}(R)) − π_{Name}(σ_{Topic='Algo'}(R)) | Correct! Compute DBMS names minus Algo names!
c | π_{Name}(σ_{Topic='Algo'}(R)) − π_{Name}(σ_{Topic='DBMS'}(R)) | Reversed! Finds Algo-only students (remember − is NOT commutative!).
explain: `σ` checks one row at a time — it cannot notice a student has a *second* row with `Topic = 'Algo'`. Compute `D ← π_{Name}(σ_{Topic='DBMS'}(R))` and `A ← π_{Name}(σ_{Topic='Algo'}(R))`, then return **`D − A`**.
trap: Single-row `σ_{Topic='DBMS' ∧ Topic≠'Algo'}` is one of the most classic RA exam blunders!
```

### Q11 · `Cartesian Product` Size & Degree
```quiz
q: If |R| = 4, Arity(R) = 2, and |S| = 3, Arity(S) = 3, what are (|R × S|, Arity(R × S))?
a | (7, 5) | Cardinality multiplies (4 × 3 = 12), not adds!
b | (12, 6) | Arity ADDS (2 + 3 = 5), not multiplies!
*c | (12, 5) | Correct! |R × S| = 4 × 3 = 12 rows; Arity(R × S) = 2 + 3 = 5 columns.
d | Error — R and S are not union-compatible | × NEVER requires union compatibility!
explain: Every tuple of `R` pairs with every tuple of `S` (`4 × 3 = 12` rows), concatenating their column lists (`2 + 3 = 5` columns).
trap: Multiply row counts (`n_r · n_s`), add column counts (`arity_r + arity_s`).
```

### Q12 · Handling Duplicate Column Names in `R × S`
```quiz
q: R(a, b) and S(c, b, d) share column name 'b'. Under the most common naming convention, what is the schema of R × S?
a | (a, b, c, d) | That drops S's column b — × keeps ALL 5 columns!
*b | (a, R.b, c, S.b, d) | Correct! Convention 1 prefixes colliding column names with their relation name.
c | Invalid — columns must be disjoint | R × S is completely valid; just disambiguate matching names.
explain: Convention 1 (most widely used) keeps all `2 + 3 = 5` columns and prefixes colliding names: `(a, R.b, c, S.b, d)`. Convention 2 refers to colliding columns purely by position (`1, 2, 3, 4, 5`).
trap: Never drop a duplicate column in `×` — only **Natural Join (`⋈`)** merges shared column names!
```

### Q13 · Commutativity & Database Mutation Rules
```quiz
q: Which statement about Relational Algebra operators {∪, ∩, −, ×} is TRUE?
a | All four are commutative | − is NOT commutative (R − S ≠ S − R)!
b | × is NOT commutative because R × S puts R's columns first | In RA (unordered column names), R × S ≡ S × R up to column ordering!
*c | ∪, ∩, and × are commutative (× up to column order); − is NOT; RA never mutates the original DB | Correct!
d | Executing R − S deletes S's rows from R in the database | RA is strictly non-mutating — it only returns a new relation!
explain: Both `∪` and `∩` are strictly commutative & associative; `×` is commutative & associative (up to column ordering); **`−` is neither commutative nor associative**. No RA expression ever alters stored database tables.
trap: Contrast with SQL `DELETE` — RA never modifies the DB!
```

### Q14 · Rename (`ρ`) Syntax Forms
```quiz
q: What does the expression ρ_{myRelation(A→E, B→K)}(r − s) produce (given r, s have schema (A, B))?
a | Deletes columns A and B from r − s | Rename never drops columns or rows!
*b | Same tuples as (r − s), renamed table myRelation with columns (E, K) | Correct! Selective renaming changes table and specified column names without altering data.
c | Modifies r in place to be named myRelation | RA never modifies stored relations!
explain: `ρ` (unary) renames the table, its columns, or both, leaving every tuple unchanged. Notice `ρ_{myRelation}(r − s)` is equivalent to assignment `myRelation ← (r − s)`.
trap: Remember the 3 forms: `ρ_S(R)` (table only), `ρ_(B₁…Bₙ)(R)` (columns only), `ρ_{S(B₁…Bₙ)}(R)` (both).
```

### Q15 · Twitter Query Part 1 — Single-Table Query
```quiz
q: Given Twitter table T(uid1, uid2) meaning "uid1 follows uid2" with rows {(A,B), (B,A), (B,C), (A,C), (C,B)}, what does π_{uid2}(σ_{uid1='A'}(T)) return?
a | {A, B, C} | A is filtered on uid1, not projected on uid2!
*b | {B, C} | Correct! A follows B and C — a single table suffices here.
c | {B} | C is also followed by A (even though C doesn't follow A back!).
explain: `σ_{uid1='A'}(T)` keeps `{(A, B), (A, C)}`. Projecting `uid2` returns `{B, C}`. No self-join or rename is needed because only one edge `(A, x)` is inspected per row.
trap: Only **mutual** ("true friend") queries need a self-join `T × ρ_{T₂}(T)`!
```

### Q16 · Twitter Query Part 2 — Mutual "True Friends" Self-Join
```quiz
q: On the same Twitter table T(uid1, uid2) = {(A,B), (B,A), (B,C), (A,C), (C,B)}, which pairs does π_{uid1, uid2}(σ_{uid1=sid2 ∧ uid2=sid1}(T × ρ_{T₂(sid1, sid2)}(T))) return?
a | {(A,B), (B,A), (B,C), (A,C), (C,B)} | (A, C) is NOT mutual — (C, A) is missing!
*b | {(A,B), (B,A), (B,C), (C,B)} | Correct! Both (A,B)/(B,A) and (B,C)/(C,B) match mutually; (A,C) is excluded!
c | {(A,B), (B,C)} | Both directions (x,y) and (y,x) pass the symmetric filter!
explain: Pairing `T` with `T₂ = ρ_{T₂(sid1, sid2)}(T)` checks for every row `(uid1, uid2)` whether a second row `(sid1, sid2)` equals `(uid2, uid1)`:
- `(A,B)` matches `(B,A)` ✓ · `(B,A)` matches `(A,B)` ✓
- `(B,C)` matches `(C,B)` ✓ · `(C,B)` matches `(B,C)` ✓
- `(A,C)` has no `(C,A)` ✗ → excluded!
Result: **`{(A,B), (B,A), (B,C), (C,B)}`**.
trap: Single-table `σ` cannot express self-referencing pairs — renaming a copy `ρ_{T₂}(T)` is mandatory!
```
