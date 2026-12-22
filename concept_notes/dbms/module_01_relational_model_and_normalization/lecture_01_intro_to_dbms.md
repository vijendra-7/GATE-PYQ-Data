# Lecture 1: Introduction to DBMS, Data Models & Design Process

---

## 1. GATE CSE Overview & Reference Books

DBMS carries approximately **8–10 marks** in GATE CSE.

| Topic Area | Typical Weightage |
| :--- | :---: |
| Basics + Relational Model + Normalization | 2–3 marks |
| Queries (SQL, Relational Algebra, Relational Calculus) | 2–3 marks |
| Transactions & Concurrency Control | 2–3 marks |
| Indexing | 0–2 marks |
| ER Diagram / Model | 0–1 mark |

### Standard Reference Books
- **Navathe** — Transaction Management, Indexing, Queries, Normalization
- **Korth** — ER Model, Normalization
- **Raghu Ramakrishnan** — Queries (SQL, Relational Algebra, Relational Calculus)

---

## 2. Data, Database, DBMS & Database System (DBS)

- **Data:** Known facts that can be recorded or stored and have implicit meaning.
  - *Example:* Customer attributes — `c_name`, `c_passport_no`, `c_city`.
  - These are intuitive definitions; focus on understanding the concept rather than memorizing exact phrasing.
- **Database (DB):** A large (sometimes historical) collection of **interrelated data** that models some aspect of the real world—its entities and relationships.
  - *Example (School Database):* `Student` (`s_name`, `f_name`, `m_name`, `address`, `DOB`), `Teachers`, `Staff`, `Courses`, and `Enroll(s_name, course)`.
  - Everyday examples: banking, airline/hotel reservations, library catalogs, online retail, supermarket inventory, mobile phone contacts.
- **Database Management System (DBMS):** A general-purpose **software package** designed to define, create, construct, store, manipulate, and maintain databases, enabling multiple user applications to access the same database concurrently.
  - Acts as the **interface between users/applications and the database**:

```text
+------------------+       +--------------+       +------------------+
|  Users / Apps    | <---> |     DBMS     | <---> |    Database      |
|                  |       |  (Software)  |       | (Stored Data)    |
+------------------+       +--------------+       +------------------+
```

- **Database System (DBS):**

```text
DBS = Database + DBMS
```

> [!tip] Exam Convention
> In practice and in exam questions, the terms **DBS** and **DBMS** are often used interchangeably—read carefully to see whether the question refers to the *data* (Database) or the *software* (DBMS).

### Brief History of DBMS
| Era | Milestone | Model Used |
| :--- | :--- | :--- |
| **1960s** | Early DBMS systems | Network Model |
| **1970s** | IBM DBMS (e.g., IMS) | Hierarchical Model |
| **1980s–Present** | **E. F. Codd** | **Relational Model** (tables — simple & natural) |

---

## 3. File Systems vs. DBMS

Traditionally, OS file systems (such as NTFS or FAT) store data as collections of flat disk files.

### Drawbacks of File Systems
Consider an enterprise managing **500 GB** of multi-user data (employees, departments, products, sales) with concurrent access and restricted fields (e.g., salaries):

1. **Main Memory Limits:** All 500 GB cannot fit in RAM, so programs must manually manage moving relevant chunks between disk/tape and memory.
2. **Complex Special-Purpose Programs:** Every new user query requires writing custom search/processing code over large files.
3. **Data Redundancy & Inconsistency:** Duplicating data across files (e.g., employee address stored in both `File 1` and `File 2`) wastes space and causes conflicting values when updates miss one copy. It is also hard to enforce integrity rules (e.g., `salary ≤ 30000`) consistently across all programs.
4. **Concurrent Access Anomalies:** When multiple users modify shared data at the same time (e.g., IRCTC seat booking), ensuring consistency makes custom file-based programs very complex.
5. **No Built-in Crash Recovery:** Restoring data to a consistent state after a system crash mid-update is difficult to implement manually.
6. **Weak Security:** OS file systems mainly provide password/file-level protection, which is not flexible enough for fine-grained, user-specific access policies.

### Advantages of a DBMS
1. **Data Independence:** Abstracts low-level storage and data representation details away from application programs.
2. **Efficient Data Access:** Uses sophisticated indexing, storage, and retrieval techniques—critical for large external storage.
3. **Data Integrity & Security:** Enforces integrity constraints (e.g., checking department budget before inserting salary) and fine-grained access control policies.
4. **Concurrent Access & Crash Recovery:** Schedules concurrent accesses so users perceive isolated single-user execution, and protects data against system failures.

### Concept Check
**Question:** *What is a database management system (DBMS)?*
- (a) A collection of data stored on a computer
- (b) A collection of related data representing facts that have meaning in the real world *(defines a **Database**, not a DBMS)*
- **(c) A software system allowing users to create and maintain a database** *(Correct)*
- (d) A software system allowing users to define web-portal interfaces that interact with data files

---

## 4. Database Design Process Overview

```text
Problem
  │
  ▼  1. Requirements Analysis
Data Requirements
  │
  ▼  2. Conceptual Design       (User-friendly model -> e.g., ER Model)
Conceptual Schema
  │
  ▼  3. Logical Design          (Implementation-friendly -> e.g., Relational Model)
Logical Schema
  │
  ▼  4. Physical Design / Implementation
Physical Schema (Storage, Indexing, UI, Security)
```

1. **Requirements Analysis:** Gather information about the real-world enterprise from stakeholders (natural language, case studies, diagrams).
2. **Conceptual Design:** Represent requirements in a **user-friendly** model—most popularly the **ER Model** (entities and relationships).
3. **Logical Design:** Convert the conceptual schema into an **implementation-friendly** model—most popularly the **Relational Model** (tables + functional dependencies + normalization).
4. **Physical Design / Implementation:** Decide physical storage structures, efficiency/indexing, user interfaces, and security policies; create tables and populate records.

### Alternate 4-Stage View
| Stage | Key Activities |
| :--- | :--- |
| **Analysis** | Case Study |
| **Specification** | Extended Entity-Relationship (EER) Model |
| **Design** | Mapping EER → Relations; Relational Query Languages (Algebra, Calculus, SQL) |
| **Implementation** | Normalization, User Interface, Efficiency & Indexing |

---

## 5. Data Models

- **Definition:** A set of rules, conventions, and high-level constructs used to represent, store, manage, and describe:
  - **Data**
  - **Data relationships**
  - **Data semantics**
  - **Data constraints**
  while hiding low-level storage details.
- **Analogy:** Just as Regular Expressions, Regular Grammars, and Finite Automata are mathematical models for describing regular languages in TOC (or a globe/map models Earth), a data model lets us analyze and manage part of the real world at far lower cost than working with reality directly.

### Common Data Models
| Category | Purpose / Notes | Examples |
| :--- | :--- | :--- |
| **Relational Model** | Most widely used today; tables & relationships | IBM DB2, Oracle, Informix, Sybase, MS Access, FoxBase, Paradox, Tandem, Teradata |
| **Entity-Relationship (ER) Model** | Mainly used for conceptual database design | Entities, attributes, relationships |
| **Object-Based Models** | Object-oriented & object-relational | IBM, Informix, ObjectStore, Oracle, Versant |
| **Semi-Structured Model** | Self-describing hierarchical tags | XML |
| **Older Models** | Historical / legacy systems | Network (IDS, IDMS), Hierarchical (IBM IMS) |

---

## 6. Introduction to Relational Data Model & RDBMS

### ER Model → Relational Model Example (University DB)
From conceptual entities (`Student`, `Course`, `Professor`) and relationships (`Takes`, `Advises`, `Teaches`), we derive relational tables:

**`Student`**
| SSN | Name | Category |
| :--- | :--- | :--- |
| 123-45-6789 | Charles | undergrad |
| 234-56-7890 | Dan | grad |

**`Course`**
| CID | Name | Quarter |
| :--- | :--- | :--- |
| CSE444 | Databases | fall |
| CSE541 | Operating systems | winter |

**`Takes`**
| SSN | CID |
| :--- | :--- |
| 123-45-6789 | CSE444 |
| 234-56-7890 | CSE142 |

*(Note: A duplicate `123-45-6789 | CSE444` row appearing on slide 60 has been omitted here.)*

### Relational Data Model vs. RDBMS
| Term | Meaning |
| :--- | :--- |
| **Relational Data Model** | The **theoretical model** — set of rules, conventions, and terminology to represent/store data as tables and relationships (introduced by **E. F. Codd**). |
| **RDBMS** | **DBMS software** built on the Relational Data Model — the most common DBMS category in enterprises today. Examples: **MySQL, Oracle, MS SQL Server, IBM DB2, MS Access**. |

---

*Next Lecture: The Relational Model (Concepts & Terminology)*
