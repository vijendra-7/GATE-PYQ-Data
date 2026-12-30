## 1. Core Definitions: Full, Partial & 2NF

* **[[Full Functional Dependency]]:** `X → Y` such that for **every** `A ∈ X`, `(X − {A}) ↛ Y` (no attribute can be dropped from `X`).
* **[[Partial Functional Dependency]]:** `X → Y` such that for **some** `A ∈ X`, `(X − {A}) → Y` (at least one attribute in `X` is redundant).
* **[[Second Normal Form|2NF]]:** A [[Relation]] `R` is in 2NF iff it is in [[First Normal Form|1NF]] and every [[Non-Prime Attribute]] is fully functionally dependent on every [[Candidate Key|CK]] of `R`.

```formula
2NF Violation:   X → A   where  ∅ ≠ X ⊂ CK  and  A is a non-prime attribute
Automatic 2NF:   all CKs are single-attribute, OR no non-prime attributes exist
```

```figure
id: dbms_6a_partial_vs_full
caption: Figure 1 — Full FD requires the entire LHS; partial FD lets a proper subset determine the RHS.
```

**Why convert 1NF → 2NF?** Partial dependencies force duplicate facts across tuples. In `R(a, b, c)` with `CK = ab` and `F = { b → c }`, whenever `t1.b = t2.b` the FD forces `t1.c = t2.c`, duplicating `(b, c)` mappings across rows (e.g., `(1, 2, 10)` and `(2, 2, 10)`).

```aside
label: Watch out.
tone: warn
Check prime membership against the **union of ALL candidate keys**, not just one chosen [[Primary Key]]. An attribute absent from the PK may still be prime via another CK!
```

```summary
2NF forbids proper subsets of any candidate key from determining any non-prime attribute.
```

## 2. 2NF Decomposition Formula & Properties

Given a 2NF violation `X → A` in `R` (`∅ ≠ X ⊂ CK`, `A` non-prime):

```formula
R1 = (R − X⁺) ∪ X      (keep X in R1 for losslessness)
R2 = X⁺
```

* **Lossless guarantee:** `R1 ∩ R2 = X`, and `X → X⁺ = R2` holds (`X` is a [[Superkey]] of `R2`), so `R1 ⋈ R2 = R` with zero spurious tuples.
* **Dropping `X` from `R1` breaks it:** `(R − X⁺) ∩ X⁺ = ∅` causes a lossy Cartesian product.
* **Two ways to handle multiple violations:**
  1. **Simultaneous removal:** Peel off every disjoint violating closure `Xᵢ⁺`, leaving `R1 = (R − ⋃ Xᵢ⁺) ∪ ⋃ Xᵢ`.
  2. **Step-by-step (safer):** Fix one 2NF violation at a time, then **re-check every subrelation** until all are in 2NF.

**Existence Theorem:** For *every* relation `R`, a **lossless AND dependency-preserving** 2NF decomposition **always exists** (guaranteed because `3NF ⊆ 2NF`, and 3NF synthesis always yields both properties).

```aside
label: Subtle exam trap.
tone: warn
Although a lossless, dependency-preserving 2NF decomposition *always exists*, the naive split `R1 = (R − X⁺) ∪ X, R2 = X⁺` can lose an FD if a removed non-prime attribute appears on the **LHS** of another FD (e.g., `R(A,B,C,D)`, `{A→C, BC→D, CD→B}` split into `ABD, AC` loses `BC→D` and `CD→B`). Always verify dependency preservation after decomposing.
```

```quiz
q: In a relation R(a, b, c, d, e, f) with F = { a → bc, d → e, ad → f }, after step 1 removes a⁺ = {a, b, c} to produce R1(a, d, e, f) and R2(a, b, c), what is the status of R1 and R2?
a | Both R1 and R2 are in 2NF. | R1 still contains the partial dependency d → e on CK = ad.
*b | R2 is in 2NF, but R1 violates 2NF via d → e. | Correct! R2 has single-attribute CK = a, while R1 needs one more split into (a, d, f) and (d, e).
c | R1 is in 2NF, but R2 violates 2NF via a → bc. | Single-attribute CK = a has no proper non-empty subset.
d | Neither R1 nor R2 is in 2NF. | R2(a, b, c) with a → bc has single-attribute CK = a, so it is already in 2NF.
explain: First find CK of R: a and d are essential, and (ad)⁺ = abcdef, so CK = ad.
- After step 1: R2(a, b, c) has FD a → bc and CK = a (single attribute → in 2NF).
- R1(a, d, e, f) has FDs { d → e, ad → f } and CK = ad; non-prime attributes are {e, f}. Since d ⊂ ad and d → e, R1 violates 2NF.
- Step 2 splits R1 into R1'(a, d, f) and R3(d, e), giving three lossless, dependency-preserving 2NF tables.
trap: Never stop after removing just one 2NF violation — always re-check every resulting subrelation!
```

```summary
Use R1(R − X⁺ + X) and R2(X⁺) step by step so every split stays lossless, then confirm all subrelations satisfy 2NF and dependency preservation.
```

## 3. Worked Examples Summary

| Original Relation | Candidate Key(s) | 2NF Violations | Final 2NF Decomposition | Lossless & Dep. Preserving? |
| --- | --- | --- | --- | --- |
| `R(a, b, c)`, `{b → c}` | `ab` | `b → c` | `R1(a, b)`, `R2(b, c)` | Yes, Yes |
| `R(a, b, c, d, e, f)`, `{a→bc, d→e, ad→f}` | `ad` | `a → bc`, `d → e` | `R1(a, d, f)`, `R2(a, b, c)`, `R3(d, e)` | Yes, Yes |
| `R(a, b, c, d)`, stated `{ad, bd}`, non-prime `c` | `ad, bd` | `d → c` | `R1(a, b, d)`, `R2(d, c)` | Yes, Yes *(see note)* |
| `Employee1(S, F, L, P, N, H)` | `SP` | `S → FL`, `P → N` | `R1(S, P, H)`, `R2(S, F, L)`, `R3(P, N)` | Yes, Yes |
| `EMP_PROJ(Ssn, Pnumber, Hours, Ename, Pname, Plocation)` | `(Ssn, Pnumber)` | `FD2: Ssn → Ename`, `FD3: Pnumber → {Pname, Plocation}` | `EP1(Ssn, Pnumber, Hours)`, `EP2(Ssn, Ename)`, `EP3(Pnumber, Pname, Plocation)` | Yes, Yes |

*(Note on `R(a, b, c, d)`: the handwritten FD lines read `abc → d, acd → b, d → c`, which literally give CKs `ad, abc` with no non-prime attribute; `{ad → b, bd → a, d → c}` or `{acd → b, bcd → a, d → c}` matches the teacher's stated CKs `ad, bd`, violation `d → c`, and output `R1(a, b, d), R2(d, c)`.)*

```figure
id: dbms_6a_emp_proj_types
caption: Figure 2 — EMP_PROJ splits cleanly along FD1 (kept in EP1), FD2 (EP2), and FD3 (EP3).
```

```quiz
q: In Employee1(SSN, Fname, LName, PNumber, PName, Hours) with key (SSN, PNumber) and FDs { SSN → Fname, SSN → LName, PNumber → PName, (SSN, PNumber) → Hours }, which attribute remains ONLY in the link relation R1?
a | Fname | Fname is determined by SSN alone and moves to R2(SSN, Fname, LName).
b | PName | PName is determined by PNumber alone and moves to R3(PNumber, PName).
*c | Hours | Correct! Hours depends on the full key (SSN, PNumber), so it stays exclusively in R1(SSN, PNumber, Hours).
d | LName | LName is determined by SSN alone and moves to R2(SSN, Fname, LName).
explain: Using shorthand Emp(S, F, L, P, N, H):
- Step 1 removes S⁺ = {S, F, L} → R2(S, F, L) and R1(S, P, N, H).
- Step 2 removes P⁺ = {P, N} from R1 → R3(P, N) and R1'(S, P, H).
- SSN and PNumber appear in multiple tables as join keys; Hours appears only in R1'.
trap: Remember that the key attributes S and P must stay in R1' to preserve both the full-key dependency SP → H and lossless joins with R2 and R3.
```

```quiz
q: Which statement is TRUE about decomposing an arbitrary 1NF relation R into 2NF?
a | Every relation has a lossless 2NF decomposition, though dependency preservation may fail. | Unlike BCNF, 2NF always permits BOTH losslessness and dependency preservation.
*b | Every relation has a decomposition into 2NF that is both lossless and dependency preserving. | Correct! Even 3NF guarantees lossless + dependency-preserving decomposition, and every 3NF relation is already in 2NF.
c | A lossless 2NF decomposition requires every attribute to be prime. | Non-prime attributes are allowed as long as they depend fully on every CK.
d | Removing X⁺ without keeping X in R1 preserves losslessness. | Dropping X leaves R1 ∩ R2 = ∅, creating a lossy Cartesian product.
explain: The normal-form hierarchy satisfies BCNF ⊂ 3NF ⊂ 2NF ⊂ 1NF.
- Since 3NF synthesis produces a lossless, dependency-preserving 3NF decomposition for any relation R, and every 3NF relation is in 2NF, option b is unconditionally true.
- Keeping X in R1(R − X⁺ + X) is mandatory so that R1 ∩ R2 = X → R2.
trap: Do not mix up 2NF/3NF (lossless + dependency preserving always possible) with BCNF (lossless always possible, dependency preservation not always possible).
```

```summary
Every classic 2NF normalization separates single-part-key entity facts into their own tables while keeping the composite key plus full-key attributes together.
```
