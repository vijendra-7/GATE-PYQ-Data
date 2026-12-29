## 1. Legal Instances & FD Violations

Because FDs are sets of attributes, order never matters: `AB → C` is identical to `BA → C`.

| Term | Exact Definition |
| :--- | :--- |
| **Instance `r` satisfies `X → Y`** | No pair `t₁, t₂ ∈ r` has `t₁[X] = t₂[X]` and `t₁[Y] ≠ t₂[Y]` |
| **Legal Instance** | Satisfies **all** ICs defined on schema `R` |
| **Valid FD on Schema `R`** | Holds on **every** legal instance of `R` |

```aside
label: Composite violation rule.
tone: warn
AB → CD is violated iff two tuples share (A, B) yet differ in C OR D — not necessarily both!
```

- **GATE CSE 1994 Q3.7:** An instance of `R(A,B,C)` has distinct values for `A`. Can you conclude `A` is a [[Candidate Key]]? **NO** — uniqueness on one snapshot cannot guarantee future tuples won't duplicate `A`.

```summary
In GATE questions, schema FDs are given in the prompt; from an instance alone you can only eliminate violated FDs.
```

## 2. Armstrong's 3 Axioms

**[[Armstrong's Axioms]]** are the complete foundation — *every* valid FD inference rule can be proven from just these three.

| Axiom | Formal Rule | Example |
| :--- | :--- | :--- |
| **1. Reflexivity** | `Y ⊆ X ⇒ X → Y` | `AB → A` |
| **2. Augmentation** | `X → Y ⇒ XZ → YZ` | `A → B ⇒ AC → BC` |
| **3. Transitivity** | `X → Y, Y → Z ⇒ X → Z` | `AB → C, C → D ⇒ AB → D` |

- **Proof intuition (Augmentation):** If `XZ → YZ` failed, two tuples would share `(X, Z)` yet differ on `Y` — directly violating `X → Y`!
- **Movie table example (Transitivity):** `Title Year → StudioName` and `StudioName → StudioAddr` ⇒ `Title Year → StudioAddr`.

```summary
Reflexivity yields all [[Trivial FD]]s; combine with Augmentation & Transitivity to prove every rule in Part 3.
```

## 3. Split/Combine, Derived Rules & Fallacies

You can **combine on both sides**, but you can **only split the RHS**.

```figure
id: fd_split_combine_matrix
caption: RHS allows both Combine & Split; LHS allows Combine ONLY (Split on LHS is invalid).
```

| Derived Rule | Formula |
| :--- | :--- |
| **Decomposition (RHS Split)** | `X → YZ ⇒ X → Y, X → Z` |
| **Union (RHS Combine)** | `X → Y, X → Z ⇒ X → YZ` |
| **[[Pseudotransitivity]]** | `X → Y, WY → Z ⇒ WX → Z` |
| **Composition** | `X → Y, Z → W ⇒ XZ → YW` |

```aside
label: Why LHS split fails.
tone: warn
Pincode + HouseNo → Location does NOT imply Pincode → Location. Counterexample: (1,2,3), (1,3,4), (2,3,5) satisfies XY → Z yet violates both X → Z and Y → Z.
```

- **Converse Fallacy:** `X → Y ⇏ Y → X` (`IFSC → Bank`, not `Bank → IFSC`). Both directions *can* coexist in 1-to-1 schemas, but one never implies the other.
- **Slide P83 typo fix:** A textbook snippet wrote *"conclude A→B and A→C from AB→C"* — it means **`A→C` and `B→C`** (both invalid).

```summary
Proof of Decomposition via Armstrong's Axioms: X → YZ (given), YZ → Y (reflexivity) ⇒ X → Y (transitivity).
```

## 4. Attribute Closure (`X⁺`)

The **[[Attribute Closure]]** `X⁺` is the set of **ALL** attributes functionally determined by `X` under FD set `F`.

```figure
id: fd_closure_pushout
caption: Ullman Fig. 3.4 — Push outward from X using FDs in F until no new attribute can be added.
```

**Algorithm 3.7:**
1. *(Optional)* Split multi-attribute RHS FDs into single-attribute RHS.
2. Initialize `res = X`.
3. Repeatedly add `R` whenever an FD `L → R` satisfies `L ⊆ res` and `R ⊈ res`.
4. Return `res = X⁺`. *(Trap: `AB → ABC` does NOT mean `(AB)⁺ = {A,B,C}`!)*

```quiz
q: GATE CSE 2006 Q70 — Given AB→CD, AF→D, DE→F, C→G, F→E, G→A. Which closure is FALSE?
a | {CF}⁺ = {ACDEFG} | TRUE: C→G, F→E, G→A, AF→D yield {A,C,D,E,F,G}.
b | {BG}⁺ = {ABCDG} | TRUE: G→A and AB→CD yield {A,B,C,D,G}.
*c | {AF}⁺ = {ACDEFG} | Correct (FALSE)! {AF} → {A,D,F} (AF→D) → {A,D,E,F} (F→E). B, C, and G are unreachable!
d | {AB}⁺ = {ABCDG} | TRUE: AB→CD and C→G yield {A,B,C,D,G}.
```

```summary
Notice B never appears on any RHS in GATE 2006 Q70 — only sets containing B can include B in their closure.
```

## 5. Superkeys, Candidate Keys & Essential Attributes

```formula
\text{Superkey: } X^+ = R
\text{Candidate Key: } X^+ = R \;\land\; \forall\, Y \subsetneq X,\; Y^+ \neq R
```

- In Ullman & most GATE questions, bare **"Key" ≡ [[Candidate Key]]**.
- **Primary Key** is chosen by the designer — you **cannot** deduce which CK is the PK from FDs alone.
- **[[Essential Attribute]]:** Any attribute absent from the RHS of *every* FD must belong to **every Candidate Key**.

```quiz
q: In relation R, if X⁺ equals the entire attribute set R, what is X guaranteed to be?
a | Candidate Key | Needs minimality too — e.g., {sid, sname}⁺ = R is a SK, not a CK.
*b | Superkey | Correct! X⁺ = R is the exact definition of a Superkey.
c | Primary Key | PK is a chosen CK; cannot guarantee minimality or designer choice.
d | Foreign Key | An FK references another table's key and need not determine R.
```

- **Exam Sheet P152 · `R(A,B,C,G,H,I)`:** `A→BCG, BC→GH, B→G, G→A, C→I`.
  - `A⁺ = B⁺ = G⁺ = R` ⇒ **CKs = `{A, B, G}`**.
  - **Superkey count** = `2⁶ − 2³ = 64 − 8 = 56`.

```summary
Test a Candidate Key X by verifying X⁺ = R, then deleting one attribute at a time to ensure every proper subset has closure ≠ R.
```

## 6. Candidate Key Drills & GATE PYQs

```quiz
q: GATE CSE 1999 Q1.24 — R(A,B,C,D,E,F) with C→F, E→A, EC→D, A→B. Which is a key?
a | CD | Missing essential attribute E (never on RHS).
*b | EC | Correct! Essential attrs = {C, E}; (EC)⁺ = R, while C⁺ = {C,F} and E⁺ = {A,B,E}.
c | AE | Missing essential attribute C (never on RHS).
d | AC | Missing essential attribute E (never on RHS).
```

```quiz
q: GATE CSE 2005 Q78 — R(A,B,C,D,E,H) with A→B, BC→D, E→C, D→A. Candidate keys?
a | AE, BE | Both lack essential attribute H (never on RHS).
b | AE, BE, DE | All lack essential attribute H (never on RHS).
c | AEH, BEH, BCH | BCH lacks essential attribute E — (BCH)⁺ = {A,B,C,D,H} ≠ R.
*d | AEH, BEH, DEH | Correct! Essential = {E, H}; (EH)⁺ = {C,E,H}. Adding A, B, or D gives all 3 CKs.
```

| Problem | Verified Answer |
| :--- | :--- |
| **P155.1** `R(ABCDE): A→B, BC→E, ED→A` | `ACD, BCD, CDE` |
| **P155.2** `R(ABCDEF): A→BC, E→ABC, F→CD, CD→BEF` | **`F, AD, CD, DE`** *(F⁺ = R directly!)* |
| **P155.3** Equivalence check (S1 vs S2) | **NO** *(S2 lacks `B→D` and `CD→E`)* |
| **P160 / P161** | `AE` / `BDEF` *(all CKs: `ABDF, BCDF, BDEF, BDFG`)* |
| **P164.1 / .2 / .3** | `AB,BC,BD` / `AB,AD,BC,CD` / `AB,AC,AD` |

```aside
label: Verified catch (P155.2).
tone: warn
Because E → ABC puts A on the RHS, A is NOT essential! F⁺ reaches {C,D} → {B,E,F} → {A,B,C}, so {F} alone is a 1-attribute CK.
```

- **GATE CSE 2002 Q2.25 (`R(A,B,C)`):** Rows `(1,1,1), (1,1,0), (2,3,2), (2,3,2)` prove **only C: `B` does not functionally determine `C`** — never conclude `A → B` from one instance.

```summary
End of 5B. Open the Short Note for Armstrong's laws, Split/Combine, and all GATE PYQ answers on one page.
```
