## 1. Query Languages & Relational Algebra Basics
- **[[Relational Model]] (E. F. Codd, 1981):** Relations are sets of tuples (no duplicates) with atomic [[Domain|domains]].
- **Theoretical vs. Practical QLs:**
  - *Theoretical:* Relational Algebra (procedural — *what & how*), Relational Calculus TRC/DRC (declarative — *what*).
  - *Practical:* SQL (declarative — majorly RC, minorly RA), QUEL, Datalog.
- **DBMS Optimizer Flow:** SQL query `P` → equivalent RA query `Q₁` → transformed efficient RA query `Q₂`.
- **Closure Property:** Every RA operator takes 1–2 relation instances and returns a new relation instance. Original database never changes.
- **Six Basic Operators:** Selection (`σ`), Projection (`π`), [[Cartesian Product]] (`×`), Set-Difference (`−`), Union (`∪`), Rename (`ρ`).
- **Derived Operators (no extra expressive power):** Intersection (`∩`), [[Natural Join]] (`⋈`), Theta-Join (`⋈_c`), Division (`÷`).

## 2. Selection (σ) & Projection (π)
| Property | Selection `σ_p(R)` | Projection `π_L(R)` |
| :--- | :--- | :--- |
| Type | Unary, horizontal filter (rows) | Unary, vertical filter (columns) |
| Degree | Unchanged (`= Degree(R)`) | `|L| ≤ Degree(R)` |
| Cardinality | `0 ≤ |σ_p(R)| ≤ |R|` | `|π_L(R)| ≤ |R|` (duplicates removed) |
| Cardinality = `|R|` guaranteed? | Only if `p` is always true | **Iff `L` is a [[Superkey]]** of `R` |
| Evaluation | Single tuple at a time (no cross-row comparisons like max) | Extracts `L` in order, then deduplicates |

```formula
Cascading of σ:      σ_{C₁ ∧ C₂}(R) ≡ σ_{C₁}(σ_{C₂}(R))
Commutativity of σ:  σ_{C₁}(σ_{C₂}(R)) ≡ σ_{C₂}(σ_{C₁}(R))
Cascading of π:      π_Y(π_Z(R)) ≡ π_Y(R)   iff Y ⊆ Z
Commutativity of π:  DOES NOT HOLD in general
σ and π together:    π_A(σ_C(R)) ≡ σ_C(π_A(R))  iff C uses only attributes in A
```

```aside
label: Watch out.
tone: warn
Pushing Selection inside Projection `σ_C(π_A(R)) → π_A(σ_C(R))` is **always** valid whenever the left-hand side is valid. Pulling Selection outside Projection `π_A(σ_C(R)) → σ_C(π_A(R))` is **incorrect** in general (GATE CSE 1998 Q2.19).
```

```quiz
q: Let R(a, b, c) have FD set F = {a → b, bc → a}. Which projection is guaranteed to return the same number of tuples as r?
a | π_a(r) | Not a superkey; a+ = {a, b}.
b | π_{a,b}(r) | Not a superkey; {a, b}+ = {a, b}.
*c | π_{a,c}(r) | Correct! ac is a candidate key (superkey), so no duplicates can appear.
d | π_b(r) | Not a superkey; b+ = {b}.
explain: Candidate keys of R(a, b, c) under F = {a → b, bc → a} are ac and bc. A projection preserves cardinality for all valid instances iff its attribute list is a superkey. Only π_{a,c}(r) (option c) contains a candidate key.
trap: Attribute a → b does not make a a key because c is not determined by a.
```

## 3. Set Operations & Cartesian Product
- **Union Compatibility** (required for `∪`, `∩`, `−`): Same [[Degree]] (`m = n`) and `Domain(aᵢ) = Domain(bᵢ)` for all `i`. Attribute names may differ; the **left operand** determines the output schema.
- **Union (`R ∪ S`):** Tuples in `R` or `S`, deduplicated. Commutative on tuple data.
- **Set Difference (`R − S`):** Tuples in `R` not in `S`. **Not commutative** (`r − s ≠ s − r`).
- **Intersection (`R ∩ S`):** Tuples in both `R` and `S` (`R − (R − S)`).
- **[[Cartesian Product]] (`R × S`):** Does **not** require union compatibility. Degree `= m + n`, Cardinality `= |R| × |S|`.

```quiz
q: Which of the following query transformations is INCORRECT (R1, R2 relations; C1, C2 conditions; A1 attribute of R1)?
a | σ_{C₁}(σ_{C₂}(R₁)) → σ_{C₂}(σ_{C₁}(R₁)) | Valid — selection is commutative.
b | σ_{C₁}(π_{A₁}(R₁)) → π_{A₁}(σ_{C₁}(R₁)) | Valid — if LHS is valid, C1 uses only A1.
c | σ_{C₁}(R₁ ∪ R₂) → σ_{C₁}(R₁) ∪ σ_{C₁}(R₂) | Valid — selection distributes over union.
*d | π_{A₁}(σ_{C₁}(R₁)) → σ_{C₁}(π_{A₁}(R₁)) | Correct! Invalid if C1 references attributes not in A1.
explain: Transformation (d) pulls selection outside projection. If C1 mentions an attribute not present in A1, then π_{A₁}(R₁) drops that attribute, making σ_{C₁}(π_{A₁}(R₁)) invalid.
trap: Compare (b) and (d) carefully — only pushing σ inside π is unconditionally valid!
```

```summary
Master σ/π commutativity, the superkey rule for duplicate-free projections, and union compatibility (same degree + matching domains, ignoring names).
```


## 4. Derived `∩`, [[Cartesian Product]] (`×`) & Operator Laws

- **Intersection (`∩`) is NOT basic:**
  - `R ∩ S = R − (R − S) = S − (S − R)`
  - `R ∩ S = (R ∪ S) − ((R − S) ∪ (S − R)) = [(R ∪ S) − (R − S)] − (S − R)`
  - **WRONG (textbook trap!):** `(R ∪ S) − ((R − S) − (S − R))` leaves **`{2, 3}`** (keeps `S − R`!) — and watch the printed Navathe typo `((R ∪ S) − (S − R)) − (S − R)`!
- **[[Cartesian Product]] (`R × S`):** Does **NOT** require [[Union Compatibility]].
  - `|r × s| = |r| × |s|` · `Arity(r × s) = Arity(r) + Arity(s)`.
  - Duplicate column names: **Convention 1** `R.b, S.b` *(most used)* vs. **Convention 2** positional `1, 2, 3, 4`.
- **Laws & Immutability:** `∪, ∩, ×` are **commutative & associative** (`×` up to column ordering); **`−` is NOT commutative**. RA **never modifies the original DB** — it only produces new relation instances.

```summary
Five basic operators {σ, π, ∪, −, ×} suffice; ∩ is derived from −, and × needs no union compatibility.
```

## 5. Assignment (`←`), [[Rename Operator]] (`ρ`) & Self-Join

- **Assignment (`←`):** Names intermediate expressions (`Temp₁ ← σ_P(R); Temp₂ ← π_A(Temp₁)`). Note: `myRel ← (r − s) ≡ ρ_{myRel}(r − s)`.
- **Rename (`ρ`, "rho" — unary):**
  - `ρ_S(R)` — relation name only · `ρ_(B₁,…,Bₙ)(R)` — attribute names only · `ρ_{S(B₁,…,Bₙ)}(R)` — both · `ρ_{S(a→a₁, b→b₁)}(R)` — selective.
- **Classic Twitter Self-Join (`T(uid1, uid2)` = "`uid1` follows `uid2`"):**
  - *People `A` follows:* `π_{uid2}(σ_{uid1='A'}(T))` *(single table enough)*.
  - *All **true friends** (mutual follows `x → y` and `y → x`):* **`π_{uid1, uid2}(σ_{uid1=sid2 ∧ uid2=sid1}(T × ρ_{T₂(sid1, sid2)}(T)))`**.

```quiz
q: In Twitter table T(uid1, uid2) meaning "uid1 follows uid2", why is ρ (Rename) needed to find all mutual "true friends"?
a | Because selection σ cannot compare uid1 with 'A' | Selection easily filters uid1='A' on a single table!
*b | Because a self-join T × ρ_{T₂}(T) pairs every row with another row from T without column-name ambiguity | Correct! Single-table σ checks only one row at a time, so finding (x,y) AND (y,x) requires renaming a copy of T!
c | Because × requires union compatibility | Cartesian product NEVER requires union compatibility!
explain: Because `σ` evaluates one row independently, checking whether the reverse edge `(y, x)` also exists requires pairing `T` with a renamed copy `T₂ = ρ_{T₂(sid1, sid2)}(T)` and filtering `uid1 = sid2 ∧ uid2 = sid1`.
trap: `σ` cannot compare across two different rows of the same table without a self-join!
```

```summary
End of Module 2 · Lecture 1. Complete all 16 problems in the Practice deck, then skim the Short Note.
```
