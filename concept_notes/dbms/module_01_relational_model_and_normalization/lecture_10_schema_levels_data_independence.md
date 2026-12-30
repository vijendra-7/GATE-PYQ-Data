## 1. Three-Level Schema Architecture & Synonyms

A database separates its **schema (intension)** — the rarely changing blueprint of names and types — from its **data / instance (extension)** — the live [[Tuple|tuples]] changing continuously. The DBMS uses three abstraction levels to deliver **data independence** and **access control** (analogy: in a Telegram group, Owner, Admins, and Moderator share one group but see different views).

| Level | Exam Synonym | Answers | Stored? | Count per DB |
| :--- | :--- | :--- | :--- | :--- |
| **External Schema (ES)** | View Schema | **How** data is used | **No** (virtual / derived) | **Many** (0, 1, or several) |
| **Conceptual Schema (CS)** | Logical Schema | **What** data is stored | Blueprint of stored [[Relation|relations]] | **Exactly 1** |
| **Physical Schema (PS)** | Internal Schema | **How** data is stored on disk | Storage layout & indexes | **Exactly 1** |

```aside
label: Watch out.
tone: warn
Lock the synonym pairs: Internal = Physical, Conceptual = Logical, External = View. (One slide says "Viewed Schema"; standard textbook name is View Schema.)
```

```figure
id: dbms_arch
caption: Figure 1 — Three-level DBMS abstraction: multiple external views over one conceptual schema and one physical schema.
```

```summary
Every database has exactly 1 Physical Schema, exactly 1 Conceptual Schema, and 0 to many External Schemas layered above them.
```

## 2. Inside Each Schema Level

- **Conceptual (Logical) Schema:** Describes *all* stored base [[Relation|relations]], [[Attribute|attributes]], and [[Domain|domains]] in the [[Relational Model]] — excluding file layout and indexes. A [[Relation]] is a **set**, so row order does not matter (`Student(sid, sname)` with `(10, a), (11, b), (9, a)` is identical in any order). Most application queries (`SELECT sid FROM Stud WHERE sname = 'John'`) run against CS.
  - University DB CS (7 base relations): `Students`, `Faculty`, `Courses`, `Rooms`, `Enrolled`, `Teaches`, `Meets_In`.
- **Physical (Internal) Schema:** Specifies secondary-storage representation for best performance — **file organization** (sorted vs unsorted heap files) and **indexes** (e.g., B⁺-trees, `(key | PTR)` lookup tables).
  - Example: `Students`, `Faculty`, `Courses`, `Rooms`, `Enrolled`, `Teaches`, `Meets_In` stored unsorted, with indexes on `sid`, `fid`, `cid`, `Faculty.sal`, `Rooms.capacity`.
  - Example (`RegularUser`): file sorted on `LastName`, `B⁺-tree on Salary`, index on `CurrentCity` *(slide typo — `CurrentCity` is not in the 7-column `RegularUser` schema; `Hometown` is!)*.
- **External (View) Schema:** Role-specific virtual tables derived from CS by **application programs** (`CREATE VIEW`).
  - **Data privacy:** Hide `Faculty.sal` from students.
  - **Derived / convenient data:** Store `DOB` in CS (`Stud(sid, sname, DOB)`), derive `Age` in ES (`HowOld(sname, Age)`).
  - **Avoid redundancy & [[Update Anomaly]]:** Define `Courseinfo(cid, fname, enrollment)` as a view rather than storing it in CS — otherwise inserting into `Enrolled` without incrementing `enrollment` creates inconsistency.

```quiz
q: In the University database, why is Courseinfo(cid, fname, enrollment) placed in the External Schema rather than stored in the Conceptual Schema?
a | Views automatically run faster than stored tables. | Incorrect — virtual views are computed on demand unless materialized.
*b | Storing it wastes space and risks inconsistency (e.g., inserting into Enrolled without incrementing enrollment). | Correct! Derived data should not be duplicated in CS.
c | Conceptual schemas cannot contain integer attributes. | Incorrect — Students.age, Courses.credits, and Rooms.capacity are all integers.
d | External schemas are stored on faster SSD blocks. | Incorrect — external views are virtual and not stored on disk at all.
explain: Courseinfo can be computed from Teaches, Faculty, and Enrolled in the conceptual schema.
- Storing redundant derived summaries causes wasted space and [[Update Anomaly|update anomalies]] (inconsistency when base tables update without updating the summary).
trap: External views are virtual tables ("an illusion" / window into DB) — never assume they are stored separately on disk.
```

```summary
CS defines unordered stored relations (time-invariant), PS controls disk order and indexes (for speed), and ES defines virtual role-specific views (to enforce privacy and prevent redundancy).
```

## 3. Data Independence (PDI vs LDI)

Data independence always shields the **upper** layer from changes in the **lower** layer:

```formula
ES / App Programs  ◄── LDI (CS changes ⇏ ES/App changes) ──  Conceptual Schema (CS)
Conceptual Schema  ◄── PDI (PS changes ⇏ CS/App changes) ──  Physical Schema (PS)
```

- **Physical Data Independence (PDI):** Ability to change **internal (physical) schema** (sorting, file organization, adding/dropping indexes, disk layout) without changing **CS** or application programs written against CS. Handled mostly by the DBMS itself (**almost perfect**). *Caveat:* **performance** may change even though query results stay identical.
- **Logical Data Independence (LDI):** Ability to change **conceptual (logical) schema** (splitting/merging tables, adding/removing attributes) without changing **ES** or application programs written for ES. DBMS **cannot guarantee perfect LDI**.
  - **Worked example:** Splitting `Faculty(fid, fname, sal)` via [[Decomposition]] into `Faculty_public(fid, fname, office)` and `Faculty_private(fid, sal)` preserves all original data under [[Natural Join|⋈]] on `fid`; `Courseinfo` is redefined over the updated CS (specifically `Faculty_public` suffices for `fname`) so end-user queries return identical answers.

```quiz
q: Which statement correctly describes Physical Data Independence (PDI)?
a | Changes in the conceptual schema do not lead to changes in the physical schema. | Incorrect — reverses the shielding direction!
*b | Changes in the internal (physical) schema do not lead to changes in the conceptual schema. | Correct! Internal = Physical; lower-layer changes are hidden from CS.
c | Changes in the external schema do not lead to changes in the conceptual schema. | Incorrect — ES lies above CS, not below it.
d | Changes in application programs do not lead to changes in query performance. | Incorrect — irrelevant to PDI (and PDI does not guarantee unchanged performance).
explain: PDI protects the conceptual schema (and apps written on CS) when physical storage details change.
- Remember the upward arrow: PS changes ⇏ CS changes.
- Internal schema and physical schema are exact synonyms.
trap: Exams frequently swap "conceptual" and "internal" to test direction. Never pick "CS without changing PS/IS" for PDI.
```

```summary
PDI insulates CS from internal storage changes (performance may shift); LDI insulates ES/view apps from CS schema reorganizations.
```

## 4. PDI vs LDI Comparison & High-Yield Traps

| Property | PDI | LDI |
| :--- | :--- | :--- |
| **Changed → Shielded** | PS (Internal) → CS (Logical) | CS (Logical) → ES (View) / App |
| **Difficulty** | **Easier** ("almost perfect") | **Harder** (cannot be perfect) |
| **Typical changes** | Indexes, B⁺-trees, sorted/unsorted files | Table split/merge, add/drop/rename columns |
| **Why harder / easier?** | Handled internally by DBMS engine | ES is derived (not stored) by app programs |

```quiz
q: [GATE CSE 1994 · Question 3.11] True or False: "Logical data independence is easier to achieve than physical data independence."
a | True | Incorrect — LDI requires adapting derived views and app logic whenever CS changes.
*b | False | Correct! LDI is more difficult to achieve than PDI.
explain: External schemas are virtual (not stored) and derived from the conceptual schema by application programs.
- Changes in CS (e.g., splitting or dropping attributes) very often force changes to views and application code.
- Changes in PS (sorting, indexes) are hidden cleanly by the DBMS without affecting CS.
```

```aside
label: Watch out.
tone: warn
Slide MCQ Errata: On the lecture's Logical Data Independence MCQ, all 4 original options (`a–d`) copied from the PDI question are FALSE (marked ✕). Rewriting `c` ("change CS without changing ES") and `d` ("change CS without changing application programs") yields **two** valid definitions of LDI! Also watch `RegularUser`: `CurrentCity` is referenced in both the Internal index and `HighPayFemales` view even though only `Hometown` exists in the 7-column schema.
```

```summary
Lock three facts for GATE: (1) Internal = Physical, Conceptual = Logical, External = View; (2) Shielding runs strictly upward (PS ⇏ CS ⇏ ES); (3) LDI is strictly harder to achieve than PDI.
```
