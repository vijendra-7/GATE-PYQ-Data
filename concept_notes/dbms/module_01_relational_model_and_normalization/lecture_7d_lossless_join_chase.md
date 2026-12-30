## 1. Core Definitions & Binary Test

A decomposition ρ = {R1, …, Rk} of R under FD set F must first satisfy **Attribute Preservation**: each Ri ⊆ R and `R1 ∪ … ∪ Rk = R` (otherwise invalid / lossy).

- **Lossless-join (non-additive join):** `π_{R1}(r) ⋈ … ⋈ π_{Rk}(r) = r` for **all** legal instances r satisfying F (no spurious tuples).
- **Lossy-join:** `π_{R1}(r) ⋈ … ⋈ π_{Rk}(r) ⊃ r` for **at least one** legal instance r (creates spurious tuples, losing information on which rows were real).

```formula
Binary Decomposition Test (k = 2 ONLY):
  Lossless  ⟺  (R1 ∩ R2 → R1) ∈ F+   OR   (R1 ∩ R2 → R2) ∈ F+
  (Check whether R1 ⊆ (R1 ∩ R2)+  OR  R2 ⊆ (R1 ∩ R2)+ under F)
```

```figure
id: dbms_5d_infer_test
caption: Figure 1 — Binary lossless check boils down to an [[Attribute Closure]] test on the shared attributes R1 ∩ R2.
```

| Decomposition (Binary) | R1 ∩ R2 | (R1 ∩ R2)+ | Verdict |
| --- | --- | --- | --- |
| `R(ABC)`, `{AC, BC}` (given instance: `a1b1c1, a1b2c2`) | C | instance has `C→A, C→B` | No spurious rows here |
| `R(ABC)`, `{AB, AC}` (same instance) | A | `a1→b1,b2` & `a1→c1,c2` | Lossy (4 rows, 2 spurious) |
| `R(ABCD)`, `F={A→BC}`, `{ABC, AD}` | A | ABC ⊇ R1 | Lossless |
| `R(ABCDE)`, `F={A→BC, CD→E, B→D, E→A}`, `{ABC, ADE}` | A | ABCDE ⊇ R1, R2 | Lossless |
| `R(ABCDE)`, same F, `{ABC, CDE}` | C | C | Lossy |
| `R(SAIP)`, `F={S→A, SI→P}`, `{SA, SIP}` | S | SA ⊇ R1 | Lossless |

```aside
label: Watch out.
tone: warn
The intersection rule only works for **k = 2**. Never use it as a one-shot test on 3+ subrelations, and remember F+ is the [[FD Set Closure]], not an [[Attribute Closure]].
```

## 2. Non-Binary Decompositions: Successive Combining vs Chase

For **k ≥ 3** subrelations:

- **Successive Combining (one-way shortcut):** Repeatedly merge two subrelations `Ri, Rj` if `Ri ∩ Rj` is a [[Superkey]] of `Ri` or `Rj`.
  - Complete merge into R ⇒ **definitely lossless**.
  - Gets stuck ⇒ **inconclusive** (false negatives happen!).
  - **Classic false negative:** `R(ABCDE)`, `F={A→C, B→C, C→D, DE→C, CE→A}`, `D={AD, AB, BE, CDE, AE}` gets stuck in every disjoint merge branch (`R12(ABD)` and `R145(ACDE)`), yet is **lossless** by Chase! (Same for Ullman Ex 3.22: `R(ABCD)`, `F={A→B, B→C, CD→A}`, `{AD, AC, BCD}`.)

- **Chase Algorithm (Algorithm 7.2 — exact for ALL k ≥ 2):**

```steps
1 | Setup | Table with k rows (R1…Rk) and n columns (A1…An).
2 | Init | Put a_j where Aj ∈ Ri; else distinct subscripted b_{ij}.
3 | Enforce X → Y | If two rows agree on X, equate their Y cells (a_j beats b; update every copy of that b label).
4 | Terminate | Stop when any row becomes (a1…an) (LOSSLESS) or a full pass makes zero changes (LOSSY).
```

```aside
label: Watch out.
tone: warn
Always subscript `b_{ij}` distinctly—two unrelated blanks are NOT equal unless an FD equates them! And check `a1 … a_n` (all n columns), not `a1 … a_k`.
```

```quiz
q: In the Chase test for R(A,B,C,D), S1={A,D}, S2={A,C}, S3={B,C,D} with F={A→B, B→C, CD→A}, what is the verdict?
*a | Lossless (S3 becomes all a-entries) | Correct! A→B equates S1,S2 on B (b12), B→C gives S1 C=a3, then CD→A gives S3 A=a1.
b | Lossy (no row ever gets all a-entries) | Chase does connect S1 and S2 through shared b12!
c | Lossless (S1 becomes all a-entries) | S1 never acquires B = a2; S3 becomes all a-entries.
d | Inconclusive without Successive Combining | Chase is exact (necessary and sufficient); Successive Combining is the inconclusive one.
explain: Initial rows: S1=(a1,b12,b13,a4), S2=(a1,b22,a3,b24), S3=(b31,a2,a3,a4).
- A→B (S1,S2 agree on a1): b22 ← b12.
- B→C (S1,S2 agree on b12, S2 has a3): b13 ← a3.
- CD→A (S1,S3 agree on a3,a4, S1 has a1): b31 ← a1.
- S3 is now (a1,a2,a3,a4) ⇒ Lossless!
trap: Notice Successive Combining fails to merge even a single pair here (S1∩S2=A, A+=ABC; S1∩S3=D, D+=D; S2∩S3=C, C+=C), yet the Chase test proves it is lossless via b12.
```

## 3. Dependency Preservation & 2×2 Matrix

A decomposition preserves F iff `(F1 ∪ F2 ∪ … ∪ Fk)+ = F+`, where `Fi = { X → Y ∈ F+ | X ∪ Y ⊆ Ri }`.

```figure
id: dbms_5d_cover_equiv
caption: Figure 2 — Check [[FD Set Equivalence]] between G = F1 ∪ … ∪ Fk and F by testing Y ⊆ X+ under G for every X → Y ∈ F.
```

- **Crucial rule:** Project **F+**, not just F! (In `R(ABCDE)`, `{ABC, BCD, ACE}`, `{A→D, D→E, B→D}`, `R3` preserves `A→E ∈ F+` even though `A→D` and `D→E` are lost; in `{A→D, CD→E, E→D}`, `R3` preserves `AC→E ∈ F+` even though all 3 FDs of F are lost!)
- **Complete independence:** Losslessness and dependency preservation form a 2×2 grid:

| Case | Example | Key Check |
| --- | --- | --- |
| Lossless + Dep. Pres. | GATE IT 2008 Q61: `{AB, BC, BD}`, `{A→B, B→C, C→D, D→B}` | `B→C` + `C→B` (F2) & `B→D` + `D→B` (F3) imply `C→D` |
| Lossless + Not Dep. Pres. | GATE 2002 Q16: `{LMNP, MO}`, `{M→O, NO→P, P→L, L→MN}` | `M→MO` (lossless), `NO→P` lost; both relations in [[Boyce-Codd Normal Form]] (R1 CKs: `L, P, MN`) |
| Lossy + Dep. Pres. | GATE 2001: `{AB, CD}`, `{A→B, C→D}` | `R1∩R2=∅` (lossy), `F1∪F2 = F` |
| Lossy + Not Dep. Pres. | Ullman 3.4.1(a): `{ABC, BCD, ACE}`, `{B→E, CE→A}` | Chase stalls; `B→E` lost |

```quiz
q: For R(A,B,C,D) with F={A→B, B→C, C→D, D→B}, the decomposition into (A,B), (B,C), (B,D) (GATE IT 2008 Q61) is:
*a | Gives a lossless join, and is dependency preserving | Correct! R1∩R2=B (B→BC), R12∩R3=B (B→BD), and C→D follows from C→B in (B,C) plus B→D in (B,D).
b | Gives a lossless join, but is not dependency preserving | Check F+ projections: C→B is in F2 and B→D is in F3, so C→D IS preserved!
c | Does not give a lossless join, but is dependency preserving | B+ = BCD, so merging (AB)+(BC)→(ABC) and +(BD)→(ABCD) is lossless.
d | Does not give a lossless join and is not dependency preserving | Both lossless join and dependency preservation hold.
explain: F1={A→B}, F2={B→C, C→B}, F3={B→D, D→B}.
- Lossless: Chase applies B→C (all rows get C=a3) then C→D (all rows get D=a4); R1 becomes (a1,a2,a3,a4).
- Dependency preserving: C+ under F1∪F2∪F3 = {C,B,D} ⇒ C→D is covered.
trap: Do not check only originally printed FDs inside each subrelation; B→C, C→D, D→B imply C→B inside (B,C), which recovers C→D when combined with B→D in (B,D).
```

## 4. Fast Exam Shortcuts & Traps

- **Disconnected attribute shortcut (GATE 2021 Q33):** If an attribute (like `T` in `D2`'s `(T, X)`) appears in **only one** subrelation, never on an FD's RHS, and its subrelation has no FD LHS attributes, that row is isolated ⇒ instantly **lossy**!
- **Counterexample extraction:** From a stuck Chase table, map `a_j` to a single value and every distinct `b_{ij}` to a distinct value; 2 rows are usually enough to violate equality under natural join while satisfying F.
- **Hidden [[Candidate Key]] trap (GATE 2002 Q16):** When checking [[Boyce-Codd Normal Form|BCNF]] on a decomposed table like `R1(LMNP)`, compute closures under the **full F** before intersecting with `R1`—`MN+ = LMNOP` makes `MN` a third [[Candidate Key]] alongside `L` and `P`!

```quiz
q: In GATE 2021 Q33, R(P,Q,S,T,X,Y,Z,W) has F={PQ→X, P→YX, Q→Y, Y→ZW}. Compare D1=[(P,Q,S,T),(P,T,X),(Q,Y),(Y,Z,W)] and D2=[(P,Q,S),(T,X),(Q,Y),(Y,Z,W)].
*a | D1 is a lossless decomposition, but D2 is a lossy decomposition | Correct! In D1, R1 chases to all a-entries; in D2, R2(T,X) is isolated (T never on any RHS, T/X never on any LHS).
b | D1 is a lossy decomposition, but D2 is a lossless decomposition | D1 actually merges losslessly via Y→ZW, Q→Y, P→YX, Y→ZW.
c | Both D1 and D2 are lossless decompositions | D2 leaves R2(T,X) completely disconnected from P, Q, Y.
d | Both D1 and D2 are lossy decompositions | D1 turns R1 into all a-entries in Chase.
explain: D1: Y→ZW gives R3 Z,W=a; Q→Y gives R1 Y=a; P→Y gives R2 Y=a; P→X gives R1 X=a; Y→ZW gives R1,R2 Z,W=a ⇒ R1 is all a-entries (lossless).
- D2: Y→ZW gives R3 Z,W=a; Q→Y gives R1 Y=a; Y→ZW gives R1 Z,W=a; P appears only in R1 and T,X appear in no LHS ⇒ stuck, no all-a row (lossy).
trap: Notice PQ→X is redundant because P→YX already contains P→X. Always split RHS attributes (P→Y, P→X, Y→Z, Y→W) before running Chase.
```

```summary
Use the intersection test for k=2, Chase (with subscripted b_{ij}) for k≥3, F+ projections for dependency preservation, and full-F closures for post-decomposition [[Boyce-Codd Normal Form|BCNF]]/[[Third Normal Form|3NF]] keys.
```
