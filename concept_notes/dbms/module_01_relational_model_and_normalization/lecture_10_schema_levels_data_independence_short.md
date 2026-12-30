# L10 · Three Levels of Schema & Data Independence (Short Note)

One-page revision sheet for three-schema abstraction, intension vs extension, and PDI vs LDI exam traps.

- **Intension vs Extension:** Schema = **intension** (types/blueprint, time-invariant, rarely changes); Data/Instance = **extension** (live [[Tuple|tuples]], changes continuously).
- **DBMS Two Core Benefits:** (1) **Data independence** (shield apps from storage/structure changes) and (2) **Access control** (restrict user visibility, e.g., Telegram roles / hide `Faculty.sal`).
- **Synonyms (Exam Lock):** **External = View Schema** (how data is used) · **Conceptual = Logical Schema** (what data is stored) · **Physical = Internal Schema** (how data is stored on disk).
- **Cardinality per DB:** **Exactly 1** Physical Schema · **Exactly 1** Conceptual Schema · **0, 1, or many** External Schemas.
- **Conceptual Schema Rules:** Describes all stored base [[Relation|relations]] as **unordered sets** (row order irrelevant); excludes file layout & indexes; most apps run on CS.
- **Physical Schema Rules:** Controls file organization (sorted vs unsorted heap), disk layout, and auxiliary **indexes** (e.g., B⁺-tree on `Salary`, `(key | PTR)` lookup) purely for performance.
- **External Schema Rules:** **Virtual / unstored** tables derived from CS by **application programs** (`CREATE VIEW`). Store `DOB` (derive `Age`); keep `Courseinfo` as a view to prevent redundancy & [[Update Anomaly|update anomalies]].
- **Upward-Shielding Direction:** **PDI:** `PS changes ⇏ CS/App changes` (almost perfect; **performance** may still shift). **LDI:** `CS changes ⇏ ES/App changes` (e.g., `Faculty` → `Faculty_public` + `Faculty_private`). Never reverse arrows!
- **GATE CSE 1994 Trap:** **LDI is MORE difficult to achieve than PDI** (perfect LDI impossible) because ES is derived (not stored) from CS by application programs, whereas PS changes stay inside the DBMS.
