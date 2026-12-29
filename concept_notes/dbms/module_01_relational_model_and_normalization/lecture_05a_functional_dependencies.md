## 1. What is a Functional Dependency?

A **[[Functional Dependency]]** (`X → Y`) is a schema-level integrity constraint generalizing the concept of a key over a [[Relation]].

```formula
X \to Y \iff \forall\, t_1, t_2 \in r(R):\; t_1[X] = t_2[X] \implies t_1[Y] = t_2[Y]
```

```figure
id: fd_tuple_agreement
caption: Ullman Fig. 3.1 — Agreeing on X forces two tuples to agree on Y.
```

| Attributes | Which FD holds? |
| :--- | :--- |
| `District, State` | `District → State` ✓ · `State ↛ District` ✗ |
| `IFSC Code, Bank` | `IFSC → Bank` ✓ · `Bank ↛ IFSC` ✗ |
| `Name, Marks` | **Neither** direction holds |
| `Aadhar, PAN` | **Both** hold (1-to-1 bijection) |

```aside
label: Reading tip.
"X determines Y" ≡ "X implies Y" ≡ "Y is functionally dependent on X" ≡ reverse arrow `Y ← X`.
```

```summary
A single pair of [[Tuple]]s with identical X and different Y immediately violates X → Y.
```

## 2. Schema vs. Instance Asymmetry

FDs are defined on the **schema** (every legal instance), *never* inferred from a single snapshot table.

| Observed on Instance `r` | Conclusion for Schema `R` |
| :--- | :--- |
| **Violated** (`∃` pair: same `X`, diff `Y`) | **Definitely does NOT hold** on `R` |
| **Satisfied** (no violating pair seen) | **Cannot say** *(may or may not hold)* |

### Exercise 1 (Part 1) · `R(A, B, C)`

Instance: `(0,2,4), (0,3,4), (1,3,5), (0,2,4)` *(rows 1 & 4 identical)*.

| FD | Instance | Schema | Reason |
| :--- | :---: | :---: | :--- |
| `A → B` | ✗ | ✗ | `A = 0 → B = 2, 3` |
| `A → C` | ✓ | ? | `0 → 4, 1 → 5` |
| `B → A` | ✗ | ✗ | `B = 3 → A = 0, 1` |
| `B → C` | ✗ | ✗ | `B = 3 → C = 4, 5` |
| `C → A` | ✓ | ? | `4 → 0, 5 → 1` |
| `C → B` | ✗ | ✗ | `C = 4 → B = 2, 3` |

```quiz
q: In Apply(SSN, cName, state, date, major), what does SSN, cName → date enforce?
a | A student can only apply to one college. | Nothing restricts distinct cName values per SSN.
b | A student can apply to each college only once. | A student can apply to multiple majors at the same college (e.g., CS, AI, CDS on 4 April).
c | A student must apply to all colleges on the same date. | Different colleges (e.g., IITB vs IISc) can have different dates.
*d | Every application from a student to a specific college must be on the same date. | Correct! Same (SSN, cName) forces identical date, while different majors/colleges remain allowed.
```

```summary
Schema FDs come from real-world semantics — Quiz 30 satisfied name → marks, yet Quiz 31 violated it.
```

## 3. Composite FDs & Co-Existence

Braces are omitted for brevity: `{A, B} → {C}` is written `AB → C`. Attribute order inside a set never matters.

```aside
label: Co-existence check.
tone: warn
Given cid → title and title → dept, rows (c1, database, 2010, cs) and (c2, database, 2012, ee) cannot co-exist — they violate title → dept!
```

### Exercise 1 (Part 2) · Same Instance `R(A, B, C)`

| FD | Instance | Check |
| :--- | :---: | :--- |
| `AB → C` | ✓ | `(0,2)→4, (0,3)→4, (1,3)→5` |
| `AC → B` | ✗ | `AC=(0,4)` gives `B = 2` and `B = 3` |
| `BC → A` | ✓ | `(2,4)→0, (3,4)→0, (3,5)→1` |

### 15-Point Drill · `R(A, B, C)`

Rows: `(1,2,3), (4,2,5), (6,2,3), (6,2,5), (7,8,9), (7,8,5)`.

| FD | Holds? | Violating pairs / Reason |
| :--- | :---: | :--- |
| `AB → C` | ✗ | `(6,2,3)&(6,2,5)`; `(7,8,9)&(7,8,5)` |
| `A → B` | ✓ | `1→2, 4→2, 6→2, 7→8` |
| `C → A` | ✗ | `C=3: (1,6)`; `C=5: (4,6,7)` |
| `BC → A` | ✗ | `(2,3)→1,6`; `(2,5)→4,6` |
| `ABC → A` | ✓ | [[Trivial FD]] (`A ⊆ ABC`) |
| `AB → AC` | ✗ | `(6,2,3)&(6,2,5)`; `(7,8,9)&(7,8,5)` |

```summary
Convention: A, B, C denote single [[Attribute]]s; X, Y, Z denote sets of attributes.
```

## 4. Trivial, Non-Trivial & Completely Non-Trivial FDs

Classify `X → Y` strictly by the set relationship between LHS (`X`) and RHS (`Y`).

```figure
id: fd_type_partition
caption: Partition of all FDs into Trivial, Non-Trivial with overlap, and Completely Non-Trivial.
```

| FD on `R(A,B,C,D)` | Classification |
| :--- | :--- |
| `A → A`, `AB → A`, `ABCD → AB` | **[[Trivial FD]]** (`Y ⊆ X`) |
| `AB → AC`, `A → AB` | **[[Non-Trivial FD]]** *(overlap ≠ ∅)* |
| `A → B`, `A → BC`, `AB → CD` | **[[Completely Non-Trivial FD]]** (`X ∩ Y = ∅`) |

```quiz
q: Which best describes a Completely Non-Trivial FD (X → Y)?
a | None of these | One option matches Ullman's exact definition.
b | Y is a subset of X (Y ⊆ X) | That defines a Trivial FD.
*c | X and Y share no attributes (X ∩ Y = ∅) | Correct! Disjoint LHS & RHS (e.g., title year → length).
d | Y is not a subset of X (Y ⊈ X) | That defines a general Non-Trivial FD (allows overlap like AB → AC).
```

```summary
Trivial FDs always hold on every instance — ignore them during normalization and strip overlapping RHS attributes.
```

## 5. Diagrammatic FD Notation

In Elmasri & Navathe Fig. 14.3, horizontal bars represent FDs: **plain vertical stems** attach LHS attributes, while **arrowed stems** point into RHS attributes.

```figure
id: fd_diagram_emp
caption: Diagrammatic FD notation for EMP_PROJ (Ssn and Pnumber form the PK).
```

- **`EMP_DEPT` (Fig. 14.3a, PK `Ssn`):** `Ssn → Ename, Bdate, Address, Dnumber` and `Dnumber → Dname, Dmgr_ssn`.
- **Exercise 2 · `R(A, B, C, D, E, F, G)` (PK `AB`):**
  - Top bar: plain stems from `A, B` → arrows to `C, D, E, F, G`
  - Bottom bars: `A → D`, `C → B`, `E → G`
  - **Result:** `AB → CDEFG`, `A → D`, `C → B`, `E → G`.

```summary
Always group every attribute attached without an arrowhead together as one composite LHS.
```

## 6. GATE 2000 Q2.24 & Cardinality Bound

Relation instance `R(X, Y, Z)`:

| X | Y | Z |
| :---: | :---: | :---: |
| 1 | 4 | 2 |
| 1 | 5 | 3 |
| 1 | 6 | 3 |
| 3 | 2 | 2 |

```quiz
q: GATE CSE 2000 Q2.24 — Which FDs are satisfied by this instance?
a | XY → Z and Z → Y | Z → Y fails: Z=2 gives Y=4,2 and Z=3 gives Y=5,6.
*b | YZ → X and Y → Z | Correct! All Y values {4,5,6,2} are distinct, so both Y → Z and YZ → X hold.
c | YZ → X and X → Z | X → Z fails: rows 1 & 2 have X=1 with Z=2 ≠ 3.
d | XZ → Y and Y → X | XZ → Y fails: rows 2 & 3 have XZ=(1,3) with Y=5 ≠ 6.
```

```quiz
q: R(A,B,C,D,E) with AB → C and CD → E. At most 3 distinct values each for A, B, D. Max distinct values for E?
a | 3 | C is NOT capped at 3; up to 9 (A,B) pairs can produce 9 distinct C values.
b | 9 | 9 is max |C|, not max |E| — multiply by |D| ≤ 3.
*c | 27 | Correct! Max (A,B)=9 ⇒ max C=9 ⇒ max (C,D)=27 ⇒ max E=27 (also ABD → E).
d | 81 | 3⁴ = 81 trap: treats C as independent of (A,B).
```

```summary
End of 5A. Whenever X → Y holds, |Y| ≤ |X|. Open the Short Note for the 1-page revision sheet.
```
