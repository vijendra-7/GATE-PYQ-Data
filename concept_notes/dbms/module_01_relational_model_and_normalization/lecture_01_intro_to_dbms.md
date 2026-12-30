## 1. GATE CSE Overview & Books

Where DBMS marks concentrate, the recommended teaching sequence, and the three textbooks worth consulting.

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

| Book | Rating | Topics |
| :--- | :---: | :--- |
| **Navathe** | `★★★★` | Transactions, Indexing, Queries, Normalization |
| **Raghu Ramakrishnan** | `★★★★` | SQL, Relational Algebra, Relational Calculus |
| **Korth** | `★★★` | ER Model, Normalization |

```summary
Roughly three-quarters of DBMS marks come from Basics/Normalization, Queries, and Transactions — ER Model and Indexing carry lighter weight.
```

## 2. Data, Database, DBMS & DBS

Distinguishing the facts stored on disk from the software layer that manages them.

- **Data:** Known facts that can be recorded or stored and have implicit meaning — e.g., `c_name`, `c_passport_no`, `c_city`.
- **Database (DB):** A collection of interrelated data modeling real-world entities and relationships (of *any* size — from phone contacts to a school DB with `Student`, `Staff`, `Teachers`, `Courses`, and `Enroll`, or multi-TB warehouses).
- **DBMS:** General-purpose software package acting as the **interface between users and the database** to define, create, store, manipulate, query, back up/restore, and maintain databases concurrently.

```figure
id: dbms_arch
caption: Figure 1 — The DBMS sits between applications and stored data, handling access, integrity, concurrency, and recovery.
```

```aside
label: Note.
DBS = Database + DBMS. In exams and textbooks, DBS and DBMS are frequently used interchangeably. Also note that these opening definitions are intuitive rather than strictly formal — focus on the distinction between **stored data** (DB) and **software** (DBMS).
```

### Why Manage Data at All?

Without management tools, growing data causes the **data explosion paradox**: storage and maintenance costs outweigh the value extracted from the data. Everyday databases span banking, airline/hotel reservations, library catalogs, online purchases, and supermarket inventory updates.

### Evolution of DBMS

| Era | Milestone |
| :--- | :--- |
| `1960s` | Network Model DBMS |
| `1970s` | IBM DBMS — Hierarchical Model |
| `1980s–Now` | **E. F. Codd** — [[Relational Model]] (tables — simple & natural, like a shopkeeper's paper register) |

```summary
Database is the data. DBMS is the software interface. DBS combines both.
```

## 3. File Systems vs. DBMS

Consider a 500 GB multi-user enterprise database on raw OS files (NTFS, FAT, disk, or tape) with concurrent edits and restricted salary fields — ad hoc file systems quickly break down.

| File System Problem | DBMS Solution |
| :--- | :--- |
| Manual RAM ↔ disk paging | **Data independence** abstracts storage |
| Custom program for every query | **Efficient access** via indexing & query engines |
| Redundancy & stale duplicates | **Integrity constraints** (`salary ≤ 30000`, dept budget checks) |
| Concurrent update conflicts (e.g., 3 users booking IRCTC seats) | **Concurrency control** isolates users |
| No recovery after mid-update crash | **Crash recovery** restores consistent state |
| Coarse OS password/file access | **Fine-grained security** per user role |

### Concrete Redundancy → Inconsistency Example

| File | Stored Row | After Updating Address |
| :--- | :--- | :--- |
| `File 1 (Name, Address)` | `(A, 100)` | `(A, 102)` *(updated)* |
| `File 2 (Name, Address, Salary)` | `(A, 100, 25000)` | `(A, 100, 25000)` *(stale!)* |

Two files now disagree about `A`'s address — that is **data inconsistency** caused by uncontrolled **redundancy**.

```quiz
q: What is a database management system?
a | A collection of data stored on a computer | Just raw stored data — missing the software layer.
b | A collection of related data representing facts that have meaning in the real world | That is the textbook definition of a Database (DB), not the DBMS software.
*c | A software system allowing users to create and maintain a database | Correct! A DBMS is general-purpose software for creating, querying, and maintaining databases.
d | A software system allowing users to define web-portal interfaces that interact with data files | Too narrow — a DBMS is general-purpose, not limited to web-portal interfaces.
explain: Focus on the core distinction: a Database (DB) is the interrelated data itself, whereas a DBMS is the **software system** acting as an interface between users and that data. Option (a) describes raw data only. Option (b) is the textbook definition of a Database. Option (d) restricts the system to web-portal interfaces over files. Option (c) captures general-purpose software for creating and maintaining a database.
trap: Option (b) sounds polished and textbook-accurate, so hasty readers miss that it defines a **Database**, not a **Database Management System**.
```

```summary
A DBMS centralizes memory management, querying, integrity, concurrency, recovery, backup/restore, and security.
```

## 4. Database Design Process

Think of a school principal hiring you as a database designer: you progress top-down from plain-language requirements to physical disk structures.

```figure
id: dbms_design_flow
caption: Figure 2 — Stage 03 (Logical Design) is the focus of the rest of Module 1.
```

### Alternate 4-Stage View & Normalization Preview

| Stage | Activities |
| :--- | :--- |
| **Analysis** | Case study & requirements gathering |
| **Specification** | Extended Entity-Relationship (EER) Model — *user-friendly* |
| **Design** | EER → Relations (plus [[Functional Dependency]]s) → **Normalization** (splitting wide tables) · Algebra, Calculus, SQL |
| **Implementation** | Create tables, **populate tuples**, UI, Efficiency & Indexing |

```aside
label: Distinction.
ER Model targets **humans** (Conceptual Design — user-friendly). [[Relational Model]] targets **implementation** (Logical Design — implementation-friendly).
```

```summary
Always top-down — Requirements → ER (conceptual) → Relational + FDs (logical) → Normalization & Physical storage.
```

## 5. Data Models

A set of rules and conventions describing **data**, **relationships**, **semantics**, and **constraints** — intuitively, a *way of representing and storing data* that hides low-level storage details.

```aside
label: Analogy.
Just as Regular Expressions `(a+b)*a`, Regular Grammars `S → Aa | a`, and Finite Automata all model regular languages in TOC (or a globe/map models Earth to analyze it at lower cost), data models let us reason about real-world data cheaply.
```

### Taxonomy

| Model | Role / Examples |
| :--- | :--- |
| **Relational** | Most common today — IBM DB2, Oracle, Informix, Sybase, MS Access, FoxBase, Paradox, Tandem, Teradata |
| **Entity-Relationship** | Conceptual database design (most popular with Relational) |
| **Object-Based** | OO / OR — IBM, ObjectStore, Oracle, Versant |
| **Semi-Structured** | Self-describing tags — XML |
| Network *(legacy)* | IDS, IDMS |
| Hierarchical *(legacy)* | IBM IMS DBMS |

```summary
Every data model covers four things: data, relationships, semantics, and constraints.
```

## 6. Relational Data Model & RDBMS

Conceptual entities map directly into tables (alongside `Professor`, `Advises`, and `Teaches` in the full university ER diagram). Underlined [[Attribute|attributes]] denote [[Primary Key|Primary Keys]].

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

```aside
label: Slide slips to watch out for.
tone: warn
Two common textbook/slide inaccuracies worth spotting early:
(1) A duplicate row `(123-45-6789, CSE444)` sometimes appears in `Takes` illustrations — in a true relational table with composite PK `(SSN, CID)`, duplicate rows are **forbidden** (and `CSE142` would also require a matching row in `Course`).
(2) **SQL is a query language, NOT a DBMS** — MySQL, Oracle, MS SQL Server, IBM DB2, and MS Access *are* RDBMS products implementing the Relational Model.
```

### Theory vs. Software

| Concept | Meaning |
| :--- | :--- |
| **[[Relational Model]]** | Theoretical rules, conventions, and terminology for table-based representation (introduced by **E. F. Codd**). |
| **RDBMS** | Actual software implementing it — MySQL, Oracle, MS SQL Server, IBM DB2, MS Access. |

```summary
End of Lecture 1. Open the Short Note for a single-page quick revision sheet.
```
