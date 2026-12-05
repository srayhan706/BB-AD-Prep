# 🗄️ Database Management System: Preliminary MCQ Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis:** Bangladesh Bank circular 95/2026 lists *Database Management Systems* in the ICT syllabus (Preliminary ICT = 70 marks of 100). Detailed sub-topics: Keys · Normalization (1NF–BCNF), FD · ER Diagram · SQL, JOIN, Subquery, GROUP BY/HAVING · Views, Indexing · Transactions, ACID, Serializability, Deadlock · B-Tree, B+ Tree
> (Reference texts: Silberschatz, Korth & Sudarshan *Database System Concepts*; Elmasri & Navathe *Fundamentals of Database Systems*)
>
> **How to use:** Part A is the core bank carried over from the topic notes; Part B is a newer practice set. Attempt each question before reading its green **Answer** box. Marking: +1 per correct answer, −0.25 per wrong answer.
>
> ⭐ = very frequently asked (⭐⭐/⭐⭐⭐ for higher priority)  |  🧮 = numerical / trace problem  |  📜 = asked in a previous exam (source in brackets after the question)

---

## 📑 Table of Contents

- [Part A: Core MCQs](#part-a-core-mcqs)
  - [A1. DBMS Basics, Data Models, Architecture](#a1-dbms-basics-data-models-architecture)
  - [A2. Keys and ER Model](#a2-keys-and-er-model)
  - [A3. Functional Dependency and Normalization](#a3-functional-dependency-and-normalization)
  - [A4. SQL: DDL, DML, JOIN, Subquery, Aggregates](#a4-sql-ddl-dml-join-subquery-aggregates)
  - [A5. Views and Indexing (B-Tree, B+ Tree)](#a5-views-and-indexing-b-tree-b-tree)
  - [A6. Transactions, ACID, Serializability, Concurrency, Deadlock](#a6-transactions-acid-serializability-concurrency-deadlock)
- [Part B: Practice Set](#part-b-practice-set)
  - [B1. DBMS Concepts and Architecture](#b1-dbms-concepts-and-architecture)
  - [B2. ER Model and Keys](#b2-er-model-and-keys)
  - [B3. Functional Dependency and Normalization](#b3-functional-dependency-and-normalization)
  - [B4. SQL](#b4-sql)
  - [B5. Relational Algebra](#b5-relational-algebra)
  - [B6. Indexing, Transactions, Concurrency and Recovery](#b6-indexing-transactions-concurrency-and-recovery)
  - [B7. Previous-Exam Questions](#b7-previous-exam-questions)

---

# Part A: Core MCQs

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

# Part B: Practice Set

## B1. DBMS Concepts and Architecture

**61.** Which is **not** an advantage of a DBMS over a file-processing system?
- (a) Reduced redundancy and inconsistency
- (b) Controlled concurrent access
- (c) Lower initial cost and complexity
- (d) Centralised security and integrity

<details><summary>Answer</summary>

**(c) Lower initial cost and complexity:** A DBMS costs more to buy, set up and administer. It pays off through data sharing, integrity, recovery and security.
</details>

**62.** ⭐ The data stored in a database at a **particular moment** is called the:
- (a) Schema
- (b) Instance (database state)
- (c) Metadata
- (d) View

<details><summary>Answer</summary>

**(b) Instance (database state):** The schema is the design, which rarely changes; the instance changes with every insert, update or delete.
</details>

**63.** ⭐ Changing the storage structure (e.g. adding an index or moving files) **without changing the conceptual schema** is:
- (a) Logical data independence
- (b) Physical data independence
- (c) Referential integrity
- (d) Data abstraction failure

<details><summary>Answer</summary>

**(b) Physical data independence:** Physical independence is easier to achieve than logical independence (changing the conceptual schema without affecting external views).
</details>

**64.** SQL is best described as a:
- (a) Procedural language
- (b) Non-procedural (declarative) language
- (c) Machine language
- (d) Markup language

<details><summary>Answer</summary>

**(b) Non-procedural (declarative) language:** You state **what** data you want, and the optimiser decides **how** to get it. Relational algebra is procedural.
</details>

**65.** Codd proposed how many rules (numbered 0 to 12) that a system must satisfy to be fully relational?
- (a) 10
- (b) 12 (13 counting Rule 0)
- (c) 15
- (d) 7

<details><summary>Answer</summary>

**(b) 12 (13 counting Rule 0):** Rule 0 is the foundation rule; Rule 1 is the information rule (all data stored in tables); Rule 2 is guaranteed access.
</details>

**66.** ⭐ 🧮 A relation has 5 attributes and 100 tuples. Its **degree** and **cardinality** are:
- (a) 100 and 5
- (b) 5 and 100
- (c) 5 and 500
- (d) 105 and 5

<details><summary>Answer</summary>

**(b) 5 and 100:** Degree is the number of attributes (columns); cardinality is the number of tuples (rows).
</details>

**67.** A **domain** in the relational model is:
- (a) A table name
- (b) The set of permissible atomic values for an attribute
- (c) A foreign key
- (d) A database server

<details><summary>Answer</summary>

**(b) The set of permissible atomic values for an attribute:** Example: Age is an integer from 18 to 65. 1NF requires the values to be atomic.
</details>

**68.** Which are **TCL** (Transaction Control Language) commands?
- (a) GRANT, REVOKE
- (b) COMMIT, ROLLBACK, SAVEPOINT
- (c) SELECT, INSERT
- (d) CREATE, ALTER

<details><summary>Answer</summary>

**(b) COMMIT, ROLLBACK, SAVEPOINT:** DCL = GRANT and REVOKE; DML = SELECT, INSERT, UPDATE, DELETE; DDL = CREATE, ALTER, DROP, TRUNCATE.
</details>

**69.** ⭐ The **entity integrity** constraint states that:
- (a) A foreign key must match a primary key
- (b) No primary-key attribute may be NULL
- (c) Every column must be unique
- (d) Each table needs an index

<details><summary>Answer</summary>

**(b) No primary-key attribute may be NULL:** Referential integrity is the foreign-key rule: an FK value must match an existing PK value or be NULL.
</details>

**70.** In a **three-tier** architecture, business logic usually sits in the:
- (a) Client
- (b) Application server (middle tier)
- (c) Database server
- (d) Network switch

<details><summary>Answer</summary>

**(b) Application server (middle tier):** Client (presentation) → application server (logic) → database (data). In a two-tier design the client talks to the database directly.
</details>

**71.** Which is a **NoSQL document** database (not an RDBMS)?
- (a) Oracle
- (b) PostgreSQL
- (c) MongoDB
- (d) Microsoft SQL Server

<details><summary>Answer</summary>

**(c) MongoDB:** MongoDB stores JSON-like (BSON) documents. The others are relational.
</details>

**72.** The DBMS component that chooses the most efficient execution plan for a query is the:
- (a) DDL interpreter
- (b) Query optimiser
- (c) Buffer manager
- (d) Log manager

<details><summary>Answer</summary>

**(b) Query optimiser:** It uses statistics and cost estimates to choose join order, join algorithms and index use.
</details>

## B2. ER Model and Keys

**73.** ⭐ Candidate keys that are **not chosen** as the primary key are called:
- (a) Super keys
- (b) Alternate keys
- (c) Foreign keys
- (d) Composite keys

<details><summary>Answer</summary>

**(b) Alternate keys:** Example: Student has candidate keys StudentID and NID. If StudentID is chosen as primary key, NID is the alternate key.
</details>

**74.** A key made of **two or more attributes** is a:
- (a) Surrogate key
- (b) Composite key
- (c) Foreign key
- (d) Partial key

<details><summary>Answer</summary>

**(b) Composite key:** Example: (StudentID, CourseID) in an Enrollment table.
</details>

**75.** A system-generated identifier with no business meaning (e.g. an auto-increment ID) is a:
- (a) Natural key
- (b) Surrogate key
- (c) Candidate key from real data
- (d) Secondary key

<details><summary>Answer</summary>

**(b) Surrogate key:** Surrogate keys stay stable even when business data such as phone or email changes.
</details>

**76.** 🧮 R(A, B, C, D) has candidate keys A and B (each alone). How many super keys does R have?
- (a) 8
- (b) 12
- (c) 16
- (d) 4

<details><summary>Answer</summary>

**(b) 12:** Sets containing A: 2³ = 8. Sets containing B: 8. Sets containing both: 2² = 4. By inclusion-exclusion, 8 + 8 − 4 = 12.
</details>

**77.** ⭐ In an ER diagram, a **multivalued** attribute (e.g. phone numbers) is drawn as a:
- (a) Dashed ellipse
- (b) Double ellipse
- (c) Double rectangle
- (d) Diamond

<details><summary>Answer</summary>

**(b) Double ellipse:** Dashed ellipse = derived attribute; double rectangle = weak entity; diamond = relationship; double diamond = identifying relationship.
</details>

**78.** ⭐ When mapping a **multivalued** attribute to tables, it becomes:
- (a) An extra column in the same table
- (b) A separate table with the owner's key plus the attribute value
- (c) A view
- (d) A comma-separated string column

<details><summary>Answer</summary>

**(b) A separate table with the owner's key plus the attribute value:** Storing several values in one column breaks 1NF.
</details>

**79.** A **1:N** relationship (one Department has many Employees) is mapped by:
- (a) Creating a new relationship table always
- (b) Putting the Department's primary key as a foreign key in the Employee table
- (c) Putting the Employee key in Department
- (d) Merging both entities into one table

<details><summary>Answer</summary>

**(b) Putting the Department's primary key as a foreign key in the Employee table:** The FK goes on the "many" side. Only M:N relationships need a separate relationship table.
</details>

**80.** ⭐ **Total participation** of an entity in a relationship is shown by:
- (a) A single line
- (b) A double line
- (c) A dashed line
- (d) An arrow

<details><summary>Answer</summary>

**(b) A double line:** Example: every Loan must belong to some Customer. Partial participation uses a single line.
</details>

**81.** **Specialisation** in the EER model is a ______ process.
- (a) Bottom-up
- (b) Top-down
- (c) Random
- (d) Recursive

<details><summary>Answer</summary>

**(b) Top-down:** It defines sub-classes from a super-class (Employee → Manager, Engineer). Generalisation is bottom-up.
</details>

**82.** A relationship that involves **three** entity sets is called:
- (a) Unary
- (b) Binary
- (c) Ternary
- (d) Recursive

<details><summary>Answer</summary>

**(c) Ternary:** A unary (recursive) relationship links an entity set to itself, e.g. Employee *manages* Employee.
</details>

**83.** ⭐ `ON DELETE CASCADE` on a foreign key means:
- (a) Deleting a parent row is blocked
- (b) Deleting a parent row automatically deletes the matching child rows
- (c) Child foreign keys become NULL
- (d) The parent table is dropped

<details><summary>Answer</summary>

**(b) Deleting a parent row automatically deletes the matching child rows:** `ON DELETE SET NULL` sets the child FKs to NULL instead. `RESTRICT` / `NO ACTION` blocks the delete.
</details>

**84.** A foreign key:
- (a) Can never be NULL
- (b) May be NULL (unless declared NOT NULL) and may reference its own table
- (c) Must be the primary key of its own table
- (d) Must be unique

<details><summary>Answer</summary>

**(b) May be NULL (unless declared NOT NULL) and may reference its own table:** A self-referencing example is Employee.manager_id → Employee.id.
</details>

## B3. Functional Dependency and Normalization

**85.** ⭐ A functional dependency X → Y is **trivial** if:
- (a) X is a key
- (b) Y ⊆ X
- (c) X ∩ Y = ∅
- (d) Y is a key

<details><summary>Answer</summary>

**(b) Y ⊆ X:** Example: {A, B} → A always holds, so it carries no information.
</details>

**86.** Which inference rule is **derived** (not one of Armstrong's three axioms)?
- (a) Reflexivity
- (b) Augmentation
- (c) Transitivity
- (d) Union

<details><summary>Answer</summary>

**(d) Union:** The axioms are reflexivity, augmentation and transitivity. Union, decomposition and pseudo-transitivity are derived from them.
</details>

**87.** ⭐ 🧮 R(A, B, C, D, E) with F = {A → B, BC → D, D → E}. A candidate key of R is:
- (a) A
- (b) AC
- (c) BC
- (d) AD

<details><summary>Answer</summary>

**(b) AC:** {A, C}⁺: A → B gives ABC; BC → D gives ABCD; D → E gives ABCDE, which is all attributes. Neither A nor C alone reaches everything, and both appear on no right-hand side, so they must be in every key.
</details>

**88.** 🧮 R(A, B, C) with F = {A → B, B → C, C → A}. The candidate keys are:
- (a) A only
- (b) A and B only
- (c) A, B and C (each alone)
- (d) ABC only

<details><summary>Answer</summary>

**(c) A, B and C (each alone):** The dependencies form a cycle, so each attribute alone determines all the others.
</details>

**89.** ⭐ 🧮 R(StudentID, CourseID, StudentName, Grade) has key (StudentID, CourseID) and StudentID → StudentName. The highest normal form of R is:
- (a) 1NF
- (b) 2NF
- (c) 3NF
- (d) BCNF

<details><summary>Answer</summary>

**(a) 1NF:** StudentName depends on only part of the key (a partial dependency), which violates 2NF.
</details>

**90.** ⭐ 🧮 R(A, B, C) has key A and F = {A → B, B → C}. The highest normal form of R is:
- (a) 1NF
- (b) 2NF
- (c) 3NF
- (d) BCNF

<details><summary>Answer</summary>

**(b) 2NF:** With a single-attribute key there are no partial dependencies, so R is in 2NF. A → B → C is a transitive dependency of the non-prime C, which violates 3NF.
</details>

**91.** Any relation with exactly **two attributes** is always in:
- (a) 1NF only
- (b) 2NF only
- (c) 3NF but not BCNF
- (d) BCNF

<details><summary>Answer</summary>

**(d) BCNF:** Every non-trivial FD is A → B or B → A, and its left side is then a key.
</details>

**92.** ⭐ Which is TRUE about decomposing into 3NF and BCNF?
- (a) BCNF decomposition is always dependency-preserving
- (b) 3NF decomposition can always be both lossless and dependency-preserving; BCNF sometimes loses dependency preservation
- (c) Neither can be lossless
- (d) 3NF always loses data

<details><summary>Answer</summary>

**(b) 3NF decomposition can always be both lossless and dependency-preserving; BCNF sometimes loses dependency preservation:** This is why 3NF is often accepted in practice.
</details>

**93.** A relation is in 3NF if, for every non-trivial FD X → A:
- (a) X is a superkey, or A is a prime attribute
- (b) X is a superkey only
- (c) A is a key
- (d) X is a single attribute

<details><summary>Answer</summary>

**(a) X is a superkey, or A is a prime attribute:** BCNF drops the "or A is prime" escape, so it is stricter.
</details>

**94.** 🧮 R(A, B, C) with F = {A → B}. Which decomposition is **lossless**?
- (a) R1(A, B), R2(B, C)
- (b) R1(A, B), R2(A, C)
- (c) R1(A), R2(B, C)
- (d) R1(B), R2(A, C)

<details><summary>Answer</summary>

**(b) R1(A, B), R2(A, C):** The common attribute A is a key of R1(A, B), because A → B. In (a), the common attribute B determines nothing.
</details>

**95.** The **5th Normal Form (5NF)** is also called:
- (a) Domain-Key NF
- (b) Project-Join Normal Form (PJNF), which handles join dependencies
- (c) Boyce-Codd NF
- (d) Elementary Key NF

<details><summary>Answer</summary>

**(b) Project-Join Normal Form (PJNF), which handles join dependencies:** 4NF removes non-trivial multivalued dependencies (written A →→ B).
</details>

**96.** **Denormalisation** is:
- (a) A mistake that should never be made
- (b) Deliberately adding redundancy to speed up read-heavy queries
- (c) Converting to 1NF
- (d) Removing all keys

<details><summary>Answer</summary>

**(b) Deliberately adding redundancy to speed up read-heavy queries:** It is common in data warehouses (star schemas) and reporting tables. The trade-off is more complex updates.
</details>

**97.** A **canonical (minimal) cover** of a set of FDs has:
- (a) Every FD with a multi-attribute right side
- (b) No extraneous attributes, no redundant FDs, and (usually) a single attribute on each right side
- (c) Only trivial FDs
- (d) Exactly one FD

<details><summary>Answer</summary>

**(b) No extraneous attributes, no redundant FDs, and (usually) a single attribute on each right side:** It is the starting point for the 3NF synthesis algorithm.
</details>

## B4. SQL

**98.** ⭐ 🧮 For the questions in this section, table **Emp** is:
```text
id | name   | dept | salary
1  | Rahim  | IT   | 50000
2  | Karim  | IT   | 60000
3  | Salma  | HR   | 45000
4  | Nadia  | HR   | NULL
5  | Tanvir | FIN  | 70000
```
`SELECT COUNT(salary) FROM Emp;` returns:
- (a) 5
- (b) 4
- (c) 3
- (d) NULL

<details><summary>Answer</summary>

**(b) 4:** `COUNT(column)` skips NULLs; `COUNT(*)` would return 5.
</details>

**99.** ⭐ 🧮 (Emp table above) `SELECT AVG(salary) FROM Emp;` returns:
- (a) 45000
- (b) 56250
- (c) 50000
- (d) NULL

<details><summary>Answer</summary>

**(b) 56250:** NULL is ignored: (50000 + 60000 + 45000 + 70000) ÷ 4 = 56250. `AVG(COALESCE(salary, 0))` would divide by 5, giving 45000.
</details>

**100.** 🧮 (Emp) `SELECT dept, COUNT(*) FROM Emp GROUP BY dept HAVING COUNT(*) > 1;` returns how many rows?
- (a) 1
- (b) 2
- (c) 3
- (d) 5

<details><summary>Answer</summary>

**(b) 2:** IT has 2 and HR has 2 (the NULL salary row still counts in `COUNT(*)`); FIN has 1 and is filtered out.
</details>

**101.** ⭐ 🧮 (Emp) `SELECT MAX(salary) FROM Emp WHERE salary < (SELECT MAX(salary) FROM Emp);` returns:
- (a) 70000
- (b) 60000
- (c) 50000
- (d) 45000

<details><summary>Answer</summary>

**(b) 60000:** This is the classic **second highest salary** query: the largest value below 70000.
</details>

**102.** 🧮 (Emp) `SELECT name FROM Emp WHERE salary BETWEEN 45000 AND 60000;` returns how many rows?
- (a) 1
- (b) 2
- (c) 3
- (d) 4

<details><summary>Answer</summary>

**(c) 3:** BETWEEN is inclusive at both ends: Rahim, Karim and Salma. NULL is never between anything.
</details>

**103.** 🧮 (Emp) `SELECT COUNT(DISTINCT dept) FROM Emp;` returns:
- (a) 5
- (b) 3
- (c) 2
- (d) 1

<details><summary>Answer</summary>

**(b) 3:** IT, HR and FIN.
</details>

**104.** ⭐ 🧮 (Emp) `SELECT name FROM Emp WHERE salary NOT IN (50000, 60000);` returns:
- (a) Salma, Tanvir
- (b) Salma, Nadia, Tanvir
- (c) Nadia only
- (d) No rows

<details><summary>Answer</summary>

**(a) Salma, Tanvir:** For Nadia, `NULL NOT IN (...)` evaluates to UNKNOWN, so the row is not returned. NULLs drop out of comparisons.
</details>

**105.** 🧮 (Emp) `SELECT name FROM Emp WHERE name LIKE '%a';` returns:
- (a) Rahim, Karim
- (b) Salma, Nadia
- (c) Salma, Nadia, Tanvir
- (d) All five

<details><summary>Answer</summary>

**(b) Salma, Nadia:** `%a` means the name ends with "a".
</details>

**106.** 🧮 (Emp) `SELECT name FROM Emp ORDER BY salary DESC LIMIT 1;` returns:
- (a) Rahim
- (b) Karim
- (c) Tanvir
- (d) Nadia

<details><summary>Answer</summary>

**(c) Tanvir:** The highest salary is 70000. `LIMIT` (MySQL, PostgreSQL, SQLite) corresponds to `TOP` in SQL Server and `FETCH FIRST` in Oracle and standard SQL.
</details>

**107.** ⭐ 🧮 (Emp) plus **Dept**(code, dname) holding rows IT, HR, ADM. `SELECT * FROM Emp e INNER JOIN Dept d ON e.dept = d.code;` returns how many rows?
- (a) 3
- (b) 4
- (c) 5
- (d) 6

<details><summary>Answer</summary>

**(b) 4:** Rahim, Karim (IT) and Salma, Nadia (HR) match. Tanvir (FIN) and ADM have no partner.
</details>

**108.** 🧮 (Same Emp and Dept) a **FULL OUTER JOIN** on `e.dept = d.code` returns how many rows?
- (a) 4
- (b) 5
- (c) 6
- (d) 15

<details><summary>Answer</summary>

**(c) 6:** 4 matched rows + Tanvir (no dept row) + ADM (no employee) = 6. A LEFT JOIN from Emp gives 5; a CROSS JOIN gives 15.
</details>

**109.** 🧮 (Emp) `SELECT name FROM Emp WHERE salary > ALL (SELECT salary FROM Emp WHERE dept = 'IT');` returns:
- (a) Karim
- (b) Tanvir
- (c) Karim, Tanvir
- (d) No rows

<details><summary>Answer</summary>

**(b) Tanvir:** It needs a salary greater than both 50000 and 60000. `> ANY` would need only one: Karim and Tanvir.
</details>

**110.** ⭐ Why does `SELECT dept FROM Emp WHERE AVG(salary) > 50000 GROUP BY dept;` fail?
- (a) GROUP BY must come before SELECT
- (b) Aggregate functions are not allowed in WHERE; use HAVING
- (c) AVG does not exist
- (d) dept must be numeric

<details><summary>Answer</summary>

**(b) Aggregate functions are not allowed in WHERE; use HAVING:** WHERE filters rows **before** grouping. Correct form: `GROUP BY dept HAVING AVG(salary) > 50000`.
</details>

**111.** `SELECT 5 + NULL;` and the condition `NULL = NULL` give:
- (a) 5 and TRUE
- (b) NULL and UNKNOWN (treated as not true)
- (c) 0 and FALSE
- (d) Error

<details><summary>Answer</summary>

**(b) NULL and UNKNOWN (treated as not true):** Any arithmetic with NULL gives NULL. Use `IS NULL` / `IS NOT NULL` to test for NULL.
</details>

**112.** `COALESCE(a, b, c)` returns:
- (a) The sum of its arguments
- (b) The first non-NULL argument
- (c) The last argument
- (d) NULL always

<details><summary>Answer</summary>

**(b) The first non-NULL argument:** Oracle's `NVL(x, y)` and SQL Server's `ISNULL(x, y)` are two-argument versions.
</details>

**113.** `EXISTS (subquery)` is TRUE when:
- (a) The subquery returns exactly one row
- (b) The subquery returns at least one row
- (c) The subquery returns no NULLs
- (d) The subquery is uncorrelated

<details><summary>Answer</summary>

**(b) The subquery returns at least one row:** It stops at the first matching row, which often makes it efficient with a correlated subquery.
</details>

**114.** The SQL set operator that returns rows found in **both** queries is:
- (a) UNION
- (b) INTERSECT
- (c) EXCEPT / MINUS
- (d) JOIN

<details><summary>Answer</summary>

**(b) INTERSECT:** EXCEPT (MINUS in Oracle) returns rows in the first query but not the second. All set operators need union-compatible columns.
</details>

**115.** ⭐ 🧮 Salaries 100, 90, 90, 80 ordered descending. `RANK()` and `DENSE_RANK()` assign to the value 80:
- (a) 4 and 3
- (b) 3 and 3
- (c) 4 and 4
- (d) 3 and 4

<details><summary>Answer</summary>

**(a) 4 and 3:** RANK leaves a gap after a tie (1, 2, 2, 4); DENSE_RANK does not (1, 2, 2, 3). ROW_NUMBER gives 1, 2, 3, 4.
</details>

**116.** A **trigger** differs from a stored procedure in that a trigger:
- (a) Must be called explicitly
- (b) Runs automatically when a specified event (INSERT, UPDATE, DELETE) occurs on a table
- (c) Cannot contain SQL
- (d) Returns a result set to the client

<details><summary>Answer</summary>

**(b) Runs automatically when a specified event (INSERT, UPDATE, DELETE) occurs on a table:** Triggers are used for auditing, enforcing complex constraints and maintaining derived data.
</details>

**117.** `CHAR(10)` vs `VARCHAR(10)`:
- (a) CHAR is variable-length, VARCHAR is fixed-length
- (b) CHAR is fixed-length (space-padded); VARCHAR stores only the actual length
- (c) They are identical
- (d) VARCHAR cannot hold digits

<details><summary>Answer</summary>

**(b) CHAR is fixed-length (space-padded); VARCHAR stores only the actual length:** CHAR suits fixed-size codes (e.g. country code 'BD'); VARCHAR suits names.
</details>

**118.** Declaring a PRIMARY KEY on a column automatically:
- (a) Creates a unique index and a NOT NULL constraint
- (b) Creates a foreign key
- (c) Sorts the table alphabetically
- (d) Allows duplicates

<details><summary>Answer</summary>

**(a) Creates a unique index and a NOT NULL constraint:** Most DBMSs also make it the clustered index by default (e.g. SQL Server, MySQL InnoDB).
</details>

**119.** The **CHECK** constraint is used to:
- (a) Link two tables
- (b) Restrict column values to those satisfying a condition, e.g. `CHECK (age >= 18)`
- (c) Speed up queries
- (d) Encrypt a column

<details><summary>Answer</summary>

**(b) Restrict column values to those satisfying a condition, e.g. `CHECK (age >= 18)`:** The other constraints are NOT NULL, UNIQUE, PRIMARY KEY, FOREIGN KEY and DEFAULT.
</details>

## B5. Relational Algebra

**120.** 🧮 R has 3 attributes and 10 tuples; S has 4 attributes and 5 tuples. R × S has:
- (a) 7 attributes, 50 tuples
- (b) 12 attributes, 15 tuples
- (c) 7 attributes, 15 tuples
- (d) 12 attributes, 50 tuples

<details><summary>Answer</summary>

**(a) 7 attributes, 50 tuples:** Cartesian product: attributes add (3 + 4); tuples multiply (10 × 5).
</details>

**121.** ⭐ "Find students who have taken **all** courses" is expressed using the:
- (a) Union operator
- (b) Division operator (÷)
- (c) Selection operator
- (d) Rename operator

<details><summary>Answer</summary>

**(b) Division operator (÷):** Enrolled(sid, cid) ÷ π_cid(Course). In SQL it needs a double `NOT EXISTS`.
</details>

**122.** Which is **not** a fundamental relational algebra operation?
- (a) Selection (σ)
- (b) Set difference (−)
- (c) Cartesian product (×)
- (d) Natural join (⋈)

<details><summary>Answer</summary>

**(d) Natural join (⋈):** The fundamental operations are σ, π, ∪, −, × and ρ. Join, intersection and division are derived from them.
</details>

**123.** The **rename** operator in relational algebra is:
- (a) σ
- (b) π
- (c) ρ
- (d) δ

<details><summary>Answer</summary>

**(c) ρ:** Example: ρ_S(R) renames relation R to S. It is needed for self-joins.
</details>

**124.** For R ∪ S to be valid, R and S must be:
- (a) The same size
- (b) Union-compatible: same number of attributes with matching domains
- (c) Disjoint
- (d) Indexed

<details><summary>Answer</summary>

**(b) Union-compatible: same number of attributes with matching domains:** The same rule applies to intersection and difference.
</details>

**125.** 🧮 (Emp table from the SQL section) π_dept(Emp) returns how many tuples?
- (a) 5
- (b) 3
- (c) 2
- (d) 1

<details><summary>Answer</summary>

**(b) 3:** Relational algebra works on sets, so duplicates are removed. SQL `SELECT dept` keeps duplicates (5 rows) unless you add DISTINCT.
</details>

**126.** Tuple relational calculus is:
- (a) Procedural
- (b) Non-procedural (declarative)
- (c) A storage structure
- (d) An indexing method

<details><summary>Answer</summary>

**(b) Non-procedural (declarative):** Example: {t | t ∈ Emp ∧ t.salary > 50000}. Codd showed that relational algebra and safe relational calculus are equally expressive.
</details>

## B6. Indexing, Transactions, Concurrency and Recovery

**127.** ⭐ A **sparse** index:
- (a) Has an entry for every record
- (b) Has entries for only some search-key values and requires the file to be sorted on that key
- (c) Cannot be used for primary keys
- (d) Is always a hash index

<details><summary>Answer</summary>

**(b) Has entries for only some search-key values and requires the file to be sorted on that key:** A dense index has an entry for every search-key value. Secondary indexes must be dense.
</details>

**128.** **Extendible hashing** is an example of:
- (a) Static hashing
- (b) Dynamic hashing, where the directory grows as buckets split
- (c) Tree indexing
- (d) Bitmap indexing

<details><summary>Answer</summary>

**(b) Dynamic hashing, where the directory grows as buckets split:** It avoids rehashing the whole file when it grows. Linear hashing is another dynamic scheme.
</details>

**129.** The main **disadvantage** of creating many indexes on a table is:
- (a) Slower SELECTs
- (b) Slower INSERT, UPDATE and DELETE plus extra storage
- (c) Data loss
- (d) Lost referential integrity

<details><summary>Answer</summary>

**(b) Slower INSERT, UPDATE and DELETE plus extra storage:** Every index must be updated whenever the data changes.
</details>

**130.** ⭐ Two transactions read the same balance, and both write back their own update, so one update is overwritten. This is the:
- (a) Dirty read problem
- (b) Lost update problem
- (c) Phantom problem
- (d) Deadlock

<details><summary>Answer</summary>

**(b) Lost update problem:** It is prevented by locking (an exclusive lock before update) or by optimistic version checks.
</details>

**131.** ⭐ Which lock modes are **compatible** with each other?
- (a) Shared and Exclusive
- (b) Shared and Shared
- (c) Exclusive and Exclusive
- (d) No modes are ever compatible

<details><summary>Answer</summary>

**(b) Shared and Shared:** Many transactions can read (S) at once; a write (X) needs exclusive access.
</details>

**132.** **Strict 2PL** holds all **exclusive** locks until the transaction commits or aborts. This guarantees:
- (a) Deadlock freedom
- (b) Serializable and cascadeless (strict) schedules
- (c) No locking overhead
- (d) Starvation freedom

<details><summary>Answer</summary>

**(b) Serializable and cascadeless (strict) schedules:** Strict 2PL still allows deadlocks. Rigorous 2PL holds all locks (shared too) until commit.
</details>

**133.** ⭐ In the **wound-wait** scheme, when an older transaction requests a lock held by a younger one:
- (a) The older transaction waits
- (b) The younger transaction is rolled back ("wounded")
- (c) Both abort
- (d) The request is ignored

<details><summary>Answer</summary>

**(b) The younger transaction is rolled back ("wounded"):** Wound-wait is pre-emptive: an older transaction wounds a younger holder, while a younger requester simply waits. In wait-die, an older requester waits and a younger requester dies.
</details>

**134.** Deadlock **detection** in a DBMS is usually done by finding a cycle in the:
- (a) Precedence graph
- (b) Wait-for graph
- (c) ER diagram
- (d) B+ tree

<details><summary>Answer</summary>

**(b) Wait-for graph:** The DBMS picks a victim, usually the cheapest to roll back, to break the cycle.
</details>

**135.** The **timestamp-ordering** protocol ensures serializability by:
- (a) Locking every item
- (b) Ordering conflicting operations by the transactions' start timestamps
- (c) Running transactions one at a time
- (d) Using checkpoints

<details><summary>Answer</summary>

**(b) Ordering conflicting operations by the transactions' start timestamps:** Thomas's write rule refines it by ignoring obsolete writes instead of aborting.
</details>

**136.** ⭐ 🧮 Schedule: R1(A), W2(A), W1(A). Is it conflict serializable?
- (a) Yes, equivalent to T1 → T2
- (b) Yes, equivalent to T2 → T1
- (c) No, its precedence graph has a cycle
- (d) It has only one transaction

<details><summary>Answer</summary>

**(c) No, its precedence graph has a cycle:** R1(A) before W2(A) gives the edge T1 → T2; W2(A) before W1(A) gives the edge T2 → T1. The cycle means it is not conflict serializable (this is the lost-update pattern).
</details>

**137.** 🧮 The number of different **serial** schedules of 3 transactions is:
- (a) 3
- (b) 6
- (c) 9
- (d) 27

<details><summary>Answer</summary>

**(b) 6:** 3! = 6 orderings.
</details>

**138.** A **checkpoint** in log-based recovery:
- (a) Deletes the log
- (b) Limits how much of the log must be scanned after a crash
- (c) Commits all active transactions
- (d) Locks the database

<details><summary>Answer</summary>

**(b) Limits how much of the log must be scanned after a crash:** Changes from transactions committed before the checkpoint are already on disk, so they need no REDO.
</details>

**139.** ⭐ After a crash, log-based recovery:
- (a) Undoes committed transactions and redoes uncommitted ones
- (b) Redoes committed transactions and undoes uncommitted ones
- (c) Redoes everything
- (d) Ignores the log

<details><summary>Answer</summary>

**(b) Redoes committed transactions and undoes uncommitted ones:** REDO makes committed work durable; UNDO removes partial work, providing atomicity. ARIES is the standard algorithm.
</details>

**140.** **Shadow paging** recovery:
- (a) Keeps a log of every update
- (b) Keeps a shadow copy of the page table and switches to the new one atomically at commit
- (c) Uses no disk
- (d) Needs two-phase locking

<details><summary>Answer</summary>

**(b) Keeps a shadow copy of the page table and switches to the new one atomically at commit:** It needs no UNDO or REDO, but it fragments data and complicates concurrency.
</details>

**141.** ⭐ The isolation level **READ COMMITTED** prevents:
- (a) Dirty reads only
- (b) Dirty and non-repeatable reads
- (c) All anomalies
- (d) Nothing

<details><summary>Answer</summary>

**(a) Dirty reads only:** Non-repeatable and phantom reads can still happen. REPEATABLE READ adds protection against non-repeatable reads; SERIALIZABLE prevents all three.
</details>

**142.** The **two-phase commit (2PC)** protocol is used to:
- (a) Lock data in two phases
- (b) Make a transaction spanning several database sites commit atomically at all sites or none
- (c) Back up databases twice
- (d) Normalise in two steps

<details><summary>Answer</summary>

**(b) Make a transaction spanning several database sites commit atomically at all sites or none:** Phase 1: the coordinator asks the participants to prepare and vote. Phase 2: it sends global commit or abort. Do not confuse it with two-phase **locking** (2PL).
</details>

**143.** ⭐ The **CAP theorem** says a distributed data store cannot guarantee all three at once during a network partition:
- (a) Concurrency, Atomicity, Persistence
- (b) Consistency, Availability, Partition tolerance
- (c) Cost, Accuracy, Performance
- (d) Commit, Abort, Prepare

<details><summary>Answer</summary>

**(b) Consistency, Availability, Partition tolerance:** When a partition happens, a system must choose consistency (CP, e.g. HBase) or availability (AP, e.g. Cassandra).
</details>

## B7. Previous-Exam Questions

Questions from the **BB AD (ICT) 2025**, **BB Assistant Programmer 2023** and **49th BCS Computer Science (2025)** papers. Already in this bank: NoSQL document database (Q71), primary key properties (Q11), metadata (Q8), B+ tree leaves hold the data (Q46), DELETE vs TRUNCATE vs DROP (Q30).

**144.** ⭐ 📜 Which is **not** an ACID property? *(49th BCS CS 2025)*
- (a) Authenticity
- (b) Consistency
- (c) Isolation
- (d) Durability

<details><summary>Answer</summary>

**(a) Authenticity:** ACID = Atomicity, Consistency, Isolation, Durability. Authenticity is a security goal.
</details>

**145.** ⭐ 📜 Money is debited from A but never credited to B. Which ACID property has been violated? *(BB AD ICT 2025)*
- (a) Atomicity
- (b) Consistency
- (c) Isolation
- (d) Durability

<details><summary>Answer</summary>

**(a) Atomicity:** A transfer must happen completely or not at all; the recovery manager undoes the partial debit.
</details>

**146.** 📜 "Either all of its operations are executed or none" describes: *(49th BCS CS 2025)*
- (a) Consistency
- (b) Isolation
- (c) Atomicity
- (d) Durability

<details><summary>Answer</summary>

**(c) Atomicity:** Atomicity treats a transaction as one indivisible unit.
</details>

**147.** 📜 Which ACID property keeps a committed transaction's changes after a system failure? *(BB AD ICT 2025)*
- (a) Atomicity
- (b) Consistency
- (c) Isolation
- (d) Durability

<details><summary>Answer</summary>

**(d) Durability:** Durability is ensured by the redo log/write-ahead logging.
</details>

**148.** ⭐ 📜 Which clause of an SQL query is processed **first**? *(BB AD ICT 2025)*
- (a) WHERE
- (b) SELECT
- (c) FROM
- (d) ORDER BY

<details><summary>Answer</summary>

**(c) FROM:** Logical order: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY.
</details>

**149.** ⭐ 📜 Which is a **DML** command? *(BB AD ICT 2025)*
- (a) CREATE
- (b) DELETE
- (c) DROP
- (d) ALTER

<details><summary>Answer</summary>

**(b) DELETE:** DML = SELECT, INSERT, UPDATE, DELETE. CREATE, DROP and ALTER are DDL.
</details>

**150.** 📜 Which is a **DDL** command? *(BB AD ICT 2025)*
- (a) SELECT
- (b) INSERT
- (c) UPDATE
- (d) CREATE

<details><summary>Answer</summary>

**(d) CREATE:** DDL defines structure: CREATE, ALTER, DROP, TRUNCATE, RENAME.
</details>

**151.** ⭐ 📜 Which makes data access from a database **faster**? *(BB AD ICT 2025; also 49th BCS CS 2025)*
- (a) Indexing
- (b) Normalization
- (c) Denormalization
- (d) All of the above

<details><summary>Answer</summary>

**(a) Indexing:** An index (B+ tree or hash) locates rows without a full table scan. Denormalisation can also speed some reads, but the standard answer is indexing.
</details>

**152.** 📜 The ability to change the schema at one level without changing the next higher level is data: *(49th BCS CS 2025)*
- (a) Binding
- (b) Abstraction
- (c) Mapping
- (d) Independence

<details><summary>Answer</summary>

**(d) Independence:** Physical data independence (internal → conceptual) and logical data independence (conceptual → external).
</details>

**153.** 📜 Which command makes all changes of the current transaction permanent? *(49th BCS CS 2025)*
- (a) SAVEPOINT
- (b) COMMIT
- (c) SAVE
- (d) ROLLBACK

<details><summary>Answer</summary>

**(b) COMMIT:** COMMIT ends the transaction and makes its changes durable; ROLLBACK undoes them; SAVEPOINT marks a point inside a transaction.
</details>

**154.** 📜 Which reduces redundancy and improves data integrity? *(49th BCS CS 2025)*
- (a) Indexing
- (b) Normalization
- (c) Denormalization
- (d) Partitioning

<details><summary>Answer</summary>

**(b) Normalization:** Normalisation decomposes tables (1NF → BCNF) to remove redundancy and insert/update/delete anomalies.
</details>

**155.** 🧮 📜 Table EMPLOYEE has 10 rows and a UNIQUE, non-NULL SALARY column. What does this return? *(BB Asst. Programmer 2023)*
```sql
SELECT COUNT(*) FROM EMPLOYEE
WHERE SALARY > ALL (SELECT SALARY FROM EMPLOYEE);
```
- (a) 10
- (b) 9
- (c) 5
- (d) 0

<details><summary>Answer</summary>

**(d) 0:** No salary is greater than **all** salaries, including itself, so the count is 0.
</details>

**156.** ⭐ 📜 Schema (Acc_no, Branch_name, Acc_name, Balance, Branch_city, Assets) with Branch_name → Branch_city, Assets is decomposed into Account(**Acc_no**, Acc_name, Balance, Branch_name) and Branch(**Branch_name**, Branch_city, Assets). The foreign key is: *(BB AD ICT 2025 written)*
- (a) Acc_no in Branch
- (b) Branch_name in Account
- (c) Assets in Account
- (d) Branch_city in Branch

<details><summary>Answer</summary>

**(b) Branch_name in Account:** Account.Branch_name refers to the primary key of Branch. The split removes the transitive dependency Acc_no → Branch_name → Branch_city, Assets, so both tables are in 3NF.
</details>
