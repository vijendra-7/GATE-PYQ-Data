## 1. Prime vs. Non-Prime Attributes (Why We Label Them First)

Every normal form (2NF, 3NF, BCNF) is really asking one question: ***"Are non-key columns stored cleanly with the right key?"*** So step one is always splitting a [[Relation]]'s columns into two buckets using **ALL [[Candidate Key]]s**:
- **[[Prime Attribute]]:** appears in **at least one** Candidate Key *(part of the ID)*.
- **[[Non-Prime Attribute]]:** appears in **NO** Candidate Key *(ordinary data column)*.

**Worked mini-example:**
- `R(A, B, C)` with `A → B, B → C`: Unique CK is `{A}` → **Prime = `{A}`**, **Non-Prime = `{B, C}`**.
- `R(A, B, C)` with `A → B, B → C, C → A`: Every letter closes to `R`, so CKs are `{A}, {B}, {C}` → **Prime = `{A, B, C}`**, **Non-Prime = `∅`**!

```aside
label: Entity Integrity (Codd).
One CK is arbitrarily chosen as [[Primary Key]]; no row may hold [[NULL]] for any PK attribute. Other columns may hold NULL.
```

```summary
Never label Prime vs Non-Prime until you have found EVERY Candidate Key — missing just one CK breaks the whole 2NF/3NF check!
```

## 2. Cleaning Up FDs Before Normal Forms

To keep normal-form checks simple and trap-free, textbooks always simplify FDs using **3 cleanup rules** (RHS only!):

| Cleanup Rule | Plain-English Meaning | Example |
| :--- | :--- | :--- |
| **Drop [[Trivial FD]] (`β ⊆ α`)** | Tells you nothing new | Ignore `AB → A`, `A → A` |
| **Split RHS** | Break multi-column RHS into 1 column each | `ABC → DE` ⇒ `ABC → D`, `ABC → E` |
| **Remove Overlap (`Z = α ∩ β`)** | Strip columns already sitting on LHS | `AB → BC` ⇒ `AB → C` · `ABC → CDE` ⇒ `ABC → DE` |

```aside
label: Two definitions of Non-Trivial FD!
tone: warn
Def 1 says β ⊄ α; Def 2 says α ∩ β = ∅. For multi-attribute RHS they differ (AB → BD passes Def 1, fails Def 2)! They match ONLY after stripping overlap α ∩ β or when RHS has 1 attribute ([[Simple FD]]).
```

```formula
Normal-Form Convention: Check ONLY Non-Trivial, Single-RHS FDs (α → y)
```

```summary
Remember: left augmentation (α → β ⇒ αZ → β) is valid, while its reverse (αZ → β ⇏ α → β) is strictly FALSE.
```

## 3. Full FD vs. Partial FD (The Parent–Child Intuition)

Imagine a child `A` who depends on two parents `B` and `C`:
- **`BC → A` is a [[Full Functional Dependency]]** if you genuinely need **both** parents together (`B ↛ A` AND `C ↛ A`).
- **`BC → A` is a [[Partial Functional Dependency]]** if just **one** parent alone (`B → A` OR `C → A`) already determines `A` — the other parent is just along for the ride!

```figure
id: dbms_6a_partial_vs_full
caption: Partial FD (some proper subset Y ⊂ X already gives A) vs Full FD (no proper subset suffices).
```

**3-step check for ANY FD `X → A`:**
1. **Is it valid?** Check `A ∈ X⁺` first! *(Example trap: on `CD→E, D→A, A→E`, **`BD → C`** has `(BD)⁺ = {ABDE}` — `C` isn't even reachable, so it's **invalid**, neither full nor partial!)*
2. **Is `|LHS| = 1`?** Automatically **Full FD** *(you can't drop anything from a 1-attribute LHS like `D → E`!)*.
3. **Otherwise:** Test every proper subset `Y ⊂ X`. If any `Y` reaches `A` → **Partial FD**; if none do → **Full FD**!

```quiz
q: R(A,B,C,D,E) with CD → E, D → A, A → E. Classify CD → E and D → E:
a | Both are Partial FDs | Single-attribute LHS D → E cannot drop any attribute, so D → E is Full.
b | CD → E is Full; D → E is Partial | Reversed! D⁺ = {D, A, E} already contains E, so C is redundant in CD → E.
*c | CD → E is Partial; D → E is Full | Correct! CD → E is Partial (D → E holds), and D → E itself is Full (|LHS|=1).
d | CD → E is invalid (CK is BCD) | LHS need NOT be a CK! CD → E holds in F⁺, so it is a valid Partial FD.
explain:
- For CD → E: (CD)⁺ = {ACDE} (valid!). Proper subset D gives D⁺ = {ADE} ∋ E ⇒ Partial FD!
- For D → E: |LHS| = 1 ⇒ no non-empty proper subset exists ⇒ Full FD!
trap: Notice the unique CK of R is BCD — the general definition of Partial FD does NOT require LHS to be a CK!
```

```summary
Validity first, then test proper subsets of LHS. Singleton LHS is ALWAYS a Full FD!
```

## 4. Seeing Partial FDs in Real Schemas (`EMP_PROJ`, `CLASS`, Codd)

Look at a real company project table **`EMP_PROJ(Ssn, Pnumber, Hours, Ename, Pname, Plocation)`** with key **`(Ssn, Pnumber)`**:
- To know **`Hours`**, you need *both* the employee (`Ssn`) **and** the project (`Pnumber`) → **Full FD**!
- To know **`Ename`**, just `Ssn` alone is enough → **`(Ssn, Pnumber) → Ename` is Partial!** *(Same for `Pname`/`Plocation` from `Pnumber` alone.)*

```figure
id: dbms_6a_emp_proj_types
caption: EMP_PROJ — FD1 (Hours) is Full; FD2 & FD3 make CK → Ename/Pname/Plocation Partial.
```

- **Also watch prime RHS (Codd's Schema):** `R(A..F): ABC ↔ DE → F, AB → D, E → C`.
  - **All 3 CKs:** `ABC`, `DE`, and **`ABE`** *(check `(ABE)⁺ = R`!)*.
  - `DE → C` is **Partial** (via `E → C`), even though `C` is **prime**!
  - `ABC → D` is **Partial** (via `AB → D`), even though `D` is **prime**!
- **`CLASS(STUID, COURSE#, STUNAME, FACID, SCHED, ROOM, GRADE)`:** Only `GRADE` is fully dependent on `(STUID, COURSE#)` — the other 4 columns depend on just half the key!

```summary
Tap Practice → after finishing to solve all 15 questions (including Q1–Q14 individually + bonus trap)!
```

## 5. Transitive Functional Dependency (Korth's 5 Rules)

Think of a chain of **3 stepping stones**: `α → β → A`, where `β` is a **one-way bridge** (you can walk `α → β`, **NOT** backwards `β ↛ α`).

```formula
α → A is Transitive  ⇔  ∃ β:  (1) α → β  ·  (2) β ↛ α  ·  (3) β → A  ·  (4) A ∉ α  ·  (5) A ∉ β
```

```figure
id: dbms_6a_transitive_codd
caption: Codd Fig. 4 — β ↛ α is required, A ↛ α is proven automatically, and A → β is optional.
```

**Why can `A → α` NEVER hold?** If `A → α` held, combining `β → A` and `A → α` would give `β → α` — breaking rule (2)! *(Meanwhile, Codd notes `A → β` is optional — neither required nor forbidden.)*

**Worked mini-example · `R(A,B,C,D)` with `A→B, B→C, C→D`:**
Test `A → D` with bridge **`β = {B}`**: (1) `A→B` ✓ · (2) `B⁺={BCD}` misses `A` (`B↛A` ✓) · (3) `B→D` ✓ · (4) `D∉{A}` ✓ · (5) `D∉{B}` ✓ ⇒ **Transitive FD ✓**!

```summary
"Simple attribute" in lecture notes simply means a single (non-composite) attribute — not a set!
```

## 6. Wait — Can an FD Be Both Full & Transitive? (Yes!)

Do **NOT** treat Full, Partial, and Transitive as mutually exclusive buckets! Check each definition independently:

| Schema & FD | Full / Partial | Transitive? | Why / Witness `β` |
| :--- | :---: | :---: | :--- |
| `F={A→C}`: `A → C` | Full | No | Every `β ⊆ A⁺={A,C}` fails a Korth rule |
| `F={A→C}`: `AB → C` | Partial | **Yes** | `β = {A}` (`AB→A`, `A↛AB`, `A→C`) |
| `F={A→B,B→C,C→D}`: `A → D` | **Full** | **Yes** | `|LHS|=1` (Full) + `β = {B}` (Transitive) |
| `F={A→B,A→C}`: `AB → C` | Partial | **No*** | `A → AB` breaks `β ↛ α`! |

```quiz
q: On R(A,B,C,D) with F = {A→B, B→C, C→D}, how is A → D classified?
a | Partial FD only | |LHS|=1 cannot be Partial!
b | Transitive FD only (not Full) | Single-attribute LHS ⇒ Full FD automatically!
*c | BOTH Full FD and Transitive FD | Correct! Full (|LHS|=1) AND Transitive (β = {B} or {C}).
d | Neither Full nor Transitive | It satisfies both definitions!
explain:
- Full vs Partial: LHS = {A} has size 1 ⇒ Full FD.
- Transitive: witness β = {B} (or {C}) satisfies all 5 Korth conditions.
trap: Partial FD on a Candidate Key is always transitive, while on a non-CK superkey (like AB above in {A→B, A→C}) it need NOT be transitive!
```

```summary
Finished Learn mode for DBMS 6A! Tap Practice → to solve ALL 15 standalone questions with full explanations!
```
