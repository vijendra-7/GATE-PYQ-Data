# The Relational Model

Core definitions, counting formulas, and key rules on one page.

### Terminology

| Informal | Formal |
| :--- | :--- |
| Table | Relation |
| Row / Record | Tuple |
| Column / Field | Attribute |
| #Columns / #Rows | Degree / Cardinality |

### Formal Relation & Counting
- **E. F. Codd (1970):** Theoretical query languages = RA & RC; commercial = **SQL** (IBM).
- **Atomic values only:** Indivisible cells (no composite or multi-valued sets).
- **Schema vs. Instance:** Outline/domains vs. snapshot of rows.
- **Definition:** `R ⊆ D₁ × D₂ × … × Dₙ` (set of ordered n-tuples).
- **Counting:** Max cardinality = `∏|Dᵢ|` · Total instances = `2^(∏|Dᵢ|)`.
- **Row order:** Ignored · **Duplicates:** Forbidden (*SQL allows bags!*) · **Column order:** Fixed.
- **NULL meanings:** (1) Not applicable, (2) Not known, (3) Absent.

### Keys Cheat Sheet

| Key | Rule | NULL? |
| :--- | :--- | :--- |
| **Superkey (SK)** | Uniquely identifies non-null tuples (all attrs always SK) | Yes |
| **Candidate Key (CK)** | Minimal SK (simple or composite) | Yes |
| **Primary Key (PK)** | Exactly 1 chosen CK · underlined · no attr NULL | **Never** |
| **Alternate Key** | Remaining CKs not chosen as PK | Yes |

**All-NULL tuple?** Never allowed in the Relational Model (because PK cannot be NULL).
