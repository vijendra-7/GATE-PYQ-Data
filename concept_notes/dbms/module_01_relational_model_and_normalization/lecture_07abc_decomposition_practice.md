## 1. Natural Join Drills

### Q1 · Student ⋈ Pay-Grade Cross-Table Lookup
```quiz
q: Given Student S(Name, SSN, DOB, Grade) = {(A, 121, 2367, 2), (A, 132, 3678, 3), (B, 101, 3498, 4), (C, 106, 2987, 2)} and Pay-Grade T(Grade, Salary) = {(2, 80), (3, 70), (4, 70)}, what are (Salary of SSN = 132, Salary of SSN = 106, Degree of S ⋈ T, Cardinality of S ⋈ T)?
a | (80, 70, 6, 4) | Grade values are swapped, and common column Grade is NOT duplicated in natural join.
*b | (70, 80, 5, 4) | Correct! Grade 3 → 70, Grade 2 → 80, Grade appears once giving 5 columns and 4 rows.
c | (70, 80, 6, 4) | Degree is 5, not 6, because Grade is written only once.
d | (70, 70, 5, 3) | SSN = 106 has Grade = 2 (Salary 80), and all 4 students match.
explain: Common attribute between S and T is Grade.
- Join S ⋈ T yields schema (Name, SSN, DOB, Grade, Salary) → Degree = 5.
- Rows: (A, 121, 2367, 2, 80), (A, 132, 3678, 3, 70), (B, 101, 3498, 4, 70), (C, 106, 2987, 2, 80) → Cardinality = 4.
- SSN = 132 has Grade = 3 → Salary = 70; SSN = 106 has Grade = 2 → Salary = 80.
- Single-table lookups: DOB(SSN = 132) = 3678; Name(SSN = 106) = C.
trap: Do not count the common attribute twice in the Degree of a natural join.
```

### Q2 · Student_Details ⋈ Student_Result
```quiz
q: Student_Details(Roll No., Name, Address) has {(1, Anoop, Delhi), (2, Anurag, Noida), (3, Ganesh, UP)} and Student_Result(Roll No., Marks) has {(1, 20), (2, 30), (3, 10)}. What is the schema and row count of Student_Details ⋈ Student_Result?
a | (Roll No., Name, Address, Roll No., Marks), 3 rows | Natural join projects out the duplicate Roll No. column.
*b | (Roll No., Name, Address, Marks), 3 rows | Correct! Matched on Roll No. = 1, 2, 3 with Roll No. written once.
c | (Roll No., Name, Address, Marks), 9 rows | That would be a Cartesian product, not a natural join on Roll No.
d | (Name, Address, Marks), 3 rows | One copy of Roll No. IS kept in the natural join result.
explain: Equate the single common attribute Roll No. and keep one copy:
- (1, Anoop, Delhi, 20)
- (2, Anurag, Noida, 30)
- (3, Ganesh, UP, 10)
- Degree = 4, Cardinality = 3.
```

### Q3 · Employee ⋈ Department (Non-Aligned Empid)
```quiz
q: Employee(Empid, Name, City) = {(1, Rahul, Delhi), (2, Krish, Kol), (3, Jay, Mum)} and Department(did, DepName, Empid) = {(101, IT, 3), (102, HR, 1), (103, Admin, 2)}. In Employee ⋈ Department, which DepName pairs with Rahul?
a | IT | That joins row 1 with row 1 instead of matching equal Empid values!
*b | HR | Correct! Rahul has Empid = 1, which matches (102, HR, 1).
c | Admin | Admin belongs to Empid = 2 (Krish).
d | Empty result (no match) | All three Empid values 1, 2, 3 match across the two tables.
explain: Common attribute is Empid. Match values, never row positions:
- Empid = 1: (1, Rahul, Delhi, 102, HR)
- Empid = 2: (2, Krish, Kol, 103, Admin)
- Empid = 3: (3, Jay, Mum, 101, IT)
trap: Relational tables are unordered sets; never join row-by-row visually.
```

### Q4 · AnonPatient P ⋈ Voters V (Composite Join)
```quiz
q: P(age, zip, disease) = {(54, 98125, heart), (20, 98120, flu)} and V(name, age, zip) = {(p1, 54, 98125), (p2, 20, 98120)}. What is the schema and result of P ⋈ V?
a | (age, zip, disease, name, age, zip), 2 rows | Both shared columns age and zip must appear only once each.
b | (age, zip, disease, name), 4 rows | Matching (age, zip) keeps only equal pairs: 2 rows, not 4.
*c | (age, zip, disease, name), 2 rows: (54, 98125, heart, p1) and (20, 98120, flu, p2) | Correct! Both age and zip match together and are projected once.
d | (disease, name), 2 rows | Natural join retains one copy of each shared attribute.
explain: Common attribute set is {age, zip}. Equate both columns simultaneously:
- (54, 98125, heart) joins (p1, 54, 98125) → (54, 98125, heart, p1).
- (20, 98120, flu) joins (p2, 20, 98120) → (20, 98120, flu, p2).
- Schema has 4 attributes (age, zip, disease, name) and 2 rows.
```

### Q5 · R(A, B) ⋈ S(B, C) With Dangling & Multi-Match Tuples
```quiz
q: Given R(A, B) = {(X, Y), (X, Z), (Y, Z), (Z, V)} and S(B, C) = {(Z, U), (V, W), (Z, V)}, how many rows are in R ⋈ S?
a | 3 | Remember B = Z appears twice in R and twice in S (2 × 2 = 4 matches!).
b | 4 | Don't forget (Z, V) matching (V, W).
*c | 5 | Correct! (X, Z, U), (X, Z, V), (Y, Z, U), (Y, Z, V), and (Z, V, W).
d | 6 | (X, Y) has no match for B = Y in S, so it drops out.
explain: Common attribute is B:
- (X, Y): no B = Y in S → dropped.
- (X, Z) × {(Z, U), (Z, V)} → (X, Z, U), (X, Z, V) (2 rows).
- (Y, Z) × {(Z, U), (Z, V)} → (Y, Z, U), (Y, Z, V) (2 rows).
- (Z, V) × {(V, W)} → (Z, V, W) (1 row).
- Total = 5 rows.
trap: Dangling tuples are silently dropped in a natural join (no NULL padding).
```

### Q6 · Compute R(A, B, C) ⋈ S(B, C, D) — Degree & Cardinality
```quiz
q: Suppose R(A, B, C) = {(3, 3, 2), (6, 4, 3), (2, 4, 1), (3, 5, 1), (7, 1, 2)} and S(B, C, D) = {(5, 1, 6), (1, 5, 8), (4, 3, 9)}. What are the schema, degree (arity), and resulting rows of R ⋈ S?
a | (A, B, C, D), degree 4, 3 rows (including (7, 1, 2) with (1, 5, 8)) | (B, C) = (1, 2) ≠ (1, 5).
*b | (A, B, C, D), degree 4, 2 rows: (6, 4, 3, 9) and (3, 5, 1, 6) | Correct! Only (B, C) = (4, 3) and (5, 1) match.
c | (A, B, C, B, C, D), degree 6, 2 rows | Common columns B and C are each written only once.
d | (A, B, C, D), degree 4, 1 row | Both (4, 3) and (5, 1) match across R and S.
explain: Equate the composite pair (B, C):
- R has (B, C) ∈ {(3, 2), (4, 3), (4, 1), (5, 1), (1, 2)}.
- S has (B, C) ∈ {(5, 1), (1, 5), (4, 3)}.
- Intersection: {(4, 3), (5, 1)}.
- Output rows: (6, 4, 3, 9) and (3, 5, 1, 6) → Degree = Arity = 4, Cardinality = 2.
trap: (3, 5, 1) matches (5, 1, 6) because (B, C) = (5, 1), whereas (7, 1, 2) fails against (1, 5, 8) since C differs.
```

### Q7 · Natural Join With Zero Common Attributes — S(a, b) ⋈ R(c, d)
```quiz
q: Given S(a, b) = {(1, 2), (2, 2)} and R(c, d) = {(2, 3), (1, 2)}, what is S ⋈ R?
a | Empty relation (0 rows) because there is no common attribute | When S ∩ R = ∅, natural join becomes the Cartesian product, NOT empty!
b | 2 rows matching b = c | Attribute names differ (b ≠ c), so natural join does NOT equate them!
*c | 4 rows: S × R = {(1, 2, 2, 3), (1, 2, 1, 2), (2, 2, 2, 3), (2, 2, 1, 2)} | Correct! Disjoint schemas produce the Cartesian product.
d | 3 rows matching b = d | Natural join only equates attributes with the exact same name.
explain: Because S ∩ R = ∅ (no shared column names), the join condition is vacuously true for every pair of rows:
- S ⋈ R = S × R.
- Cardinality = |S| × |R| = 2 × 2 = 4 rows; Degree = 4.
trap: Classic GATE blunder: confusing "no matching names" (Cartesian product) with "matching names with no matching values" (empty set).
```

---

## 2. FDs, Redundancy Anomalies & Valid Decomposition

### Q8 · Who Decides FDs & Where Do They Apply?
```quiz
q: Which statement accurately describes Functional Dependencies (FDs) in relational database design?
a | FDs are discovered from a single table instance and apply only to that table. | Instances cannot prove FDs, and FDs are not restricted to one table.
*b | FDs are defined by the database owner/domain semantics, belong to the schema across the entire database, and every valid instance must satisfy them. | Correct! E.g., Passportno → Name holds in any table containing both attributes.
c | FDs are automatically generated by SQL whenever a PRIMARY KEY is omitted. | SQL does not invent semantic FDs automatically.
d | Once a relation is decomposed, FDs from the original table no longer apply to the database. | Domain FDs hold across the entire database even after splitting.
explain: FDs express real-world rules decided by the database owner (e.g., Rollno → Name, District → State, Passportno → Name).
- They are schema properties enforced across every valid database instance.
- Whenever attributes P and N appear together in any table of the database, P → N still holds.
```

### Q9 · Anomalies in Emp-Dep (12-Row Table)
```quiz
q: In Emp-Dep(ID, name, salary, dept_name, building, budget) with PK = ID and FD dept_name → building, budget, deleting Mozart (15151, Music, Packard, 80000) and failing to insert a new department "Herapheri" (budget 500) with no employees exemplify which anomalies respectively?
a | Update anomaly and Deletion anomaly | Deleting Mozart loses department data; inserting Herapheri is blocked.
b | Insertion anomaly and Update anomaly | That reverses the operations and mislabels update.
*c | Deletion anomaly and Insertion anomaly (Type 2) | Correct! Mozart is Music's sole employee; Herapheri lacks an employee ID (PK cannot be NULL).
d | Spurious tuple anomaly and Deletion anomaly | Spurious tuples come from lossy joins, not single-table operations.
explain: Check the three anomalies on Emp-Dep:
- Deletion anomaly: Mozart is the only row with dept_name = Music, so deleting Mozart erases (Music, Packard, 80000).
- Insertion anomaly Type 2: Adding Herapheri without an employee forces ID = NULL, violating Entity Integrity.
- Insertion anomaly Type 1: Adding a new employee in Physics requires repeating (Watson, 70000) accurately.
- Update anomaly: Changing Comp. Sci. building from Taylor to Watson in one row leaves the other Comp. Sci. rows inconsistent.
```

### Q10 · Hourly_Emps & Whether NULLs Fix Anomalies
```quiz
q: In Hourly_Emps(ssn, name, lot, rating, hourly_wages, hours_worked) with PK = ssn and FD rating → hourly_wages (5 rows: rating 8 → 10 three times; rating 5 → 7 twice), which statement about using NULL values is TRUE?
a | NULL values eliminate redundant storage and update anomalies completely. | NULLs never remove repeated (8, 10) pairs or prevent inconsistent edits.
b | Inserting a dummy row with ssn = NULL solves deleting Smethurst and Guldu (rating 5). | Primary key ssn cannot be NULL (violates Entity Integrity).
*c | NULLs can let you insert an employee with an unknown wage, but cannot store a rating's wage with no employee or fix redundancy/update anomalies. | Correct! Because ssn is the primary key and cannot be NULL.
d | NULLs fix every anomaly except the deletion anomaly. | NULLs also fail on redundant storage, update anomalies, and parent-only insertion.
explain: Check every anomaly with NULLs in Hourly_Emps:
- Redundant storage & update anomaly: untouched (rating 8 still stores wage 10 three times).
- Parent-only insertion (new rating with no employee) & keeping rating 5 after deleting Smethurst and Guldu: BOTH require ssn = NULL, forbidden by Entity Integrity.
- Decomposition into Hourly_Emps2(ssn, name, lot, rating, hours_worked) and Wages(rating, hourly_wages) resolves all of them.
```

### Q11 · Valid Decomposition Check on R(a, b, c, d, e)
```quiz
q: For relation R(a, b, c, d, e), evaluate the three candidate decompositions: D₁ = (ab, cd, e), D₂ = (ab, cd), and D₃ = (ab, cde, af). Which one(s) are VALID decompositions?
*a | Only D₁ | Correct! D₁ preserves all five attributes with no extra attributes; D₂ drops e; D₃ invents f.
b | D₁ and D₂ | D₂ loses attribute e (ab ∪ cd = abcd ≠ abcde).
c | D₁ and D₃ | D₃ adds attribute f, which is not a subset of R.
d | All three (D₁, D₂, D₃) | Both D₂ and D₃ violate the formal definition of decomposition.
explain: A valid decomposition D = {R₁, …, Rₘ} must satisfy Rᵢ ⊆ R for every i AND ⋃ Rᵢ = R (Attribute Preservation):
- D₁: ab ∪ cd ∪ e = abcde = R and all subsets of R → Valid.
- D₂: ab ∪ cd = abcd ≠ R (attribute e lost) → Invalid.
- D₃: af ⊈ R (extra attribute f invented) → Invalid.
trap: Attribute overlap (like a in R₁ and R₂) IS allowed; losing or inventing attributes is NOT.
```

---

## 3. Lossless vs Lossy Decomposition

### Q12 · What Does "Lossy Decomposition" Actually Mean?
```quiz
q: Which statement correctly characterizes a lossy decomposition D = {R₁, R₂, …, Rₘ} of R?
a | Some original tuples of R disappear when R₁ ⋈ R₂ ⋈ … ⋈ Rₘ is computed. | Original tuples are never lost — R ⊆ R₁ ⋈ … ⋈ Rₘ always holds!
*b | Original tuples remain, but for some valid instance the natural join produces extra spurious (wrong) tuples, causing loss of information. | Correct! R₁ ⋈ … ⋈ Rₘ ⊃ R for some valid instance.
c | At least one attribute of R is missing from ⋃ Rᵢ. | Missing attributes make it an invalid decomposition, not a lossy join.
d | Every single valid instance of R must generate spurious tuples. | "May generate" on SOME valid instance is enough to make it lossy.
explain: For ANY decomposition, R₁ ⋈ … ⋈ Rₘ ⊇ R always holds.
- Lossy means strict superset (⊃) on at least one valid instance: extra spurious tuples dilute truth with falsehood ("loss of knowledge," like mixing correct and wrong concepts).
- Lossless means equality (=) on every valid instance: zero spurious tuples ever.
```

### Q13 · Instance Analysis — R(a, b, c) Under D₁ vs D₂
```quiz
q: Given instance R(a, b, c) = {(1, 2, 3), (2, 2, 3), (3, 2, 2)}, compare D₁ = {R₁(a, b), R₂(b, c)} and D₂ = {R₁(a, b), R₂(a, c)} on this instance.
a | D₁ gives 3 rows (no spurious tuples); D₂ gives 6 rows (3 spurious). | That swaps D₁ and D₂!
*b | D₁ gives 6 rows (3 spurious: (1,2,2), (2,2,2), (3,2,3)); D₂ gives 3 rows (equals R). | Correct! b = 2 repeats in R₁ and R₂ creating 3 × 2 = 6 rows; a is unique (1, 2, 3) in D₂.
c | Both D₁ and D₂ give 3 rows on this instance. | D₁ has R₁ = 3 rows with b = 2 and R₂ = 2 rows with b = 2 → 6 rows.
d | D₁ gives 4 rows; D₂ gives 3 rows. | 3 × 2 = 6 rows, not 4.
explain: Compute projections and natural joins:
- D₁: R₁(a, b) = {(1,2), (2,2), (3,2)}, R₂(b, c) = {(2,3), (2,2)}. Join on b = 2 gives 3 × 2 = 6 rows — 3 spurious tuples: (1,2,2), (2,2,2), (3,2,3). Thus c = 2 wrongly maps to a ∈ {1, 2, 3}.
- D₂: R₁(a, b) = {(1,2), (2,2), (3,2)}, R₂(a, c) = {(1,3), (2,3), (3,2)}. Join on unique a gives exactly 3 rows = R.
trap: Remembering schema vs instance: D₁ is proven lossy by this valid instance, whereas D₂ only matches *this* instance unless an FD guarantees a → b or a → c.
```

### Q14 · Employee(ID, name, street, city, salary) Split on name
```quiz
q: employee = {(57766, Kim, Main, Perryridge, 75000), (98776, Kim, North, Hampton, 67000)} is decomposed into R₁(ID, name) and R₂(name, street, city, salary). How many rows and spurious tuples appear in R₁ ⋈ R₂?
a | 2 rows, 0 spurious tuples | Both rows share name = Kim, so each row in R₁ matches both rows in R₂!
b | 3 rows, 1 spurious tuple | 2 × 2 = 4 rows, not 3.
*c | 4 rows, 2 spurious tuples | Correct! (57766, Kim, North, Hampton, 67000) and (98776, Kim, Main, Perryridge, 75000) are spurious.
d | 0 rows, because name is not a key | Natural join matches equal values regardless of whether the column is a key.
explain: Common attribute name = Kim is NOT a superkey of R₁ (maps to 57766 and 98776) or R₂ (maps to both addresses/salaries).
- Natural join R₁ ⋈ R₂ yields 2 × 2 = 4 tuples: the 2 original rows plus 2 cross-matched spurious rows.
- Hence the decomposition is lossy.
```

### Q15 · Spurious Tuple in R(A, B, C, D) → R₁(A, B, C), R₂(B, C, D)
```quiz
q: Given R(A, B, C, D) = {(1, 2, 3, 4), (1, 2, 3, 5), (4, 2, 3, 4), (3, 1, 4, 2)}, decomposed into R₁(A, B, C) and R₂(B, C, D), which tuple in R₁ ⋈ R₂ (written R₁ * R₂) is spurious?
a | (1, 2, 3, 5) | Present in original R (row 2).
b | (4, 2, 3, 4) | Present in original R (row 3).
*c | (4, 2, 3, 5) | Correct! (4, 2, 3) ∈ R₁ joins with (2, 3, 5) ∈ R₂ on (B, C) = (2, 3), even though (4, 2, 3, 5) ∉ R.
d | (3, 1, 4, 2) | Present in original R (row 4).
explain: Compute projections:
- R₁(A, B, C) = {(1, 2, 3), (4, 2, 3), (3, 1, 4)}.
- R₂(B, C, D) = {(2, 3, 4), (2, 3, 5), (1, 4, 2)}.
- Join R₁ * R₂ yields 5 rows: (1,2,3,4), (1,2,3,5), (4,2,3,4), (4,2,3,5), (3,1,4,2).
- The 4th row (4, 2, 3, 5) was never in R — it is the sole spurious tuple.
```

### Q16 · Diagram Instance Comparison — {AC, BC} vs {AB, AC}
```quiz
q: Consider R(A, B, C) = {(a₁, b₁, c₁), (a₁, b₂, c₂)}. Compare D₁ = {R₁(A, C), R₂(B, C)} and D₂ = {R₁(A, B), R₂(A, C)} on this instance (and note R(A, B, C) = {(α, 1, A), (β, 2, B)} with {AB, BC}).
a | D₁ produces 4 rows; D₂ produces 2 rows. | That swaps D₁ and D₂!
*b | D₁ produces 2 rows (equals R); D₂ produces 4 rows (2 spurious: (a₁, b₁, c₂) and (a₁, b₂, c₁)). | Correct! C is unique (c₁, c₂) in D₁, while A repeats (a₁) in D₂.
c | Both D₁ and D₂ produce 2 rows. | D₂ joins two a₁ rows with two a₁ rows → 4 rows.
d | Both D₁ and D₂ produce 4 rows. | C takes distinct values c₁ and c₂, so D₁ produces only 2 rows.
explain:
- D₁ = {AC, BC}: {(a₁, c₁), (a₁, c₂)} ⋈ {(b₁, c₁), (b₂, c₂)} = {(a₁, b₁, c₁), (a₁, b₂, c₂)} = R (2 rows). Similarly, {(α, 1, A), (β, 2, B)} split into {AB, BC} joins on distinct B ∈ {1, 2} to give R (note: Π_{A,B}(r) ⋈ Π_{B,C}(r), NOT semijoin).
- D₂ = {AB, AC}: {(a₁, b₁), (a₁, b₂)} ⋈ {(a₁, c₁), (a₁, c₂)} joins on repeated a₁ → 4 rows, adding spurious (a₁, b₁, c₂) and (a₁, b₂, c₁).
```

### Q17 · Binary Lossless Check Part 1 (Korth 7.2)
```quiz
q: R = {A, B, C, D, E} with F = {A → BC, CD → E, B → D, E → A} is decomposed into R₁ = {A, B, C} and R₂ = {A, D, E}. Is this decomposition lossless?
*a | Yes — lossless, because R₁ ∩ R₂ = A and A⁺ = ABCDE covers R₁ (and R₂). | Correct! A is a candidate key of R and a superkey of both R₁ and R₂.
b | No — lossy, because A is not a key of R₂. | A⁺ = ABCDE contains {A, D, E}, so A IS a key of R₂ (and R₁).
c | No — lossy, because CD → E crosses both relations. | Crossing FDs affect dependency preservation, NOT lossless join.
d | Cannot be determined without sample tuples. | Lossless join is tested purely on schema and F, never on sample tuples.
explain: Apply the binary lossless test:
- R₁ ∩ R₂ = A.
- Compute A⁺ under F: A → ABC → ABCD (via B → D) → ABCDE (via CD → E).
- Since A⁺ = ABCDE, both A → R₁ and A → R₂ hold in F⁺ → Lossless join.
```

### Q18 · Binary Lossless Check Part 2
```quiz
q: Using the same R = {A, B, C, D, E} and F = {A → BC, CD → E, B → D, E → A}, is the decomposition R₁ = {A, B, C} and R₂ = {C, D, E} lossless?
a | Yes — lossless, because C → R₁. | C⁺ = C, which does not contain A or B.
b | Yes — lossless, because C → R₂ via CD → E. | C alone lacks D, so CD → E cannot fire!
*c | No — lossy, because R₁ ∩ R₂ = C and C⁺ = C covers neither R₁ nor R₂. | Correct! Neither C → R₁ nor C → R₂ holds in F⁺.
d | Yes — lossless, because A⁺ = ABCDE. | A is NOT in the intersection R₁ ∩ R₂ = {C}.
explain: Binary lossless test checks ONLY the intersection R₁ ∩ R₂:
- R₁ ∩ R₂ = C.
- Check F for any FD whose LHS is a subset of {C}: none! So C⁺ = {C}.
- Since C ↛ R₁ AND C ↛ R₂, the decomposition is lossy.
```

### Q19 · The Single-Instance Trap
```quiz
q: Given schema R(a, b, c) with F = {a → b, a → c} and decomposition D₂ = {R₁(a, b), R₂(b, c)}, a student tests instance R = {(2, 3, 4)} and finds R₁ ⋈ R₂ = R. Is D₂ lossless?
a | Yes — R₁ ⋈ R₂ = R proves D₂ is lossless. | Never judge losslessness from a single instance!
*b | No — D₂ is lossy because b⁺ = b covers neither R₁ nor R₂ (e.g., {(2,3,4), (3,3,5), (4,3,5)} produces 6 rows on join). | Correct! Schema test fails and a 3-row valid counterexample yields 3 spurious tuples.
c | Indeterminate — more FDs are needed to know. | F = {a → b, a → c} completely determines b⁺ = {b}.
d | Yes — because a is a candidate key of R. | The common attribute is b, not a!
explain:
- Schema test: R₁ ∩ R₂ = b. Under F = {a → b, a → c}, b⁺ = {b}, so b ↛ ab and b ↛ bc → Lossy!
- Valid counterexample obeying F (all a values distinct: 2, 3, 4): R = {(2, 3, 4), (3, 3, 5), (4, 3, 5)}.
- R₁(a, b) = {(2, 3), (3, 3), (4, 3)} (3 rows), R₂(b, c) = {(3, 4), (3, 5)} (2 rows).
- #Rows(R₁ ⋈ R₂) = 3 × 2 = 6 rows (3 spurious: (2,3,5), (3,3,4), (4,3,4)).
- Compare D₁ = {R₁(a, b), R₂(a, c)}: R₁ ∩ R₂ = a, a → R₁ → Lossless!
trap: Always check lossy/lossless on schema (F⁺), NEVER on an instance.
```

---

## 4. Dependency Preservation & FD Projection Drills

### Q20 · FD Projection F₁ on R₁(A, B, C)
```quiz
q: For R = {A, B, C, D, E} and F = {A → BC, CD → E, B → D, E → A}, what is a minimal cover of the FD projection F₁ onto R₁ = {A, B, C}?
a | {A → BC} | You missed a non-trivial FD implied by F⁺ using attributes outside R₁!
*b | {A → BC, BC → A} | Correct! (BC)⁺ = BCDEA contains A, so BC → A holds in R₁.
c | {A → BC, B → C} | B⁺ = BD, which does not contain C!
d | {A → BC, E → A} | E is not an attribute of R₁ = {A, B, C}.
explain: Compute closures under F for every non-empty proper subset of {A, B, C}:
- A⁺ = ABCDE → keep A → BC.
- B⁺ = BD → B⁺ ∩ ABC = B (nothing).
- C⁺ = C → nothing.
- (BC)⁺: start BC → BCD (B → D) → BCDE (CD → E) → BCDEA (E → A) → keep BC → A!
- AB and AC contain A (already determines ABC), so skip.
- Result: F₁ = {A → BC, BC → A}.
trap: Never restrict F₁ to FDs printed directly in F — always project from F⁺.
```

### Q21 · FD Projection F₂ on R₂(A, D, E)
```quiz
q: For the same R = {A, B, C, D, E} and F = {A → BC, CD → E, B → D, E → A}, what is the FD projection F₂ onto R₂ = {A, D, E}?
a | {E → A} | A⁺ = ABCDE also yields A → DE (and E → D follows via A → DE).
*b | {A → DE, E → AD} (equivalently {A → DE, E → A}) | Correct! Both A and E are keys of R₂; D⁺ = D.
c | {A → D, D → E, E → A} | D⁺ = D, so D → E does NOT hold!
d | {A → DE, CD → E, E → A} | C is not in R₂ = {A, D, E}.
explain: Compute closures under F for subsets of {A, D, E}:
- A⁺ = ABCDE → A⁺ ∩ ADE = ADE → keep A → DE.
- D⁺ = D → nothing.
- E⁺ = EABCD → E⁺ ∩ ADE = ADE → keep E → AD.
- Notice E → A and A → DE already imply E → D by transitivity, so {A → DE, E → AD} ≡ {A → DE, E → A}.
- Subsets AD, AE, DE all contain A or E (already keys of R₂), so nothing new.
```

### Q22 · Dependency Preservation of {ABC, ADE} (Exercise 2)
```quiz
q: For R = {A, B, C, D, E}, F = {A → BC, CD → E, B → D, E → A}, decomposed into R₁ = {A, B, C} and R₂ = {A, D, E}, is the decomposition dependency preserving? Which FDs in F are NOT preserved?
a | Yes — dependency preserving; all 4 FDs hold in F₁ ∪ F₂. | Test (CD)⁺ and B⁺ under F₁ ∪ F₂!
b | No — only B → D is lost. | Check CD → E under F₁ ∪ F₂: (CD)⁺ = CD.
*c | No — CD → E and B → D are NOT preserved (A → BC and E → A ARE preserved). | Correct! Under F₁ ∪ F₂, B⁺ = B and (CD)⁺ = CD.
d | No — E → A, CD → E, and B → D are all lost. | E → A IS preserved because E → AD ∈ F₂.
explain: We have F₁ ∪ F₂ = {A → BC, BC → A, A → DE, E → AD}. Test each FD in F:
- A → BC: A⁺ = ABCDE → Preserved.
- E → A: E⁺ = EABCD → Preserved.
- CD → E: (CD)⁺ = CD (E missing) → NOT preserved.
- B → D: B⁺ = B (D missing) → NOT preserved.
- Since {ABC, ADE} is lossless, B → D and CD → E are NOT truly lost from the database—they just cannot be enforced without joining R₁ and R₂.
```

### Q23 · Subset Laws — Can Decomposition Create Extra Dependencies?
```quiz
q: For ANY decomposition D = {R₁, R₂, …, Rₘ} of R under F, with projected FD sets Fᵢ, which statement is TRUE?
a | F⁺ ⊂ (⋃ Fᵢ)⁺ is possible if Fᵢ includes multi-attribute LHS FDs from F⁺. | Every Fᵢ is a subset of F⁺, so its union's closure can NEVER exceed F⁺.
*b | (⋃ Fᵢ)⁺ ⊆ F⁺ ALWAYS holds; equality (=) means dependency preserving, and strict subset (⊂) means non-dependency preserving. | Correct! F always covers ⋃ Fᵢ — decomposing can never create extra FDs.
c | (⋃ Fᵢ)⁺ = F⁺ holds for every lossless decomposition. | False! E.g., {ABC, ADE} is lossless yet non-dependency-preserving.
d | If (⋃ Fᵢ)⁺ ⊂ F⁺, then the decomposition must be lossy. | False! Lossless and DP are independent properties.
explain: Because every Fᵢ ⊆ F⁺, taking their union gives ⋃ Fᵢ ⊆ F⁺, and applying closure gives (⋃ Fᵢ)⁺ ⊆ (F⁺)⁺ = F⁺.
- F⁺ ⊂ (⋃ Fᵢ)⁺: NEVER happens.
- (⋃ Fᵢ)⁺ = F⁺: Dependency preserving (enforce FDs without joins).
- (⋃ Fᵢ)⁺ ⊂ F⁺: Non-dependency preserving (joins required to enforce missing FDs).
```

### Q24 · Projection Drill — F₁ on R₁(A, B, E)
```quiz
q: Same R = {A, B, C, D, E} and F = {A → BC, CD → E, B → D, E → A}. What is the FD projection F₁ onto R₁(A, B, E)?
a | {A → B, E → A} | Missing A → E, so E → B cannot be derived either.
*b | {A → BE, E → BA} | Correct! A⁺ = ABCDE and E⁺ = EABCD both cover all of {A, B, E}; B⁺ = BD adds nothing inside ABE.
c | {A → BE, B → E, E → BA} | B⁺ = BD does NOT contain E or A!
d | {A → E, B → A} | B⁺ = BD does NOT contain A!
explain: Intersect closures with R₁ = {A, B, E}:
- A⁺ ∩ ABE = ABE → A → BE.
- B⁺ ∩ ABE = BD ∩ ABE = B → nothing.
- E⁺ ∩ ABE = EABCD ∩ ABE = EAB → E → BA.
- Pairs AB, AE, BE all contain A or E (already keys of R₁), so nothing extra.
```

### Q25 · Projection Drill — F₂ on R₂(B, C, E)
```quiz
q: Same R = {A, B, C, D, E} and F = {A → BC, CD → E, B → D, E → A}. What is the FD projection F₂ onto R₂(B, C, E)?
a | {E → CB} | Don't stop at single attributes — compute (BC)⁺!
*b | {E → CB, BC → E} | Correct! E⁺ = EABCD gives E → CB, and (BC)⁺ = BCDEA gives BC → E.
c | {B → C, E → CB} | B⁺ = BD does not contain C.
d | {C → E, E → CB} | C⁺ = C does not contain E.
explain: Check every non-empty proper subset of {B, C, E}:
- B⁺ = BD → B; C⁺ = C → nothing; E⁺ = EABCD → E → CB.
- (BC)⁺ = BCDEA (via B → D, CD → E, E → A) → BC → E!
- BE and CE contain E (already determines all of BCE).
- Result: F₂ = {E → CB, BC → E}.
```

### Q26 · Projection Drill — F₃ on R₃(B, C, D)
```quiz
q: Same R = {A, B, C, D, E} and F = {A → BC, CD → E, B → D, E → A}. What is the minimal/non-redundant FD projection F₃ onto R₃(B, C, D)?
a | {B → D} | Missed CD → B from (CD)⁺ = CDEAB!
b | {B → D, CD → B, BC → D} | Redundant: BC → D is already implied by B → D (augmentation).
*c | {B → D, CD → B} | Correct! Both are non-trivial and neither implies the other.
d | {B → CD, CD → B} | B⁺ = BD does NOT contain C!
explain: Intersect closures with R₃ = {B, C, D}:
- B⁺ ∩ BCD = BD → B → D.
- C⁺ = C, D⁺ = D → nothing.
- (BC)⁺ = BCDEA → BC → D (redundant because B → D already holds!).
- (BD)⁺ = BD → nothing new.
- (CD)⁺ = CDEAB → CD → B (keep!).
- Thus F₃ = {B → D, CD → B}.
```

### Q27 · Projection Drill — F₄ on R₄(C, E)
```quiz
q: Same R = {A, B, C, D, E} and F = {A → BC, CD → E, B → D, E → A}. What is the FD projection F₄ onto R₄(C, E)?
a | ∅ (no non-trivial FDs) | Check E⁺: E → A → BC, which contains C!
*b | {E → C} | Correct! E⁺ ∩ CE = CE, while C⁺ = C.
c | {C → E} | C⁺ = C, so C does not determine E.
d | {E → C, C → E} | C⁺ = C fails to reach E.
explain: Only two proper non-empty subsets exist for R₄ = {C, E}:
- C⁺ = C → nothing.
- E⁺ = EABCD → E⁺ ∩ CE = {C, E} → E → C.
- Result: F₄ = {E → C}.
```

### Q28 · Projection Drill — F₅ on R₅(C, D, E)
```quiz
q: Same R = {A, B, C, D, E} and F = {A → BC, CD → E, B → D, E → A}. What is the FD projection F₅ onto R₅(C, D, E)?
a | {CD → E} | Missed E → CD from E⁺ = EABCD!
b | {E → CD} | Missed CD → E directly from F!
*c | {E → CD, CD → E} | Correct! Both E and CD are keys of R₅.
d | {E → CD, C → E, D → E} | C⁺ = C and D⁺ = D; neither alone determines E.
explain: Check subsets of {C, D, E}:
- C⁺ = C, D⁺ = D → nothing.
- E⁺ = EABCD → E⁺ ∩ CDE = CDE → E → CD.
- (CD)⁺ = CDEAB → (CD)⁺ ∩ CDE = CDE → CD → E.
- CE and DE contain E, so nothing new.
```

### Q29 · Projection Drill — F₆ on R₆(B, D, E)
```quiz
q: Same R = {A, B, C, D, E} and F = {A → BC, CD → E, B → D, E → A}. What is the FD projection F₆ onto R₆(B, D, E)?
a | {B → D} | Missed E → BD from E⁺ = EABCD!
*b | {E → BD, B → D} (equivalent minimal cover: {E → B, B → D}) | Correct! E⁺ covers BDE and B⁺ covers BD; D⁺ = D.
c | {E → BD, B → D, D → E} | D⁺ = D does not determine E.
d | {E → D, B → D} | Missed E → B!
explain: Intersect closures with R₆ = {B, D, E}:
- B⁺ ∩ BDE = BD → B → D.
- D⁺ = D → nothing.
- E⁺ ∩ BDE = EABCD ∩ BDE = EBD → E → BD.
- (BD)⁺ = BD → nothing new; BE, DE contain E.
- Note: E → D inside E → BD is implied by E → B and B → D (transitivity), so {E → BD, B → D} ≡ {E → B, B → D}.
```

---

## 5. Classic Transitive & 4-Combination Exercises

### Q30 · Transitive Exercise Part 1 — R(A, B, C) Split Into {AB, AC}
```quiz
q: Given R = (A, B, C), F = {A → B, B → C, A → C}, key A, decomposed into R₁(A, B) and R₂(A, C). Classify it.
a | Lossless and Dependency Preserving | Check B⁺ under F₁ ∪ F₂ = {A → B, A → C}.
*b | Lossless, NOT Dependency Preserving (B → C is lost) | Correct! A is a key of R₁ (and R₂), yet B → C cannot be inferred from {A → B, A → C}.
c | Lossy and Dependency Preserving | A → R₁ makes it lossless!
d | Lossy and NOT Dependency Preserving | A is in the intersection and A → AB holds.
explain:
- Lossless test: R₁ ∩ R₂ = A. A⁺ = ABC ⊇ R₁ → Lossless.
- Projections: F₁ = {A → B}, F₂ = {A → C}.
- Check F under F₁ ∪ F₂: B⁺ = B (C not reached!) → B → C is NOT preserved.
- Hence (F₁ ∪ F₂)⁺ ⊂ F⁺ → NOT Dependency Preserving.
```

### Q31 · Transitive Exercise Part 2 — R(A, B, C) Split Into {AB, BC}
```quiz
q: Given the same R = (A, B, C), F = {A → B, B → C, A → C}, key A, decomposed into R₁(A, B) and R₂(B, C). Is A → C preserved even though A and C never share a table?
a | Lossless, NOT Dependency Preserving because A → C sits in neither R₁ nor R₂. | Classic trap! An FD need NOT sit inside one table if it is implied by F₁ ∪ F₂!
*b | Lossless AND Dependency Preserving (A → C is implied by A → B and B → C). | Correct! B → BC gives lossless, and transitivity recovers A → C in (F₁ ∪ F₂)⁺.
c | Lossy and Dependency Preserving | R₁ ∩ R₂ = B and B⁺ = BC = R₂ → Lossless!
d | Lossy and NOT Dependency Preserving | Both properties hold here.
explain:
- Lossless test: R₁ ∩ R₂ = B. B⁺ = BC ⊇ R₂ (B is a key of R₂) → Lossless.
- Projections: F₁ = {A → B}, F₂ = {B → C}.
- Test A → C using F₁ ∪ F₂: A⁺ = A → AB (F₁) → ABC (F₂). Since C ∈ A⁺, A → C IS logically implied!
- Therefore (F₁ ∪ F₂)⁺ = F⁺ → Dependency Preserving!
trap: Most students wrongly assume A and C must coexist in one table to preserve A → C — transitivity across R₁ and R₂ preserves it automatically!
```

### Q32 · Example 2a — R = ABCD, F = {A → B, C → D}, D₁ = {AB, CD}
```quiz
q: Given R = ABCD, F = {A → B, C → D}, and D₁ = {AB, CD} (where both AB and CD are in 3NF), classify D₁.
a | Lossless and Dependency Preserving | R₁ ∩ R₂ = ∅! Disjoint tables with no constant FDs are lossy.
*b | Lossy and Dependency Preserving | Correct! F₁ = {A → B}, F₂ = {C → D} preserves F, while AB ∩ CD = ∅ makes it lossy.
c | Lossless and NOT Dependency Preserving | Exact opposite on both counts!
d | Lossy and NOT Dependency Preserving | Both FDs sit intact inside AB and CD.
explain:
- Dependency preservation: F₁ = {A → B} on AB, F₂ = {C → D} on CD → F₁ ∪ F₂ = F → DP holds!
- Lossless check: R₁ ∩ R₂ = ∅. Neither ∅ → AB nor ∅ → CD holds → Lossy (natural join degrades to Cartesian product AB × CD!).
trap: Every sub-schema being in 3NF does NOT guarantee a lossless decomposition!
```

### Q33 · Example 2b — R = ABCD, F = {A → B, B → C, C → D}, D = {ABC, CD}
```quiz
q: Given R = ABCD, F = {A → B, B → C, C → D}, and D = {ABC, CD}, classify D and identify F₁ and F₂.
a | Lossy, DP; F₁ = {A → B, B → C}, F₂ = {C → D} | C⁺ = CD = R₂, so D IS lossless!
*b | Lossless, DP; F₁ covers {A → B, B → C} (plus transitive A → C), F₂ = {C → D} | Correct! R₁ ∩ R₂ = C → R₂ (lossless) and (F₁ ∪ F₂)⁺ = F⁺ (DP).
c | Lossless, NOT DP; A → D is lost | A → B → C → D recovers A → D in (F₁ ∪ F₂)⁺.
d | Lossy, NOT DP | Both lossless and DP hold!
explain:
- Closures under F: A⁺ = ABCD, B⁺ = BCD, C⁺ = CD.
- Lossless check: R₁ ∩ R₂ = C. C⁺ = CD = R₂ → C → R₂ holds → Lossless.
- Projections: F₁ = Π_{ABC}(F⁺) has cover {A → B, B → C} (also includes transitive A → C, A → BC); F₂ = {C → D}.
- Check F under F₁ ∪ F₂: A → B ∈ F₁, B → C ∈ F₁, C → D ∈ F₂ → (F₁ ∪ F₂)⁺ = F⁺ → Dependency Preserving.
trap: Strictly, FD projection takes dependencies from F⁺, so A → C is also in F₁, though {A → B, B → C} is an equivalent cover of F₁.
```

## 6. Non-Additive Join, Classic `AB → C, C → B` Splits & Non-Binary Rules

### Q34 · Example 3 — Non-Additive Join on `R(A, B, C), F = {A → B}`
```quiz
q: Given R(A, B, C) with F = {A → B} and 5 rows {(1,2,3), (1,2,4), (2,1,1), (3,1,0), (3,1,4)}, compare D₁ = {AB, AC} and D₂ = {AB, BC}. Which rows are spurious in D₂?
a | D₁ is lossy; D₂ is lossless | Exact opposite! A → B makes D₁ lossless.
*b | D₂ is lossy, producing 3 spurious rows: (2, 1, 0), (2, 1, 4), and (3, 1, 1); D₁ is lossless | Correct! On B = 1, AB = {(2,1), (3,1)} crosses with BC = {(1,1), (1,0), (1,4)} to yield 6 rows instead of 3!
c | Both D₁ and D₂ are lossless on this instance | On B = 1, D₂ produces 3 extra rows that are NOT in R!
explain: Group the 5 rows by B:
- On B = 2: `(1,2,3)` and `(1,2,4)` have only one `A` value (`1`), so joining gives the exact 2 original rows.
- On B = 1: `AB` has `{(2,1), (3,1)}` and `BC` has `{(1,1), (1,0), (1,4)}`.
- Their natural join produces `2 × 3 = 6` rows: `(2,1,1)` ✓, `(2,1,0)` *(spurious!)*, `(2,1,4)` *(spurious!)*, `(3,1,1)` *(spurious!)*, `(3,1,0)` ✓, `(3,1,4)` ✓ — **3 spurious tuples total**!
- Meanwhile D₁ = {AB, AC} has `R₁ ∩ R₂ = A`, and `A → B ∈ F⁺` → **Non-Additive (Lossless) Join**!
trap: Always check **every** value of the shared column `B` — when 2 distinct `A` values share `B = 1` with 3 distinct `C` values, `2 × 3 = 6` rows appear!
```

### Q35 · `R(A, B, C), F = {AB → C, C → B}` — Split Into `{AC, BC}` vs `{AB, BC}`
```quiz
q: Given R(A, B, C) with F = {AB → C, C → B}, classify BOTH D₁ = {R₁ = AC, R₂ = BC} and D₂ = {R₁ = AB, R₂ = BC}.
a | D₁: Lossless & DP · D₂: Lossy & DP | Neither preserves AB → C!
*b | D₁: Lossless & NOT DP · D₂: Lossy & NOT DP | Correct! In D₁, C → CB makes it lossless while AB → C is lost; in D₂, B⁺ = B is lossy and both F₁, F₂ are empty!
c | D₁: Lossy & NOT DP · D₂: Lossless & NOT DP | Reversed! Check R₁ ∩ R₂ = C vs B.
d | Both are Lossless and DP | Neither preserves AB → C.
explain: Test both splits carefully:
- **D₁ = {AC, BC}:** `R₁ ∩ R₂ = C`. `C⁺ = {C, B} ⊇ BC` → **Lossless!** Projections: `F₁ = ∅` (only trivial), `F₂ = {C → B}`. Under `F₁ ∪ F₂`, `(AB)⁺ = {A, B}` (misses `C`) → **NOT DP!**
- **D₂ = {AB, BC}:** `R₁ ∩ R₂ = B`. `B⁺ = {B}` (covers neither `AB` nor `BC`) → **Lossy!** Projections: `F₁ = ∅`, `F₂ = ∅` (only trivial) → **NOT DP!**
trap: `D₁ = {AC, BC}` is the single most famous BCNF example in GATE showing that BCNF is always lossless but NOT always dependency preserving!
```

### Q36 · Ullman Example 2c — 4-Cycle `D → A` Preservation Trap
```quiz
q: Given R(A, B, C, D), F = {A → B, B → C, C → D, D → A}, and D = {R₁ = AB, R₂ = BC, R₃ = CD}, is the FD D → A lost in the projections?
a | Yes — no sub-relation contains both D and A | Classic trap! You must project from F⁺, NOT just F!
*b | No — D → A is preserved via transitivity across F₁, F₂, and F₃ | Correct! From F⁺, F₁ has B → A, F₂ has C → B, and F₃ has D → C, yielding D → C → B → A!
c | Only if we join R₁ and R₃ first | Dependency preservation checks logical implication without joining!
explain: Because `A → B → C → D → A` is a 4-cycle in `F⁺`, every attribute determines every other attribute (`A⁺ = B⁺ = C⁺ = D⁺ = ABCD`)!
- `F₁ = Π_{AB}(F⁺) = {A → B, B → A}`
- `F₂ = Π_{BC}(F⁺) = {B → C, C → B}`
- `F₃ = Π_{CD}(F⁺) = {C → D, D → C}`
- Under `F₁ ∪ F₂ ∪ F₃`, `D⁺ = {D, C, B, A}` contains `A` → **`D → A` IS preserved** (and DP holds!).
trap: Never test DP by looking only at whether the LHS and RHS appear together in a single table!
```

### Q37 · Example 5 — Binary Partition Check on `R(A, B, C, D), F = {A → B, C → D}`
```quiz
q: Given R(A, B, C, D) and F = {A → B, C → D}, which binary partition is LOSSLESS with respect to F?
a | ρ₁ = {AB, CD} | R₁ ∩ R₂ = ∅ → Lossy!
b | ρ₂ = {AC, BCD} | R₁ ∩ R₂ = C; neither C → A nor C → BD is in F⁺ → Lossy!
*c | ρ₃ = {ABC, CD} | Correct! R₁ ∩ R₂ = C, and C → D ∈ F⁺ (so C → CD) → Lossless!
d | ρ₄ = {BD, ACD} | R₁ ∩ R₂ = D; neither D → B nor D → AC is in F⁺ → Lossy!
explain: Apply `F ⊨ (R₁ ∩ R₂) → (R₁ − R₂)` OR `(R₁ ∩ R₂) → (R₂ − R₁)` to all four partitions:
- `ρ₁ = {AB, CD}`: intersection `∅` → No.
- `ρ₂ = {AC, BCD}`: intersection `C`; `C⁺ = {C, D}` covers neither `A` nor `BD` → No.
- `ρ₃ = {ABC, CD}`: intersection `C`; `C⁺ = {C, D} ⊇ D` (`C → D`) → **Yes (Lossless!)**.
- `ρ₄ = {BD, ACD}`: intersection `D`; `D⁺ = {D}` covers neither `B` nor `AC` → No.
trap: Remember in the original table, `{BD, ACD}` is accidentally printed with the label `ρ₂` a second time — always verify by attributes, not label!
```

### Q38 · Non-Binary (`k ≥ 3`) Lossless & DP Test Rule
```quiz
q: For a non-binary decomposition D = {R₁, R₂, …, Rₖ} (k ≥ 3), which pair of testing methods is ALWAYS mathematically valid?
a | DP: (⋃ Fᵢ)⁺ = F⁺ · Lossless: successively join pairs 2-by-2 using the binary test | WRONG! Successive pairwise joining fails for k ≥ 3!
*b | DP: (⋃ Fᵢ)⁺ = F⁺ · Lossless: The Chase Test (tableau test) | Correct! DP generalizes directly, while losslessness for k ≥ 3 requires the Chase Test!
c | DP: check each FD lies in one Rᵢ · Lossless: The Chase Test | Wrong! DP allows FDs to be implied via transitivity across Fᵢ (see Q36!).
d | Both require the Chase Test | Only losslessness requires the Chase Test; DP uses (⋃ Fᵢ)⁺ = F⁺.
explain:
- **Dependency Preservation (`k ≥ 3`):** Same exact rule as binary — project `Fᵢ = Π_{Rᵢ}(F⁺)` onto every sub-relation and verify `(F₁ ∪ … ∪ Fₖ)⁺ = F⁺`.
- **Lossless-Join (`k ≥ 3`):** Successively applying the binary test to pairs is **INVALID** — a 3-way decomposition can be lossless even when no pair is lossless. Use **The Chase Test**.
trap: Pairwise 2-by-2 checking is one of the most frequent GATE mistakes on 3-way and 4-way decompositions!
```
