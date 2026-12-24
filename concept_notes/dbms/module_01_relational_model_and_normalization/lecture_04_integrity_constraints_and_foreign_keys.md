## 1. Integrity Constraints Overview

Defined on the **schema ([[DDL]])** and enforced by the DBMS **at runtime**. An instance satisfying all ICs is a *legal instance*.

| IC Type | Rule / Example |
| :--- | :--- |
| **Domain IC** | Atomic value in `dom(A)` (`28.33` or `29,52` fails `int`) |
| **`NOT NULL`** | Forbids `NULL` on mandatory attributes |
| **Key (`UNIQUE`)** | Uniqueness on non-nulls; **allows `NULL`** |
| **Entity Integrity (EIC)** | **No partial or full `NULL`** in any PK attribute |
| **Primary Key IC** | **`UNIQUE + NOT NULL`** |

```summary
All 5 ICs above strictly reject violating changes; only Foreign Key supports compensating actions.
```

## 2. Foreign Key Rules & Composite FKs

```figure
id: dbms_composite_fk
caption: Composite FK values must exist together in the SAME tuple of the referenced (parent) table.
```

- Target `D` in Parent `S` **must be a CK or PK** (`UNIQUE` or `PRIMARY KEY`).
- FK `B` in Child `R`: need NOT be unique/key, **CAN be `NULL`**, names may differ.
- A table can have **0 or more FKs** — including **self-referencing FKs** (`EMPLOYEE.Super_ssn → Ssn`).

```summary
If S references R AND R references S, which table is referencing vs referenced depends on which FK you examine.
```

## 3. Positional Matching & Composite vs Separate

- `FOREIGN KEY (B, C) REFERENCES S(D, E)` ⇒ `dom(B) = dom(D)`, `dom(C) = dom(E)`.
- `FOREIGN KEY (sid) REFERENCES Students` — omitting columns defaults to the **PK of `Students`**.
- Must list target columns when referencing a non-PK [[Candidate Key]] (`UNIQUE`).
- **1 composite FK** `(B,C) → S(D,E)` checks the pair together; **2 separate FKs** check columns independently.
- Referencing a non-key attribute is **illegal**.

```summary
Always check positional domain order when columns are listed in REFERENCES S(D, E) vs S(E, D).
```

## 4. Actions on Referenced vs Referencing Updates

| Table | Op | Can Violate FK? | Action |
| :--- | :--- | :---: | :--- |
| Parent (Ref'd) | `INSERT` | **NEVER** | N/A *(PK IC only)* |
| Parent (Ref'd) | `DELETE` | **Yes** | `NO ACTION / CASCADE / SET NULL / SET DEFAULT` |
| Parent (Ref'd) | `UPDATE` key | **Yes** | `NO ACTION / CASCADE / SET NULL / SET DEFAULT` |
| Child (Ref'ing) | `INSERT` | **Yes** | **Always REJECT** |
| Child (Ref'ing) | `UPDATE` FK | **Yes** | **Always REJECT** |
| Child (Ref'ing) | `DELETE` | **NEVER** | N/A |

```aside
label: Where declared?
Always in the Child (Referencing) table! ON DELETE and ON UPDATE are configured independently.
```

## 5. GATE 1997 Q6.10 & UGC NET 2018

`R(a, b, c)` and `S(d, e, f)`, where `d` is FK in `S` referencing PK of `R`. Operations: `I. Insert R · II. Insert S · III. Delete R · IV. Delete S`.

```quiz
q: Which operations can cause a referential integrity violation?
a | I and II | Inserting into Parent R can violate PK IC, NEVER FK IC!
*b | Both II and III | Correct! Inserting into Child S (II) and deleting from Parent R (III) can violate referential integrity!
c | III and IV | Deleting from Child S (IV) can NEVER violate FK integrity.
```

```aside
label: "Can" vs "Will" wording trap!
tone: warn
Some reprints print "which WILL cause violation" — under strict literal "will", the answer is D (None of these) because operations may or may not violate!
```

## 6. Self-Referencing ON DELETE CASCADE (GATE 2005 Q76)

```figure
id: dbms_cascade_tree_2005
caption: GATE CSE 2005 Q76 — Delete (2, 4) and follow C = deleted A values recursively.
```

```quiz
q: When tuple (2, 4) is deleted from T, which tuples are ADDITIONALLY deleted?
a | (3, 4) and (6, 4) | Trap! Don't follow C = 4 — (3,4) and (6,4) point to A = 4, which was NOT deleted!
b | (5, 2) and (7, 2) | Keep cascading! Deleting (5,2) deletes A = 5, which triggers (9,5)!
*c | (5, 2), (7, 2) and (9, 5) | Correct! A=2 deleted → (5,2) & (7,2) deleted → A=5 deleted → (9,5) deleted. Stop (no C=9 or C=7).
d | (3, 4), (5, 2), (6, 4), (7, 2), (9, 5) | Over-deleted — (3,4), (4,3), (6,4) survive because A=4 and A=3 were never deleted.
```

```summary
End of 4. Open the Short Note for the complete Integrity Constraints cheat sheet.
```
