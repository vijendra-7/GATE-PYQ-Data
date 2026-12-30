## 1. First Normal Form (1NF) — No Packed Lists!

Think of a spreadsheet cell holding `"CS, Math, AI"` instead of separate atomic values. **[[First Normal Form]] (1NF)** simply says: **every cell must hold one single, indivisible value** (an **[[Atomic Domain]]**).

| Normal Form | Checks |
| :--- | :--- |
| **1NF** | **Domains** *(atomic, indivisible values)* |
| **2NF, 3NF, BCNF** | **Non-trivial, [[Simple FD]]s** *(single-attribute RHS)* |

**Subtle usage check (Korth):** Look at a roll number like **`CS0012`** or **`EE1127`**:
- If you only look up the whole roll number as one ID → **atomic (1NF ✓)**.
- If your queries slice out the first 2 characters (`'CS'`) to find the student's department → **NOT atomic (1NF fails ✗)**!

```summary
In the pure Relational Model, values are atomic by definition — so every pure relation is trivially in 1NF.
```

## 2. Second Normal Form (2NF) — Plain-English Idea

Imagine storing `(StudentID, CourseID, StudentName, Grade)` in one table where **`(StudentID, CourseID)`** is the Candidate Key:
- `Grade` genuinely needs **both** `StudentID` and `CourseID`.
- **`StudentName`** depends on **only `StudentID`** (half the key!) — so every time the same student takes a new course, you repeat their name over and over!

**[[Second Normal Form]] (2NF)** bans that exact mistake: **every [[Non-Prime Attribute]] must depend on the *WHOLE* [[Candidate Key]], never on just a proper subset of it!**

**All 3 equivalent definitions (remember: "key" = Candidate Key!):**
1. In 1NF, and **every** NP attribute is **fully dependent** on **every** CK.
2. In 1NF, and **no** NP attribute is **partially dependent** on **any** CK.
3. In 1NF, and there is **NO** non-trivial simple FD **`(Y ⊂neq CK) → NP`**.

```formula
Step 1: Find ALL CKs → label Prime vs NP   |   Step 2: Any (Y ⊂neq CK) → NP?  YES ⇒ NOT 2NF · NO ⇒ 2NF
```

```aside
label: The #1 misconception!
tone: warn
In R(ABCD): AB → CD, B → C (CK = AB), B → C itself is a FULL FD (|LHS| = 1)! It violates 2NF because B ⊂ AB makes AB → C a PARTIAL FD.
```

```summary
Say it right: "B → C makes AB → C a partial dependency" — never call B → C itself partial!
```

## 3. Watch 2NF Work on Two Classic Diagrams

**Diagram 1 — `Invoice Line` (`CK = (inv_no, line_no)`):**
Notice **`prod_no → prod_desc`** sits completely on the *non-prime* side (`NP → NP`). Neither `inv_no` alone nor `line_no` alone predicts any non-prime column → **IS in 2NF ✓**! *(3NF fixes `NP → NP` later.)*

```figure
id: dbms_6b_invoice_2nf
caption: Invoice Line — CK = (inv_no, line_no); prod_no → prod_desc is NP → NP, so R IS in 2NF!
```

**Diagram 2 — `R(C1..C5)` (`CK = (C1, C3)`):**
Look at the two bottom arrows: **`C1 → C2`** starts at *part of the key* (`C1 ⊂ C1C3`) and hits non-prime `C2` (**violates 2NF ✗!**), whereas `C4 → C5` is just `NP → NP` (allowed in 2NF!).

```figure
id: dbms_6b_c1c5_diagram
caption: Diagram Drill R(C1..C5) — CK = (C1, C3); compare C1 → C2 vs C4 → C5.
```

```quiz
q: In R(C1..C5) above (C1→C2, C4→C5, C1C3→C2C4C5), is R in 2NF?
a | Yes — C1 → C2 is a full FD | C1 → C2 is full, but C1 is a proper subset of CK C1C3 and C2 is non-prime!
b | No — C4 → C5 is a partial dependency | C4 is non-prime (not a subset of CK C1C3) — NP → NP never violates 2NF.
*c | No — C1 → C2 makes CK C1C3 → C2 partial | Correct! CK = C1C3, NP = {C2, C4, C5}; proper subset C1 → C2 violates 2NF.
d | No — both C1 → C2 and C4 → C5 violate 2NF | Only C1 → C2 violates 2NF; C4 → C5 is allowed in 2NF.
explain:
- Step 1: C1 and C3 never appear on RHS ⇒ unique CK = {C1, C3}. NP = {C2, C4, C5}.
- Step 2: C1 ⊂ C1C3 determines non-prime C2 ⇒ NOT in 2NF! (C4 → C5 is NP → NP, legal in 2NF.)
```

```summary
Only proper subsets of a Candidate Key hitting a Non-Prime attribute can break 2NF!
```

## 4. Two 1-Second Shortcuts (C1 & C2) + Prime Partial FDs

Before checking any FD at all, check these **two instant guarantees**:
- **C1:** **Zero non-prime attributes** (`NP = ∅`) ⇒ **automatically 2NF!** *(Nothing non-prime exists to violate!)*
- **C2:** **Zero composite CKs** (every CK has size `1`) ⇒ **automatically 2NF!** *(A 1-attribute key has no non-empty proper subset to break!)*

*(Watch out: the converse is FALSE — `Invoice` has NP attributes AND a composite CK, yet IS in 2NF!)*

**Wait — can a 2NF relation have partial dependencies?**
**YES — when the RHS is a [[Prime Attribute]]!**
- **Example (P69):** `R(ABCD), AB ↔ CD, B → D` → CKs = **`{AB, BC, CD}`**, `NP = ∅` ⇒ **2NF ✓** even though `B → D` makes `AB → D` partial!
- **Example (Codd P90):** `R(A..F), ABC ↔ DE → F, AB → D, E → C` → CKs = **`{ABC, DE, ABE}`**, `NP = {F}`. Prime `C` is partial on `DE`, prime `D` is partial on `ABC` — yet non-prime `F` is *fully* dependent on all 3 CKs ⇒ **2NF ✓**!

```summary
All 4 options in Practice Q1 & Q5 pass instantaneously via C1 (NP = ∅) or C2 (|CK| = 1)!
```

## 5. Watch Out for the 5 Quantifier Traps

Changing even **one word** (`ALL` ↔ `SOME`, `non-prime` ↔ `prime`, `CK` ↔ `superkey`) flips 2NF completely:

| Statement ("`R` is in 2NF iff …") | T / F | Quick Counterexample |
| :--- | :---: | :--- |
| **some** NP fully dep on all CKs | **FALSE** | One bad NP attr still breaks 2NF! |
| **all** NP fully dep on **all** CKs | **TRUE** | Exact 2NF definition |
| **all** NP fully dep on **some** CK | **FALSE** | `AB→CD, BC→AD, A→D` *(D full on BC, partial on AB!)* |
| **all prime** fully dep on all CKs | **FALSE** | Codd P90 *(prime C, D are partial, yet 2NF!)* |
| all NP fully dep on all **superkeys** | **FALSE** | `AB→CD, C→D` *(SK `ABC → D` is partial even in 2NF!)* |

```summary
Only ONE of the five is true: "ALL non-prime attributes are fully dependent on ALL Candidate Keys."
```

## 6. Which Attribute Edges Are Legal? (`NP → P` Is Impossible!)

```figure
id: dbms_6b_attr_type_matrix
caption: Complete 2NF edge chart — notice NP → P is impossible in ANY schema (not just 2NF)!
```

**Why `NP → P` can NEVER exist (plain-English proof):**
1. Suppose a purely non-prime set `A` determined a prime attribute `B` (`A → B`).
2. Since `B` is prime, it belongs to some Candidate Key `XB`.
3. If `A` gives you `B`, then **`XA` can replace `XB`** (`XA → XB → R`) — making **`XA` a superkey**!
4. Any minimal key inside `XA` *cannot* sit purely inside `X` (otherwise `XB` wouldn't have been minimal!). So it **must grab something from `A`** — which makes that attribute **PRIME**, contradicting non-prime! ∎

```quiz
q: Can a relation schema (even unnormalized 1NF) contain a non-trivial FD A → B where A is non-prime and B is prime?
a | Yes, only in 1NF relations | Even in 1NF, XA becomes a superkey forcing A into some CK!
b | Yes, in 2NF relations (allowed like P → P) | NP → NP and P → P are allowed; NP → P is mathematically impossible.
*c | No — IMPOSSIBLE in ANY relation schema | Correct! Proven by contradiction: A would have to belong to some CK!
d | Only if A is part of a composite superkey | Being in a superkey doesn't change the contradiction.
explain:
- B prime ⇒ ∃ CK XB (B ∉ X). A non-prime ⇒ A ∩ XB = ∅.
- Augment A → B with X ⇒ XA → XB → R ⇒ XA is a superkey.
- Any CK K ⊆ XA cannot satisfy K ⊆ X (else K ⊂ XB, breaking minimality of XB) ⇒ K must intersect A ⇒ contradiction!
```

```summary
Finished Learn mode for DBMS 6B! Tap Practice → to solve ALL 22 standalone questions with full explanations!
```
