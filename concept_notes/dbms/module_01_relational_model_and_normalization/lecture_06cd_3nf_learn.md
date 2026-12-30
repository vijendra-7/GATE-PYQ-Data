## 1. From 2NF to 3NF: Why Eliminating Partial Dependencies Isn't Enough

**Intuition / Analogy:** Imagine a college directory table storing `(RollNo, DeptCode, DeptOffice)`. Here `RollNo` is the sole [[Candidate Key]], so no attribute can depend on a *proper subset* of the key—meaning the table already passes [[Second Normal Form]]. Yet every student in the same department repeats the exact same `DeptOffice` room number. Why? Because `DeptOffice` doesn't wait directly on `RollNo`; it waits on `DeptCode`, which waits on `RollNo`. That indirect chain (`RollNo → DeptCode → DeptOffice`) creates update, insert, and delete anomalies all over again. [[Third Normal Form]] (3NF) is the rule that breaks these indirect chains.

**Formal Rule:** Before stepping into [[Third Normal Form]], keep the exact recap of [[Second Normal Form]] right beside it:

* **[[Second Normal Form]] (2NF):** No [[Non-Prime Attribute]] is partially dependent on any [[Candidate Key]] (i.e., no proper subset of a [[Candidate Key]] determines a [[Non-Prime Attribute]]).
* **[[Third Normal Form]] (3NF) — Negative Form:** A [[Relation]] `R` is in 3NF if it is in [[Second Normal Form]] and **no** [[Non-Prime Attribute]] is transitively dependent on **any** [[Candidate Key]].
* **[[Third Normal Form]] (3NF) — Positive Form:** A [[Relation]] `R` is in 3NF if it is in [[Second Normal Form]] and **every** [[Non-Prime Attribute]] is non-transitively dependent on **every** [[Candidate Key]].

```aside
label: Subtle history catch (Codd vs. General 3NF)
Codd's original definition of 3NF checked transitive dependencies only against the single chosen [[Primary Key]]. The modern, GATE-tested definition strengthens that to **every** [[Candidate Key]]—because two [[Candidate Key]]s can expose different hidden dependencies.
```

**Worked Walkthrough:** Look at the student-department table below.

```schema
name: StudentDept
tag: 2NF, fails 3NF
pk: RollNo
cols: RollNo | DeptCode | DeptOffice
101 | CS | Block A-204
102 | CS | Block A-204
103 | EE | Block B-110
```

| Check | Result | Why |
| --- | --- | --- |
| [[Candidate Key]]s | `{RollNo}` | Unique identifier (1 attribute) |
| [[Prime Attribute]]s / [[Non-Prime Attribute]]s | `{RollNo}` / `{DeptCode, DeptOffice}` | Only `RollNo` belongs to a CK |
| [[Second Normal Form]] | Pass | Single-attribute CK has no proper non-empty subset |
| [[Third Normal Form]] | Fail | `RollNo → DeptCode → DeptOffice` (`DeptCode` is non-prime and `DeptCode ↛ RollNo`) |

```figure
id: dbms_6cd_3nf_proof_flow
caption: Figure 1 — Proof that any non-trivial (Not a Superkey) → (Non-Prime) FD causes either a partial dependency (2NF & 3NF) or a transitive dependency (3NF).
```

```summary
Third Normal Form goes one step beyond 2NF by forbidding every non-prime attribute from being transitively dependent on any candidate key.
```

## 2. The One-Line Master Test (and Its Proof)

**Intuition / Analogy:** Checking "partial dependency" and "transitive dependency" separately feels like running two different airport security scanners. Fortunately, both bad patterns share the exact same fingerprint: **someone who does NOT have master-key clearance is dictating a non-key column.** Once you spot that fingerprint, one single check catches both 2NF and 3NF failures at once.

**Formal Rule:** Let `R` be a [[Relation]] with a [[Functional Dependency]] `X → A` (where `A` is a single attribute).

```formula
3NF Master Test (General Definition):
For every non-trivial FD  X → A  (meaning A ∉ X):
   Either  (a) X is a Superkey of R
   OR      (b) A is a Prime Attribute of R

Equivalently, R VIOLATES 3NF iff there exists a non-trivial FD:
   (Not a Superkey)  →  (Non-Prime Attribute)
```

For a multi-attribute right-hand side `X → Y`, break it into single attributes using decomposition: for every `A ∈ Y` with `A ∉ X`, either `X` must be a [[Superkey]] or `A` must be a [[Prime Attribute]]. Note why the **non-trivial** condition (`A ∉ X`) matters: `A → A` always holds trivially for every attribute, prime or non-prime, and is never a violation.

**Formal Proof — Why `(Not a Superkey) → (Non-Prime)` Always Breaks 3NF:**

Suppose `X → A` is a non-trivial [[Functional Dependency]] in `R`, where `X` is **not** a [[Superkey]] and `A` is a [[Non-Prime Attribute]]. Because `X` is not a [[Superkey]], no [[Candidate Key]] is contained inside `X` (if some CK `K ⊆ X`, then `X` would automatically be a [[Superkey]]). Now pick any [[Candidate Key]] `K` of `R`. There are exactly two cases:

```steps
1 | Case 1: X is a proper subset of some CK (X ⊂ K) | Since A is non-prime and X ⊂ K determines A, this is a [[Partial Functional Dependency]]—violating [[Second Normal Form]] and therefore [[Third Normal Form]].
2 | Case 2: X is not a subset of any CK (X ⊄ K for all K) | Pick any CK K. Since K is a superkey, K → X holds. Since X is NOT a superkey, X ↛ K. Combined with X → A (where A ∉ X and A ∉ K because A is non-prime), we get K → X → A: a [[Transitive FD]] of non-prime A on K!
```

*Converse:* Every partial dependency `X → A` (`X ⊂ K`) has a non-superkey LHS (by minimality of `K`), and every transitive dependency `K → X → A` (with `X ↛ K`) has a non-superkey LHS (`X` cannot contain any CK without implying `K`). So the two formulations are mathematically identical.

```aside
label: Watch out.
tone: warn
Slides often say "a non-key attribute cannot determine a non-prime attribute." Strictly, the LHS must be tested for being a **[[Superkey]]**, NOT merely a [[Candidate Key]]! A strict [[Superkey]] (such as `CK ∪ {extra}`) is completely legal on the LHS in 3NF.
```

**Worked Walkthrough — Testing the Proof on Two Non-Trivial Questions:**

1. **Is `Non-Prime A → Non-Prime B` (`A ≠ B`) a problem for 3NF?**
   * **Yes — always!** Because `A` is a [[Non-Prime Attribute]], `{A}` cannot contain any [[Candidate Key]], so `A` is not a [[Superkey]]. With `B` also non-prime (`B ≠ A`), we immediately trigger `(Not a Superkey) → (Non-Prime)`.
   * Equivalently, for any [[Candidate Key]] `K`, we have `K → A`, `A ↛ K`, and `A → B` — a textbook [[Transitive FD]] `K → A → B`.
2. **Is `Non-Prime A → Prime B` a problem for 3NF?**
   * **No — never a 3NF violation!** Here the RHS `B` is a [[Prime Attribute]], so condition (b) of the 3NF master test is satisfied automatically.

```aside
label: Slide wording trap ("Never possible")
When asked *"Is Non-Prime A → Prime B a problem to 3NF?"*, the slide answers *"Never possible."* That means it is **never possible for it to violate 3NF**—NOT that the FD itself cannot exist! Such FDs genuinely exist in 3NF relations (for example, `D → B` in `R(A,B,C,D)` with `A → BCD, BC → AD, D → B`); they only violate [[Boyce-Codd Normal Form]], not 3NF.
```

```summary
Checking one condition—every non-trivial FD X → A has either a superkey LHS or a prime RHS—is mathematically equivalent to banning both partial and transitive dependencies on non-prime attributes.
```

## 3. All Forms of 3NF Violations & The 3NF-Implies-2NF Hierarchy

**Intuition / Analogy:** Picture a [[Superkey]] as a full security badge and a [[Non-Prime Attribute]] as a locked vault. A 3NF breach occurs whenever an *incomplete* badge opens the vault. Depending on who holds that incomplete badge, the lecture classifies three classic shapes—plus one subtle multi-key edge case worth knowing for GATE.

**Formal Rule — Dissecting `(Non-Superkey) → (Non-Prime Attribute)`:**

| # | LHS Shape (not a [[Superkey]]) | RHS | What It Is | Example (assume CK = `AB`, non-prime = `C, D`) |
| --- | --- | --- | --- | --- |
| 1 | `Non-Prime(s)` | Non-prime | [[Transitive FD]] (pure non-key chain) | `C → D` (gives `AB → C → D`) |
| 2 | `Proper subset of a CK` (prime-only) | Non-prime | [[Partial Functional Dependency]] (breaks 2NF & 3NF) | `A → C` |
| 3 | `Prime + Non-Prime` (not containing any CK) | Non-prime | Mixed non-superkey (2NF ok, breaks 3NF) | `AC → D` (gives `AB → AC → D`) |
| 4 | `Primes from different CKs` (not a SK) | Non-prime | Cross-CK prime mix (not a subset of one CK!) | CKs `AB, CD`; non-prime `E`; FD `AC → E` |

Notice Case 4 is a favorite exam edge case: `{A, C}` consists solely of [[Prime Attribute]]s, yet it is neither a [[Superkey]] nor a proper subset of a single CK. So `AC → E` passes 2NF (no partial dependency on a single CK!) yet **fails 3NF** under the master test!

**Why 3NF Automatically Implies 2NF (`3NF ⊂ 2NF`):**

Every 2NF violation has the shape `(Proper subset of CK) → (Non-Prime)`. By definition of a [[Candidate Key]], it is minimal—so no proper subset of a CK can ever be a [[Superkey]]. Therefore:

```formula
2NF Violations  ⊂  3NF Violations
Contrapositive:  3NF  ⊂  2NF  ⊂  1NF
```

Every relation that satisfies [[Third Normal Form]] is guaranteed to satisfy [[Second Normal Form]] and [[First Normal Form]] (assuming atomic domains). The reverse is false: a relation can pass 2NF while failing 3NF via Case 1, Case 3, or Case 4 above.

```figure
id: dbms_6cd_3nf_violation_venn
caption: Figure 2 — Dual Venn diagrams: 2NF violations ⊂ 3NF violations (left) and valid relations 3NF ⊂ 2NF ⊂ 1NF (right).
```

```figure
id: dbms_6cd_3nf_violation_shapes
caption: Figure 3 — All four non-superkey → non-prime 3NF violation shapes at a glance.
```

**Worked Walkthrough — Checking a Mixed-LHS Violation:**

Consider `R(A, B, C, D)` with `{AB → C, ABD → C, ABC → D, AC → D}`.
1. Essential attributes (never on RHS): `A, B`. `(AB)+ = {A, B, C, D}`, so the sole [[Candidate Key]] is `AB`.
2. [[Prime Attribute]]s = `{A, B}`; [[Non-Prime Attribute]]s = `{C, D}`.
3. Proper subsets of `AB`: `A+ = {A}`, `B+ = {B}` → neither determines `C` or `D`. So `R` is **in 2NF**.
4. Check `AC → D`: `AC` mixes prime `A` and non-prime `C` (Case 3!). `(AC)+ = {A, C, D}` lacks `B`, so `AC` is NOT a [[Superkey]], and `D` is non-prime → **fails 3NF** (also seen via transitive chain `AB → AC → D`).

```summary
Every 2NF violation is automatically a 3NF violation, so 3NF ⊂ 2NF; however, 3NF also blocks non-prime chains, mixed prime-plus-non-prime determinants, and cross-CK prime combinations that are not superkeys.
```

## 4. Transitive Dependencies Allowed in 3NF (and the Three Equivalent Statements)

**Intuition / Analogy:** Does 3NF ban *every* indirect chain `K → X → Y`? No! It only bans indirect chains that land on a **[[Non-Prime Attribute]]**. If the final destination `Y` is a **[[Prime Attribute]]** (part of *some* [[Candidate Key]]), 3NF waves it right through. That's the exact loophole that [[Boyce-Codd Normal Form]] (BCNF) later closes.

**Formal Rule — The Three Equivalent Definitions of 3NF:**

1. `R` is in [[Second Normal Form]], and no [[Non-Prime Attribute]] `y` is transitively dependent on any [[Candidate Key]].
2. No [[Non-Prime Attribute]] `y` is non-trivially dependent on any attribute set `X` that is not a [[Superkey]].
3. For every non-trivial [[Functional Dependency]] `X → y` (single attribute `y`), either `y` is a [[Prime Attribute]] or `X` is a [[Superkey]].

This yields the classic textbook property **P5**: *Every [[Non-Prime Attribute]] of `R` is both fully functionally dependent and non-transitively dependent on every [[Candidate Key]] of `R`.*

| Question (Assuming `R` Is in 3NF) | Answer | Why |
| --- | --- | --- |
| Can a [[Non-Prime Attribute]] be transitively determined by a CK? | **False** | Directly forbidden by Definition 1. |
| Can a [[Prime Attribute]] be transitively determined by a CK? | **True** | Condition (b) allows any prime attribute on the RHS. |
| Can a [[Non-Prime Attribute]] be determined by another distinct [[Non-Prime Attribute]]? | **False** | A non-prime attribute is never a superkey, triggering a 3NF violation. |
| If *all* attributes are prime, is `R` guaranteed to be in 3NF? | **True** | Zero non-prime attributes means zero violations are possible! |

**Worked Walkthrough — A Genuine Transitive FD Inside a 3NF Relation:**

Consider `R(A, B, C, D)` with FDs `{A → BCD, BC → AD, D → B}`.
1. Check [[Candidate Key]]s: `A+ = {A, B, C, D}` and `(BC)+ = {A, B, C, D}`. No single attribute other than `A` covers `A`, and `(BD)+ = {B, D}`, `(CD)+ = {B, C, D}` both miss `A`. So CKs = `{A, BC}`.
2. [[Prime Attribute]]s = `{A, B, C}`; [[Non-Prime Attribute]]s = `{D}`.
3. Test every FD against the master test:
   * `A → BCD`: `A` is a [[Superkey]] → Pass.
   * `BC → AD`: `BC` is a [[Superkey]] → Pass.
   * `D → B`: `D` is NOT a [[Superkey]] (`D+ = {D, B}`), **but `B` IS a [[Prime Attribute]]** → Pass!
4. Therefore `R` **IS in 3NF**.
5. Now spot the **non-trivial [[Transitive FD]]**: `A → D` holds, `D ↛ A`, and `D → B` holds (`B ∉ A`, `B ∉ D`). So `A → D → B` transitively determines **prime attribute `B`** from candidate key `A` — completely legal in 3NF!

```aside
label: Precision check on the lecture's quick example
To show a transitive FD inside 3NF, one slide sketches `AB → C → A` with CK `AB`. Strictly speaking, since `A ∈ AB`, `AB → A` is trivial; the relation `R(A,B,C,D)` with `{A → BCD, BC → AD, D → B}` (yielding `A → D → B`, with `B ∉ A`) is a cleaner strictly non-trivial proof—as is `R(A,B,C,D)` with `{AB → C, C → D, D → B}` (all attributes prime, giving `AB → C → D`).
```

```summary
3NF blocks transitive dependencies only when the target is non-prime; if every attribute is prime—or if the target of a non-superkey FD is prime—the relation still passes 3NF.
```

## 5. Step-by-Step 3NF Exam Workflow & Worked Relations

**Intuition / Analogy:** Solving a 3NF question under time pressure is like assembling IKEA furniture: always follow the exact sequence—find the keys first, color the attributes prime vs. non-prime, and *only then* inspect the arrow rules. Skipping straight to staring at FDs causes missed candidate keys and false alarms.

```steps
1 | Find all Candidate Keys | Identify [[Essential Attribute]]s (never on any RHS), compute [[Attribute Closure]]s starting from essential sets, and expand minimally until every CK is found.
2 | Label Prime vs. Non-Prime | Take the union of all CKs as Prime attributes. Every remaining attribute is Non-Prime. Shortcut: if Non-Prime = ∅, stop immediately—R is ALWAYS in 3NF!
3 | Scan every non-trivial FD X → A | Pass if X contains any CK (Superkey) OR if A is Prime. Fail immediately if X contains no CK AND A is Non-Prime. (To also classify 2NF, check if any proper subset of a CK reaches a Non-Prime attribute via closure.)
```

**Worked Walkthrough 1 — The Quick Shortcut vs. Subtle 2NF Checks:**

Test `R(A, B, C, D)` with `{ACD → B, AC → D, D → C, AC → B}`:
* **Step 1:** Essential = `{A}`. `A+ = {A}`. `(AC)+ = {A, C, D, B}` (CK). `(AD)+ = {A, D, C, B}` (CK). `(AB)+ = {A, B}` (no). So CKs = `{AC, AD}`.
* **Step 2:** Prime = `{A, C, D}`; Non-prime = `{B}`.
* **Step 3:**
  * `ACD → B`: `ACD` contains CK `AC` (Superkey) → Pass.
  * `AC → D`: `AC` is a CK → Pass.
  * `D → C`: `C` is Prime → Pass.
  * `AC → B`: `AC` is a CK → Pass.
* Verdict: **In 3NF** (also check 2NF closures: `A+ = {A}`, `C+ = {C}`, `D+ = {D, C}` — none reach `B`).

**Worked Walkthrough 2 — Hidden Derived Partial Dependency:**

Test `R(A, B, C, D)` with `{ABD → C, A → B, AB → C, B → A}`:
* **Step 1:** Essential = `{D}`. `(AD)+ = {A, B, D, C}` (CK). `(BD)+ = {B, A, D, C}` (CK). So CKs = `{AD, BD}`.
* **Step 2:** Prime = `{A, B, D}`; Non-prime = `{C}`.
* **Step 3:** `AB → C` fails 3NF immediately because `(AB)+ = {A, B, C}` misses `D` (not a [[Superkey]]) and `C` is non-prime.
* **Crucial 2NF check:** Even though neither `A → C` nor `B → C` is listed explicitly, compute `A+`: `A → B` gives `{A, B}`, then `AB → C` fires, giving **`A+ = {A, B, C}`**! Similarly `B+ = {A, B, C}`! So `A → C` and `B → C` are *derived* partial dependencies — `R` fails **both 2NF and 3NF**.

```figure
id: dbms_5c_ck_workflow
caption: Figure 4 — Standard candidate-key discovery workflow executed in Step 1 before labeling prime vs. non-prime attributes.
```

```summary
Never eyeball only the explicitly written FDs for 2NF; always compute attribute closures of proper subsets, and check non-trivial FDs against the exact CK set for 3NF.
```

## 6. Two Classic Schema-Diagram Homework Exercises

**Worked Walkthrough — Exercise A: `R(C1, C2, C3, C4, C5)`**

From the dependency diagram, the arrows are: `{C1, C3} → {C2, C4, C5}` (top bar), `C1 → C2` (bottom-left), and `C4 → C5` (bottom-right).

| Check | Result | Detail |
| --- | --- | --- |
| [[Candidate Key]]s | `{C1, C3}` | `C1, C3` are essential; `(C1, C3)+ = {C1, C2, C3, C4, C5}` |
| Prime / Non-Prime | `{C1, C3}` / `{C2, C4, C5}` | `C2, C4, C5` appear only on RHS |
| `C1 → C2` | Fails 2NF & 3NF | `C1 ⊂ {C1, C3}` (proper subset, non-superkey) → non-prime `C2` |
| `C4 → C5` | Fails 3NF | `C4` is non-prime (non-superkey) → non-prime `C5`; transitive `{C1, C3} → C4 → C5` |
| Normal Form | **1NF only** (neither 2NF nor 3NF) | Assuming atomic domains |

```figure
id: dbms_6b_c1c5_diagram
caption: Figure 5 — Dependency structure for the five-attribute R(C1, C2, C3, C4, C5) schema exhibiting both partial (C1 → C2) and transitive (C4 → C5) dependencies.
```

*Clean 3NF fix:* Decompose into `R1(C1, C2)`, `R2(C4, C5)`, and `R3(C1, C3, C4)`. All three are in 3NF (in fact BCNF), lossless, and dependency-preserving.

**Worked Walkthrough — Exercise B: `R(A, B, C, D, E)`**

From the dependency diagram, there are **three** arrows: **`AB → D`** (top bar), **`C → B`** (bottom inner), and **`E → A`** (bottom outer).

| Check | Result | Detail |
| --- | --- | --- |
| [[Candidate Key]]s | `{C, E}` | `C, E` never appear on RHS (`D` IS on RHS of `AB → D`!); `(CE)+ = {A, B, C, D, E}` via `C→B`, `E→A`, then `AB→D` |
| Prime / Non-Prime | `{C, E}` / `{A, B, D}` | `A, B, D` are non-prime |
| `C → B` | Fails 2NF & 3NF | `C ⊂ CE` (partial dependency on non-prime `B`) |
| `E → A` | Fails 2NF & 3NF | `E ⊂ CE` (partial dependency on non-prime `A`) |
| `AB → D` | Fails 3NF | `AB` is non-prime (not a superkey) → non-prime `D`; transitive `CE → AB → D` |
| Normal Form | **1NF only** (neither 2NF nor 3NF) | Assuming atomic domains |

```aside
label: Watch out for thin top-bar arrows!
tone: warn
Because `AB → D` sits above the attribute boxes, missing it tricks you into treating `D` as an essential attribute and getting the wrong CK `{C, D, E}` instead of **`{C, E}`** — always trace both top and bottom edges!
```

```figure
id: dbms_6cd_hw_abcde
caption: Figure 6 — Full HW 2 schema diagram for R(A, B, C, D, E) showing the top bar AB → D and bottom arrows C → B and E → A (unique CK = {C, E}).
```

*Clean 3NF fix:* Decompose into `R1(C, B)`, `R2(E, A)`, `R3(A, B, D)`, and `R4(C, E)` — all in 3NF/BCNF, lossless, and dependency-preserving.

```summary
Schema-arrow homework problems yield instantly to the same 3-step pipeline: trace every top and bottom arrow first, find the CK from essential attributes, label prime attributes, and test every arrow.
```
