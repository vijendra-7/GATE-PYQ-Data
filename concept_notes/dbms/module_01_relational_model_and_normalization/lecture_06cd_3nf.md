## 1. Equivalent Definitions & Master Test

A [[Relation]] `R` is in **[[Third Normal Form]] (3NF)** under any of these three equivalent definitions:

1. **Transitive Form:** `R` is in [[Second Normal Form]] and **no** [[Non-Prime Attribute]] is transitively dependent on **any** [[Candidate Key]] (equivalently, **every** [[Non-Prime Attribute]] is fully and non-transitively dependent on **every** [[Candidate Key]] — textbook property **P5**).
2. **Non-Superkey Form:** No [[Non-Prime Attribute]] `y` is non-trivially dependent on any attribute set `X` that is not a [[Superkey]].
3. **General Definition (Master Test):** For every non-trivial [[Functional Dependency]] `X → A` (`A ∉ X`), either `X` is a [[Superkey]] or `A` is a [[Prime Attribute]].

```formula
3NF Violation  ⟺  ∃ non-trivial FD  X → A  such that:
   X is NOT a Superkey   AND   A is a Non-Prime Attribute

Hierarchy:  3NF  ⊂  2NF  ⊂  1NF   (2NF violations ⊂ 3NF violations)
```

```aside
label: Codd's original vs. modern 3NF
Codd originally checked only the single [[Primary Key]]. GATE always tests against **every** [[Candidate Key]]. Also verify **every** attribute `A ∈ Y \ X` separately when an FD has a composite RHS `X → Y`.
```

```summary
One test—every non-trivial FD X → A has a superkey LHS or a prime RHS—captures both 2NF and 3NF completely.
```

## 2. All Violation Shapes & Prime-Attribute Exceptions

```figure
id: dbms_6cd_3nf_violation_venn
caption: Figure 1 — Every 2NF violation is a 3NF violation, so 3NF ⊂ 2NF ⊂ 1NF.
```

| Non-Trivial FD Shape | Allowed in 3NF? | Reason |
| --- | --- | --- |
| `Superkey → Anything` | Yes | Satisfies condition (a) |
| `Anything → Prime` (incl. `Non-Prime → Prime`) | Yes | Satisfies condition (b); e.g., `D → B` when CK = `BC` |
| `Non-Prime(s) → Non-Prime` | **No** | [[Transitive FD]] `CK → X → A` (e.g., `C → D`) |
| `Proper subset of CK → Non-Prime` | **No** | [[Partial Functional Dependency]] (breaks 2NF & 3NF) |
| `(Prime + Non-Prime) \ SK → Non-Prime` | **No** | Mixed non-superkey (2NF ok, breaks 3NF) |
| `Primes from different CKs (not SK) → Non-Prime` | **No** | Non-superkey prime mix (2NF ok, breaks 3NF) |

**Key True/False Facts (assuming `R` is in 3NF):**
* Can a [[Non-Prime Attribute]] be transitively determined by a CK? **False.**
* Can a [[Prime Attribute]] be transitively determined by a CK? **True** — e.g., `R(A,B,C,D)` with `{A → BCD, BC → AD, D → B}` has CKs `{A, BC}`, non-prime `{D}`, passes 3NF (`D → B` has prime `B`), and exhibits the non-trivial transitive chain `A → D → B`.
* Can a [[Non-Prime Attribute]] be determined by another distinct [[Non-Prime Attribute]]? **False.**
* **All-attributes-prime shortcut:** If `Non-Prime = ∅`, `R` is **automatically in 3NF** regardless of FDs.

```aside
label: Watch out.
tone: warn
"Never possible" in answer to *"Is Non-Prime → Prime a problem for 3NF?"* means it can **never violate 3NF**—not that such an FD cannot exist. `D → B` in `R(A,B,C,D)` above proves it exists inside 3NF (it violates [[Boyce-Codd Normal Form]], not 3NF).
```

```quiz
q: Consider R(A, B, C, D) with FDs {A → BCD, BC → AD, D → B}. Which statement is TRUE?
a | R violates 2NF because D is not a superkey | Wrong. Only A and BC are CKs; neither has a proper subset determining D.
b | R violates 3NF because D → B has a non-superkey LHS | Wrong. B is a prime attribute (part of CK BC), so 3NF allows D → B.
*c | R is in 3NF and contains a non-trivial transitive FD A → D → B | Correct! B is prime, so both 3NF and A → D → B hold simultaneously.
d | R has no non-prime attributes | Wrong. D does not belong to CK A or CK BC, so D is non-prime.
explain: CKs are A (A+ = ABCD) and BC ((BC)+ = ABCD). Prime = {A, B, C}, Non-prime = {D}.
- A → BCD and BC → AD have superkey LHS.
- D → B has prime RHS (B ∈ BC), so 3NF passes.
- A → D, D ↛ A (D+ = {D, B}), and D → B give a non-trivial transitive FD targeting prime attribute B.
trap: Failing to check the RHS for primeness causes false 3NF rejections whenever a non-key attribute points to a prime attribute.
```

```summary
3NF blocks non-prime targets of non-superkeys across all four violation shapes, while permitting transitive dependencies that land on prime attributes.
```

## 3. Fast 3-Step Algorithm & Classic Exam Traps

```steps
1 | Compute all CKs | Start from [[Essential Attribute]]s (never on RHS) and find every minimal set whose [[Attribute Closure]] equals R.
2 | Partition Prime vs. Non-Prime | Union of all CKs = Prime; remainder = Non-Prime. If Non-Prime = ∅, return IN 3NF immediately.
3 | Test every non-trivial FD X → A | Fail iff X contains no CK AND A is Non-Prime. For 2NF, test closures of proper subsets of each CK (catch derived partial FDs!).
```

| Relation & FDs | CKs | Non-Prime | 2NF? | 3NF? | Decisive FD |
| --- | --- | --- | --- | --- | --- |
| `A→C, B→A, A→D, AD→C` | `B` | `A, C, D` | Yes | **No** | `A → C`, `A → D`, `AD → C` |
| `C→D, CD→A, AB→C, BD→A` | `AB, BC, BD` | `∅` | Yes | **Yes** | All attributes prime |
| `A→D, C→A, D→B, AC→B` | `C` | `A, B, D` | Yes | **No** | `A → D`, `D → B` |
| `BD→C, AB→D, AC→B, BD→A` | `AB, AC, BD` | `∅` | Yes | **Yes** | All attributes prime |
| `B→C, AC→D, ABD→C, BCD→A` | `AB, BD` | `C` | **No** | **No** | `B → C` (partial) |
| `AB→C, ABD→C, ABC→D, AC→D` | `AB` | `C, D` | Yes | **No** | `AC → D` (mixed LHS) |
| `ABD→C, A→B, AB→C, B→A` | `AD, BD` | `C` | **No** | **No** | Derived `A → C`, `B → C`; `AB → C` |
| `ACD→B, AC→D, D→C, AC→B` | `AC, AD` | `B` | Yes | **Yes** | `D → C` has prime `C` |
| HW1 `R(C1..C5)`: `C1C3→C2C4C5, C1→C2, C4→C5` | `C1C3` | `C2, C4, C5` | **No** | **No** | `C1 → C2` & `C4 → C5` |
| HW2 `R(A..E)`: `AB→D, C→B, E→A` | `CE` | `A, B, D` | **No** | **No** | `C → B`, `E → A` (partial) & `AB → D` (transitive) |

```quiz
q: In R(A, B, C, D) with FDs {ABD → C, A → B, AB → C, B → A}, what is the highest normal form satisfied among 1NF, 2NF, 3NF (assuming atomic domains)?
a | 3NF | Wrong. AB is not a superkey ((AB)+ = ABC) and C is non-prime, so AB → C fails 3NF.
b | 2NF (fails 3NF) | Wrong. Even though A → C is not written explicitly, A+ = ABC reveals a derived partial dependency!
*c | 1NF (fails 2NF and 3NF) | Correct! CKs are AD and BD, and A → B plus AB → C derive A → C (partial dependency on non-prime C).
d | Cannot be determined | Wrong. Essential attribute D forces checking AD and BD; both closures yield ABCD.
explain: Essential = {D}. (AD)+ = ABCD and (BD)+ = ABCD, so CKs = {AD, BD}, Prime = {A, B, D}, Non-prime = {C}.
- Computing A+: A → B gives {A, B}, then AB → C fires, giving {A, B, C}!
- Thus A → C (and similarly B → C) is a partial dependency of non-prime C on a proper subset of a CK, violating 2NF and therefore 3NF.
trap: Only scanning the explicitly written FDs misses derived partial dependencies created by chaining A → B and AB → C.
```

```summary
Most 3NF exam errors come from three mistakes: missing a second CK, forgetting to compute closures for derived partial FDs, or rejecting an FD whose RHS is prime.
```
