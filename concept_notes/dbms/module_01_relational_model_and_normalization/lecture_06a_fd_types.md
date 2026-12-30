## 1. Prime & Non-Prime Attributes

Every normal form partitions a [[Relation]]'s attributes strictly using its set of **ALL [[Candidate Key]]s**.

| Term | Exact Definition |
| :--- | :--- |
| **[[Prime Attribute]]** | Member of **at least one** Candidate Key *(key attribute)* |
| **[[Non-Prime Attribute]]** | Member of **NO** Candidate Key *(non-key attribute)* |
| **1-to-1 (`A ↔ B`)** | Both `A → B` AND `B → A` hold |

| Schema & FDs | Candidate Keys | Prime / Non-Prime |
| :--- | :--- | :--- |
| `R(ABC): A→B, B→C` | `{A}` | `P = {A}` · `NP = {B, C}` |
| `R(ABC): A→B, B→C, C→A` | `{A}, {B}, {C}` | `P = {A, B, C}` · `NP = ∅` |

```aside
label: Entity Integrity (Codd).
One CK is arbitrarily chosen as [[Primary Key]]; no tuple may hold [[NULL]] for any PK attribute. Other attributes may hold NULL.
```

```summary
Always find ALL Candidate Keys first — missing even one CK can misclassify a prime attribute as non-prime.
```

## 2. Trivial vs Non-Trivial & Simplification Rules

Before checking Full, Partial, or Transitive FDs (or any normal form), simplify FDs using RHS-only splitting and common-attribute removal.

| Rule | Equivalence / Example |
| :--- | :--- |
| **[[Trivial FD]]** | `β ⊆ α` *(always holds; e.g., `AB → A`, `DC → C`)* |
| **RHS Split / Combine** | `α → βγ ⇔ α → β, α → γ` *(`ABC → DE` splits to `ABC → D, ABC → E`)* |
| **Self-Inclusion** | `α → β ⇔ α → αβ` *(`A → B ⇔ A → AB`)* |
| **Drop Overlap (`Z = α ∩ β`)** | `αZ → Zβ ⇔ αZ → β` *(`AB → BC ⇔ AB → C`; `ABC → CDE ⇔ ABC → DE`)* |

```aside
label: Def 1 vs Def 2 caveat (P35).
tone: warn
Two textbook definitions of Non-Trivial FD appear: Def 1 (β ⊄ α) and Def 2 (α ∩ β = ∅). Strictly, they are NOT equivalent for multi-attribute RHS (e.g., AB → BD passes Def 1 but fails Def 2). They coincide only after removing α ∩ β from the RHS or when RHS is a single attribute ([[Simple FD]]).
```

```formula
Normal-Form Convention:  Consider ONLY Non-Trivial, Single-RHS FDs (α → y)
```

```summary
Left augmentation (α → β ⇒ αZ → β) is valid, but its converse (αZ → β ⇏ α → β) is strictly FALSE.
```

## 3. Full FD vs Partial FD

Test a **valid, non-trivial** FD `X → A`: can *any* attribute be dropped from `X` while keeping `A` determined?

**Intuition (parent–child analogy):** Child `A` is *fully dependent* on parents `BC` iff `BC → A` holds while neither `B → A` nor `C → A` holds alone.

```figure
id: dbms_6a_partial_vs_full
caption: Partial FD (some proper subset Y ⊂ X determines A) vs Full FD (no proper subset determines A).
```

```formula
Full FD: ∀ a ∈ X, (X − {a}) ↛ A    |    Partial FD: ∃ a ∈ X, (X − {a}) → A
```

- **Singleton LHS rule:** Every valid non-trivial FD with `|LHS| = 1` (e.g., `D → E`, `A → C`) is automatically a **[[Full Functional Dependency]]**.
- **Validity first!** Never classify an invalid FD — e.g., on `R(ABCDE): CD→E, D→A, A→E`, `BD → C` has `(BD)⁺ = {A,B,D,E}` (no `C`), so it is *neither* full nor partial!
- **General scope:** LHS need *not* be a CK, and RHS may be a prime attribute.

```quiz
q: R(A,B,C,D,E) with CD → E, D → A, A → E. Classify CD → E and D → E:
a | Both are Partial FDs | Single-attribute LHS D → E cannot drop any attribute, so D → E is Full.
b | CD → E is Full; D → E is Partial | Reversed! D⁺ = {D, A, E} already contains E, so C is redundant in CD → E.
*c | CD → E is Partial; D → E is Full | Correct! CD → E is Partial (D → E holds), and D → E itself is Full (|LHS|=1).
d | CD → E is invalid (CK is BCD) | LHS need NOT be a CK! CD → E holds in F⁺, so it is a valid Partial FD.
explain:
- For CD → E, check validity first: (CD)⁺ = {A, C, D, E} contains E ⇒ valid non-trivial FD.
- Test proper subsets of CD: C⁺ = {C} (misses E), D⁺ = {D, A, E} (contains E via D → A → E!). Since D ⊂ CD already determines E, CD → E is a Partial FD.
- For D → E: LHS has only 1 attribute ({D}), so no non-empty proper subset exists to remove ⇒ D → E is automatically a Full FD.
trap: Do not confuse "LHS is not a CK" with "invalid FD". The unique CK here is BCD, yet CD → E is still a valid Partial FD!
```

```summary
Validity first, then test proper subsets of LHS. Singleton LHS always gives a Full FD.
```

## 4. EMP_PROJ, CLASS & Codd's Schema

Applying **[[Partial Functional Dependency]]** to real schemas — including non-CK LHS and prime RHS cases.

```figure
id: dbms_6a_emp_proj_types
caption: EMP_PROJ — FD1 is Full; FD2 and FD3 make CK → Ename/Pname/Plocation Partial.
```

- **Codd's Schema · `R(A,B,C,D,E,F)`:** `R.(A,B,C) ↔ R.(D,E) → R.F`, `R.(A,B) → R.D`, `R.E → R.C`.
  - **Verified CKs:** `ABC`, `DE`, and **`ABE`** *(third CK `ABE` also closes to `R`)*.
  - `DE → C` is **Partial** (via `E → C`, prime RHS `C`).
  - `ABC → D` is **Partial** (via `AB → D`, prime RHS `D`).
  - `E → C` is **Full** (`|LHS| = 1`).
- **`CLASS(STUID, COURSE#, STUNAME, FACID, SCHED, ROOM, GRADE)`:** `STUID → STUNAME` and `COURSE# → FACID, SCHED, ROOM` make those partial on `(STUID, COURSE#)`.

```summary
Tap Practice → at the end to drill every single question (all 14 items + bonus trap = 15 Qs) with full step-by-step explanations.
```

## 5. Transitive Functional Dependency

For a single attribute `A` and set `α`, `α → A` is a **[[Transitive FD]]** iff there exists an attribute set `β` satisfying all 5 Korth conditions:

```formula
1. α → β   ·   2. β ↛ α   ·   3. β → A   ·   4. A ∉ α   ·   5. A ∉ β
```

```figure
id: dbms_6a_transitive_codd
caption: Codd Fig. 4 — β ↛ α is required, A ↛ α is proven, and A → β is optional.
```

```aside
label: Proof that A ↛ α.
Suppose A → α held. Combining β → A and A → α by transitivity gives β → α — contradicting condition (2)!
```

```aside
label: Reverse edge A → β?
tone: warn
Codd notes A → β is neither prohibited nor required. If A → β also holds, both β and A are transitively dependent on α.
```

```summary
"Simple attribute" in Korth/lecture notes means a single (non-composite) attribute — distinct from a set of attributes.
```

## 6. Full, Partial & Transitive Overlap

The three classifications are **NOT mutually exclusive** — test each definition independently on the given `F`!

| Schema & FD | Full / Partial | Transitive? | Reason / Witness `β` |
| :--- | :---: | :---: | :--- |
| `F = {A→C}`: `A → C` | Full | No | No valid `β` in `A⁺ = {A,C}` |
| `F = {A→C}`: `AB → C` | Partial | **Yes** | Take `β = {A}` (`A ↛ AB`) |
| `F = {A→B, B→C, C→D}`: `A → D` | **Full** | **Yes** | Take `β = {B}` or `{C}` |
| `F = {A→B, A→C}`: `AB → C` | Partial | **No*** | `A → AB` breaks `β ↛ α`! |

```quiz
q: On R(A,B,C,D) with F = {A→B, B→C, C→D}, how is A → D classified?
a | Partial FD only | Single-attribute LHS A cannot drop any attribute, so it cannot be Partial.
b | Transitive FD only (not Full) | Because |LHS|=1, A → D IS automatically a Full FD too!
*c | BOTH Full FD and Transitive FD | Correct! Full (|LHS|=1) AND Transitive (β = B or C satisfies all 5 Korth conditions).
d | Neither Full nor Transitive | It satisfies both the Full FD definition and the Transitive FD definition.
explain:
- Validity: A⁺ = {A, B, C, D} contains D ⇒ A → D is valid and non-trivial.
- Full vs Partial: LHS is singleton {A}; nothing can be removed from LHS ⇒ A → D is a Full FD.
- Transitive test (take β = {B}): (1) A → B holds; (2) B⁺ = {B, C, D} misses A ⇒ B ↛ A; (3) B → D holds (B→C→D); (4) D ∉ {A}; (5) D ∉ {B}. (Witness β = {C} also works.)
- Therefore A → D is BOTH Full and Transitive!
trap: Never treat Full, Partial, and Transitive as mutually exclusive buckets — always test each definition separately.
```

```summary
End of 6A. Partial FD on a CK is always Transitive, but on a non-CK superkey it need not be. Tap Practice → for all 15 full-solution drills!
```
