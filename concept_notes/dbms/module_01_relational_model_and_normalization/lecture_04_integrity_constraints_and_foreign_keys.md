## 1. Integrity Constraints Overview

Integrity Constraints (ICs) are conditions specified on a **database schema ([[DDL]])** by the DBA/designer and enforced by the DBMS **at runtime** on every modification. An instance satisfying *all* ICs is a **legal instance**.

| IC Type | Rule / Edge Case |
| :--- | :--- |
| **[[Domain Constraint]]** | Checks **type + atomicity** in `dom(A)` (`John`, `28.33`, `(29,52)` fail `int`; **`-50` & `500` PASS!**) |
| **`NOT NULL`** | Forbids `[[NULL]]` on mandatory attributes |
| **Key (`UNIQUE`)** | Uniqueness on non-nulls; **allows `NULL`** *(no PK required in SQL)* |
| **[[Entity Integrity]] (EIC)** | **No partial or full `NULL`** in ANY PK attribute (`(NULL, 2)` & `(NULL, NULL)` both fail `PK(A,B)`!) |
| **Primary Key IC** | **`UNIQUE + NOT NULL`** *(at most 1 PK per table)* |

```aside
label: Before Foreign Keys!
All 5 ICs above strictly REJECT violating changes. Only Referential Integrity (Foreign Key) supports compensating actions!
```

```summary
Note on cost: arbitrary cross-table predicates are expensive, so DBMSs enforce ICs checkable with minimal overhead.
```

## 2. Foreign Key Rules, Self-Ref & Cyclic FKs

```figure
id: dbms_composite_fk
caption: Composite FK values must exist together in the SAME tuple of the referenced (parent) table.
```

**Five Core FK Rules** for `R.B → S.D` (`R` = **Child / Referencing**, `S` = **Parent / Referenced**):
1. `D` **must be a [[Candidate Key]]** (usually [[Primary Key]]) of `S`.
2. `B` (FK) **need NOT be unique or a key** of `R` (duplicates allowed, e.g., `Enroll.sid = 100` repeated 3×).
3. **Attribute names may differ** (`B` vs `D`).
4. **`Domain(B) = Domain(D)`** (compatible types).
5. Every **non-NULL** value in `B` must match an existing value in `D` (**FK CAN hold `NULL`!**).

- **Table FK count:** **0 or more** FKs allowed (e.g., `EMPLOYEE` has both `Super_ssn` and `Dno`).
- **[[Self-Referencing]] FKs:** Allowed (`IISc.Advisor → IISc.Sid`; `EMPLOYEE.Super_ssn → Ssn` with CEO having `NULL`).
- **Cyclic FKs:** Allowed (`R.C → S.F` AND `S.E → R.A`). Parent vs Child is defined **per FK's point of view**, never globally!

```summary
Why "Foreign" Key? Because it references a Candidate Key (usually Primary Key) in a foreign (referenced) table.
```

## 3. SQL Syntax, Positional Matching & Composite vs Separate

- **Default PK target:** `FOREIGN KEY (sid) REFERENCES Students` omits column list → defaults to **PK of `Students`**.
- **Non-PK CK target (`UNIQUE`):** **must** list columns: `FOREIGN KEY (B, C) REFERENCES S(D, E)`.
- **Arity mismatch:** `R(B, C)` referencing single `S(D)` is **illegal ("nonsense")**.
- **Positional matching:** `REFERENCES S(D, E)` checks `dom(B)=dom(D), dom(C)=dom(E)`; swapping to `S(E, D)` swaps the domain checks!
- **1 Composite FK vs 2 Separate FKs:**
  - `FOREIGN KEY (B, C) REFERENCES S(D, E)` → pair `(α, β)` must appear in the **same tuple** of `S`.
  - `FOREIGN KEY (B) REFERENCES S(D)` + `FOREIGN KEY (C) REFERENCES S(E)` → `D` and `E` must *each* be a CK/PK, checked independently.
- **Partial-`NULL` composite FK (Ullman `MATCH SIMPLE`):** If *any* attribute of a composite FK is `NULL`, SQL treats it as non-violating (rule triggers only when **all** attributes of the composite FK are non-`NULL`).

```summary
Always check positional column order AND whether a composite FK is declared as one constraint vs two separate FKs!
```

## 4. Actions on Parent vs Child Modifications

| Table | Operation | Can Violate FK? | DBMS Action |
| :--- | :--- | :---: | :--- |
| **Parent (Ref'd)** | `INSERT` | **NEVER** | N/A *(may violate PK IC only!)* |
| **Parent (Ref'd)** | `DELETE` | **Yes** | `NO ACTION` / `CASCADE` / `SET NULL` / `SET DEFAULT` |
| **Parent (Ref'd)** | `UPDATE` key | **Yes** | `NO ACTION` / `CASCADE` / `SET NULL` / `SET DEFAULT` |
| **Child (Ref'ing)** | `INSERT` | **Yes** | **Always REJECT** *(no compensating action!)* |
| **Child (Ref'ing)** | `UPDATE` FK | **Yes** | **Always REJECT** *(no compensating action!)* |
| **Child (Ref'ing)** | `DELETE` | **NEVER** | N/A |

```aside
label: Where are actions declared?
ALWAYS in the Child (Referencing) table! ON DELETE and ON UPDATE are configured independently (default: NO ACTION).
```

```formula
FOREIGN KEY (sid) REFERENCES Students  ON DELETE CASCADE  ON UPDATE NO ACTION
```

```summary
On ON UPDATE CASCADE from T2(8,3) → (10,4) where T1.Q → T2.R, child T1.Q becomes 10 (the referenced column's new value), NOT 4!
```

## 5. GATE 1997 Q6.10, "Will" Trap & UGC NET 2018

`R(a, b, c)` and `S(d, e, f)`, where `d` is FK in `S` referencing PK of `R`. Operations: `I. Insert R · II. Insert S · III. Delete R · IV. Delete S`.

```quiz
q: GATE CSE 1997 Q6.10 — Which operations CAN cause a referential integrity violation?
a | I and IV | Inserting into Parent R (I) and deleting from Child S (IV) can NEVER violate FK integrity!
*b | Both II and III | Correct! Inserting into Child S (II) and deleting from Parent R (III) can violate referential integrity!
c | All of these | Only II and III can violate FK integrity.
d | None of these | That is the answer ONLY under the strict literal wording "WILL cause"!
explain:
- Identify roles: R is Parent (Referenced); S is Child (Referencing, holds FK d).
- I. Insert into R (Parent): NEVER violates FK IC (may violate PK IC only).
- II. Insert into S (Child): CAN violate FK IC if inserted d is non-NULL and missing from R's PK.
- III. Delete from R (Parent): CAN violate FK IC if deleted PK value is still referenced by some row in S.d.
- IV. Delete from S (Child): NEVER violates FK IC.
trap: Watch "CAN" vs "WILL" wording! Under strict literal "WILL definitely cause", answer becomes D (None of these) because II & III may or may not violate (note UGC NET 2018 Q69 uses "will" loosely to mean "can").
```

```summary
Always label Parent (Referenced) vs Child (Referencing) first — UGC NET 2018 swaps R₁ and R₂ roles!
```

## 6. Self-Referencing `ON DELETE CASCADE` (GATE 2005 Q76)

```figure
id: dbms_cascade_tree_2005
caption: GATE CSE 2005 Q76 — Delete (2, 4) and follow C = deleted A values recursively.
```

```quiz
q: When tuple (2, 4) is deleted from T(A PK, C FK→A), which tuples are ADDITIONALLY deleted?
a | (3, 4) and (6, 4) | Trap! Don't follow C = 4 — (3,4) and (6,4) point to A = 4, which was NOT deleted!
b | (5, 2) and (7, 2) | Keep cascading! Deleting (5,2) deletes A = 5, which triggers (9,5)!
*c | (5, 2), (7, 2) and (9, 5) | Correct! A=2 deleted → (5,2) & (7,2) deleted → A=5 deleted → (9,5) deleted. Stop (no C=9 or C=7).
d | (3, 4), (5, 2), (6, 4), (7, 2), (9, 5) | Over-deleted — (3,4), (4,3), (6,4) survive because A=4 and A=3 were never deleted.
explain:
- FK direction is C → A: deleting a tuple removes its A value, cascading to every tuple whose C equals that removed A.
- Round 1: Delete (2, 4) ⇒ removed A = 2. Match C = 2 ⇒ delete (5, 2) and (7, 2).
- Round 2: Removing (5, 2) and (7, 2) removes A = 5 and A = 7. Match C = 5 ⇒ delete (9, 5). Match C = 7 ⇒ none.
- Round 3: Removing (9, 5) removes A = 9. Match C = 9 ⇒ none. Terminate!
- Tuples additionally deleted (excluding (2, 4) itself): (5, 2), (7, 2), (9, 5) — 3 tuples.
trap: Three classic traps: (1) flipping direction A→C (follows C=4), (2) stopping after 1 hop (misses (9,5)), and (3) counting (2,4) itself when asked "additionally".
```

```summary
End of 4. Tap Practice → to drill ALL 18 standalone questions (every IC, T1/T2 action & PYQ), then lock in the Short Note!
```
