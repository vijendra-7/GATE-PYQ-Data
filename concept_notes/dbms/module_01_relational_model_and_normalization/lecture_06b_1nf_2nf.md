## 1. First Normal Form (1NF)

A [[Relation]] schema `R` is in **[[First Normal Form]]** iff every attribute uses an **[[Atomic Domain]]** (indivisible values).

| Normal Form | Defined With Respect To |
| :--- | :--- |
| **1NF** | **Attribute domains** (atomic values) |
| **2NF, 3NF, BCNF** | **Non-trivial, [[Simple FD]]s** (single-attribute RHS) |

```aside
label: Atomicity depends on usage (Korth).
Roll numbers like CS0012 or EE1127 are atomic strings if used whole — but NOT atomic if queries slice the first 2 characters to extract the department!
```

```summary
In the formal Relational Model, values are atomic by definition — so every pure relation is trivially in 1NF.
```

## 2. Second Normal Form (2NF)

Here **"key" always means [[Candidate Key]]** (never superkey). All 3 definitions below are equivalent:

1. In 1NF, and **every [[Non-Prime Attribute]]** is **fully dependent** on **every CK**.
2. In 1NF, and **no NP attribute** is **partially dependent** on **any CK**.
3. In 1NF, and there is **NO** non-trivial simple FD `(proper subset of CK) → NP`.

```formula
Step 1: Find ALL CKs → split Prime vs NP  |  Step 2: Any (Y ⊂neq CK) → NP?  YES ⇒ NOT 2NF · NO ⇒ 2NF
```

```aside
label: Common misconception (P58–60)!
tone: warn
In R(ABCD): AB → CD, B → C (CK = AB), B → C itself is a Full FD (|LHS| = 1)! It violates 2NF because B ⊂ AB makes AB → C a Partial FD.
```

```summary
The two "NOT 2NF" patterns — (Y ⊂ CK) → NP and CK --partially--> NP — are logically identical.
```

## 3. Diagrams & Schema Walkthrough

```figure
id: dbms_6b_invoice_2nf
caption: Invoice Line — CK = (inv_no, line_no); prod_no → prod_desc is NP → NP, so R IS in 2NF.
```

```figure
id: dbms_6b_c1c5_diagram
caption: Diagram Drill R(C1..C5) — CK = (C1, C3); inspect bottom FDs C1 → C2 and C4 → C5.
```

```quiz
q: In R(C1..C5) above (C1→C2, C4→C5, C1C3→C2C4C5), is R in 2NF?
a | Yes — C1 → C2 is a full FD | C1 → C2 is full, but C1 is a proper subset of CK C1C3 and C2 is non-prime!
b | No — C4 → C5 is a partial dependency | C4 is non-prime (not a subset of CK C1C3) — NP → NP never violates 2NF.
*c | No — C1 → C2 makes CK C1C3 → C2 partial | Correct! CK = C1C3, NP = {C2, C4, C5}; proper subset C1 → C2 violates 2NF.
d | No — both C1 → C2 and C4 → C5 violate 2NF | Only C1 → C2 violates 2NF; C4 → C5 is allowed in 2NF.
explain:
- Step 1 — Find CKs: C1 and C3 never appear on any RHS ⇒ essential attributes = {C1, C3}. (C1C3)⁺ = {C1, C2, C3, C4, C5} = R ⇒ unique CK = {C1, C3}.
- Prime = {C1, C3}; Non-Prime = {C2, C4, C5}.
- Step 2 — Test proper subsets of CK {C1, C3}: C1⁺ = {C1, C2} hits non-prime C2! (Method 1: C1C3 → C2 is partial; Method 2: C1 → C2 is (Y ⊂ CK) → NP.)
- Meanwhile, C4 → C5 is NP → NP (C4 is not part of CK C1C3), which is allowed in 2NF. Therefore R is NOT in 2NF.
```

- **Ex 15.2 note:** CKs are **`{ACD, BCD, CDE}`** *(corrects `BCB` slip to `BCD`)*.

```summary
All 4 options in Practice Q1 & Q5 (P28, P64) are in 2NF — drill every one individually in Practice →!
```

## 4. Sufficient Conditions & Prime Partial FDs

Two instant checks guarantee **[[Second Normal Form]]** without inspecting a single FD:

```formula
C1: No non-prime attributes (NP = ∅)   |   C2: No composite CK (all |CK| = 1)
```

- **Converse is FALSE:** A relation with NP attributes *and* a composite CK can still be in 2NF (e.g., Invoice Line).
- **Partial FDs ARE allowed in 2NF when the RHS is a [[Prime Attribute]]!**
  - **P69:** `R(ABCD), AB ↔ CD, B → D` → CKs = **`{AB, BC, CD}`** *(includes `BC`!)* → `NP = ∅` ⇒ **2NF**.
  - **Codd P90:** `R(ABCDEF), ABC ↔ DE → F, AB → D, E → C` → CKs = **`{ABC, DE, ABE}`**, `NP = {F}` ⇒ **2NF** despite partial FDs to prime `C` and `D`.

```summary
2NF forbids ONLY partial dependencies onto NON-PRIME attributes — prime RHS partial FDs are 100% legal!
```

## 5. The 5 True/False Quantifier Traps

| Statement ("`R` is in 2NF iff …") | T / F | Why / Counterexample |
| :--- | :---: | :--- |
| **some** NP fully dep on all CKs | **FALSE** | Must be **ALL** non-prime |
| **all** NP fully dep on **all** CKs | **TRUE** | Exact 2NF definition |
| **all** NP fully dep on **some** CK | **FALSE** | `AB→CD, BC→AD, A→D` |
| **all prime** fully dep on all CKs | **FALSE** | Codd P90 (prime can be partial) |
| all NP fully dep on all **superkeys** | **FALSE** | `AB→CD, C→D` (SK `ABC→D`) |

```summary
Requiring full dependence on all superkeys is way too strong — even valid 2NF relations fail it!
```

## 6. Allowed vs Forbidden: `NP → P` Proof

```figure
id: dbms_6b_attr_type_matrix
caption: Dependency matrix across (Y ⊂ CK) / NP vs Prime / Non-Prime attributes in 2NF.
```

**Proof by Contradiction (`NP → P` is IMPOSSIBLE in ANY schema):**
1. Suppose purely non-prime set `A → B` where `B` is prime.
2. Since `B` is prime, some CK has form `XB` (`B ∉ X`); since `A` is NP, `A ∩ XB = ∅`.
3. Augment `A → B` with `X` ⇒ `XA → XB` ⇒ `XA` is a superkey!
4. Any CK `K ⊆ XA` cannot lie inside `X` (else `K ⊂ XB`, breaking minimality of `XB`), so `K` must include an attribute of `A` — making it **prime**! Contradiction ∎

```quiz
q: Can a relation schema (in 2NF or even 1NF) contain a non-trivial FD A → B where A is non-prime and B is prime?
a | Yes, only in 1NF relations | Even in 1NF, XA becomes a superkey forcing A into some CK!
b | Yes, in 2NF relations (allowed like P → P) | NP → NP and P → P are allowed; NP → P is mathematically impossible.
*c | No — IMPOSSIBLE in ANY relation schema | Correct! Proven by contradiction: A would have to belong to some CK!
d | Only if A is part of a composite superkey | Being in a superkey doesn't change the contradiction.
explain:
- Assume for contradiction that A → B holds with A purely non-prime and B prime.
- Since B is prime, there exists some Candidate Key K₁ = XB (with B ∉ X). Because A is non-prime, A is disjoint from K₁.
- Augment A → B with X to get XA → XB. Since XB is a CK (so XB → R), transitivity gives XA → R — meaning XA is a superkey!
- Every superkey contains at least one CK K₂ ⊆ XA. Could K₂ ⊆ X? NO, because X ⊂ XB would contradict the minimality of CK XB!
- Therefore K₂ must contain at least one attribute from A — making that attribute PRIME! Contradiction ∎
trap: This theorem holds for ANY relation schema (even unnormalized 1NF) and generalizes to any purely non-prime LHS set!
```

```summary
End of 6B. Tap Practice → to solve ALL 22 standalone questions with full step-by-step explanations!
```
