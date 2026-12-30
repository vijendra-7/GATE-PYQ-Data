## 1. Natural Join — Combining Split Tables Back Together

### Intuition & Analogy

Think of a university office that keeps two separate registers: one register (`Student`, called `S`) stores each student's name, `SSN`, date of birth, and pay `Grade`, while a second register (`Pay-Grade`, called `T`) stores how much salary each `Grade` earns. Looking up `DOB` for `SSN = 132` takes just one register (`3678`), but finding the `Salary` of `SSN = 132` (`70`) or `SSN = 106` (`80`) forces you to match the `Grade` column across both registers. That natural row-matching operation—sticking two tables together wherever their same-named columns agree, without duplicating those shared columns—is the Natural Join (`⋈`).

### Formal Rule

```formula
R₃ := R₁ ⋈ R₂
Common attributes: C = R₁ ∩ R₂ (attributes with the exact same name)
Step 1: Keep every pair of tuples (t₁ ∈ R₁, t₂ ∈ R₂) such that t₁[C] = t₂[C]
Step 2: Write each common attribute in C only once in the output schema (R₁ ∪ R₂)
Special case (C = ∅): R₁ ⋈ R₂ = R₁ × R₂  (Cartesian product: |R₁| × |R₂| rows)
```

- When two [[Relation]]s share **multiple** attributes (a composite match like `(age, zip)` or `(B, C)`), **every** shared attribute must match simultaneously for two [[Tuple]]s to join.
- Match **equal values**, never row positions—rows in two tables can appear in completely different orders.
- A tuple whose value in the common column(s) has **no match** in the other table simply drops out of the result (no NULL padding in a natural join).
- A tuple whose common value matches **k** rows in the other table produces **k** output rows.
- If the two [[Relation]]s share **zero** same-named [[Attribute]]s (`R₁ ∩ R₂ = ∅`), every row of the first pairs with every row of the second—producing the Cartesian product `R₁ × R₂`.

### Worked Walkthroughs

**Walkthrough A — `Student` (`S`) ⋈ `Pay-Grade` (`T`)**

```schema
name: S (Student)
tag: 4 rows
pk: SSN
cols: Name | SSN | DOB | Grade
A | 121 | 2367 | 2
A | 132 | 3678 | 3
B | 101 | 3498 | 4
C | 106 | 2987 | 2
```

```schema
name: T (Pay-Grade)
tag: 3 rows
pk: Grade
cols: Grade | Salary
2 | 80
3 | 70
4 | 70
```

Common attribute: `Grade`. Match each student's `Grade` to `T.Grade` and keep `Grade` once:

```schema
name: R = S ⋈ T
tag: degree 5 · 4 rows
pk: SSN
cols: Name | SSN | DOB | Grade | Salary
A | 121 | 2367 | 2 | 80
A | 132 | 3678 | 3 | 70
B | 101 | 3498 | 4 | 70
C | 106 | 2987 | 2 | 80
```

Single-table lookups: `DOB` of `SSN = 132` is `3678`; `Name` of `SSN = 106` is `C`. Cross-table lookups (now readable in `S ⋈ T`): `Salary` of `SSN = 132` is `70`; `Salary` of `SSN = 106` is `80`.

**Walkthrough B — `Student_Details` ⋈ `Student_Result`**

```schema
name: Student_Details ⋈ Student_Result
tag: common: Roll No.
pk: Roll No.
cols: Roll No. | Name | Address | Marks
1 | Anoop | Delhi | 20
2 | Anurag | Noida | 30
3 | Ganesh | UP | 10
```

**Walkthrough C — Non-Aligned Keys: `Employee` ⋈ `Department`**

```schema
name: Employee
pk: Empid
cols: Empid | Name | City
1 | Rahul | Delhi
2 | Krish | Kol
3 | Jay | Mum
```

```schema
name: Department
pk: did
cols: did | DepName | Empid
101 | IT | 3
102 | HR | 1
103 | Admin | 2
```

Equating `Empid` (not row number!) gives `(1, Rahul, Delhi, 102, HR)`, `(2, Krish, Kol, 103, Admin)`, and `(3, Jay, Mum, 101, IT)`.

**Walkthrough D — Composite Common Attributes: `AnonPatient P` ⋈ `Voters V`**

Common attributes are `(age, zip)` together. `(54, 98125, heart)` matches `(p1, 54, 98125)` → `(54, 98125, heart, p1)`, and `(20, 98120, flu)` matches `(p2, 20, 98120)` → `(20, 98120, flu, p2)`.

**Walkthrough E — Dangling Rows & Duplicate Matches: `R(A, B)` ⋈ `S(B, C)`**

- `R` = `{(X, Y), (X, Z), (Y, Z), (Z, V)}`
- `S` = `{(Z, U), (V, W), (Z, V)}`
- `(X, Y)` finds no `B = Y` in `S` → **dropped**.
- `(X, Z)` matches both `(Z, U)` and `(Z, V)` → `(X, Z, U)`, `(X, Z, V)`.
- `(Y, Z)` matches both `(Z, U)` and `(Z, V)` → `(Y, Z, U)`, `(Y, Z, V)`.
- `(Z, V)` matches `(V, W)` → `(Z, V, W)`.
- Output: **5 rows** (`Degree` = 3, `Cardinality` = 5).

**Walkthrough F — Two Shared Columns: `R(A, B, C)` ⋈ `S(B, C, D)`**

- `R` = `{(3, 3, 2), (6, 4, 3), (2, 4, 1), (3, 5, 1), (7, 1, 2)}`
- `S` = `{(5, 1, 6), (1, 5, 8), (4, 3, 9)}`
- Common attributes: `(B, C)`. Check pairs strictly in `(B, C)` order: `(4, 3)` matches `(4, 3, 9)` → `(6, 4, 3, 9)`; `(5, 1)` matches `(5, 1, 6)` → `(3, 5, 1, 6)`.
- Output schema: `(A, B, C, D)`, **Degree (arity) = 4**, **Cardinality = 2 rows**.

**Walkthrough G — Zero Common Attributes: `S(a, b)` ⋈ `R(c, d)`**

Recall discrete math Cartesian product: for `A = {a, b}` and `B = {1, 2, 3}`, `A × B = {(a,1), (a,2), (a,3), (b,1), (b,2), (b,3)}`. Similarly, with `S(a, b) = {(1, 2), (2, 2)}` and `R(c, d) = {(2, 3), (1, 2)}`, we have `S ∩ R = ∅`, so `S ⋈ R = S × R` has `2 × 2 = 4` rows:

```schema
name: S ⋈ R (= S × R)
tag: disjoint schemas · 4 rows
cols: a | b | c | d
1 | 2 | 2 | 3
1 | 2 | 1 | 2
2 | 2 | 2 | 3
2 | 2 | 1 | 2
```

```summary
Natural Join matches tuples on all equal same-named attributes (writing each once) and collapses to a Cartesian product whenever schemas share no attribute names.
```

---

## 2. Redundancy, Anomalies, and Who Decides FDs

### Intuition & Analogy

As Charles Dickens quipped, *"It is a melancholy truth that even great men have their poor relations."* Putting unrelated facts inside one giant "universal" table forces the database to copy the same fact over and over—like writing `"Kanpur → UP"` or `"Comp. Sci. is in Taylor with budget 100000"` on every student or employee line. Every copy is an opportunity for data to go out of sync, block new records, or accidentally vanish.

### Formal Rule

- **Who decides [[Functional Dependency|FDs]]?** The **database owner / real-world domain rules**, never a single sample table snapshot. An FD is a **property of the schema**, and every valid instance of the database must satisfy it (for example, `Passportno → Name`, `Rollno → Name`, `District → State`).
- **Scope of FDs:** FDs belong to the **entire database**, not just one isolated table! If `P → N` (`Passportno → Name`) holds in the domain, it holds in *whatever* table happens to contain both `P` and `N`.
- **Four problems caused by redundancy:**
  1. **Redundant storage:** The exact same fact is stored repeatedly across multiple [[Tuple]]s, wasting space.
  2. **Update (modification) anomaly:** Updating one copy without updating every other copy leaves the database inconsistent.
  3. **Insertion anomaly (two sub-types):**
     - *Type 1:* Inserting a new dependent row (e.g., an employee in `Physics`) requires re-entering all department details accurately to stay consistent with existing rows.
     - *Type 2:* You **cannot** insert independent parent information (e.g., a brand-new department with zero employees yet) because the [[Primary Key]] (`ID` / `ssn` / `SSN`) **cannot be [[NULL]]** (violates [[Entity Integrity]]).
  4. **Deletion anomaly:** Deleting the last tuple referencing an entity (e.g., the sole employee in a department) silently erases all information about that entity too.

```figure
id: fd_tuple_agreement
caption: Figure 1 — Functional dependencies force matching determinants to share the same dependent values, driving repetition whenever the determinant is not a key.
```

```aside
label: Watch out.
Can NULL values fix redundancy anomalies? NO! NULLs cannot eliminate redundant storage or update anomalies at all. They can only partially mask one case (inserting an employee without knowing their wage/dept), and they completely FAIL to store a rating/department/grade with no employees or preserve it after the last employee leaves, because Primary Key columns cannot be NULL.
```

### Worked Walkthroughs

**Example 1 — `Emp-Dep` Table (12 rows)**

```schema
name: Emp-Dep
tag: FD: dept_name → building, budget
pk: ID
cols: ID | name | salary | dept_name | building | budget
22222 | Einstein | 95000 | Physics | Watson | 70000
12121 | Wu | 90000 | Finance | Painter | 120000
32343 | El Said | 60000 | History | Painter | 50000
45565 | Katz | 75000 | Comp. Sci. | Taylor | 100000
98345 | Kim | 80000 | Elec. Eng. | Taylor | 85000
76766 | Crick | 72000 | Biology | Watson | 90000
10101 | Srinivasan | 65000 | Comp. Sci. | Taylor | 100000
58583 | Califieri | 62000 | History | Painter | 50000
83821 | Brandt | 92000 | Comp. Sci. | Taylor | 100000
15151 | Mozart | 40000 | Music | Packard | 80000
33456 | Gold | 87000 | Physics | Watson | 70000
76543 | Singh | 80000 | Finance | Painter | 120000
```

- **Update anomaly:** Change `Comp. Sci.` building from `Taylor` to `Watson` in Katz's row (`45565`) but forget Srinivasan (`10101`) or Brandt (`83821`) → `Comp. Sci.` now contradicts itself across rows (or conflicts with another table listing `Taylor`).
- **Insertion anomaly:** Trying to add a brand-new department with no employee yet (teacher example: `"Herapheri"`, budget `500`) fails because `ID` is the [[Primary Key]] and cannot be [[NULL]]. And adding a new `Physics` employee forces retyping `Watson, 70000` consistently.
- **Deletion anomaly:** Deleting `Mozart` (`15151`) removes the **only** employee in `Music`, so `(Music, Packard, 80000)` disappears completely.

```aside
label: Slide slip caught.
One textbook note pasted alongside Emp-Dep mentions changing "the manager of department 5" across employee rows. That is a generic illustration from another schema—the Emp-Dep table shown here has columns (ID, name, salary, dept_name, building, budget) and no manager column or department 5.
```

**Example 2 — `Hourly_Emps` Table (5 rows)**

```schema
name: Hourly_Emps
tag: FD: rating → hourly_wages
pk: ssn
cols: ssn | name | lot | rating | hourly_wages | hours_worked
123-22-3666 | Attishoo | 48 | 8 | 10 | 40
231-31-5368 | Smiley | 22 | 8 | 10 | 30
131-24-3650 | Smethurst | 35 | 5 | 7 | 30
434-26-3751 | Guldu | 35 | 5 | 7 | 32
612-67-4134 | Madayan | 35 | 8 | 10 | 40
```

- `(rating = 8, hourly_wages = 10)` repeats 3 times; `(5, 7)` repeats 2 times.
- Updating wage for rating `8` in one row creates inconsistency. Deleting both `Smethurst` and `Guldu` destroys `(5 → 7)`. Recording a new rating's wage before hiring an employee with that rating is blocked because `ssn` cannot be [[NULL]].
- **Solution (Decomposition):** Replace with `Hourly_Emps2(ssn, name, lot, rating, hours_worked)` (5 rows) and `Wages(rating, hourly_wages)` (2 rows: `(8, 10)` and `(5, 7)`). Now wages can be inserted, updated in one row, or kept with zero employees!

```aside
label: Slide slip caught.
On the repeated copy of Hourly_Emps later in the slides, Smethurst's row shows "355" merged together where lot = 35 and rating = 5 should be separated (verified against the original Figure 15.1 table).
```

**Example 3 — `R(Name, SSN, DOB, Grade, Salary)` → Split into `S` & `T`**

- Original `R` repeats `"Grade = 2 implies Salary = 80"` twice. Deleting `SSN = 132` erases `Grade = 3 → Salary = 70`. Planning ahead to store `Grade = 1 → Salary = 90` before hiring fails because `SSN` cannot be [[NULL]].
- **Solution:** Split `R` into `S(Name, SSN, DOB, Grade)` and `T(Grade, Salary)`. Now you can delete `SSN = 132` while keeping `(3, 70)` in `T`, insert `(1, 90)` into `T` with no employee yet, and reconstruct `R` anytime with SQL natural join:
  `SELECT INTO R Name, SSN, DOB, S.Grade AS Grade, Salary FROM T, S WHERE T.Grade = S.Grade;`

```aside
label: Slide slip caught.
The bullet text on the split-table slide accidentally reads 'Store "Grade = 2 implies Salary = 90", planning for hiring employees with Grade = 1'. Looking directly at table T right below it confirms the intended rule is Grade = 1 → Salary = 90 (while Grade = 2 stays Salary = 80).
```

**Four informal guidelines for good schema design:**
1. Keep attribute semantics clear in each schema.
2. Reduce redundant information in tuples.
3. Reduce [[NULL]] values in tuples.
4. Disallow the possibility of generating spurious tuples.

```summary
Redundancy caused by non-key FDs triggers storage waste plus Update, Insertion, and Deletion anomalies—NULLs cannot fix them; decomposition into smaller tables can.
```

---

## 3. Formal Decomposition & Attribute Preservation

### Intuition & Analogy

Decomposition is like splitting one giant messy ledger into smaller, focused registers ("putting up a dividing wall" between unrelated details—just like the classic Hindi comedy wall scene dividing one house into two!). You must make sure **every single column** lands in at least one smaller table—columns are allowed to **overlap** (that overlap is the glue we join on later!), never vanish, and never appear out of thin air.

### Formal Rule

```formula
Given relation schema R = {A₁, A₂, …, Aₙ}:
A decomposition D_R = {R₁, R₂, …, Rₘ} is valid iff:
  1. Each Rᵢ ⊆ R  (no brand-new invented attributes outside R)
  2. ⋃ᵢ₌₁ᵐ Rᵢ = R  (Attribute Preservation: no attribute of R is lost)
Note: Rᵢ and Rⱼ do NOT need to be disjoint (overlap is essential for lossless joins!).
```

```figure
id: dbms_design_flow
caption: Figure 2 — Decomposition turns a redundant universal schema into smaller schemas while aiming to preserve information and dependencies.
```

Two fundamental quality properties decide whether a valid decomposition is actually **good**:
1. **Lossless-join property:** Recover every instance of `R` exactly by natural-joining `R₁, …, Rₘ` (mandatory!).
2. **Dependency preservation property:** Enforce every constraint in `F` inside individual `Rᵢ` without joining tables (desirable!).

### Worked Walkthroughs

**Valid vs Invalid Decompositions of `R = ABCD`:**
- `D₁ = {AB, CD}` — valid binary decomposition (note: later we'll see it can be lossy if disjoint!).
- `D₂ = {AB, ACD}` — valid binary decomposition (`A` overlaps).
- `D₃ = {A, BCD}` — valid binary decomposition.
- `D₄ = {AB, BC, CD, AD}` — valid 4-way decomposition.

**Check on `R(a, b, c, d, e)`:**
- `D₁(ab, cd, e)` → **Valid** (`ab ∪ cd ∪ e = abcde`, all subsets of `R`).
- `D₂(ab, cd)` → **Invalid** (`e` is lost!).
- `D₃(ab, cde, af)` → **Invalid** (`f ∉ R`—invented attribute!).

```summary
A decomposition is valid only when every sub-schema is a subset of R and their union equals R (Attribute Preservation); overlap between sub-schemas is allowed and usually needed.
```

---

## 4. Lossless vs Lossy Decomposition & The Binary Test

### Intuition & Analogy

A **huge beginner mistake** is thinking "lossy" means *losing original rows*. It doesn't! Every original tuple is always still sitting inside the natural join. Instead, "lossy" means **gain of spurious (fake/extra) tuples**, causing a **loss of information/knowledge**.

Teacher's **"Hulu-Hulu Teacher" analogy**: A standard textbook gives you only correct concepts. A "Hulu-Hulu" teacher mixes the correct concepts *together with wrong concepts*—you didn't lose the real facts, you drowned them in fake facts, causing **loss of knowledge**!

### Formal Rule

```formula
For ANY decomposition D = {R₁, R₂, …, Rₘ} of R:
  R₁ ⋈ R₂ ⋈ … ⋈ Rₘ ⊇ R    (ALWAYS holds — never lose original tuples!)

Lossless iff (for EVERY valid instance r of R):
  Π_{R₁}(r) ⋈ Π_{R₂}(r) ⋈ … ⋈ Π_{Rₘ}(r) = r   (NEVER produces spurious tuples)

Lossy iff (for SOME valid instance r of R):
  Π_{R₁}(r) ⋈ Π_{R₂}(r) ⋈ … ⋈ Π_{Rₘ}(r) ⊃ r   (MAY produce spurious tuples)
```

**Binary Decomposition Theorem (Necessary & Sufficient!):**

```formula
For D = {R₁, R₂} of R under FD set F:
  Lossless ⟺  (R₁ ∩ R₂) → R₁  OR  (R₁ ∩ R₂) → R₂   in F⁺
           ⟺  (R₁ ∩ R₂) is a Superkey of R₁ OR of R₂
  Lossy    ⟺  (R₁ ∩ R₂) ↛ R₁  AND (R₁ ∩ R₂) ↛ R₂   in F⁺
```

```figure
id: dbms_5d_infer_test
caption: Figure 3 — To test (R₁ ∩ R₂) → R₁ or R₂ in F⁺, compute the attribute closure (R₁ ∩ R₂)⁺ and check whether it covers all of R₁ or all of R₂.
```

- **Important nuance:** `R₁ ∩ R₂` only needs to be a [[Superkey]] of **at least one** of `R₁` or `R₂`—it may or may not be a [[Superkey]] of the original universal relation `R`!
- **Schema vs Instance Golden Rule:** [[Functional Dependency|FDs]], [[Candidate Key|keys]], normal forms (`2NF`, `3NF`, `BCNF`), lossless/lossy decomposition, and dependency preservation are **all properties of the SCHEMA (and `F`), NEVER of a single instance!**
  - Seeing `R₁ ⋈ R₂ = R` on one instance **never** proves a decomposition is lossless!
  - Seeing `R₁ ⋈ R₂ ⊃ R` on a *valid* instance (one obeying `F`) **does** prove it is lossy!

### Worked Walkthroughs

**Walkthrough A — Instance Lossy vs Lossless (`R(a, b, c)`)**

Original instance `R` = `{(1, 2, 3), (2, 2, 3), (3, 2, 2)}`.
- **`D₁ = {R₁(a, b), R₂(b, c)}` (Lossy!):** `R₁ = {(1,2), (2,2), (3,2)}` (3 rows), `R₂ = {(2,3), (2,2)}` (2 rows). Natural join `R₁ ⋈ R₂` has `3 × 2 = 6` rows: original `(1,2,3), (2,2,3), (3,2,2)` **plus 3 spurious tuples** `(1,2,2), (2,2,2), (3,2,3)`. Now asking `"When c = 2, what is a?"` wrongly answers `1, 2, or 3` instead of only `3`! (`R₁ ⋈ R₂ ⊃ R`.)
- **`D₂ = {R₁(a, b), R₂(a, c)}` (Lossless on this instance—`a` is unique in `R₁`!):** `R₁ = {(1,2), (2,2), (3,2)}`, `R₂ = {(1,3), (2,3), (3,2)}`. Join reconstructs exactly `{(1,2,3), (2,2,3), (3,2,2)} = R` (3 rows, 0 spurious).

**Walkthrough B — `employee(ID, name, street, city, salary)` Split on `name`**

Original `employee`: `(57766, Kim, Main, Perryridge, 75000)` and `(98776, Kim, North, Hampton, 67000)`. Decomposed into `R₁(ID, name)` and `R₂(name, street, city, salary)`. Common attribute `name` is NOT a [[Superkey]] of `R₁` or `R₂` (two distinct employees are named `Kim`). Natural join returns **4 rows**: the 2 originals plus 2 spurious cross-matched rows `(57766, Kim, North, Hampton, 67000)` and `(98776, Kim, Main, Perryridge, 75000)`.

*(Note: A handwritten label on the first copy of this slide wrote "Not a natural join" before the next slide corrected it to show that those 4 rows ARE indeed the natural join.)*

**Walkthrough C — `R(A, B, C, D)` → `R₁(A, B, C)`, `R₂(B, C, D)` (`*` = natural join)**

- `R` = `{(1,2,3,4), (1,2,3,5), (4,2,3,4), (3,1,4,2)}` (4 rows).
- `R₁` = `{(1,2,3), (4,2,3), (3,1,4)}`; `R₂` = `{(2,3,4), (2,3,5), (1,4,2)}`.
- `R₁ * R₂` has **5 rows**: `(1,2,3,4), (1,2,3,5), (4,2,3,4), (4,2,3,5), (3,1,4,2)`. Row **`(4, 2, 3, 5)`** is spurious! Why? `R₁ ∩ R₂ = BC` determines neither `A` nor `D`.

**Walkthrough D — Diagrammed `R(A, B, C)` Instances**

- `R = {(α, 1, A), (β, 2, B)}` split into `R₁(A, B), R₂(B, C)` joins back to `R` (2 rows). *(Slide typo note: bottom caption prints `Π_A(r) ⋉ Π_B(r)` instead of `Π_{A,B}(r) ⋈ Π_{B,C}(r)`.)*
- `R = {(a₁, b₁, c₁), (a₁, b₂, c₂)}` split into `{AC, BC}` joins cleanly to 2 rows (no spurious tuples here); the **same** instance split into `{AB, AC}` joins on shared `a₁` to produce **4 rows** (`(a₁, b₁, c₁), (a₁, b₁, c₂), (a₁, b₂, c₁), (a₁, b₂, c₂)` — 2 spurious!).

**Walkthrough E — Schema-Based Binary Test (`R = {A, B, C, D, E}`, Korth 7.2)**

Given `F = {A → BC, CD → E, B → D, E → A}`:
- `A⁺ = ABCDE` (so `A` is a [[Candidate Key]] of `R`); `C⁺ = C`.
- **Decomposition 1:** `R₁ = {A, B, C}`, `R₂ = {A, D, E}`. `R₁ ∩ R₂ = A`. Since `A⁺ = ABCDE ⊇ R₁` (and `⊇ R₂`), `A → R₁` holds → **Lossless!**
- **Decomposition 2:** `R₁ = {A, B, C}`, `R₂ = {C, D, E}`. `R₁ ∩ R₂ = C`. `C⁺ = C`, which contains neither `R₁` nor `R₂` → `C ↛ R₁` AND `C ↛ R₂` → **Lossy!**

**Walkthrough F — The Single-Instance Trap (`R(a, b, c)`, `F = {a → b, a → c}`)**

- Check `D₂ = {R₁(a, b), R₂(b, c)}` on a single-row table `R = {(2, 3, 4)}`: `R₁ ⋈ R₂ = {(2, 3, 4)} = R`! Is `D₂` lossless? **NO!**
- Counterexample valid instance obeying `a → b` and `a → c` (distinct `a` values `2, 3, 4`): `R = {(2, 3, 4), (3, 3, 5), (4, 3, 5)}`.
  - `R₁(a, b) = {(2, 3), (3, 3), (4, 3)}` (3 rows)
  - `R₂(b, c) = {(3, 4), (3, 5)}` (2 rows)
  - `#Rows(R₁ ⋈ R₂) = 3 × 2 = 6` rows! (3 spurious tuples: `(2,3,5), (3,3,4), (4,3,4)`!)
- Schema check confirms immediately: `R₁ ∩ R₂ = b`, `b⁺ = b`, so `b ↛ R₁` and `b ↛ R₂` → **Lossy**.
- Contrast with `D₁ = {R₁(a, b), R₂(a, c)}`: `R₁ ∩ R₂ = a`, `a⁺ = abc ⊇ R₁` → **Lossless** on every valid instance!

```summary
Lossless means ZERO spurious tuples on every valid instance; for binary decompositions, check (R₁ ∩ R₂)⁺ ⊇ R₁ or R₂ on the schema—never trust a single sample instance.
```

---

## 5. Dependency Preservation & FD Projections (`Fᵢ`)

### Intuition & Analogy

Suppose you split a single office ledger into three department desks (`R₁, R₂, R₃`). Every time someone inserts or updates a row, you want to verify business rules ([[Functional Dependency|FDs]]). If every rule can be checked at a **single desk** without calling another desk to combine files (no **expensive join**!), the decomposition is **dependency preserving**. If you have to merge two desks just to check a rule like `B → D`, that rule isn't lost *forever* (assuming lossless join!), **but** enforcing it requires a costly join!

### Formal Rule

```formula
Projection of F onto Rᵢ:
  Fᵢ = { X → Y ∈ F⁺  |  X ∪ Y ⊆ Rᵢ }    (take from F⁺, NOT just F!)
  (In practice, keep only non-trivial FDs with no redundant LHS attributes.)

Four Universal Laws for ANY decomposition D = {R₁, …, Rₘ}:
  1. (⋃ Fᵢ)⁺ ⊆ F⁺    ALWAYS holds  (F always covers ⋃ Fᵢ)
  2. F⁺ ⊂ (⋃ Fᵢ)⁺    NEVER happens (decomposing cannot create extra FDs!)
  3. (⋃ Fᵢ)⁺ = F⁺    ⟺ Dependency Preserving (⋃ Fᵢ covers F)
  4. (⋃ Fᵢ)⁺ ⊂ F⁺    ⟺ Non-Dependency Preserving (joins needed to enforce F)
```

```figure
id: dbms_5d_cover_equiv
caption: Figure 4 — Checking dependency preservation reduces to FD set equivalence: since (⋃ Fᵢ)⁺ ⊆ F⁺ always holds, you only need to verify that every FD X → Y in F is implied by ⋃ Fᵢ (i.e., Y ⊆ X⁺ computed using ⋃ Fᵢ).
```

```steps
1 | Check Lossless First | Mandatory property: without lossless join, queries produce corrupted spurious tuples.
2 | Project F⁺ onto each Rᵢ | Compute closure X⁺ (under F) for every non-empty subset X ⊂ Rᵢ, keeping X⁺ ∩ Rᵢ − X (skip supersets of subsets that already cover Rᵢ).
3 | Test Every FD in F | For each X → Y in original F, compute X⁺ using ⋃ Fᵢ only. If Y ⊆ X⁺ for all FDs in F, it is Dependency Preserving!
```

```aside
label: Watch out.
Two classic GATE traps live right here:
1. Fᵢ comes from F⁺ (the FULL closure), NOT just the originally printed F! An FD like BC → A can hide inside R₁(A, B, C) even though BC → A was never written in F.
2. An FD X → Y in F does NOT have to sit physically inside a single Rᵢ to be preserved—it is preserved as long as it is LOGICALLY IMPLIED by ⋃ Fᵢ (e.g., A → C is implied by A → B ∈ F₁ and B → C ∈ F₂).
```

**Trade-off summary (why Dependency Preservation is *desirable* while Lossless is *mandatory*):**
- Single universal table: high redundancy, anomalies, wasted memory — **but** zero joins needed to read or validate FDs.
- Decomposed tables: less redundancy, fewer anomalies, less memory — **but** joins are costly operations (time).
- **Mandatory:** Lossless join (if non-dependency-preserving *and* lossless, `R₁ ⋈ R₂ = R` can still enforce every FD by joining).
- **Desirable:** Dependency preservation (enforces FDs locally without joining tables).

### Worked Walkthroughs

**Walkthrough A — Full Calculation on `R = {A, B, C, D, E}`, `F = {A → BC, CD → E, B → D, E → A}`**

Split into `R₁ = {A, B, C}` and `R₂ = {A, D, E}`:
1. **Lossless check:** `R₁ ∩ R₂ = A`, `A⁺ = ABCDE ⊇ R₁` → **Lossless**.
2. **Compute `F₁` on `R₁ = {A, B, C}`:**
   - `A⁺ = ABCDE` → `A → BC`
   - `B⁺ = BD` → `BD ∩ ABC = B` (nothing new)
   - `C⁺ = C` (nothing new)
   - `(BC)⁺ = BCDEA` (via `B → D`, `CD → E`, `E → A`!) → **`BC → A`** (hidden in `F⁺`!)
   - Skip `AB, AC` because `A` is already a [[Superkey]] of `R₁`.
   - Result: `F₁ = {A → BC, BC → A}`.
3. **Compute `F₂` on `R₂ = {A, D, E}`:**
   - `A⁺ = ABCDE` → `A → DE`
   - `D⁺ = D` (nothing)
   - `E⁺ = EABCD` → `E → AD`
   - Skip `AD, AE, DE` because `A` and `E` already determine all of `R₂`.
   - Result: `F₂ = {A → DE, E → AD}` (equivalently `{A → DE, E → A}`).
4. **Test every FD in `F` under `F₁ ∪ F₂ = {A → BC, BC → A, A → DE, E → AD}`:**
   - `A → BC`: preserved (`A → BC ∈ F₁`).
   - `E → A`: preserved (implied by `E → AD ∈ F₂`).
   - `CD → E`: `(CD)⁺` under `F₁ ∪ F₂` is `CD` (`E` missing!) → **NOT preserved**.
   - `B → D`: `B⁺` under `F₁ ∪ F₂` is `B` (`D` missing!) → **NOT preserved**.
5. **Verdict:** **Lossless, NOT Dependency Preserving.** (We didn't "truly destroy" `B → D` because `R₁ ⋈ R₂ = R` still enforces it—we just cannot check `B → D` without joining `R₁` and `R₂`!)

**Walkthrough B — Six `Fᵢ` Projection Drills (same `R = {A, B, C, D, E}`, `F = {A → BC, CD → E, B → D, E → A}`)**

Precomputed closures: `A⁺ = ABCDE`, `B⁺ = BD`, `C⁺ = C`, `D⁺ = D`, `E⁺ = EABCD`, `(BC)⁺ = BCDEA`, `(CD)⁺ = CDEAB`, `(BD)⁺ = BD`.

| Sub-relation | Projection `Fᵢ` (canonical / teacher form) | Key Insight |
| --- | --- | --- |
| `R₁(A, B, E)` | `{A → BE, E → BA}` | Both `A` and `E` are keys of `R₁` |
| `R₂(B, C, E)` | `{E → CB, BC → E}` | `BC → E` comes from `F⁺` (`B→D, CD→E`) |
| `R₃(B, C, D)` | `{B → D, CD → B}` | `BC → D` is redundant (implied by `B → D`) |
| `R₄(C, E)` | `{E → C}` | `C⁺ = C`, only `E → C` survives |
| `R₅(C, D, E)` | `{E → CD, CD → E}` | Both `E` and `CD` are keys of `R₅` |
| `R₆(B, D, E)` | `{E → BD, B → D}` | Equivalent minimal cover: `{E → B, B → D}` |

**Walkthrough C — Classic Transitive Dependency Split (`R(A, B, C)`, `F = {A → B, B → C, A → C}`, Key: `A`)**

- **`D₁ = {R₁(A, B), R₂(A, C)}`:**
  - Lossless? `R₁ ∩ R₂ = A`, `A → R₁` → **Lossless**.
  - `F₁ = {A → B}`, `F₂ = {A → C}`. Under `F₁ ∪ F₂`, `B⁺ = B` → `B → C` is lost! → **NOT Dependency Preserving**.
- **`D₂ = {R₁(A, B), R₂(B, C)}` (`★★★★★` high-yield exam classic!):**
  - Lossless? `R₁ ∩ R₂ = B`, `B⁺ = BC ⊇ R₂` (`B` is a key of `R₂`!) → **Lossless**.
  - `F₁ = {A → B}`, `F₂ = {B → C}`. What about `A → C`? `A → B` and `B → C` **logically imply `A → C`** by transitivity (`A⁺ = ABC` under `F₁ ∪ F₂`)! → **Dependency Preserving!**

**Walkthrough D — All Four Combinations Exist! (Examples 2a & 2b)**

- **Example 2a (`R = ABCD`, `F = {A → B, C → D}`, `D₁ = {AB, CD}`):**
  - `F₁ = {A → B}`, `F₂ = {C → D}` → `F₁ ∪ F₂ = F` → **Dependency Preserving!**
  - `R₁ ∩ R₂ = ∅` → neither `∅ → AB` nor `∅ → CD` holds → **Lossy!**
  - Notice both `AB` and `CD` are in [[Third Normal Form|3NF]]—being in 3NF does NOT make an arbitrary split lossless!
- **Example 2b (`R = ABCD`, `F = {A → B, B → C, C → D}`, `D = {ABC, CD}`):**
  - `R₁ ∩ R₂ = C`, `C⁺ = CD = R₂` (`C → R₂`) → **Lossless!**
  - `F₁ = {A → B, B → C}` (note: strictly `Π_{ABC}(F⁺)` also contains transitive `A → C`), `F₂ = {C → D}` → `(F₁ ∪ F₂)⁺ = F⁺` → **Dependency Preserving!**

```aside
label: Slide slip caught.
On Example 2b, the printed text writes F₁ = Π_{ABC}(F) = {A → B, B → C} and F = F₁ ∪ F₂. Formally, FD projection takes dependencies from F⁺ (so A → C and A → BC also belong to F₁), and the correct condition is (F₁ ∪ F₂)⁺ = F⁺—which still holds identically here.
```

```summary
Project F⁺ (never just F) onto each sub-relation, and remember (⋃ Fᵢ)⁺ ⊆ F⁺ always—Dependency Preservation holds iff every FD in F is logically implied by ⋃ Fᵢ.
```

## 7. Non-Additive Join, Classic `AB → C, C → B` Splits & Ullman's 4-Cycle

**Intuition / Analogy:** Why do textbooks also call a [[Lossless-Join Decomposition]] a **Non-Additive Join Decomposition**? Because joining back adds **zero phantom (spurious) rows** — nothing extra gets created!

### Example 3 — `R(A, B, C), F = {A → B}`

On the 5-row table `{(1,2,3), (1,2,4), (2,1,1), (3,1,0), (3,1,4)}`:
- **`D₁ = {AB, AC}`:** `R₁ ∩ R₂ = A`, and `A → B ∈ F⁺` (so `A → AB`) → **Lossless** (reconstructs all 5 exact rows!).
- **`D₂ = {AB, BC}`:** `R₁ ∩ R₂ = B`, and `B⁺ = B` → **Lossy** (on `B = 1`, `AB = {(2,1),(3,1)}` crosses with `BC = {(1,1),(1,0),(1,4)}` creating 3 phantom rows **`(2, 1, 0)`**, **`(2, 1, 4)`**, and **`(3, 1, 1)`**!).

### Classic BCNF-Style Contrast — `R(A, B, C), F = {AB → C, C → B}`

Watch how two different binary splits behave on the exact same schema:

| Split | `R₁ ∩ R₂` | Lossless? | `F₁`, `F₂` (non-trivial from `F⁺`) | DP? |
| :--- | :---: | :---: | :--- | :---: |
| **`{AC, BC}`** | `C` | **Yes** (`C⁺ = CB ⊇ BC`) | `F₁ = ∅`, `F₂ = {C → B}` | **No** (`(AB)⁺ = AB`, loses `AB → C`) |
| **`{AB, BC}`** | `B` | **No** (`B⁺ = B`) | `F₁ = ∅`, `F₂ = ∅` | **No** (loses both FDs!) |

### Ullman Example 2c — The Famous 4-Cycle DP Trap (`k = 3`)

Given `R(A, B, C, D)`, `F = {A → B, B → C, C → D, D → A}`, and `D = {R₁ = AB, R₂ = BC, R₃ = CD}`:
- **Question:** Is **`D → A`** lost because no sub-relation contains both `D` and `A`?
- **Answer:** **NO — `D → A` IS preserved!** Projecting from **`F⁺`** (NOT just `F`!) reveals reverse edges via the 4-cycle:
  - `F₁ = {A → B, B → A}` (since `B → C → D → A`)
  - `F₂ = {B → C, C → B}` (since `C → D → A → B`)
  - `F₃ = {C → D, D → C}` (since `D → A → B → C`)
- Under `F₁ ∪ F₂ ∪ F₃`, **`D⁺ = {D, C, B, A}`** contains `A` → **`D → A` is preserved**, so `(F₁ ∪ F₂ ∪ F₃)⁺ = F⁺` (**DP ✓**)!

### Example 4 & Example 5 — Binary Lossless Formula Drills

Binary test: `F ⊨ (R₁ ∩ R₂) → (R₁ − R₂)` **OR** `F ⊨ (R₁ ∩ R₂) → (R₂ − R₁)`.
For **`R(A, B, C, D), F = {A → B, C → D}`**:

| Partition | `R₁ ∩ R₂` | `R₁ − R₂` | `R₂ − R₁` | Lossless? |
| :--- | :---: | :---: | :---: | :---: |
| `ρ₁ = {AB, CD}` | `∅` | `AB` | `CD` | **No** |
| `ρ₂ = {AC, BCD}` | `C` | `A` | `BD` | **No** (`C ↛ A`, `C ↛ BD`) |
| **`ρ₃ = {ABC, CD}`** | `C` | `AB` | `D` | **Yes** (`C → D ∈ F⁺`!) |
| `ρ₄ = {BD, ACD}` *(printed `ρ₂` typo)* | `D` | `B` | `AC` | **No** |

```summary
Lossless-Join ≡ Non-Additive Join. Always project from F⁺ (the 4-cycle {AB, BC, CD} preserves D → A!), and check every single binary partition systematically.
```

## 8. Normalization Goals & Non-Binary (`k ≥ 3`) Decompositions

**Why Normal Forms Exist:** As you step **`1NF → 2NF → 3NF → BCNF`**, **redundancy due to functional dependencies steadily decreases**, hitting **`0%` redundancy due to FDs** in [[Boyce-Codd Normal Form|BCNF]] *(note: other kinds of redundancy, such as multi-valued dependencies, can still exist!)*.

**Goals of Normalization:**
1. Free tables from undesirable insertion, update, and deletion anomalies.
2. Minimize restructuring when new data types arrive.
3. Decompose `R` into `R₁, …, Rₖ` where each sub-schema is in good normal form ([[Third Normal Form|3NF]] or [[Boyce-Codd Normal Form|BCNF]]), **lossless** (mandatory), and preferably **[[Dependency Preservation|dependency preserving]]**.

### Non-Binary Decompositions (`k ≥ 3` Sub-Relations)

- **Checking [[Dependency Preservation]] (`k ≥ 3`):** Use the **exact same method** — project `Fᵢ = Π_{Rᵢ}(F⁺)` onto every sub-relation and verify whether **`(F₁ ∪ F₂ ∪ … ∪ Fₖ)⁺ = F⁺`**.
- **Checking [[Lossless-Join Decomposition]] (`k ≥ 3`):** **STOP — do NOT successively join 2-by-2 tables!**

```aside
label: Major GATE trap (k ≥ 3 losslessness)!
tone: warn
For `k ≥ 3` tables, joining two tables at a time using the binary test can give the **WRONG answer** (a valid lossless 3-way decomposition may have no lossless pair, and pairwise ordering tricks fail). Always use **The Chase Test** for non-binary decompositions!
```

```summary
End of Lecture 7ABC (Learn). Work through all 38 problems in the Practice deck, including the final non-additive, 4-cycle, and non-binary Chase rules!
```
