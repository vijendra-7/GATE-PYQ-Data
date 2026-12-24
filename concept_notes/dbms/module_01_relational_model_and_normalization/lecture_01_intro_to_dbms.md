## 1. GATE CSE Overview & Books

Where DBMS marks concentrate and the three textbooks worth consulting for each area.

```weightage
title: GATE CSE Weightage
total: 8–10 marks
Basics, Relational Model & Normalization | 2–3 | 88 | hi
Queries (SQL, Rel. Algebra, Calculus) | 2–3 | 88 | hi
Transactions & Concurrency Control | 2–3 | 88 | hi
Indexing & File Organization | 0–2 | 56 | mid
ER Diagram / Model | 0–1 | 32 | lo
```

### Reference Books

| Book | Topics |
| :--- | :--- |
| **Navathe** | Transactions, Indexing, Queries, Normalization |
| **Korth** | ER Model, Normalization |
| **Raghu Ramakrishnan** | SQL, Relational Algebra, Relational Calculus |

```summary
Roughly three-quarters of DBMS marks come from Normalization, Queries, and Transactions.
```

## 2. Data, Database, DBMS & DBS

Distinguishing the facts stored on disk from the software layer that manages them.

- **Data:** Known facts that can be recorded or stored and have implicit meaning — e.g., `c_name`, `c_passport_no`, `c_city`.
- **Database (DB):** A large (sometimes historical) collection of interrelated data modeling real-world entities and relationships — e.g., a school DB (`Student`, `Teachers`, `Courses`, `Enroll`).
- **DBMS:** General-purpose software package to define, create, store, manipulate, and maintain databases, enabling concurrent access across applications.

```figure
id: dbms_arch
caption: Figure 1 — The DBMS sits between applications and stored data, handling access, integrity, and recovery.
```

```aside
label: Note.
DBS = Database + DBMS. In exams and textbooks, DBS and DBMS are frequently used interchangeably — read whether the question asks about stored data or software.
```

### Evolution of DBMS

| Era | Milestone |
| :--- | :--- |
| `1960s` | Network Model DBMS |
| `1970s` | IBM DBMS — Hierarchical Model |
| `1980s–Now` | **E. F. Codd** — Relational Model (tables) |

```summary
Database is the data. DBMS is the software. DBS combines both.
```

## 3. File Systems vs. DBMS

Consider a 500 GB multi-user enterprise database with concurrent edits and restricted salary fields — raw OS files (NTFS, FAT) quickly break down.

| File System Problem | DBMS Solution |
| :--- | :--- |
| Manual RAM ↔ disk paging | **Data independence** abstracts storage |
| Custom program for every query | **Efficient access** via indexing & query engines |
| Redundancy & stale duplicates | **Integrity constraints** (`salary ≤ 30000`) |
| Concurrent update conflicts (e.g., IRCTC) | **Concurrency control** isolates users |
| No recovery after mid-update crash | **Crash recovery** restores consistent state |
| Coarse OS password/file access | **Fine-grained security** per user role |

```quiz
q: What is a database management system (DBMS)?
a | A collection of data stored on a computer | Just raw stored data — missing the software layer.
b | A collection of related data representing real-world facts | That defines a Database (DB), not the DBMS software.
*c | A software system allowing users to create and maintain a database | Correct. Look for software allowing creation and maintenance.
d | A software system for defining web-portal interfaces over files | DBMS is general-purpose, not limited to web portals.
```

```aside
label: Watch out.
tone: warn
Option b is the textbook definition of a Database, not a DBMS.
```

```summary
A DBMS centralizes memory management, querying, integrity, concurrency, recovery, and security.
```

## 4. Database Design Process

How a real-world problem progresses from plain language requirements down to physical disk structures.

```figure
id: dbms_design_flow
caption: Figure 2 — Stage 03 (Logical Design) is the focus of the rest of Module 1.
```

### Alternate 4-Stage View

| Stage | Activities |
| :--- | :--- |
| **Analysis** | Case study & requirements gathering |
| **Specification** | Extended Entity-Relationship (EER) Model |
| **Design** | EER → Relations · Algebra, Calculus, SQL |
| **Implementation** | Normalization, UI, Efficiency & Indexing |

```aside
label: Distinction.
ER Model targets humans (Conceptual Design). Relational Model targets implementation (Logical Design).
```

```summary
Always top-down — Requirements → ER → Relational → Physical storage.
```

## 5. Data Models

A set of rules and conventions describing data, relationships, semantics, and constraints — hiding low-level storage details.

```aside
label: Analogy.
Like Regular Expressions, Regular Grammars, and Finite Automata model regular languages in TOC (or a map models Earth), data models let us reason about reality at lower cost.
```

### Taxonomy

| Model | Role / Examples |
| :--- | :--- |
| **Relational** | Most common today — DB2, Oracle, Informix, Sybase, MS Access, Teradata |
| **Entity-Relationship** | Conceptual database design |
| **Object-Based** | OO / OR — IBM, ObjectStore, Oracle, Versant |
| **Semi-Structured** | Self-describing tags — XML |
| Network *(legacy)* | IDS, IDMS |
| Hierarchical *(legacy)* | IBM IMS DBMS |

```summary
Every data model covers four things: data, relationships, semantics, and constraints.
```

## 6. Relational Data Model & RDBMS

Conceptual entities map directly into tables. Underlined [[Attribute|attributes]] denote [[Primary Key|Primary Keys]].

```schema
name: Student
tag: entity
pk: SSN
cols: SSN | Name | Category
123-45-6789 | Charles | undergrad
234-56-7890 | Dan | grad
```

```schema
name: Course
tag: entity
pk: CID
cols: CID | Name | Quarter
CSE444 | Databases | fall
CSE541 | Operating systems | winter
```

```schema
name: Takes
tag: relationship · composite PK
pk: SSN, CID
cols: SSN | CID
123-45-6789 | CSE444
234-56-7890 | CSE142
```

### Theory vs. Software

| Concept | Meaning |
| :--- | :--- |
| **Relational Data Model** | The theoretical rules, conventions, and terminology for table-based representation (introduced by **E. F. Codd**). |
| **RDBMS** | The actual software implementing it — MySQL, Oracle, MS SQL Server, IBM DB2, MS Access. |

```summary
End of Lecture 1. Open the Short Note for a single-page quick revision sheet.
```
