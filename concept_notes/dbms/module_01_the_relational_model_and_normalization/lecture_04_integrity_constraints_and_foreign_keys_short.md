# 4 · Integrity Constraints & Foreign Keys (Short Note)

Every rule, matrix & GATE answer on one page.

- **`PK IC = UNIQUE + NOT NULL`**. EIC forbids even *partial* `NULL` in composite PK.
- **FK rules:** target must be CK/PK; FK may duplicate & be `NULL`; composite FK matches **same tuple**.
- **Never violates FK:** Parent `INSERT` · Child `DELETE`.
- **Always rejects:** Child `INSERT` · Child `UPDATE FK`.
- **Policies (declared in Child):** Parent `DELETE/UPDATE` → `NO ACTION, CASCADE, SET NULL, SET DEFAULT`.
- **GATE 1997 Q6.10:** **B (Child INSERT, Parent DELETE)** *(literal "will" → None)*.
- **GATE 2005 Q76:** Delete `(2,4)` cascades to **C: `(5,2), (7,2), (9,5)`**.
