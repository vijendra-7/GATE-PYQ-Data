## 1. Intuition & Formal Definition of BCNF

**Intuition / Analogy:** Picture a strict security building where the only way you are allowed to dictate *any* other column's value is if you hold a **master pass** (a [[Superkey]]). In [[Third Normal Form]] (3NF), one loophole remained: someone *without* a master pass could still dictate a **[[Prime Attribute]]**. **[[Boyce-Codd Normal Form]] (BCNF)** closes that loophole completely.

**Formal Rule:** A [[Relation]] schema `R` is in **BCNF** iff for **every non-trivial [[Functional Dependency]] `X → A`** (`A ∉ X`) that holds in `R`:

```formula
BCNF rule:  For every non-trivial FD  X → A,  X is a Superkey of R.
3NF rule:   For every non-trivial FD  X → A,  X is a Superkey  OR  A is Prime.

Hierarchy:  BCNF  ⊂  3NF  ⊂  2NF  ⊂  1NF
```

| Normal Form | Allowed Non-Trivial FD `X → A` | Forbidden Non-Trivial FD `X → A` |
| :--- | :--- | :--- |
| **[[Third Normal Form]] (3NF)** | `X` is [[Superkey]] **OR** `A` is [[Prime Attribute]] | `X` is **not** a [[Superkey]] **AND** `A` is [[Non-Prime Attribute]] |
| **[[Boyce-Codd Normal Form|BCNF]]** | `X` is [[Superkey]] | `X` is **not** a [[Superkey]] *(even if `A` is prime!)* |

**Exact Gap Between 3NF and BCNF:** A relation is **in 3NF, yet NOT in BCNF** iff there exists at least one non-trivial FD **`X → A`** where **`X` is NOT a [[Superkey]]** AND **`A` is a [[Prime Attribute]]**. (If `A` were non-prime, it would already fail 3NF.)

```figure
id: dbms_5c_ck_vs_sk
caption: Figure 1 — Under BCNF, every non-trivial FD's LHS must be a superkey (on or above the CK boundary).
```

```summary
BCNF eliminates 3NF's prime-RHS loophole — every non-trivial FD must have a superkey on the LHS.
```

## 2. Why 3NF Can Still Have Redundancy (Exact `R(A,B,C,D)` Walkthrough)

**Intuition / Analogy:** Suppose a table stores address facts across 10,000 rows for Jaipur, Rajasthan. Even if the table passes 3NF because the target attribute is prime, repeating `(Jaipur → Rajasthan)` 10,000 times wastes space and risks update anomalies if a spelling/state name changes.

**Worked Walkthrough (`AB ↔ CD`, `A → C`):**

Consider `R(A, B, C, D)` with **`AB ↔ CD`** and **`A → C`**.
1. **[[Candidate Key]]s:** `(AB)+ = ABCD`, `(CD)+ = ABCD`, and `(AD)+ = ADCB` (via `A → C` then `CD → AB`). So CKs = **`{AB, CD, AD}`**.
2. **Prime / Non-Prime:** Every attribute is prime (`Non-Prime = ∅`) → `R` **passes 3NF** automatically!
3. **Test BCNF:** Check `A → C`. `A+ = {A, C}` is **NOT** a [[Superkey]]! So `A → C` is **`Non-SK → Prime`** → **fails BCNF**.

| `A` (`District`) | `B` | `C` (`State`) | `D` | Problem |
| :--- | :---: | :--- | :---: | :--- |
| `2` (`Jaipur`) | `…` | `4` (`Rajasthan`) | `…` | `Jaipur → Rajasthan` |
| `2` (`Jaipur`) | `…` | `4` (`Rajasthan`) | `…` | repeated 10,000× |
| `2` (`Jaipur`) | `…` | `4` (`Rajasthan`) | `…` | update anomaly! |

- **Fix:** Split `(District, State)` into its own table where `(Jaipur, Raj)` is stored **once**!
- **Contrast (`A → BCD`):** If instead `A → BCD`, then **`A` IS a [[Superkey]]** — each city (`Kota → Raj`, `Jaipur → Raj`) appears cleanly under its unique key row without this `Non-SK → Prime` redundancy.

```summary
3NF still suffers from severe redundancy whenever a non-superkey determines a prime attribute (Non-SK → Prime).
```

## 3. Misconceptions, Transitive Proofs & 2-Attribute Rule

**Intuition / Analogy:** Watch out for sloppy exam slogans:
- *"2NF = no partial FD"* — **wrong!** 2NF forbids partial FDs only to **[[Non-Prime Attribute]]s**.
- *"3NF = no transitive FD"* — **wrong!** 3NF forbids transitive FDs only to **[[Non-Prime Attribute]]s**.

**Concrete 2NF-Not-3NF Counterexample:** `R(A, B, C, D)` with `{AB → CD, C → D}` has unique CK `AB`, non-primes `{C, D}`. Both `C` and `D` are **fully functionally dependent on `AB`** (so it passes 2NF!), **yet `C → D` breaks 3NF**! That proves the statement *"every non-prime is fully dependent on every key"* defines **2NF**, NOT 3NF.

### Why BCNF Forbids Even Transitive FDs to Prime Attributes

- **In 3NF: Allowed.** `R(A, B, C, D)` with `{AB ↔ CD, A → C}` has all attributes prime (passes 3NF) and exhibits `AB → A → C` (or use `{A → BCD, BC → AD, D → B}` for strictly non-trivial `A → D → B`).
- **In BCNF: Impossible (Proof by Contradiction).**
  1. Suppose `CK → β → A` is a [[Transitive FD]] targeting a [[Prime Attribute]] `A`.
  2. By definition of transitive FD, `β → A` is non-trivial (`A ∉ β, A ∉ CK`) and **`β` is NOT a [[Superkey]]** (`β ↛ CK`).
  3. Yet BCNF demands that every non-trivial FD — including `β → A` — have a **[[Superkey]]** on the LHS, forcing `β` to be a superkey. **Contradiction!**

| Dependency Type | Allowed in 3NF? | Allowed in BCNF? |
| :--- | :---: | :---: |
| Partial FD → Non-Prime | **No** | **No** |
| Transitive FD → Non-Prime | **No** | **No** |
| Partial FD → Prime | Yes | **No** |
| Transitive FD → Prime | Yes | **No** |

### Why Every 2-Attribute Relation `R(A, B)` Is ALWAYS in BCNF

Enumerate all 4 possible non-trivial FD sets on `R(A, B)`:
1. **None (`∅`):** CK = `AB`. No non-trivial FDs to violate BCNF → **BCNF!**
2. **Only `A → B`:** `A+ = AB`, so `A` is a CK/SK → **BCNF!**
3. **Only `B → A`:** `B+ = AB`, so `B` is a CK/SK → **BCNF!**
4. **Both `A → B` and `B → A`:** Both `A` and `B` are CKs/SKs → **BCNF!**

```aside
label: Scope note — decomposition comes next!
This lecture covers **testing BCNF**, the 3NF-vs-BCNF gap, and **[[Armstrong's Axioms]]**. Step-by-step **BCNF decomposition** (`R₁(X⁺)`, `R₂(X ∪ (R − X⁺))`) and the **lossless-join vs. dependency-preservation tradeoff** are covered in the next module lecture!
```

```summary
Every binary relation is automatically in BCNF, and BCNF forbids partial and transitive FDs to both prime and non-prime attributes.
```

## 4. Worked Normalization Walkthroughs

Always test **top-down (`BCNF → 3NF → 2NF → 1NF`)** after computing all [[Candidate Key]]s and labeling Prime vs. Non-Prime attributes.

### Example 1 — `R(A, B, C, D, E, F)` (`{sno, sname, age, cno, cname, group}`)

Given FDs: `A → BC`, `C → F`, `D → E`.

```steps
1 | Find Candidate Key | A and D never appear on any RHS. (AD)+ = {A, D, B, C, E, F} → unique CK = AD.
2 | Label Prime / Non-Prime | Prime: {A, D}. Non-prime: {B, C, E, F}.
3 | Test BCNF | C → F is non-trivial and C is not a superkey → fails BCNF.
4 | Test 3NF | C → F has non-SK C and non-prime F → fails 3NF.
5 | Test 2NF | Proper subset A ⊂ AD has A+ = {A, B, C, F} (reaches non-prime B, C, F!) → fails 2NF.
6 | Verdict | Highest normal form is 1NF.
```

### Example 2 — GATE IT 2005: `R(F₁, F₂, F₃, F₄, F₅)`

Given `F₁ → F₃`, `F₂ → F₄`, `(F₁, F₂) → F₅`: unique CK is **`(F₁, F₂)`**. Both `F₁ → F₃` and `F₂ → F₄` are [[Partial Functional Dependency|partial dependencies]] to non-prime attributes → **1NF only**.

### Example 3 — Tuple Semantics of `X → Y` (GATE CSE 1987)

- **If** `t₁[X] = t₂[X]`, **then** `t₁[Y] = t₂[Y]` *(forced!)*.
- **If** `t₁[X] ≠ t₂[X]`, **then** `t₁[Y]` and `t₂[Y]` *may or may not* match!
So `(1, 2)` and `(2, 2)` **can** coexist under `X → Y` — an FD is a *function*, NOT a 1-to-1 bijection!

```summary
Test BCNF → 3NF → 2NF → 1NF in order, and never confuse X → Y with a one-to-one mapping!
```

## 5. [[Armstrong's Axioms]] & Derived Inference Rules (Recap)

Armstrong's three core axioms are **sound and complete**: every FD in the [[FD Set Closure]] `F⁺` follows from them (and nothing invalid does).

| Type | Rule | Statement |
| :--- | :--- | :--- |
| **Core Axiom** | Reflexivity | `Y ⊆ X ⊢ X → Y` |
| **Core Axiom** | Augmentation | `X → Y ⊨ XZ → YZ` |
| **Core Axiom** | Transitivity | `X → Y, Y → Z ⊨ X → Z` |
| **Derived** | Decomposition | `X → YZ ⊨ X → Y, X → Z` |
| **Derived** | Union | `X → Y, X → Z ⊨ X → YZ` |
| **Derived** | Left Augmentation | `X → Y ⊢ XZ → Y` |
| **Derived** | [[Pseudotransitivity]] | `X → Y, YZ → W ⊨ XZ → W` |
| **Derived** | Addition | `X → Y, Z → W ⊢ XZ → YW` |

```figure
id: dbms_5d_infer_test
caption: Figure 2 — Armstrong's axioms define what is logically implied (F⁺); attribute closure X⁺ computes membership efficiently.
```

### Three Formal Proofs (GATE CSE 1988 Q12ii)

1. **Union:** `{X → Y, X → Z} ⊨ X → YZ`
   - Augment `X → Y` with `X` → `X → XY`.
   - Augment `X → Z` with `Y` → `XY → YZ`.
   - Transitivity on `X → XY` and `XY → YZ` → **`X → YZ`**.
2. **[[Pseudotransitivity]]:** `{X → Y, WY → Z} ⊨ XW → Z`
   - Augment `X → Y` with `W` → `XW → WY`.
   - Transitivity on `XW → WY` and `WY → Z` → **`XW → Z`**.
3. **Subset / Right Decomposition:** `{X → Y, Z ⊆ Y} ⊨ X → Z`
   - Reflexivity on `Z ⊆ Y` → `Y → Z`.
   - Transitivity on `X → Y` and `Y → Z` → **`X → Z`**.

```aside
label: Invalid rules — NEVER apply!
tone: warn
• **Cancellation is INVALID:** `XZ → YZ ⊭ X → Y`.
• **Same-RHS linking is INVALID:** `(X → Y, W → Y) ⊭ X → W`.
```

```summary
End of Lecture 6E (Learn). Solve all 16 problems & PYQs in the Practice deck, then skim the Short Note.
```
