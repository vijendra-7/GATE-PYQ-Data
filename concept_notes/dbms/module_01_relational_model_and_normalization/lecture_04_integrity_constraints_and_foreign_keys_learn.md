## 1. Why Do We Need Integrity Constraints?

Think of a **GATE application form**. Before you can submit it, the form checks simple rules: your *age* must be a number, your *name* can't be blank, and no two applicants can share the same *enrollment ID*. In a database, those rules are called **Integrity Constraints (ICs)**.

- **Where are they written?** On the **table schema** using **[[DDL]]** (`CREATE TABLE`).
- **When are they checked?** By the DBMS **at runtime**, every single time you `INSERT`, `UPDATE`, or `DELETE` a row.
- Any table state that obeys *every* rule is called a **legal instance**.

| IC Type | Plain-English Check | Concrete Example |
| :--- | :--- | :--- |
| **[[Domain Constraint]]** | Right data type & **single atomic** value | For `Age INT`: `'John'`, `28.33`, `(29, 52)` fail · **`-50` & `500` PASS!** |
| **`NOT NULL`** | Column cannot stay blank (`[[NULL]]`) | `Sname VARCHAR(20) NOT NULL` rejects empty name |
| **Key (`UNIQUE`)** | No duplicate non-null values | `sid CHAR(4) UNIQUE` *(still permits `NULL`!)* |
| **[[Entity Integrity]] (EIC)** | **No `NULL` anywhere inside PK** | For `PK(A, B)`: `(NULL, 2)` AND `(NULL, NULL)` **both fail** |
| **Primary Key IC** | **`UNIQUE + NOT NULL`** | At most **one** [[Primary Key]] per table |

```aside
label: Subtle Domain IC trap!
tone: warn
Domain checks ONLY type and atomicity — it does not understand real-world sense! So Age = -50 or 500 passes INT unless you explicitly add a range CHECK constraint.
```

```summary
All 5 ICs above strictly REJECT any bad edit. Only Foreign Key (next) supports compensating actions!
```

## 2. What Is a Foreign Key? (Plain-English First)

Suppose a college has two tables: **`Students`** (who exists in the college) and **`Enrolled`** (who registered for which course). You obviously must **never** allow an enrollment row for `sid = 99999` if no such student exists!

That cross-table link is a **[[Foreign Key]] (FK)**. It is called *"foreign"* because it points to a key in a **foreign (other) table**.

```figure
id: dbms_composite_fk
caption: Composite FK values must exist together in the SAME row of the parent table — never split across two rows!
```

- **Parent (Referenced) table:** holds the target **[[Candidate Key]]** or **[[Primary Key]]**.
- **Child (Referencing) table:** holds the **Foreign Key** pointing to the parent.

**Worked mini-example (watch what passes vs fails):**
- `Students(sid PK)`: has rows `100, 101, 102`.
- `Enrolled(sid FK, cid)`:
  - `(100, 'CS101')` → **OK** (`100` exists in `Students`)
  - `(100, 'CS102')` → **OK** *(FK **can repeat!**)*
  - `(NULL, 'CS101')` → **OK** *(FK **can be `NULL`!**)*
  - `(110, 'CS101')` → **FAIL** (`110` missing from `Students`!)

- **Multiple, Self-Ref & Cyclic FKs:** A table can have **0 or more FKs**. It can even reference **itself** ([[Self-Referencing]], like `EMPLOYEE.Super_ssn → EMPLOYEE.Ssn`, where the CEO has `Super_ssn = NULL`) — or form a cycle (`R.C → S.F` and `S.E → R.A`). Parent vs Child is always judged **per FK**, never globally!

```summary
Five golden FK rules: target is CK/PK · FK may duplicate · names may differ · matching domains · non-NULL values must exist in parent.
```

## 3. Writing Foreign Keys in SQL (Watch Out for Order!)

When declaring a Foreign Key in SQL, **column order and grouping matter**:

1. **Omitting target columns:** `FOREIGN KEY (sid) REFERENCES Students` automatically targets the **PK** of `Students`.
2. **Targeting a non-PK CK (`UNIQUE`):** You **must** list the columns explicitly: `FOREIGN KEY (B, C) REFERENCES S(D, E)`.
3. **Arity must match:** A 2-column FK `(B, C)` referencing a 1-column `S(D)` is **illegal**.
4. **Positional domain matching:** `REFERENCES S(D, E)` checks `dom(B)=dom(D)` and `dom(C)=dom(E)`. Swapping to `S(E, D)` swaps the domain checks!

**Worked comparison — 1 Composite FK vs 2 Separate FKs:**
Suppose Parent `S(D, E)` contains only two rows: `(1, 3)` and `(2, 2)`. Now you try inserting `R(B=1, C=2)`:
- **1 Composite FK** `(B, C) → S(D, E)`: looks for `(1, 2)` inside the **same row** of `S` → **NOT found → REJECTED!**
- **2 Separate FKs** `B → S(D)` AND `C → S(E)`: `1 ∈ {1, 2}` ✓ and `2 ∈ {3, 2}` ✓ → **OK** *(requires `D` and `E` to each be a key individually)*.

```aside
label: Partial-NULL composite FK (MATCH SIMPLE).
In SQL, if ANY column of a composite FK is NULL (e.g., (1, NULL)), the row is treated as non-violating — the match check only runs when ALL composite FK columns are non-NULL.
```

```summary
Always check three things on SQL FK declarations: (1) target is CK/PK, (2) positional order matches, (3) 1 composite vs 2 separate FKs.
```

## 4. What Happens When You Modify Parent vs Child?

Think of **Parent = `Students`** and **Child = `Enrolled`**:
- Adding a brand-new student (`Parent INSERT`) breaks no existing enrollment → **safe!**
- Deleting an enrollment (`Child DELETE`) leaves all students intact → **safe!**
- Enrolling a fake student ID (`Child INSERT` / `UPDATE FK`) → **always rejected!**
- Deleting or changing a student who still has enrollments (`Parent DELETE` / `UPDATE key`) → **needs a policy!**

| Table | Operation | Can Violate FK? | DBMS Response |
| :--- | :--- | :---: | :--- |
| **Parent (Ref'd)** | `INSERT` | **Never** | Allowed *(PK check only)* |
| **Parent (Ref'd)** | `DELETE / UPDATE key` | **If referenced** | `NO ACTION` · `CASCADE` · `SET NULL` · `SET DEFAULT` |
| **Child (Ref'ing)** | `INSERT / UPDATE FK` | **If missing** | **Always REJECT** *(no compensating action)* |
| **Child (Ref'ing)** | `DELETE` | **Never** | Allowed |

**Worked walkthrough — watch `T1` and `T2` change!**
Here **`T1.Q` (Child FK)** points to **`T2.R` (Parent PK)**:

| `T1` (Child: `P, Q`) | `T2` (Parent: `R, S`) |
| :---: | :---: |
| `(2, 2)` | `(2, 2)` |
| **`(3, 8)`**, **`(5, 8)`**, **`(9, 8)`** | **`(8, 3)`** ← *referenced by 3 rows!* |
| `(7, 3)` | `(3, 2)` |
| `(6, 9)`, `(8, 5)` | `(9, 7)`, `(5, 7)` |
| — | **`(7, 2)`** ← *unreferenced!* |

- **Delete `T2(7, 2)`:** Is `7` anywhere in **`T1.Q`**? **No!** *(Row `(7, 3)` has `P = 7`, NOT `Q = 7`!)* → **Allowed immediately!**
- **Insert `T2(10, 20)`:** Safe for FK (and `10` is new for PK) → **Allowed!** *(Whereas `T2(7, 3)` fails **PK IC**, NOT FK IC!)*
- **Delete `T2(8, 3)`:** `8` appears **3 times** in `T1.Q` (`(3,8), (5,8), (9,8)`):
  - `NO ACTION` *(default)* → **rejects** the delete.
  - `CASCADE` → **deletes** `(3,8), (5,8), (9,8)` too!
  - `SET NULL` → turns them into `(3, NULL), (5, NULL), (9, NULL)`.
  - `SET DEFAULT` (`15`) → turns them into `(3,15), (5,15), (9,15)` *(real SQL requires `15` to exist in `T2.R`!)*.
- **Update `T2(8, 3) → (10, 4)`** (`ON UPDATE CASCADE`): `T1.Q` tracks **`T2.R`** (NOT `S`), so `T1` rows become **`(3, 10), (5, 10), (9, 10)`** — never `4`!

```aside
label: Where are policies declared?
ALWAYS inside the Child (Referencing) table — because that is where FOREIGN KEY lives. ON DELETE and ON UPDATE are configured independently!
```

```summary
Never check the non-FK column (P=7) — only scan the FK column (T1.Q) when tracing parent deletions or updates!
```

## 5. Solving Exam Questions: GATE 1997 Q6.10 & UGC NET 2018

**Recipe:** Always label **Parent (Referenced)** vs **Child (Referencing)** FIRST before reading the options!
- **GATE 1997 Q6.10:** `R(a,b,c)` = Parent, `S(d,e,f)` = Child (`d → R.PK`).
  - `I. Insert R` (Parent) → safe · `II. Insert S` (Child) → **can violate**
  - `III. Delete R` (Parent) → **can violate** · `IV. Delete S` (Child) → safe

```quiz
q: GATE CSE 1997 Q6.10 — Which operations CAN cause a referential integrity violation?
a | I and IV | Inserting into Parent R (I) and deleting from Child S (IV) can NEVER violate FK integrity!
*b | Both II and III | Correct! Inserting into Child S (II) and deleting from Parent R (III) can violate referential integrity!
c | All of these | Only II and III can violate FK integrity.
d | None of these | That is the answer ONLY under the strict literal wording "WILL cause"!
explain:
- R is Parent (Referenced); S is Child (Referencing, holds FK d).
- Only Child INSERT/UPDATE (II) and Parent DELETE/UPDATE (III) can ever break a Foreign Key.
trap: Watch "CAN" vs "WILL" wording! Under strict literal "WILL definitely cause", answer becomes D (None of these) because II & III succeed whenever the value matches or is unreferenced. Also note UGC NET 2018 Q69 swaps R₁ (Child) and R₂ (Parent)!
```

```summary
Revise mode gives you the compact 6-row table; Learn mode keeps the full intuition + T1/T2 trace!
```

## 6. Tracing Self-Referencing `ON DELETE CASCADE` (GATE 2005 Q76)

In a self-referencing table **`T(A PK, C FK → A)`**, **one table plays both Parent and Child**. Deleting a row removes its **`A` value**, which forces deletion of every row whose **`C` value** matched that deleted `A` — **repeating round by round until nothing new matches!**

```figure
id: dbms_cascade_tree_2005
caption: GATE CSE 2005 Q76 — Delete (2, 4) and follow C = deleted A values recursively.
```

**Watch Round 1:** Delete `(2, 4)` → `A = 2` is gone → scan column `C` for **`2`** → finds `(5, 2)` and `(7, 2)`! *(Notice we did NOT look for `4`!)*

```quiz
q: When tuple (2, 4) is deleted from T(A PK, C FK→A), which tuples are ADDITIONALLY deleted?
a | (3, 4) and (6, 4) | Trap! Don't follow C = 4 — (3,4) and (6,4) point to A = 4, which was NOT deleted!
b | (5, 2) and (7, 2) | Keep cascading! Deleting (5,2) deletes A = 5, which triggers (9,5)!
*c | (5, 2), (7, 2) and (9, 5) | Correct! A=2 deleted → (5,2) & (7,2) deleted → A=5 deleted → (9,5) deleted. Stop (no C=9 or C=7).
d | (3, 4), (5, 2), (6, 4), (7, 2), (9, 5) | Over-deleted — (3,4), (4,3), (6,4) survive because A=4 and A=3 were never deleted.
explain:
- Round 1: Delete (2, 4) ⇒ removed A = 2. Match C = 2 ⇒ delete (5, 2) and (7, 2).
- Round 2: Removing (5, 2) and (7, 2) removes A = 5 and A = 7. Match C = 5 ⇒ delete (9, 5). Match C = 7 ⇒ none.
- Round 3: Removing (9, 5) removes A = 9. Match C = 9 ⇒ none. Terminate!
- Additional tuples deleted (excluding (2, 4) itself): (5, 2), (7, 2), (9, 5) — 3 tuples.
trap: Three classic mistakes: (1) flipping direction A→C (follows C=4), (2) stopping after 1 hop (misses (9,5)), and (3) counting (2,4) itself when asked "additionally".
```

```summary
Finished Learn mode for DBMS 4! Tap Practice → to drill ALL 18 standalone questions, then lock in the Short Note!
```
