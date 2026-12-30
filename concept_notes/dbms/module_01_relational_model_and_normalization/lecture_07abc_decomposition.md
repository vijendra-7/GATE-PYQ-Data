## 1. Natural Join Essentials

Natural Join (`R₁ ⋈ R₂`) combines two [[Relation]]s by matching equal values across **all** same-named [[Attribute]]s (`C = R₁ ∩ R₂`) and writing each shared column **once** in `R₁ ∪ R₂`.

| Case | Rule | Result Cardinality |
| --- | --- | --- |
| Single shared column (e.g., `Grade`, `Roll No.`, `Empid`) | Equate values (ignore row order) | 1 match → 1 row; no match → dropped; k matches → k rows |
| Composite shared columns (e.g., `(age, zip)`, `(B, C)`) | ALL shared columns must match simultaneously | Check order strictly (`(1, 2) ≠ (1, 5)`) |
| No shared columns (`R₁ ∩ R₂ = ∅`) | Collapses to Cartesian Product `R₁ × R₂` | `\|R₁\| × \|R₂\|` rows, degree `\|R₁\| + \|R₂\|` |

Key deck results: `Student(4)` ⋈ `Pay-Grade(3)` → 4 rows; `R(A,B)(4)` ⋈ `S(B,C)(3)` → 5 rows (`(X,Y)` dropped); `R(A,B,C)(5)` ⋈ `S(B,C,D)(3)` → 2 rows, degree 4; `S(a,b)(2)` ⋈ `R(c,d)(2)` → 4 rows (`S × R`).

```summary
Match equal values across every common column name; if no names match, Natural Join becomes the Cartesian product.
```

---

## 2. Redundancy Anomalies & Valid Decomposition

[[Functional Dependency|FDs]] are decided by the **database owner / domain**, apply across the **entire database** (not just one table), and hold on every valid instance. Storing non-key FDs inside one table (e.g., `dept_name → building, budget` in `Emp-Dep`, `rating → hourly_wages` in `Hourly_Emps`, `Grade → Salary` in `R(Name, SSN, DOB, Grade, Salary)`) causes:

- **Redundant storage** — repeated copies of the same fact waste space.
- **Update anomaly** — modifying one copy without all others creates inconsistency.
- **Insertion anomaly** — (1) must repeat exact parent attributes on every new child row; (2) cannot insert a parent (`Music`/`Herapheri`, new `Grade = 1`) with zero children because the [[Primary Key]] cannot be [[NULL]] (violates [[Entity Integrity]]).
- **Deletion anomaly** — deleting the last child (`Mozart`, `SSN = 132`, `Smethurst + Guldu`) wipes out the parent fact too.
- **Why NULLs fail:** Cannot stop redundancy or update anomalies, and cannot allow parent-only tuples because PKs forbid NULLs.

**Valid Decomposition `D_R = {R₁, …, Rₘ}` (Attribute Preservation):**
```formula
1. Every Rᵢ ⊆ R   (no invented attributes outside R)
2. ⋃ᵢ₌₁ᵐ Rᵢ = R   (no attributes of R lost; overlap is allowed)
```

Example on `R(a, b, c, d, e)`: `D₁(ab, cd, e)` is valid; `D₂(ab, cd)` drops `e` (invalid); `D₃(ab, cde, af)` invents `f` (invalid).

```figure
id: dbms_design_flow
caption: Figure 1 — Decomposition removes non-key FDs into smaller schemas while aiming for lossless reconstruction and dependency preservation.
```

```quiz
q: In Emp-Dep(ID, name, salary, dept_name, building, budget) with PK = ID, why can't NULL values solve the insertion anomaly of adding a department with no employees yet?
a | NULL values are forbidden in all columns of a relational table. | Only primary key attributes forbid NULLs under Entity Integrity.
*b | ID is the primary key, so Entity Integrity forbids storing NULL in ID. | Correct! A department-only row would require ID = NULL, which violates Entity Integrity.
c | Natural join deletes tuples containing NULL values automatically. | Natural join is irrelevant to inserting into a base table.
d | Foreign keys cannot reference NULL values inside the same table. | There is no self-referencing FK causing this block.
explain: Even if you put NULL in name and salary, storing a department with zero employees leaves ID = NULL, violating Entity Integrity on the primary key (same issue for ssn in Hourly_Emps and SSN in Grade-Salary).
trap: NULLs also never fix redundant storage or update anomalies.
```

```summary
Valid decompositions preserve every attribute of R without inventing new ones, fixing anomalies that NULLs cannot resolve.
```

---

## 3. Lossless vs Lossy Decomposition

**"Lossy" never means losing original tuples** — it means **gaining spurious (extra wrong) tuples** on *some* valid instance, causing loss of information/knowledge.

```formula
Any decomposition:   R₁ ⋈ R₂ ⋈ … ⋈ Rₘ ⊇ R   (always!)
Lossless:            R₁ ⋈ R₂ ⋈ … ⋈ Rₘ = R   (for EVERY valid instance)
Lossy:               R₁ ⋈ R₂ ⋈ … ⋈ Rₘ ⊃ R   (for SOME valid instance)

Binary Decomposition Test for D = {R₁, R₂}:
  Lossless ⟺ (R₁ ∩ R₂) → R₁  OR  (R₁ ∩ R₂) → R₂  in F⁺  (Superkey of R₁ or R₂)
  Lossy    ⟺ (R₁ ∩ R₂) ↛ R₁  AND (R₁ ∩ R₂) ↛ R₂  in F⁺
```

```aside
label: Watch out.
Lossless/lossy, FDs, keys, and normal forms are ALL properties of the SCHEMA (and F), NEVER of one instance! On R(a, b, c) with F = {a → b, a → c}, split D₂ = {R₁(a,b), R₂(b,c)} joins cleanly on single-row {(2,3,4)}, yet on valid instance {(2,3,4), (3,3,5), (4,3,5)} it explodes to 6 rows (3 spurious!). Always check (R₁ ∩ R₂)⁺ on the schema.
```

```figure
id: dbms_5d_infer_test
caption: Figure 2 — Test the binary lossless condition using attribute closure of the shared attributes (R₁ ∩ R₂)⁺.
```

Key note: `R₁ ∩ R₂` need **not** be a [[Superkey]] of original `R`—only of at least one of `R₁` or `R₂`. Also, FDs are **database-level** constraints (e.g., `Passportno → Name` holds in any table containing both).

```quiz
q: Given R(A, B, C, D, E) and F = {A → BC, CD → E, B → D, E → A}, classify D₁ = {ABC, ADE} and D₂ = {ABC, CDE}.
a | Both D₁ and D₂ are lossless. | Check C⁺ for D₂: C⁺ = C.
*b | D₁ is lossless; D₂ is lossy. | Correct! A is a key of R₁ (and R₂), whereas C determines neither R₁ nor R₂.
c | D₁ is lossy; D₂ is lossless. | That swaps A⁺ and C⁺.
d | Both D₁ and D₂ are lossy. | A⁺ = ABCDE makes D₁ lossless.
explain: Compute closures under F:
- For D₁: R₁ ∩ R₂ = A. A⁺ = ABCDE ⊇ R₁ (and R₂) → Lossless.
- For D₂: R₁ ∩ R₂ = C. C⁺ = C, covering neither ABC nor CDE → Lossy.
trap: Never forget that F holds globally—E → A and CD → E both help compute closures even when attributes sit in different fragments.
```

```summary
For binary splits, check whether the shared attributes form a superkey of R₁ or R₂ under F⁺—never decide losslessness from a sample table.
```

---

## 4. Dependency Preservation & All 4 Outcomes

Projection of `F` onto `Rᵢ`: **`Fᵢ = { X → Y ∈ F⁺ | X ∪ Y ⊆ Rᵢ }`** (always project from **`F⁺`**, NOT just `F`!).

```formula
ALWAYS holds:            (⋃ Fᵢ)⁺ ⊆ F⁺    (F always covers ⋃ Fᵢ)
NEVER happens:           F⁺ ⊂ (⋃ Fᵢ)⁺    (cannot create extra FDs)
Dependency Preserving:   (⋃ Fᵢ)⁺ = F⁺    (enforce FDs without joining!)
Non-Dep. Preserving:     (⋃ Fᵢ)⁺ ⊂ F⁺    (must join tables to enforce FDs)
```

```figure
id: dbms_5d_cover_equiv
caption: Figure 3 — Verify dependency preservation by checking that every FD X → Y in F is logically implied by ⋃ Fᵢ using attribute closure.
```

**Priority:** **Lossless** is **mandatory** (prevents corrupt data); **Dependency Preservation** is **desirable** (avoids costly joins when checking FDs). A non-dependency-preserving split that is lossless hasn't truly destroyed the lost FD—it just forces a join (`R₁ ⋈ R₂ = R`) to validate it.

| Schema & FDs | Decomposition | Lossless? | DP? | Key Reason |
| --- | --- | --- | --- | --- |
| `R(A,B,C)`, `A→B, B→C, A→C` | `{AB, AC}` | Yes (`A→AB`) | No (`B→C` lost) | `B⁺_{F₁∪F₂} = B` |
| `R(A,B,C)`, `A→B, B→C, A→C` | `{AB, BC}` | Yes (`B→BC`) | Yes | `A→C` implied by transitivity! |
| `R(A,B,C,D,E)`, `A→BC, CD→E, B→D, E→A` | `{ABC, ADE}` | Yes (`A→ABC`) | No (`CD→E, B→D`) | `F₁={A→BC, BC→A}`, `F₂={A→DE, E→AD}` |
| `R(A,B,C,D)`, `A→B, C→D` | `{AB, CD}` | No (`R₁∩R₂=∅`) | Yes | Both are 3NF yet lossy! |
| `R(A,B,C,D)`, `A→B, B→C, C→D` | `{ABC, CD}` | Yes (`C→CD`) | Yes | `F₁={A→B, B→C}`, `F₂={C→D}` |

```quiz
q: For R(A, B, C, D, E) with F = {A → BC, CD → E, B → D, E → A}, what is the exact canonical FD projection F₃ onto sub-relation R₃(B, C, D)?
a | {B → D} | You missed a multi-attribute FD hiding inside F⁺!
b | {B → D, CD → E} | E is not an attribute of R₃(B, C, D).
*c | {B → D, CD → B} | Correct! (CD)⁺ = CDEAB contains B, and BC → D is redundant via B → D.
d | {B → D, BC → D, CD → E} | E ∉ R₃ and BC → D is already implied by B → D.
explain: Check every non-empty proper subset of {B, C, D} under F:
- B⁺ = BD → B → D.
- C⁺ = C, D⁺ = D → nothing.
- (BC)⁺ = BCDEA → BC → D (redundant! implied by B → D).
- (BD)⁺ = BD → nothing new.
- (CD)⁺ = CDEAB → CD → B (must keep!).
- Thus F₃ = {B → D, CD → B}.
trap: Always test 2-attribute subsets like CD and BC when projecting F⁺—they often hide transitive FDs through attributes outside Rᵢ.
```

```summary
Lossless is mandatory and DP is desirable; always project from F⁺ (not just F) and check whether ⋃ Fᵢ implies every FD in F.
```

## 5. Non-Additive Join, Classic Variants & Non-Binary (`k ≥ 3`) Rule

**Alias:** **[[Lossless-Join Decomposition]] ≡ Non-Additive Join Decomposition** — zero spurious (phantom) tuples (`Π_{R₁}(r) ⋈ … ⋈ Π_{Rₘ}(r) = r`).

| Schema & FDs | Decomposition | Lossless? | DP? | Key Reason |
| :--- | :--- | :---: | :---: | :--- |
| `R(ABC), F = {A→B}` | `{AB, AC}` / `{AB, BC}` | **Yes** / No | Yes / Yes | `A→B` ✓ vs. 3 phantom rows `(2,1,0),(2,1,4),(3,1,1)` |
| `R(ABC), F = {AB→C, C→B}` | `{AC, BC}` | **Yes** | **No** | `C⁺ = CB ⊇ BC` (lossless), but `AB → C` lost! |
| `R(ABC), F = {AB→C, C→B}` | `{AB, BC}` | **No** | **No** | `B⁺ = B` (lossy); `F₁ = F₂ = ∅` (only trivial) |
| `R(ABCD), F = {A→B, B→C, C→D, D→A}` | `{AB, BC, CD}` *(Ullman 2c)* | — | **Yes** | `D → A` recovered via `D→C→B→A` from `F⁺`! |
| `R(ABCD), F = {A→B, C→D}` | `ρ₃ = {ABC, CD}` *(Ex 5)* | **Yes** | Yes | Only `ρ₃` passes (`C→D ∈ F⁺`); `ρ₁, ρ₂, ρ₄` fail |

### Normalization Goals & Non-Binary (`k ≥ 3`) Tests

- **Why normalize (`1NF → 2NF → 3NF → BCNF`):** Redundancy due to FDs decreases until [[Boyce-Codd Normal Form|BCNF]] reaches **`0%` redundancy due to FDs** *(note: other redundancy such as MVDs can still remain)*.
- **3NF vs. BCNF goal:** Decompose into `R₁, …, Rₖ` in good normal form, **lossless** (mandatory), and preferably **[[Dependency Preservation|dependency preserving]]**.
- **Non-binary (`k ≥ 3`) [[Dependency Preservation]] test:** Same exact method — check whether **`(F₁ ∪ F₂ ∪ … ∪ Fₖ)⁺ = F⁺`**.
- **Non-binary (`k ≥ 3`) lossless test:** **Do NOT successively join 2-by-2 tables!** That shortcut is mathematically wrong for `k ≥ 3` — use **The Chase Test** instead.

```aside
label: Slide typo caught (Example 5).
tone: warn
The printed table for `R(ABCD), F = {A→B, C→D}` labels the fourth partition `{BD, ACD}` as `ρ₂` a second time — it is `ρ₄`, and it is **lossy** (`D` determines neither `B` nor `AC`).
```

```summary
For k ≥ 3, keep the exact same DP closure test, never trust pairwise 2-by-2 joining for losslessness (use the Chase Test), and target BCNF/3NF to eliminate FD redundancy.
```
