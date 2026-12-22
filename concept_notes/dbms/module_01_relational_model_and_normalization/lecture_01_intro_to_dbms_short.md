# Introduction to DBMS

One-page reference sheet for rapid recall.

```weightage
title: GATE Weightage
total: 8–10 marks
Basics/Norm · Queries · Txns | 2–3 each | 88 | hi
Indexing | 0–2 | 56 | mid
ER Model | 0–1 | 32 | lo
```

### Core Definitions
- **Data:** Recorded facts with implicit meaning.
- **DB:** Interrelated real-world data (entities & relationships).
- **DBMS:** Software managing a DB — interface between users and data.
- **DBS:** `Database + DBMS`
- **History:** `1960s` Network → `1970s` Hierarchical → `1980s+` Relational (Codd).

### File System vs. DBMS

| File System | DBMS |
| :--- | :--- |
| Manual RAM/disk handling | **Data independence** |
| Custom program per query | **Efficient access** |
| Redundancy & inconsistency | **Integrity & security** |
| Concurrency & crash issues | **Concurrency & recovery** |

### Design Process

```steps
01 | Requirements |
02 | Conceptual | ER
03 | Logical | Relational
04 | Physical |
```

### Data Models & RDBMS
- **Current:** Relational · ER · Object-based · Semi-structured (XML)
- **Legacy:** Network (IDS, IDMS) · Hierarchical (IBM IMS)
- **Theory vs Software:** Relational Model (Codd) · RDBMS (MySQL, Oracle, SQL Server, DB2)
- **Books:** Navathe · Korth · Raghu Ramakrishnan
