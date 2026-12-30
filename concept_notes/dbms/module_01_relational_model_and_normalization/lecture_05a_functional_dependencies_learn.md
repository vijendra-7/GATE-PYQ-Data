## 1. What Is a Functional Dependency? (Plain-English First)

Suppose a friend tells you an Indian city district: **"Jaipur."** Can you name its state with 100% certainty? **Yes — Rajasthan!** We write that rule as **`District → State`** (*"District determines State"*).

Now flip it: if I tell you **"Rajasthan,"** can you guess one unique district? **No!** It could be Jaipur, Jodhpur, Udaipur, or Ajmer — so **`State ↛ District`**. That simple one-way guarantee is a **[[Functional Dependency]] (FD)** on a [[Relation]].

**See it in a real Bank table:**

| Row | `IFSC Code` | `Bank Name` |
| :---: | :---: | :---: |
| **`t₁`** | `SBIN0012` | **`SBI`** |
| **`t₂`** | `SBIN0034` | **`SBI`** |
| `t₃` | `HDFC0009` | `HDFC` |

- Check **`IFSC → Bank`**: No two rows share the same `IFSC` with different bank names → **HOLDS ✓**.
- Check **`Bank → IFSC`**: Look at **`t₁` and `t₂`** — **same Bank (`SBI`)**, yet **different IFSC (`SBIN0012 ≠ SBIN0034`)** → **VIOLATED ✗**!

**Now read the formal definition:**

```formula
X → Y  ⇔  ∀ t₁, t₂ ∈ r(R):  t₁[X] = t₂[X]  ⇒  t₁[Y] = t₂[Y]
```

Read it out loud: *"Whenever two rows `t₁` and `t₂` agree on column(s) `X`, they **must** also agree on column(s) `Y`."* (Reverse arrow `Y ← X` means the exact same thing!)

```figure
id: fd_tuple_agreement
caption: Ullman Fig. 3.1 — Agreeing on X forces two tuples to agree on Y.
```

| Real-World Pair | Direction | Why |
| :--- | :--- | :--- |
| `District, State` | `District → State` only | One state has many districts |
| `IFSC, Bank` | `IFSC → Bank` only | One bank has many branches |
| `Name, Marks` | **Neither** | Two `John`s can score `30` & `20`; two students can both score `20` |
| `Aadhar, PAN` | **Both (`↔`)** | True 1-to-1 bijection |

```summary
Spotting a violation takes just 2 rows: find identical X with different Y (b ≠ c)!
```

## 2. The #1 Exam Trap: Schema vs. Instance

Imagine **Quiz 30** in a school happened to have two students named `"a"` who **both** scored `30`. On that *single table snapshot*, `name → marks` looks true! Then **Quiz 31** happens, and a new student named `"a"` scores `50` — suddenly `name → marks` breaks!

That reveals the **asymmetry rule** of Functional Dependencies:
- **FDs live on the schema** (must hold in **every** legal instance — past, present, and future).
- **From a single table instance:**
  - If you **see a violation** → `X → Y` **definitely does NOT hold** on schema `R`!
  - If you **see NO violation** → you **cannot say** (it *may or may not* hold on schema `R`).

**Worked walkthrough — Exercise 1 (Part 1) on `R(A, B, C)`:**

| Row | `A` | `B` | `C` |
| :---: | :---: | :---: | :---: |
| 1 | `0` | `2` | `4` |
| 2 | `0` | `3` | `4` |
| 3 | `1` | `3` | `5` |
| 4 | `0` | `2` | `4` |

- Test **`A → B`:** Rows 1 & 2 share `A = 0` but have `B = 2 ≠ 3` → **Instance ✗, Schema ✗**.
- Test **`A → C`:** `A = 0` always gives `4`; `A = 1` always gives `5` → **Instance ✓, Schema `? (cannot say)`**.
- Same check gives: `B → A` (✗, ✗), `B → C` (✗, ✗), `C → A` (✓, `?`), `C → B` (✗, ✗).

```quiz
q: In Apply(SSN, cName, state, date, major), what does SSN, cName → date enforce?
a | A student can only apply to one college. | Nothing restricts distinct cName values per SSN.
b | A student can apply to each college only once. | A student can apply to multiple majors at the same college (e.g., CS, AI, CDS on 4 April).
c | A student must apply to all colleges on the same date. | Different colleges (e.g., IITB vs IISc) can have different dates.
*d | Every application from a student to a specific college must be on the same date. | Correct! Same (SSN, cName) forces identical date, while different majors/colleges remain allowed.
explain:
- Read composite LHS together: (SSN, cName) means "one specific student applying to one specific college."
- If Mohit applies to IITB for CS, AI, and CDS, all 3 rows share (Mohit, IITB) ⇒ all 3 must share the same date (e.g., 4 April).
- Applying to IISc changes cName, so Mohit can apply to IISc on a completely different date (10 April)!
trap: A composite FD restricts the DETERMINED column (date), NOT the number of rows sharing (SSN, cName).
```

```summary
Never claim "X → Y holds on schema R" just because one snapshot table has no violations!
```

## 3. Composite FDs & Co-Existence Check

When two or more columns work together, we omit set braces: `{A, B} → {C}` is written **`AB → C`**, and order inside a set never matters (`AB = BA`).

**Convention:** Single uppercase letters (`A, B, C`) denote single [[Attribute]]s; `X, Y, Z` denote *sets* of attributes.

**Worked walkthrough — Can these 3 course rows co-exist?**
Given schema rules `cid → title` and `title → dept`:

| `cid` | `title` | `year` | `dept` |
| :---: | :---: | :---: | :---: |
| `c1` | `database` | `2010` | `cs` |
| `c1` | `database` | `2011` | `cs` |
| `c2` | `database` | `2012` | **`ee`** |

- Check `cid → title`: `c1 → database`, `c2 → database` (OK).
- Check **`title → dept`**: Row 1 has `(database, cs)` while Row 3 has `(database, ee)` — **same `title`, different `dept` → VIOLATED!** So these rows **cannot co-exist**.

**Composite check on Exercise 1 (`(0,2,4), (0,3,4), (1,3,5), (0,2,4)`):**
- `AB → C`: `(0,2)→4, (0,3)→4, (1,3)→5` → **✓** (on instance).
- `AC → B`: `(0,4)` gives `B = 2` (row 1) AND `B = 3` (row 2) → **✗**.
- `BC → A`: `(2,4)→0, (3,4)→0, (3,5)→1` → **✓** (on instance).

```summary
To test a composite FD like AC → B, glue columns A and C together as a pair and hunt for identical pairs with different B!
```

## 4. Trivial, Non-Trivial & Completely Non-Trivial FDs

Think of an FD `X → Y` as answering: *"Does `Y` tell me something **new** beyond what I already know in `X`?"*
- **[[Trivial FD]] (`Y ⊆ X`):** Tells you *nothing* new (e.g., *"If you know RollNo and Name, then you know Name"* → `AB → A`). Always true on every table!
- **[[Non-Trivial FD]] (`Y ⊈ X`):** Contains at least one brand-new column on the RHS (allows partial overlap, like `AB → AC`).
- **[[Completely Non-Trivial FD]] (`X ∩ Y = ∅`):** LHS and RHS share **zero** columns (e.g., `title year → length`).

```figure
id: fd_type_partition
caption: Partition of all FDs into Trivial, Non-Trivial with overlap, and Completely Non-Trivial.
```

| Example on `R(A,B,C,D)` | Classification | Why |
| :--- | :--- | :--- |
| `A → A`, `AB → A`, `ABCD → AB` | **Trivial** | Every RHS attribute is already on LHS |
| `AB → AC`, `A → AB` | **Non-Trivial** *(overlap)* | Has new attr (`C`/`B`), yet shares `A` |
| `A → B`, `A → BC`, `AB → CD` | **Completely Non-Trivial** | Zero overlap (`X ∩ Y = ∅`) |

```aside
label: Myth bust!
tone: warn
You may hear websites say "Semi-Trivial FD" for overlapping FDs like AB → AC. That is NOT a real term in standard DBMS textbooks (Ullman, Korth, Navathe)!
```

```summary
In normalization and key finding, drop Trivial FDs — they carry zero constraint information.
```

## 5. Reading Diagrammatic FD Notation

Textbook schemas (Elmasri & Navathe Fig. 14.3) draw FDs directly on top of a row of attribute boxes using one simple visual rule:
- **Plain vertical stem (no arrowhead)** → attribute is on the **LHS**.
- **Arrowed vertical stem** → attribute is on the **RHS**.

```figure
id: fd_diagram_emp
caption: Diagrammatic FD notation for EMP_PROJ (underlined Ssn and Pnumber form the composite PK).
```

**Worked walkthrough — How to read `EMP_PROJ` above:**
1. **Top bar (`FD1`):** Plain stems start at `Ssn` and `Pnumber`; one arrow lands in `Hours` → **`Ssn, Pnumber → Hours`**.
2. **Middle bar (`FD2`):** Plain stem at `Ssn`; arrow lands in `Ename` → **`Ssn → Ename`**.
3. **Bottom bar (`FD3`):** Plain stem at `Pnumber`; arrows land in `Pname` and `Plocation` → **`Pnumber → Pname, Plocation`**.

*(Same rule decodes Exercise 2 `R(A..G)` into `AB → CDEFG`, `A → D`, `C → B`, `E → G`!)*

```summary
Group every plain stem attached to the same horizontal bar together as one composite LHS!
```

## 6. GATE 2000 Q2.24 & Cardinality Bounds

Whenever `X → Y` holds, every distinct value of `X` can produce **at most 1** value of `Y`, giving the golden bound **`|Y| ≤ |X|`**.

**Worked mini-example (how bounds chain together):**
Given `AB → C` and `CD → E` with at most **`3`** values each for `A`, `B`, and `D`:
1. At most `3 × 3 = 9` distinct `(A, B)` pairs exist → since `AB → C`, **`|C| ≤ 9`** *(NOT 3!)*.
2. At most `9 × 3 = 27` distinct `(C, D)` pairs exist → since `CD → E`, **`|E| ≤ 27`**.

**Now try GATE CSE 2000 Q2.24 on `R(X, Y, Z)`:** `(1,4,2), (1,5,3), (1,6,3), (3,2,2)`.

```quiz
q: GATE CSE 2000 Q2.24 — Which FDs are satisfied by this instance?
a | XY → Z and Z → Y | Z → Y fails: Z=2 gives Y=4,2 and Z=3 gives Y=5,6.
*b | YZ → X and Y → Z | Correct! All Y values {4,5,6,2} are distinct, so both Y → Z and YZ → X hold.
c | YZ → X and X → Z | X → Z fails: rows 1 & 2 have X=1 with Z=2 ≠ 3.
d | XZ → Y and Y → X | XZ → Y fails: rows 2 & 3 have XZ=(1,3) with Y=5 ≠ 6.
explain:
- Fast trick: scan column Y = {4, 5, 6, 2} — ALL 4 values are unique!
- A unique column determines EVERYTHING else, so Y → Z, Y → X, and YZ → X all hold automatically on this instance!
- Eliminate A (Z=2 gives Y=4,2), C (X=1 gives Z=2,3), and D (XZ=(1,3) gives Y=5,6).
```

```summary
Finished Learn mode for DBMS 5A! Tap Practice → for all standalone drills with full explanations, then lock in the Short Note!
```
