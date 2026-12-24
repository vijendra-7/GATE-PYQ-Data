# 3 · SQL: DDL & DML Basic Commands (Short Note)

Key distinctions on one page.

- **RM vs SQL:** RM requires PK & forbids duplicates (set); SQL makes PK optional & allows duplicates (bag).
- **DDL** = schema (`CREATE, DROP, ALTER`) · **DML** = tuples (`INSERT, DELETE, UPDATE` + **Querying**).
- **`numeric(p, d)`:** `p` total digits, `d` after decimal.
- **`ALTER TABLE ADD`:** sets existing rows to `NULL` → `NOT NULL` forbidden!
- **`UNIQUE`** = SQL keyword for CK (allows `NULL`). **`PK`** = `UNIQUE + NOT NULL`.
- **`DROP TABLE R`** removes schema + rows (`INSERT` → Error) vs **`DELETE FROM R`** removes rows only (`INSERT` → Valid).
