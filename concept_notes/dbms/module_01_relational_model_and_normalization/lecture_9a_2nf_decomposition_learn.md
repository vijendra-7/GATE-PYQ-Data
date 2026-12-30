## 1. Full vs. Partial Functional Dependency

**Intuition / Analogy:** Imagine a library slip that records `(MemberID, BookID) → MemberName`. If you already know `MemberID`, do you actually need `BookID` to look up `MemberName`? No — `BookID` is just dead weight hitching a ride on the left-hand side. When an attribute can be dropped from the determinant without breaking the rule, the dependency is **partial** (lazy determinant). When *every single* attribute on the left-hand side is strictly required — dropping even one breaks the rule — the dependency is **full**.

**Formal Rule (Elmasri & Navathe):** Let `X → Y` be a [[Functional Dependency|FD]] on a [[Relation]] `R`.

* **[[Full Functional Dependency]]:** Removing *any* attribute `A ∈ X` breaks the dependency. Formally, for every `A ∈ X`, `(X − {A}) → Y` does **not** hold.
* **[[Partial Functional Dependency]]:** Removing *some* attribute `A ∈ X` still keeps the dependency valid. Formally, there exists at least one `A ∈ X` such that `(X − {A}) → Y` still holds.

```formula
Full FD:    ∀ A ∈ X,   (X − {A}) ↛ Y
Partial FD: ∃ A ∈ X,   (X − {A}) → Y
```

```figure
id: dbms_6a_partial_vs_full
caption: Figure 1 — Comparing a full functional dependency (no LHS attribute can be dropped) with a partial functional dependency (a proper subset of the LHS already determines the RHS).
```

**Worked Walkthrough — Checking a Single-Attribute vs. Composite LHS:**

* Suppose `R(a, b, c)` has `F = { b → c }`, so its only [[Candidate Key|CK]] is `ab`.
* Consider `ab → c` (which holds by augmentation from `b → c`): try dropping `a`. We get `b → c`, which **still holds**. Therefore, `ab → c` is a [[Partial Functional Dependency]].
* Now consider `b → c` itself: `b` has only one attribute, so dropping `b` leaves `∅ → c`, which does not hold in general. Therefore, `b → c` is a [[Full Functional Dependency]] on `b`, even though it is a **partial dependency on the candidate key `ab`**!

```aside
label: Watch out.
tone: warn
Students often confuse "is `b → c` partial?" with "does `c` have a partial dependency on the candidate key `ab`?" Taken alone, `b → c` cannot shrink its LHS further. In [[Second Normal Form|2NF]], the test asks whether a [[Non-Prime Attribute]] depends on a **proper subset of a candidate key** (making `CK → non-prime` partial).
```

```summary
A dependency X → Y is full iff no attribute can be dropped from X without breaking it, and partial iff some proper subset of X already determines Y.
```

## 2. Why 2NF Exists: Redundancy and the 2NF Condition

**Intuition / Analogy:** Suppose a relation stores `(a, b, c)` with `CK = ab` and `b → c`. Think of `a` as an order line item, `b` as a product ID, and `c` as that product's unit price. Because `b` alone fixes `c`, every single row that mentions product `b = 2` is forced to copy `c = 10` over and over again. That repeated fact wastes storage and creates update, insertion, and deletion anomalies.

**Formal Rule — [[Second Normal Form|2NF]]:** A [[Relation]] `R` is in [[Second Normal Form|2NF]] if and only if:

1. `R` is in [[First Normal Form|1NF]] (every [[Attribute]] has an [[Atomic Domain]] — no multivalued or composite values inside cells), **and**
2. Every [[Non-Prime Attribute]] (an attribute not belonging to *any* [[Candidate Key|CK]]) is fully functionally dependent on *every* [[Candidate Key|CK]] of `R`.

Equivalently, a **2NF violation** exists whenever there is an FD `X → A` such that:

* `X` is a **proper subset** of some [[Candidate Key|CK]] (`X ⊂ CK`, `X ≠ ∅`), and
* `A` is a **[[Non-Prime Attribute]]** (`A` is not part of *any* CK).

```formula
2NF Violation:   X → A   where  ∅ ≠ X ⊂ CK  and  A is non-prime
Safe (No violation):  X = whole CK,  OR  X ⊄ CK (transitive/other),  OR  A is prime
```

```figure
id: dbms_6b_attr_type_matrix
caption: Figure 2 — Prime vs. non-prime attribute classification drives every 2NF check: only proper-subset → non-prime dependencies violate 2NF.
```

**Worked Walkthrough — `R(a, b, c)` with `F = { b → c }`:**

```schema
name: R
tag: CK = ab · NOT in 2NF
pk: a, b
cols: a | b | c
1 | 2 | 10
2 | 2 | 10
3 | 3 | 12
4 | 3 | 12
```

*(Note: handwritten rows 3–4 on the slide are slightly smudged in the `b, c` columns; the clean instance above matches the two distinct `(b, c)` pairs `(2, 10)` and `(3, 12)` shown after decomposition.)*

* **Step 1 — Find [[Candidate Key|CK]]s:** Neither `a` nor `b` appears on the RHS of `b → c`, so both `a` and `b` are [[Essential Attribute]]s. Compute `(ab)⁺ = {a, b, c}`. Only CK = `ab`.
* **Step 2 — Classify attributes:**
  * [[Prime Attribute]]s: `{a, b}`
  * [[Non-Prime Attribute]]s: `{c}`
* **Step 3 — Test proper subsets of every CK:** Proper non-empty subsets of `ab` are `{a}` and `{b}`.
  * `a⁺ = {a}` — no non-prime attribute determined.
  * `b⁺ = {b, c}` — determines non-prime `c`!
* **Redundancy check on the instance:** Look at tuples `t1 = (1, 2, 10)` and `t2 = (2, 2, 10)`. Because `t1.b = t2.b = 2`, the FD `b → c` forces `t1.c = t2.c = 10` — the exact same fact `(2 → 10)` is duplicated across rows! Likewise `(3 → 12)` repeats across rows 3 and 4.
* **Verdict:** `R` violates [[Second Normal Form|2NF]] because `b ⊂ ab` and `c` is non-prime (`ab → c` is a [[Partial Functional Dependency]]).

**Notice the Fix Preview:** Splitting `R(a, b, c)` into `R1(a, b)` and `R2(b, c)` eliminates the repeated `c` values immediately:

| Table | Rows stored | Redundancy |
| --- | --- | --- |
| `R1(a, b)` | `(1, 2), (2, 2), (3, 3), (4, 3)` | No `c` duplicated |
| `R2(b, c)` | `(2, 10), (3, 12)` | Each `(b, c)` mapping stored once |

Notice that `R1 ∩ R2 = {b}`, and `b → bc = R2` holds (`b` is a [[Superkey]] of `R2`). Therefore joining `R1 ⋈ R2` on `b` reconstructs the exact original 4 tuples with zero spurious tuples — the decomposition is **lossless**.

```aside
label: Subtle rule check.
If a relation has **only single-attribute candidate keys**, or **no non-prime attributes** (every attribute is prime), it has zero proper non-empty CK subsets that can determine a non-prime attribute — so it is **automatically in [[Second Normal Form|2NF]]** (assuming [[First Normal Form|1NF]]).
```

```summary
A 2NF violation happens strictly when a proper subset of a candidate key determines a non-prime attribute — creating repeated facts like t1.b = t2.b forcing t1.c = t2.c.
```

## 3. The 2NF Decomposition Formula (Lossless Split)

**Intuition / Analogy:** When a partial dependency `X → A` sneaks into a table, you evict the offending group `X⁺` into its own clean mini-table — **but you leave a forwarding address (`X`) behind** in the original table! If you forgot to leave `X` behind, the two tables would share zero columns and could never be stitched back together properly (you would get a giant Cartesian product full of fake rows).

**Formal Rule — Separating One 2NF Violation:** Let `R` contain a 2NF violation `X → A` (where `∅ ≠ X ⊂ CK` and `A` is non-prime). Compute the [[Attribute Closure]] `X⁺` in `R`, and split `R` into two relations:

```formula
R1 = (R − X⁺) ∪ X      (written on the slides as R1(R − X⁺ + X))
R2 = X⁺
```

* **Why is `X` added back to `R1`?** Without `+ X`, we would get `(R − X⁺) ∩ X⁺ = ∅`, producing a lossy Cartesian product. Keeping `X` guarantees:
  * Common attribute set: `R1 ∩ R2 = ((R − X⁺) ∪ X) ∩ X⁺ = X`
  * Since `X → X⁺` always holds by definition of [[Attribute Closure]], `R1 ∩ R2 → R2` holds (`X` is a [[Superkey]] of `R2`).
  * Therefore, the binary decomposition `(R1, R2)` is **always lossless**.

**Worked Walkthrough — Applying the Formula to `R(a, b, c)`, `F = { b → c }`:**

```steps
1 | Identify the violation | CK = ab, non-prime = c. Proper subset b has b⁺ = {b, c}, so b → c violates 2NF.
2 | Form R2 = X⁺ | R2 = b⁺ = {b, c}, with FD b → c (CK = b → in 2NF).
3 | Form R1 = (R − X⁺) ∪ X | R1 = ({a, b, c} − {b, c}) ∪ {b} = {a, b} (no non-trivial FDs, CK = ab → in 2NF).
4 | Verify lossless join | R1 ∩ R2 = {b}, and b → {b, c} = R2 holds. Join R1 ⋈ R2 recovers R exactly.
```

**Textbook Angle vs. Slide Formula:** The textbook slide notes: *"When we determine a 2NF violation `X → A` with `X` a subset of a key and `A` not part of any key, we must remove `A` from the original relation to eliminate the 2NF violation."* Using `X⁺` bundles all attributes determined by `X` together into `R2` at once instead of peeling off one `A` at a time.

```aside
label: Watch out.
tone: warn
When `X⁺` contains a **[[Prime Attribute]]** `P` that belongs to another [[Candidate Key|CK]] (not in `X`), subtracting all of `X⁺` removes `P` from `R1` and can break other FDs or alter `R1`'s CKs. Also, as a deeper GATE nuance, if a removed non-prime attribute `A` later appears on the **LHS** of another FD (e.g., `R(A, B, C, D)` with `F = { A → C, BC → D, CD → B }`), the naive split `R1(A, B, D), R2(A, C)` is lossless yet **loses** `BC → D` and `CD → B`! Always check dependency preservation explicitly after decomposing.
```

```summary
Split a 2NF violation X → A into R1(R − X⁺ + X) and R2(X⁺); keeping X inside R1 guarantees R1 ∩ R2 = X → R2, making the join lossless.
```

## 4. Two Decomposition Methods on `R(a, b, c, d, e, f)`

**Intuition / Analogy:** When a table has two separate partial dependencies — say `a → bc` and `d → e` — you can either evict both offending clusters simultaneously in one sweep, or handle them one violation at a time and re-check the leftover table after each cut. Both methods land at the same clean 2NF tables here, though the **step-by-step** method is safer in exams because you never accidentally over-remove attributes that overlap across closures!

**Slide Example Setup:**

* Relation: `R(a, b, c, d, e, f)`
* FDs: `F = { a → bc, d → e, ad → f }`
* **Find CKs:** Neither `a` nor `d` ever appears on the RHS → both `a` and `d` are [[Essential Attribute]]s.
  * `(ad)⁺ = {a, d, b, c, e, f} = R`.
  * Only CK = `ad`.
* **Classify attributes:**
  * [[Prime Attribute]]s: `{a, d}`
  * [[Non-Prime Attribute]]s: `{b, c, e, f}`
* **Test proper non-empty subsets of `ad`:**
  * `a⁺ = {a, b, c}` → contains non-prime `b, c` (**2NF violation: `a → bc`**).
  * `d⁺ = {d, e}` → contains non-prime `e` (**2NF violation: `d → e`**).

### Method 1 — Simultaneous Removal (One Shot)

Because `a⁺ = {a, b, c}` and `d⁺ = {d, e}` cover non-overlapping non-prime attributes, remove both closures while retaining their determinants `a` and `d`:

* `R1 = (R − d⁺ + d) − a⁺ + a = {a, d, f}` with FD `ad → f` (CK = `ad` → **in 2NF**)
* `R2 = a⁺ = {a, b, c}` with FD `a → bc` (CK = `a` → **in 2NF**)
* `R3 = d⁺ = {d, e}` with FD `d → e` (CK = `d` → **in 2NF**)

### Method 2 — Step-by-Step (One Violation at a Time)

```steps
1 | Eliminate a → bc (a⁺ = abc) | R1 = R − a⁺ + a = {a, d, e, f} with {d → e, ad → f};  R2 = a⁺ = {a, b, c} with {a → bc}.
2 | Check every subrelation | R2 has CK = a (single attribute) → 2NF. R1 has CK = ad and non-prime {e, f}; d⁺ = {d, e} → NOT in 2NF!
3 | Eliminate d → e from R1 | R1' = R1 − d⁺ + d = {a, d, f} with {ad → f};  R3 = d⁺ = {d, e} with {d → e}.
4 | Final check on all tables | R1'(a, d, f), R2(a, b, c), R3(d, e) — all 3 are in 2NF!
```

| Subrelation | Attributes | Preserved FD(s) | Candidate Key | In 2NF? |
| --- | --- | --- | --- | --- |
| `R1` | `a, d, f` | `ad → f` | `ad` | Yes |
| `R2` | `a, b, c` | `a → bc` | `a` | Yes |
| `R3` | `d, e` | `d → e` | `d` | Yes |

* **Lossless check:** Joining `R1(a, d, f) ⋈ R2(a, b, c)` shares `{a}`, and `a → {a, b, c} = R2`, giving `(a, b, c, d, f)`. Joining that with `R3(d, e)` shares `{d}`, and `d → {d, e} = R3`, recovering full `R(a, b, c, d, e, f)`.
* **Dependency preservation check:** Every FD from `F` (`a → bc` in `R2`, `d → e` in `R3`, `ad → f` in `R1`) sits directly inside one subrelation!

```summary
Both simultaneous and step-by-step decomposition turn R(a, b, c, d, e, f) into R1(a, d, f), R2(a, b, c), and R3(d, e) — lossless, dependency preserving, and all in 2NF.
```

## 5. General Guarantee & Multi-CK Example `R(a, b, c, d)`

**Core Theorem Stated on the Slides:**

```formula
For EVERY relation R, there ALWAYS exists a decomposition into 2NF that is:
  1. Lossless, AND
  2. Dependency Preserving.
```

**Why is this guaranteed mathematically?** Remember the normal-form hierarchy: `BCNF ⊂ 3NF ⊂ 2NF ⊂ 1NF`. Even the **3NF synthesis algorithm** guarantees a lossless and dependency-preserving decomposition into [[Third Normal Form|3NF]] for *every* relation — and since every 3NF relation is automatically in [[Second Normal Form|2NF]], a lossless, dependency-preserving 2NF decomposition always exists too! (By contrast, [[Boyce-Codd Normal Form|BCNF]] sometimes *cannot* preserve all dependencies.)

**Worked Walkthrough — Multi-CK Example `R(a, b, c, d)`:**

* Relation: `R(a, b, c, d)`
* Candidate keys stated on the slides: `ad` and `bd`
* Prime attributes: `{a, b, d}` (notice **every** attribute appearing in *at least one* CK is prime!)
* Non-prime attribute: `{c}`
* Proper non-empty subsets of `ad` and `bd`: `{a}`, `{b}`, `{d}`
* Violation of 2NF: `d → c` (`d⁺ = {d, c}`, since `d` is a proper subset of both `ad` and `bd`, and `c` is non-prime).
* **Apply the decomposition formula:**
  * `R1 = (R − d⁺) ∪ {d} = ({a, b, c, d} − {c, d}) ∪ {d} = {a, b, d}`
  * `R2 = d⁺ = {d, c}` with FD `d → c`
* **Verify `R1(a, b, d)` and `R2(d, c)`:**
  * `R1(a, b, d)`: Under FDs `{ ad → b, bd → a }`, CKs are `ad` and `bd`, so there are **zero** non-prime attributes → **in 2NF**.
  * `R2(d, c)`: Under FD `{ d → c }`, CK is `d` (single attribute) → **in 2NF**.
  * **Lossless:** `R1 ∩ R2 = {d}`, and `d → {d, c} = R2` holds.
  * **Dependency preserving:** All dependencies of `{ ad → b, bd → a, d → c }` (and even `{ acd → b, bcd → a, d → c }` via augmentation!) are implied by `F1 ∪ F2`.

```aside
label: Slide handwriting discrepancy — check carefully!
tone: warn
On the original lecture slides for `R(a, b, c, d)`, the handwritten FD set at the top reads `abc → d`, `acd → b` (partially rewritten in red as `cd → b` on the next slide), and `d → c`. Taken **literally**, `{ abc → d, acd → b, d → c }` has candidate keys **`ad` and `abc`** (because `a` is essential and `(abc)⁺ = abcd`), making *all four attributes prime* — which would leave **no 2NF violation at all**! The minimal FD sets consistent with the teacher's stated CKs (`ad, bd`), non-prime attribute (`c`), 2NF violation (`d → c`), and final tables `R1(a, b, d)` and `R2(d, c)` are `{ ad → b, bd → a, d → c }` or `{ acd → b, bcd → a, d → c }`.
```

```summary
A lossless, dependency-preserving 2NF decomposition always exists for every relation (since 3NF ⊆ 2NF); in multi-CK schemas, check prime membership across ALL candidate keys before flagging a violation.
```

## 6. Classic Textbook Walkthroughs: `Employee1` & `EMP_PROJ`

**Intuition / Analogy:** In real employee-project assignment tables, mixing personal details (`Fname`, `LName`, `Ename`), project metadata (`PName`, `Plocation`), and assignment facts (`Hours`) in one wide sheet forces you to re-type an employee's name for every project they join and re-type a project's name for every worker assigned to it. Normalizing to 2NF splits **one fact per entity/relationship**.

### Walkthrough A — `Employee1` (Shorthand `Emp(S, F, L, P, N, H)`)

```schema
name: Employee1
tag: Key = (SSN, PNumber) · NOT in 2NF
pk: SSN, PNumber
cols: SSN | Fname | LName | PNumber | PName | Hours
— | S → F, L | S → F, L | — | P → N | SP → H
```

* **Exact Diagram Arrows Observed:**
  * Curved red arrow 1: `SSN → Fname` (partial on `(SSN, PNumber)`)
  * Curved red arrow 2: `SSN → LName` (partial on `(SSN, PNumber)`)
  * Curved red arrow 3: `PNumber → PName` (partial on `(SSN, PNumber)`)
  * **No arrow** to `Hours` — `Hours` depends on the **full** composite key `(SSN, PNumber)`.
* **Shorthand mapping:** `S = SSN`, `F = Fname`, `L = LName`, `P = PNumber`, `N = PName`, `H = Hours`.
  * CK = `SP` ; Non-prime = `{F, L, N, H}`.
  * Closures of proper subsets: `S⁺ = {S, F, L}` (violation `S → FL`), `P⁺ = {P, N}` (violation `P → N`).
  * Full closure: `(SP)⁺ = {S, F, L, P, N, H}`.
* **Step-by-Step Decomposition:**
  1. Remove `S → FL` (`S⁺ = SFL`):
     * `R1 = R − S⁺ + S = {S, P, N, H}`
     * `R2 = S⁺ = {S, F, L}` (CK = `S` → **in 2NF**)
  2. Re-check `R1(S, P, N, H)`: CK is still `SP`, non-prime `{N, H}`, and `P → N` (`P⁺ = PN`) is still a 2NF violation!
  3. Remove `P → N` from `R1`:
     * `R1' = R1 − P⁺ + P = {S, P, H}` (CK = `SP`, FD `SP → H` → **in 2NF**)
     * `R3 = P⁺ = {P, N}` (CK = `P`, FD `P → N` → **in 2NF**)
* **Final result:** `R1(S, P, H)`, `R2(S, F, L)`, `R3(P, N)` — **lossless**, **dependency preserving**, all in 2NF! *(Minor slide typo caught: one intermediate slide momentarily wrote `R1(S, N, H)` missing `P`, and briefly labeled `R2` as `R3` before correcting to `R1(S, N, H, P)` and `R2(S, F, L)` on the next slide.)*

### Walkthrough B — `EMP_PROJ` (Elmasri & Navathe)

```figure
id: dbms_6a_emp_proj_types
caption: Figure 3 — Functional dependencies in EMP_PROJ: FD1 is full on {Ssn, Pnumber}, while FD2 and FD3 are partial dependencies that split out into EP2 and EP3.
```

* Original relation: `EMP_PROJ(Ssn, Pnumber, Hours, Ename, Pname, Plocation)` with PK = `(Ssn, Pnumber)`:
  * `FD1`: `{Ssn, Pnumber} → Hours` (**full** FD on PK)
  * `FD2`: `Ssn → Ename` (**partial** FD — 2NF violation!)
  * `FD3`: `Pnumber → {Pname, Plocation}` (**partial** FD — 2NF violation!)
* **2NF Normalization Output:**

| Relation | Attributes | Primary Key | Preserved FD | Normal Form |
| --- | --- | --- | --- | --- |
| `EP1` | `Ssn, Pnumber, Hours` | `(Ssn, Pnumber)` | `FD1`: `{Ssn, Pnumber} → Hours` | 2NF |
| `EP2` | `Ssn, Ename` | `Ssn` | `FD2`: `Ssn → Ename` | 2NF |
| `EP3` | `Pnumber, Pname, Plocation` | `Pnumber` | `FD3`: `Pnumber → {Pname, Plocation}` | 2NF |

* **Verification:**
  * Join `(EP1 ⋈ EP2)` shares `Ssn → Ename` (lossless); joining with `EP3` shares `Pnumber → {Pname, Plocation}` (lossless).
  * `FD1`, `FD2`, `FD3` are each preserved inside a single table.
  * Note `EP2` and `EP3` both have single-attribute keys, and `EP1` has only `Hours` depending on the entire key `(Ssn, Pnumber)` — all three are in [[Second Normal Form|2NF]].

```summary
Both Employee1 and EMP_PROJ normalize cleanly into three 2NF tables: one for the composite-key relationship (Hours), one for employee facts (Ssn), and one for project facts (Pnumber).
```
