# 🗄️ Database Management System: Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis (from `wholesyllabus.png`, Topic 3):** Primary Key, Foreign Key, Candidate Key · Super Key, Normalization (1NF, 2NF, 3NF, BCNF) · Functional Dependency, ER Diagram · SQL Queries, JOIN, Subquery · GROUP BY, HAVING, Aggregate Functions · Views, Indexing, Transactions, ACID · Serializability, Deadlock · B-Tree, B+ Tree
> (Reference texts: Silberschatz, Korth & Sudarshan *Database System Concepts*; Elmasri & Navathe *Fundamentals of Database Systems*; Ramakrishnan & Gehrke *Database Management Systems*)
>
> **How to use:** Part A is the MCQ (Preliminary) bank. Click **Answer** to check yourself. Part B is the Written / Problem-solving bank with full model answers. Part C is a cheat sheet for the night before.
>
> ⭐ = very frequently asked  |  🧮 = numerical / trace problem (written exam favourite)

---

## 📑 Table of Contents

- [Part A: MCQ (Preliminary)](#part-a-mcq-preliminary)
  - [A1. DBMS Basics, Data Models, Architecture](#a1-dbms-basics-data-models-architecture)
  - [A2. Keys and ER Model](#a2-keys-and-er-model)
  - [A3. Functional Dependency and Normalization](#a3-functional-dependency-and-normalization)
  - [A4. SQL: DDL, DML, JOIN, Subquery, Aggregates](#a4-sql-ddl-dml-join-subquery-aggregates)
  - [A5. Views and Indexing (B-Tree, B+ Tree)](#a5-views-and-indexing-b-tree-b-tree)
  - [A6. Transactions, ACID, Serializability, Concurrency, Deadlock](#a6-transactions-acid-serializability-concurrency-deadlock)
- [Part B: Written & Problem-Solving Questions](#part-b-written--problem-solving-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

---

# Part A: MCQ (Preliminary)

## A1. DBMS Basics, Data Models, Architecture

**1.** ⭐ The overall design of a database is called its:
- (a) Instance
- (b) Schema
- (c) Tuple
- (d) Domain

<details><summary>Answer</summary>

**(b) Schema:** the logical structure, which changes rarely. An **instance** is the data stored at one moment in time.
</details>

**2.** ⭐ The ability to change the conceptual schema without changing application programs / external schemas is:
- (a) Physical data independence
- (b) Logical data independence
- (c) Data integrity
- (d) Data redundancy

<details><summary>Answer</summary>

**(b) Logical data independence.** Physical data independence = changing the internal (storage) schema without affecting the conceptual schema. Logical independence is **harder** to achieve.
</details>

**3.** The three levels of the ANSI/SPARC architecture are:
- (a) Physical, Logical, Network
- (b) Internal, Conceptual, External
- (c) Hardware, Software, User
- (d) Table, Row, Column

<details><summary>Answer</summary>

**(b) Internal (physical), Conceptual (logical), External (view).** Mappings between levels provide data independence.
</details>

**4.** In the relational model, a row is called a ______ and a column is called an ______.
- (a) Attribute, tuple
- (b) Tuple, attribute
- (c) Relation, domain
- (d) Domain, relation

<details><summary>Answer</summary>

**(b) Tuple, attribute.** Table = relation; number of attributes = **degree**; number of tuples = **cardinality**.
</details>

**5.** ⭐ Which language is used to define the database structure (CREATE, ALTER, DROP)?
- (a) DML
- (b) DCL
- (c) DDL
- (d) TCL

<details><summary>Answer</summary>

**(c) DDL.** DML = SELECT, INSERT, UPDATE, DELETE · DCL = GRANT, REVOKE · TCL = COMMIT, ROLLBACK, SAVEPOINT.
</details>

**6.** Which of the following is a DCL command?
- (a) COMMIT
- (b) GRANT
- (c) TRUNCATE
- (d) MERGE

<details><summary>Answer</summary>

**(b) GRANT** (and REVOKE). TRUNCATE is DDL; COMMIT is TCL; MERGE is DML.
</details>

**7.** The hierarchical data model represents data as a:
- (a) Graph
- (b) Table
- (c) Tree
- (d) Object

<details><summary>Answer</summary>

**(c) Tree** (parent-child, one parent per child; e.g. IBM IMS). Network model = graph (many-to-many via sets, CODASYL).
</details>

**8.** Data about data is called:
- (a) Metadata
- (b) Raw data
- (c) Big data
- (d) Microdata

<details><summary>Answer</summary>

**(a) Metadata,** stored in the **data dictionary / system catalog**.
</details>

**9.** Who proposed the relational model?
- (a) Peter Chen
- (b) E. F. Codd
- (c) Charles Bachman
- (d) Ted Codd and Chris Date jointly

<details><summary>Answer</summary>

**(b) E. F. Codd** (1970, IBM). Peter Chen proposed the ER model (1976). Codd also gave the **12 rules** (actually 13, numbered 0–12).
</details>

## A2. Keys and ER Model

**10.** ⭐ A minimal super key is called a:
- (a) Foreign key
- (b) Candidate key
- (c) Composite key
- (d) Alternate key

<details><summary>Answer</summary>

**(b) Candidate key:** a super key with no redundant attribute. One candidate key is chosen as **primary key**; the rest are **alternate keys**.
</details>

**11.** ⭐ Which statement about a primary key is TRUE?
- (a) It can contain NULL
- (b) A table can have many primary keys
- (c) It must be unique and NOT NULL
- (d) It must be a single column

<details><summary>Answer</summary>

**(c) Unique and NOT NULL** (entity integrity). It can be composite. One primary key per table. A **UNIQUE** constraint, by contrast, allows NULL (one NULL in SQL Server; many in MySQL/PostgreSQL/Oracle).
</details>

**12.** ⭐ A foreign key enforces:
- (a) Entity integrity
- (b) Referential integrity
- (c) Domain integrity
- (d) User-defined integrity

<details><summary>Answer</summary>

**(b) Referential integrity:** the FK value must match a PK/candidate key value in the referenced table **or be NULL**.
</details>

**13.** 🧮 A relation R(A, B, C) has candidate key A. How many super keys does R have?
- (a) 3
- (b) 4
- (c) 7
- (d) 8

<details><summary>Answer</summary>

**(b) 4:** any superset of {A}: {A}, {A,B}, {A,C}, {A,B,C}. Formula: with n attributes and one single-attribute key, super keys = 2^(n−1).
</details>

**14.** In an ER diagram, a weak entity set is drawn with a:
- (a) Double rectangle
- (b) Dashed ellipse
- (c) Diamond
- (d) Double ellipse

<details><summary>Answer</summary>

**(a) Double rectangle.** Its identifying relationship = double diamond; partial key (discriminator) = dashed underline. Double ellipse = multivalued attribute; dashed ellipse = derived attribute.
</details>

**15.** A weak entity:
- (a) Has its own primary key
- (b) Depends on an owner (strong) entity for identification
- (c) Cannot have attributes
- (d) Is always optional

<details><summary>Answer</summary>

**(b)** It has only a partial key; its full key = owner's PK + discriminator. It has **total participation** in the identifying relationship.
</details>

**16.** "Age" computed from "DateOfBirth" is an example of a ______ attribute.
- (a) Composite
- (b) Multivalued
- (c) Derived
- (d) Key

<details><summary>Answer</summary>

**(c) Derived** (dashed ellipse). Composite = Name → First, Last. Multivalued = PhoneNumbers.
</details>

**17.** 🧮 A M:N relationship between Student and Course is mapped to relations. How many tables are needed at minimum?
- (a) 1
- (b) 2
- (c) 3
- (d) 4

<details><summary>Answer</summary>

**(c) 3:** Student, Course, and a separate **Enrolls(StudentID, CourseID, …)** table whose PK is the combination of both FKs. 1:N needs only 2 (FK on the N side).
</details>

**18.** Generalization in the EER model is a ______ approach.
- (a) Top-down
- (b) Bottom-up
- (c) Random
- (d) Recursive

<details><summary>Answer</summary>

**(b) Bottom-up:** combine lower-level entities (Car, Truck) into a higher-level one (Vehicle). **Specialization** is top-down. Aggregation treats a relationship as an entity.
</details>

## A3. Functional Dependency and Normalization

**19.** ⭐ A → B means:
- (a) B determines A
- (b) For every value of A there is exactly one value of B
- (c) A and B are always equal
- (d) A is a foreign key of B

<details><summary>Answer</summary>

**(b)** If two tuples agree on A, they must agree on B. A = determinant.
</details>

**20.** Which is NOT one of Armstrong's axioms?
- (a) Reflexivity
- (b) Augmentation
- (c) Transitivity
- (d) Decomposition

<details><summary>Answer</summary>

**(d) Decomposition** is a derived rule. The three axioms: Reflexivity (Y ⊆ X ⇒ X→Y), Augmentation (X→Y ⇒ XZ→YZ), Transitivity. Derived: Union, Decomposition, Pseudo-transitivity.
</details>

**21.** ⭐ A relation is in 1NF if:
- (a) It has no partial dependencies
- (b) All attribute values are atomic
- (c) It has no transitive dependencies
- (d) Every determinant is a key

<details><summary>Answer</summary>

**(b) Atomic values** (no repeating groups / multivalued attributes).
</details>

**22.** ⭐ 2NF removes:
- (a) Multivalued attributes
- (b) Partial dependency of non-prime attributes on a candidate key
- (c) Transitive dependency
- (d) Join dependency

<details><summary>Answer</summary>

**(b) Partial dependency.** A relation with only **single-attribute candidate keys** that is in 1NF is automatically in 2NF.
</details>

**23.** ⭐ 3NF removes:
- (a) Partial dependency
- (b) Transitive dependency of non-prime attributes on a key
- (c) Multivalued dependency
- (d) All redundancy

<details><summary>Answer</summary>

**(b) Transitive dependency.** Formal test: for every X → A, either X is a super key **or** A is a prime attribute.
</details>

**24.** ⭐ BCNF requires that for every non-trivial FD X → Y:
- (a) Y is prime
- (b) X is a super key
- (c) X is a foreign key
- (d) Y is a candidate key

<details><summary>Answer</summary>

**(b) X is a super key.** BCNF is stricter than 3NF (drops the "A is prime" escape). BCNF decomposition is always lossless but may **not preserve dependencies**; 3NF can always be both.
</details>

**25.** 4NF deals with:
- (a) Functional dependency
- (b) Multivalued dependency
- (c) Join dependency
- (d) Inclusion dependency

<details><summary>Answer</summary>

**(b) Multivalued dependency (MVD).** 5NF (PJNF) deals with join dependency.
</details>

**26.** 🧮 R(A, B, C, D) with F = {A → B, B → C, C → D}. The closure A⁺ is:
- (a) {A}
- (b) {A, B}
- (c) {A, B, C}
- (d) {A, B, C, D}

<details><summary>Answer</summary>

**(d) {A, B, C, D}:** A → B, then B → C, then C → D. So A is a candidate key.
</details>

**27.** 🧮 R(A, B, C, D) with F = {AB → C, C → D, D → A}. Which are the candidate keys?
- (a) AB only
- (b) AB, BD, BC
- (c) AB, CD
- (d) B only

<details><summary>Answer</summary>

**(b) AB, BD, BC.** B never appears on a right side, so B is in every key. B⁺ = {B} (not a key). AB⁺ = ABCD ✔; BC⁺ = BCDA ✔; BD⁺ = BDAC ✔.
</details>

**28.** A decomposition of R into R1 and R2 is lossless if:
- (a) R1 ∩ R2 → R1 or R1 ∩ R2 → R2
- (b) R1 ∪ R2 = ∅
- (c) R1 ∩ R2 = ∅
- (d) Both have the same number of attributes

<details><summary>Answer</summary>

**(a)** The common attributes must be a super key of at least one of the parts (and R1 ∪ R2 = R).
</details>

**29.** Insertion, deletion and update anomalies are primarily caused by:
- (a) Indexing
- (b) Redundancy in unnormalized tables
- (c) Too many foreign keys
- (d) Views

<details><summary>Answer</summary>

**(b) Redundancy.** Normalization removes it; denormalization deliberately adds it back for read performance (e.g. data warehouses).
</details>

## A4. SQL: DDL, DML, JOIN, Subquery, Aggregates

**30.** ⭐ Difference between DELETE, TRUNCATE and DROP:
- (a) All three remove the table structure
- (b) DELETE removes rows (can use WHERE, rollback-able); TRUNCATE removes all rows quickly (DDL); DROP removes the table itself
- (c) TRUNCATE can use a WHERE clause
- (d) DROP keeps the structure

<details><summary>Answer</summary>

**(b).** DELETE is DML, logs each row, fires triggers. TRUNCATE is DDL, resets identity, no WHERE. DROP removes data + structure + indexes.
</details>

**31.** ⭐ Which clause filters groups after aggregation?
- (a) WHERE
- (b) HAVING
- (c) ORDER BY
- (d) DISTINCT

<details><summary>Answer</summary>

**(b) HAVING.** WHERE filters **rows before** grouping and cannot contain aggregates.
</details>

**32.** ⭐ The logical order of evaluation of a SELECT statement is:
- (a) SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY
- (b) FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY
- (c) FROM → SELECT → WHERE → ORDER BY
- (d) WHERE → FROM → SELECT

<details><summary>Answer</summary>

**(b) FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT.** That is why a column alias from SELECT can be used in ORDER BY but not in WHERE.
</details>

**33.** ⭐ `COUNT(*)` vs `COUNT(column)`:
- (a) Identical
- (b) COUNT(*) counts all rows; COUNT(column) ignores NULLs in that column
- (c) COUNT(column) counts NULLs
- (d) COUNT(*) ignores duplicate rows

<details><summary>Answer</summary>

**(b).** All aggregates except COUNT(*) ignore NULLs. `COUNT(DISTINCT col)` counts distinct non-NULL values.
</details>

**34.** 🧮 Table T has column X with values 10, 20, NULL, 30. `SELECT AVG(X) FROM T;` returns:
- (a) 15
- (b) 20
- (c) NULL
- (d) 60

<details><summary>Answer</summary>

**(b) 20:** (10 + 20 + 30) / 3. NULL is ignored in both the sum and the count.
</details>

**35.** ⭐ Which JOIN returns all rows from the left table and matched rows from the right (NULLs where no match)?
- (a) INNER JOIN
- (b) LEFT OUTER JOIN
- (c) RIGHT OUTER JOIN
- (d) CROSS JOIN

<details><summary>Answer</summary>

**(b) LEFT OUTER JOIN.** FULL OUTER = all rows from both. CROSS = Cartesian product.
</details>

**36.** 🧮 Table A has 5 rows and table B has 4 rows. `SELECT * FROM A CROSS JOIN B;` returns:
- (a) 9 rows
- (b) 20 rows
- (c) 5 rows
- (d) 4 rows

<details><summary>Answer</summary>

**(b) 20 rows** (5 × 4). An INNER JOIN returns between 0 and 20.
</details>

**37.** A join of a table with itself is called a:
- (a) Natural join
- (b) Self join
- (c) Equi join
- (d) Theta join

<details><summary>Answer</summary>

**(b) Self join** (needs aliases), e.g. finding each employee's manager from the same Employee table.
</details>

**38.** ⭐ The condition `WHERE salary = NULL`:
- (a) Returns rows with NULL salary
- (b) Returns no rows; use `IS NULL`
- (c) Causes a syntax error in all DBMSs
- (d) Returns all rows

<details><summary>Answer</summary>

**(b)** Comparison with NULL yields **UNKNOWN** (three-valued logic), which WHERE treats as false.
</details>

**39.** A subquery that references a column of the outer query and executes once per outer row is a:
- (a) Scalar subquery
- (b) Correlated subquery
- (c) Inline view
- (d) Nested join

<details><summary>Answer</summary>

**(b) Correlated subquery.** Often used with EXISTS.
</details>

**40.** ⭐ `UNION` vs `UNION ALL`:
- (a) Same
- (b) UNION removes duplicates; UNION ALL keeps them (faster)
- (c) UNION ALL removes duplicates
- (d) UNION requires different column counts

<details><summary>Answer</summary>

**(b).** Both require the same number of columns with compatible types. INTERSECT and EXCEPT/MINUS are the other set operators.
</details>

**41.** `SELECT name FROM emp WHERE name LIKE '_a%';` matches names whose:
- (a) First letter is a
- (b) Second letter is a
- (c) Last letter is a
- (d) Name contains exactly two characters

<details><summary>Answer</summary>

**(b) Second letter is 'a':** `_` = exactly one character, `%` = zero or more characters.
</details>

**42.** In relational algebra, σ (sigma) and π (pi) denote:
- (a) Projection and selection
- (b) Selection (rows) and projection (columns)
- (c) Join and union
- (d) Rename and division

<details><summary>Answer</summary>

**(b) σ = selection** (WHERE), **π = projection** (SELECT column list, removes duplicates). ⋈ = join, ρ = rename, ÷ = division ("for all" queries).
</details>

## A5. Views and Indexing (B-Tree, B+ Tree)

**43.** ⭐ A view is:
- (a) A physical copy of a table
- (b) A virtual table defined by a stored query
- (c) An index
- (d) A backup

<details><summary>Answer</summary>

**(b) Virtual table.** It stores no data (except a **materialized view**, which stores the result and must be refreshed). Uses: security, simplicity, logical independence.
</details>

**44.** A view is generally NOT updatable if it contains:
- (a) A WHERE clause
- (b) GROUP BY, DISTINCT, aggregates or joins of multiple tables
- (c) A single base table
- (d) Column aliases

<details><summary>Answer</summary>

**(b).** Simple single-table views without aggregates/DISTINCT are usually updatable. `WITH CHECK OPTION` prevents updates that would make rows vanish from the view.
</details>

**45.** ⭐ A clustered index:
- (a) Can exist many times per table
- (b) Determines the physical order of rows; only one per table
- (c) Is always on a non-key column
- (d) Stores pointers only

<details><summary>Answer</summary>

**(b) One per table.** Non-clustered indexes are separate structures with pointers to rows; many allowed.
</details>

**46.** ⭐ In a B+ tree, data records (or pointers to them) are stored:
- (a) In all nodes
- (b) Only in leaf nodes, which are linked
- (c) Only in the root
- (d) In internal nodes only

<details><summary>Answer</summary>

**(b) Only in leaves**, linked as a list, so **range queries** and sequential scans are efficient. In a B-tree, keys and data appear in internal nodes too (no duplication of keys).
</details>

**47.** 🧮 The minimum number of children of a non-root internal node in a B-tree of order m is:
- (a) m
- (b) m − 1
- (c) ⌈m/2⌉
- (d) 2

<details><summary>Answer</summary>

**(c) ⌈m/2⌉** children (so ⌈m/2⌉ − 1 keys). Max = m children, m − 1 keys. The root needs at least 2 children (if not a leaf). All leaves are at the same level.
</details>

**48.** Which index type is best for equality search but useless for range search?
- (a) B+ tree
- (b) Hash index
- (c) Clustered index
- (d) Bitmap index

<details><summary>Answer</summary>

**(b) Hash index:** O(1) equality, no ordering. Bitmap index suits low-cardinality columns (gender, status) in warehouses.
</details>

**49.** A dense index has:
- (a) An index entry for every search-key value
- (b) An entry for only some records
- (c) No pointers
- (d) Only one entry

<details><summary>Answer</summary>

**(a).** A **sparse** index has entries for some values only (one per block) and requires the file to be sorted on the key.
</details>

## A6. Transactions, ACID, Serializability, Concurrency, Deadlock

**50.** ⭐ In ACID, "I" stands for:
- (a) Integrity
- (b) Isolation
- (c) Indexing
- (d) Independence

<details><summary>Answer</summary>

**(b) Isolation:** concurrent transactions behave as if executed serially. A = Atomicity, C = Consistency, D = Durability.
</details>

**51.** ⭐ Which component ensures atomicity and durability?
- (a) Query optimizer
- (b) Recovery manager (using logs)
- (c) Concurrency control manager
- (d) Data dictionary

<details><summary>Answer</summary>

**(b) Recovery manager** (undo/redo using the log, WAL). **Isolation** → concurrency-control manager. **Consistency** → programmer + integrity constraints.
</details>

**52.** After the last statement executes but before COMMIT, a transaction is in the ______ state.
- (a) Active
- (b) Partially committed
- (c) Failed
- (d) Aborted

<details><summary>Answer</summary>

**(b) Partially committed.** States: Active → Partially committed → Committed, or Active → Failed → Aborted (then restart or kill).
</details>

**53.** ⭐ Reading a value written by an uncommitted transaction is a:
- (a) Lost update
- (b) Dirty read
- (c) Phantom read
- (d) Non-repeatable read

<details><summary>Answer</summary>

**(b) Dirty read** (W-R conflict). Lost update = W-W. Non-repeatable read = same row read twice gives different values. Phantom = new rows appear in a repeated range query.
</details>

**54.** ⭐ Which isolation level prevents dirty, non-repeatable and phantom reads?
- (a) Read Uncommitted
- (b) Read Committed
- (c) Repeatable Read
- (d) Serializable

<details><summary>Answer</summary>

**(d) Serializable.** Repeatable Read still allows phantoms; Read Committed allows non-repeatable reads and phantoms; Read Uncommitted allows all three.
</details>

**55.** ⭐ Two operations conflict if they belong to different transactions, access the same item, and:
- (a) Both are reads
- (b) At least one is a write
- (c) Both are commits
- (d) They are adjacent

<details><summary>Answer</summary>

**(b) At least one is a write.** R-W, W-R, W-W conflict; R-R does not.
</details>

**56.** ⭐ A schedule is conflict serializable iff its precedence graph is:
- (a) Connected
- (b) Acyclic
- (c) A tree
- (d) Complete

<details><summary>Answer</summary>

**(b) Acyclic.** A topological order gives an equivalent serial schedule. Every conflict-serializable schedule is view serializable, not vice versa (blind writes).
</details>

**57.** ⭐ Two-Phase Locking (2PL) guarantees:
- (a) Freedom from deadlock
- (b) Conflict serializability
- (c) No cascading rollback
- (d) No starvation

<details><summary>Answer</summary>

**(b) Conflict serializability.** It does **not** prevent deadlock. **Strict 2PL** (hold exclusive locks until commit) also prevents cascading rollbacks; **Rigorous 2PL** holds all locks until commit.
</details>

**58.** In the wait-die scheme, if an older transaction requests a lock held by a younger one:
- (a) The older one is rolled back
- (b) The older one waits
- (c) The younger one is rolled back
- (d) Both abort

<details><summary>Answer</summary>

**(b) Older waits.** Younger requesting from older **dies** (rolls back). In **wound-wait**, older **wounds** (preempts) the younger; younger waits for older. Both use timestamps and are deadlock-prevention schemes.
</details>

**59.** A cascadeless schedule is one in which:
- (a) Transactions read only committed data
- (b) No transaction aborts
- (c) There are no writes
- (d) Every transaction commits immediately

<details><summary>Answer</summary>

**(a)** Read only committed values, so one abort never forces others to abort. Hierarchy: Strict ⊂ Cascadeless ⊂ Recoverable.
</details>

**60.** In the write-ahead logging (WAL) rule:
- (a) Data pages are written before log records
- (b) Log records must be flushed to stable storage before the corresponding data page
- (c) Logs are optional
- (d) Only commits are logged

<details><summary>Answer</summary>

**(b).** Enables UNDO of uncommitted changes and REDO of committed ones after a crash. **Checkpoints** limit how much log must be scanned.
</details>

---

# Part B: Written & Problem-Solving Questions

> 💡 **Written exam tip:** For "differentiate" questions, use a **table with at least 5 points**. For normalization problems, always **state the candidate keys first**, then check each normal form in order and name the violating FD.

---

### Q1. ⭐⭐⭐ Define Super key, Candidate key, Primary key, Alternate key, Foreign key and Composite key with an example.

Consider `Student(StudentID, NID, Email, Name, DeptID)`, where StudentID, NID and Email are each unique, and `Department(DeptID, DeptName)`.

| Key | Definition | Example |
|---|---|---|
| **Super key** | Any set of attributes that uniquely identifies a tuple | {StudentID}, {StudentID, Name}, {NID, Email}, … |
| **Candidate key** | Minimal super key (no proper subset is a super key) | {StudentID}, {NID}, {Email} |
| **Primary key** | The candidate key chosen by the designer; unique + NOT NULL | StudentID |
| **Alternate key** | Candidate keys not chosen as primary | NID, Email |
| **Foreign key** | Attribute(s) referring to a PK/candidate key of another (or same) relation | Student.DeptID → Department.DeptID |
| **Composite key** | A key with more than one attribute | Enrolls(StudentID, CourseID) |
| **Surrogate key** | System-generated key with no business meaning | auto-increment `id` |

Relationship: **Primary ⊆ Candidate ⊆ Super key.**

---

### Q2. ⭐⭐⭐ 🧮 Normalize the following relation up to BCNF.

`R(StudentID, StudentName, CourseID, CourseName, InstructorID, InstructorName, Grade)`

FDs:
- StudentID → StudentName
- CourseID → CourseName, InstructorID
- InstructorID → InstructorName
- StudentID, CourseID → Grade

**Step 1: Candidate key.** (StudentID, CourseID)⁺ = all attributes. Neither alone determines everything, so the key is **{StudentID, CourseID}**. Prime attributes: StudentID, CourseID.

**Step 2: 1NF.** Assume all values are atomic ✔.

**Step 3: 2NF check.** Partial dependencies (non-prime attribute depends on part of the key):
- StudentID → StudentName ✘
- CourseID → CourseName, InstructorID (and hence InstructorName) ✘

Decompose:
- `Student(StudentID, StudentName)`
- `Course(CourseID, CourseName, InstructorID, InstructorName)`
- `Enrollment(StudentID, CourseID, Grade)`

**Step 4: 3NF check.** In Course: CourseID → InstructorID → InstructorName is a **transitive** dependency ✘. Decompose:
- `Course(CourseID, CourseName, InstructorID)`
- `Instructor(InstructorID, InstructorName)`

**Step 5: BCNF check.** Every determinant in every relation is now a key:

| Relation | FDs | Key | BCNF? |
|---|---|---|---|
| Student(**StudentID**, StudentName) | StudentID → StudentName | StudentID | ✔ |
| Course(**CourseID**, CourseName, InstructorID) | CourseID → … | CourseID | ✔ |
| Instructor(**InstructorID**, InstructorName) | InstructorID → … | InstructorID | ✔ |
| Enrollment(**StudentID, CourseID**, Grade) | SID, CID → Grade | (SID, CID) | ✔ |

All decompositions share a key attribute, so they are **lossless**, and every original FD lives inside one relation, so they are **dependency preserving**.

---

### Q3. ⭐⭐ 🧮 Find the candidate key(s) and the highest normal form of R(A, B, C, D, E) with F = {A → B, BC → E, ED → A}.

**Attributes never on a right side:** C, D → must be in every key.
- CD⁺ = {C, D} → not a key.
- ACD⁺: A → B; BC → E; so {A, B, C, D, E} ✔
- BCD⁺: BC → E; ED → A; so all ✔
- ECD⁺: ED → A; A → B; so all ✔

**Candidate keys: ACD, BCD, ECD.** Prime attributes = A, B, C, D, E (all of them).

**Normal form:**
- A → B: A is not a super key, but B is prime → allowed in 3NF.
- BC → E: E prime ✔. ED → A: A prime ✔.
- Since every attribute is prime, there is no partial or transitive dependency of a non-prime attribute → **3NF** ✔.
- BCNF fails because A → B has a determinant (A) that is not a super key.

**Highest normal form: 3NF.**

---

### Q4. ⭐⭐⭐ Differentiate 3NF and BCNF.

| Point | 3NF | BCNF |
|---|---|---|
| Condition on X → A | X is a super key **or** A is prime | X must be a super key |
| Strictness | Weaker | Stronger (every BCNF relation is in 3NF) |
| Redundancy | Some redundancy possible | No redundancy due to FDs |
| Lossless decomposition | Always achievable | Always achievable |
| Dependency preservation | Always achievable | **Not** always achievable |
| When they differ | Overlapping composite candidate keys | — |

**Classic example:** R(Student, Subject, Teacher), each teacher teaches one subject: Teacher → Subject, and {Student, Subject} → Teacher. Keys: (Student, Subject), (Student, Teacher). Teacher → Subject: Subject is prime, so 3NF ✔ but Teacher is not a super key, so BCNF ✘.

---

### Q5. ⭐⭐⭐ Explain ACID properties with a bank-transfer example.

Transaction T: transfer 500 Tk from account A to B.
```
read(A); A := A − 500; write(A);
read(B); B := B + 500; write(B);
commit;
```

| Property | Meaning | In the example | Ensured by |
|---|---|---|---|
| **Atomicity** | All or nothing | If the system crashes after write(A), A's debit must be undone | Recovery manager (undo log) |
| **Consistency** | Takes the DB from one valid state to another | A + B is the same before and after | Programmer + integrity constraints |
| **Isolation** | Concurrent execution looks serial | Another transaction must not see A debited but B not yet credited | Concurrency control (locks, timestamps, MVCC) |
| **Durability** | Committed changes survive failures | After "Transfer successful", a crash cannot lose it | Recovery manager (redo log, stable storage) |

---

### Q6. ⭐⭐ 🧮 Test whether the schedule is conflict serializable.

S: R1(A), R2(A), W1(A), R3(B), W2(A), W3(B), R1(B), W1(B)

**Find conflicting pairs** (different transactions, same item, at least one write), keeping order:

| Pair | Edge |
|---|---|
| R2(A) … W1(A) | T2 → T1 |
| R1(A) … W2(A) | T1 → T2 |
| W1(A) … W2(A) | T1 → T2 |
| W3(B) … R1(B) | T3 → T1 |
| R3(B) … W1(B), W3(B) … W1(B) | T3 → T1 |

**Precedence graph:** T1 → T2, T2 → T1, T3 → T1.

```
   T3 ──► T1 ⇄ T2
```

There is a **cycle T1 → T2 → T1**, so the schedule is **NOT conflict serializable.**

(If the graph had been acyclic, the topological order, e.g. T3 → T1 → T2, would be the equivalent serial schedule.)

---

### Q7. ⭐⭐ Explain Two-Phase Locking. Why does it not prevent deadlock?

**Lock types:** Shared (S, for read; many allowed) and Exclusive (X, for write; only one).

| | S | X |
|---|---|---|
| **S** | ✔ | ✘ |
| **X** | ✘ | ✘ |

**2PL rule:** each transaction has two phases:
1. **Growing phase:** may acquire locks, may not release any.
2. **Shrinking phase:** may release locks, may not acquire any.

The moment of the last lock acquired is the **lock point**; ordering transactions by lock point gives an equivalent serial schedule → **conflict serializability**.

**Variants:**
- **Strict 2PL:** X-locks held until commit/abort → no cascading rollback (most common in practice).
- **Rigorous 2PL:** all locks held until commit → transactions serialize in commit order.

**Deadlock is still possible:**
```
T1: lock-X(A) ............ lock-X(B)  ← waits for T2
T2: ......... lock-X(B) .. lock-X(A)  ← waits for T1
```
Both are in their growing phase and wait for each other forever. Handling: **prevention** (wait-die, wound-wait, ordering resources), **detection** (wait-for graph cycle → abort a victim), or **timeout**.

---

### Q8. ⭐⭐⭐ Write SQL for the following, using `Employee(EmpID, Name, DeptID, Salary, ManagerID)` and `Department(DeptID, DeptName)`.

**(a) Second highest salary:**
```sql
SELECT MAX(Salary) FROM Employee
WHERE Salary < (SELECT MAX(Salary) FROM Employee);

-- Nth highest (N = 3), general:
SELECT DISTINCT Salary FROM Employee
ORDER BY Salary DESC
LIMIT 1 OFFSET 2;          -- OFFSET N-1
```

**(b) Department-wise average salary, only departments with average > 50000:**
```sql
SELECT d.DeptName, AVG(e.Salary) AS AvgSal
FROM Employee e JOIN Department d ON e.DeptID = d.DeptID
GROUP BY d.DeptName
HAVING AVG(e.Salary) > 50000
ORDER BY AvgSal DESC;
```

**(c) Employees earning more than their department's average (correlated subquery):**
```sql
SELECT e.Name, e.Salary
FROM Employee e
WHERE e.Salary > (SELECT AVG(Salary) FROM Employee
                  WHERE DeptID = e.DeptID);
```

**(d) Each employee with their manager's name (self join):**
```sql
SELECT e.Name AS Employee, m.Name AS Manager
FROM Employee e LEFT JOIN Employee m ON e.ManagerID = m.EmpID;
```

**(e) Departments with no employees:**
```sql
SELECT d.DeptName FROM Department d
WHERE NOT EXISTS (SELECT 1 FROM Employee e WHERE e.DeptID = d.DeptID);
```

**(f) Find duplicate names:**
```sql
SELECT Name, COUNT(*) FROM Employee
GROUP BY Name HAVING COUNT(*) > 1;
```

**(g) Give a 10% raise to department 5:**
```sql
UPDATE Employee SET Salary = Salary * 1.10 WHERE DeptID = 5;
```

---

### Q9. ⭐⭐ Explain the types of JOIN with an example.

`A(id, x)` = {(1, p), (2, q), (3, r)} and `B(id, y)` = {(2, s), (3, t), (4, u)}

| JOIN | Result rows (id, x, y) | Rule |
|---|---|---|
| INNER | (2,q,s), (3,r,t) | Only matching rows |
| LEFT OUTER | (1,p,NULL), (2,q,s), (3,r,t) | All of A + matches |
| RIGHT OUTER | (2,q,s), (3,r,t), (4,NULL,u) | All of B + matches |
| FULL OUTER | (1,p,NULL), (2,q,s), (3,r,t), (4,NULL,u) | All of both |
| CROSS | 3 × 3 = 9 rows | Cartesian product |
| NATURAL | Same as INNER on all same-named columns, `id` appears once | Implicit equi-join |
| SELF | Table joined with itself | Hierarchies (employee–manager) |

Also: **Equi join** uses `=`; **Theta join** uses any comparison (<, >, ≠). **Semi join** (EXISTS/IN) returns A rows that have a match; **anti join** (NOT EXISTS) returns those that don't.

---

### Q10. ⭐⭐ Differentiate WHERE and HAVING; GROUP BY and ORDER BY.

| WHERE | HAVING |
|---|---|
| Filters individual rows | Filters groups |
| Applied before GROUP BY | Applied after GROUP BY |
| Cannot use aggregate functions | Usually uses aggregates |
| Works with SELECT, UPDATE, DELETE | Only with SELECT |
| Faster (reduces rows early) | Works on already-aggregated data |

| GROUP BY | ORDER BY |
|---|---|
| Groups rows into summary rows | Sorts the result set |
| Used with aggregates | Used with or without aggregates |
| Output: one row per group | Output: same rows, reordered |
| Comes before HAVING | Comes last (before LIMIT) |

**Rule:** every non-aggregated column in SELECT must appear in GROUP BY.

---

### Q11. ⭐⭐ 🧮 Draw an ER diagram for a bank and convert it to relations.

**Requirements:** A bank has branches. Customers hold accounts at a branch; an account can be held jointly by many customers. Each loan is issued from one branch to one or more customers. A loan has payments identified by payment number within that loan.

```
 ┌──────────┐  1        N  ┌─────────┐  M      N  ┌──────────┐
 │  BRANCH  │──<Has_Acc>──│ ACCOUNT │──<Holds>──│ CUSTOMER │
 └──────────┘              └─────────┘            └──────────┘
      │ 1                                           │ M
   <Issues>                                      <Borrows>
      │ N                                           │ N
 ┌──────────┐  1   ‖  N  ╔═════════╗              │
 │   LOAN   │══<<Pay>>═══║ PAYMENT ║   (weak)      │
 └──────────┘            ╚═════════╝              │
      └───────────────────────────────────────────┘
```

**Relations (PK in bold):**
- Branch(**BranchID**, Name, City, Assets)
- Customer(**CustID**, Name, Address, Phone)
- Account(**AccNo**, Balance, Type, BranchID → Branch)
- Holds(**CustID → Customer, AccNo → Account**)  ← M:N becomes its own table
- Loan(**LoanNo**, Amount, BranchID → Branch)
- Borrows(**CustID, LoanNo**)
- Payment(**LoanNo → Loan, PaymentNo**, Date, Amount)  ← weak entity: owner's PK + discriminator

**Mapping rules:** strong entity → table; 1:N → FK on N side; M:N → new table; weak entity → table with owner PK as part of its PK; multivalued attribute → separate table.

---

### Q12. ⭐⭐ Differentiate B-Tree and B+ Tree. Why do databases prefer B+ Trees?

| Point | B-Tree | B+ Tree |
|---|---|---|
| Data pointers | In all nodes | Only in leaf nodes |
| Leaf linkage | Leaves not linked | Leaves linked (sequential list) |
| Key duplication | Each key appears once | Internal keys repeated in leaves |
| Search | May end at an internal node | Always goes to a leaf (uniform cost) |
| Range query | Needs tree traversal | Find start leaf, then follow links |
| Fan-out | Lower (internal nodes carry data) | Higher → shorter tree, fewer disk I/Os |

**Order-m properties (B-tree):** every node has ≤ m children; non-root internal nodes ≥ ⌈m/2⌉; root ≥ 2 (unless leaf); all leaves at the same level; node with k children has k − 1 keys.

🧮 **Insertion example (order 3, max 2 keys):** insert 10, 20, 30
```
[10 20] → insert 30 → [10 20 30] overflows → split, middle goes up:
        [20]
       /    \
    [10]    [30]
```

**Why B+ trees:** high fan-out means a table with millions of rows needs only 3–4 levels (3–4 disk reads); linked leaves make `BETWEEN`, `ORDER BY` and full scans cheap.

---

### Q13. ⭐⭐ What is a deadlock in a DBMS? Explain prevention and detection.

**Deadlock:** a set of transactions each waiting for a lock held by another in the set.

**Wait-for graph:** node per transaction, edge Ti → Tj if Ti waits for Tj. **Cycle = deadlock.**

**Prevention (timestamp-based, TS(older) < TS(younger)):**

| Scheme | Older requests younger's lock | Younger requests older's lock |
|---|---|---|
| **Wait-Die** (non-preemptive) | Older **waits** | Younger **dies** (rolled back, restarts with same TS) |
| **Wound-Wait** (preemptive) | Older **wounds** younger (younger rolled back) | Younger **waits** |

Keeping the original timestamp on restart prevents starvation.

**Other approaches:** lock all items in advance (conservative 2PL), impose a global order on data items, timeouts.

**Detection & recovery:** periodically build the wait-for graph; on a cycle choose a **victim** (least work done, fewest locks, youngest), roll it back (total or partial), and avoid choosing the same victim repeatedly (starvation).

---

### Q14. ⭐ What are views? Give advantages and an example.

```sql
CREATE VIEW HighEarners AS
SELECT EmpID, Name, DeptID FROM Employee WHERE Salary > 100000;

SELECT * FROM HighEarners WHERE DeptID = 3;
```

**Advantages:** security (hide columns such as Salary/NID), simplify complex joins, logical data independence (applications use the view even if base tables change), consistent business logic.

**Disadvantages:** possible performance cost (query re-executed each time), restrictions on updates.

**Materialized view:** stores the result physically; fast reads, must be refreshed; used in reporting/data warehouses.

---

### Q15. ⭐ Explain log-based recovery (deferred vs immediate modification).

Log records: `<T start>`, `<T, X, old, new>`, `<T commit>`, `<T abort>`.

| | Deferred modification | Immediate modification |
|---|---|---|
| When DB is updated | Only after commit | Before commit allowed |
| Log needs | Only new values | Old and new values |
| After crash | REDO committed; ignore others | UNDO uncommitted, REDO committed |

**Recovery rule:** scan the log; transaction with `<start>` and `<commit>` → **REDO**; `<start>` without `<commit>` → **UNDO** (in reverse order). **Checkpoints** mean only transactions active since the last checkpoint need examination. **ARIES** is the industrial algorithm (analysis, redo, undo phases).

---

# Part C: Last-Minute Cheat Sheet

- **Levels:** External (view) → Conceptual (logical) → Internal (physical). Logical independence is harder than physical.
- **Languages:** DDL (CREATE, ALTER, DROP, TRUNCATE, RENAME) · DML (SELECT, INSERT, UPDATE, DELETE, MERGE) · DCL (GRANT, REVOKE) · TCL (COMMIT, ROLLBACK, SAVEPOINT).
- **Terms:** relation = table, tuple = row, attribute = column, degree = #columns, cardinality = #rows, domain = allowed values.
- **Keys:** Primary ⊆ Candidate ⊆ Super. Candidate = minimal super key. PK: unique + NOT NULL, one per table. FK → referential integrity, may be NULL.
- **Integrity:** Entity (PK not NULL), Referential (FK valid), Domain (type/check).
- **ER symbols:** rectangle = entity; double rectangle = weak; diamond = relationship; double diamond = identifying; ellipse = attribute; double ellipse = multivalued; dashed ellipse = derived; underline = key; double line = total participation.
- **Mapping:** M:N → separate table; 1:N → FK on N side; 1:1 → FK on either side (prefer total-participation side).
- **Armstrong:** Reflexivity, Augmentation, Transitivity (sound & complete). Derived: Union, Decomposition, Pseudo-transitivity.
- **Candidate-key trick:** attributes never on any RHS must be in every key.
- **Normal forms:**
  - 1NF: atomic values.
  - 2NF: 1NF + no partial dependency (only matters for composite keys).
  - 3NF: no transitive dependency; X → A needs X super key **or** A prime.
  - BCNF: every determinant is a super key.
  - 4NF: no non-trivial MVD. 5NF: no join dependency.
- **Lossless:** R1 ∩ R2 → R1 or R1 ∩ R2 → R2. 3NF: lossless + dependency-preserving always possible. BCNF: lossless always, preservation not guaranteed.
- **SQL order of execution:** FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT.
- **NULL:** use `IS NULL`; aggregates ignore NULL except `COUNT(*)`; `NULL = NULL` is UNKNOWN.
- **LIKE:** `%` any number of chars, `_` exactly one.
- **UNION** removes duplicates; **UNION ALL** keeps them.
- **DELETE** (DML, WHERE, rollback) vs **TRUNCATE** (DDL, all rows, fast) vs **DROP** (structure gone).
- **CROSS JOIN** rows = m × n.
- **Relational algebra:** σ select rows, π project columns, ⋈ join, ∪ ∩ −, × product, ρ rename, ÷ division.
- **Index:** clustered (1 per table, physical order) vs non-clustered (many). Dense vs sparse. Hash = equality only. Bitmap = low cardinality.
- **B-tree order m:** max m children / m − 1 keys; min ⌈m/2⌉ children (non-root); all leaves same level. **B+ tree:** data only in linked leaves → range queries.
- **ACID:** Atomicity & Durability → recovery manager; Isolation → concurrency control; Consistency → constraints/programmer.
- **States:** Active → Partially committed → Committed; Active → Failed → Aborted.
- **Anomalies:** dirty read (W-R), lost update (W-W), non-repeatable read (R-W), phantom (new rows).
- **Isolation levels:** Read Uncommitted < Read Committed < Repeatable Read < Serializable.
- **Conflict:** different txns, same item, ≥ 1 write. **Conflict serializable ⇔ precedence graph acyclic.**
- **Schedules:** Serial ⊂ Conflict-serializable ⊂ View-serializable. Strict ⊂ Cascadeless ⊂ Recoverable.
- **2PL:** growing then shrinking → serializable, but deadlock possible. Strict 2PL → no cascading aborts.
- **Wait-Die:** old waits, young dies. **Wound-Wait:** old wounds young, young waits.
- **Deadlock detection:** cycle in wait-for graph → abort victim.
- **WAL:** log before data. Recovery: REDO committed, UNDO uncommitted. Checkpoint shortens recovery.
