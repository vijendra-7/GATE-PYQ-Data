# DBMS — Lecture 1 Short Note (Quick Revision)

---

## GATE Weightage (8–10 marks)
- Basics + Relational Model + Normalization: **2–3**
- Queries (SQL / RA / RC): **2–3**
- Transactions: **2–3**
- Indexing: **0–2** | ER Model: **0–1**
- **Books:** Navathe (Txn/Indexing/Queries/Norm) · Korth (ER/Norm) · Raghu Ramakrishnan (Queries)

---

## Core Definitions
- **Data:** Recorded facts with implicit meaning.
- **Database (DB):** Large collection of interrelated real-world data (entities + relationships).
- **DBMS:** Software package to create, store, manipulate & maintain a DB; **interface** between user and DB.
- **DBS:** `Database + DBMS` *(often used interchangeably with DBMS)*.
- **History:** 1960s Network → 1970s Hierarchical (IBM) → 1980s+ **Relational (E. F. Codd)**.

---

## File System vs. DBMS
| File System Drawbacks | DBMS Advantages |
| :--- | :--- |
| Manual RAM/disk handling | **Data independence** (hides storage details) |
| Custom program per query | **Efficient access** (indexing, optimized I/O) |
| Redundancy & inconsistency | **Integrity & security** (constraints, fine-grained access) |
| Concurrency anomalies & no crash recovery | **Concurrent access & crash recovery** |

---

## Database Design Process
`Requirements Analysis` → `Conceptual Design (ER Model, user-friendly)` → `Logical Design (Relational Model, implementation-friendly)` → `Physical Design / Implementation (Normalization, Indexing, UI, Security)`

---

## Data Models
Rules/conventions describing **data, relationships, semantics, constraints** (hiding storage details).
- **Current:** Relational *(most common)* · ER *(design)* · Object-based · Semi-structured *(XML)*
- **Legacy:** Network *(IDS, IDMS)* · Hierarchical *(IBM IMS)*

---

## Relational Model vs. RDBMS
- **Relational Data Model:** Theoretical rules & terminology for table-based representation (**E. F. Codd**).
- **RDBMS:** Software implementing the Relational Model (*MySQL, Oracle, MS SQL Server, IBM DB2, MS Access*).
