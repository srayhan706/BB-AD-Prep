# 🗄️ Database Management System: Detailed Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **2 of 12** · 🔴 **P1** · about **6–8 of 70** Preliminary MCQs, plus SQL queries, normalisation and transaction questions in the 150-mark written paper.\
> **Syllabus sub-topics:** DBMS concepts and architecture · ER model · Relational model and keys · Relational algebra · SQL (DDL, DML, joins, subqueries, views) · Functional dependency and normalisation · Transactions and ACID · Concurrency control · Recovery · Indexing (B/B+ tree, hashing) · Distributed databases and NoSQL · Database security.\
> **Practice after reading:** `Preliminary/ICT/05 - Database Management System/DBMS_MCQ` · **Written model answers:** `Written/ICT/03 - Database Management System/DBMS_Written`\
> **Priority key:** 🔴 P1 = must know, asked almost every year · 🟠 P2 = know well · 🟢 P3 = read once. **📝** marks a point that is often asked as an MCQ. All SQL outputs below were checked by running them.

---

## 📑 Contents

1. 🟠 Database basics and DBMS architecture
2. 🟠 ER model
3. 🔴 Relational model, keys and integrity constraints
4. 🟠 Relational algebra and calculus
5. 🔴 SQL: commands, constraints and queries
6. 🔴 SQL: joins, subqueries, views and classic queries
7. 🔴 Functional dependencies
8. 🔴 Normalisation
9. 🔴 Transactions and ACID
10. 🟠 Schedules and serializability
11. 🟠 Concurrency control
12. 🟢 Recovery
13. 🟠 Indexing, file organisation and query processing
14. 🟢 Distributed databases, NoSQL and database security
15. ⚠️ Exam traps and quick revision

---

## 🟠 1. Database basics and DBMS architecture

### 1.1 Key terms

- **Data:** raw facts (e.g. `5000`, `Rahim`). **Information:** processed, meaningful data ("Rahim's balance is Tk 5,000").
- **Database:** an organised, related collection of data stored so it can be accessed and updated efficiently.
- **DBMS (Database Management System):** software that creates, stores, retrieves and controls access to a database: Oracle, MySQL, PostgreSQL, SQL Server, IBM Db2. **RDBMS** = DBMS based on the relational (table) model.
- **Database system** = database + DBMS + application programs.
- **Metadata** ("data about data") is kept in the **data dictionary / system catalog**: table names, column types, constraints, users, privileges.

### 1.2 File system vs DBMS

Before DBMSs, each application kept its own files. The problems this caused are exactly what a DBMS solves.

| Problem in file systems | How a DBMS solves it |
|---|---|
| **Data redundancy** (same data in many files) | Central, integrated storage; normalisation |
| **Data inconsistency** (copies disagree) | One copy, constraints |
| Difficult data access (new program for every query) | Query language (SQL) |
| Data isolation (many formats) | One data model |
| **Integrity problems** (rules buried in code) | Declarative constraints (CHECK, FOREIGN KEY) |
| **Atomicity problems** (half-finished transfers) | Transactions (ACID) |
| **Concurrent-access anomalies** | Concurrency control (locks) |
| **Security problems** | Users, roles, GRANT/REVOKE |
| No crash recovery | Logs, backup and recovery |

**Disadvantages of a DBMS:** cost of software, hardware and staff; complexity; a central failure point; some overhead for small, simple applications.

### 1.3 People around a database

- **DBA (Database Administrator):** defines the schema, storage structure, access rights, backup and recovery, performance tuning. In a bank the DBA is central to core-banking stability.
- **Database designers:** design the conceptual and logical schema.
- **Application programmers:** write programs that use the database.
- **End users:** naive users (bank teller using forms), sophisticated users (analysts writing queries).

### 1.4 Three-schema architecture (ANSI/SPARC)

```
   External level     View 1 (Teller)    View 2 (Loan officer)    View 3 (Auditor)
                             \                   |                    /
                              \      external/conceptual mapping     /
   Conceptual level                 Logical schema: all tables,
                                    columns, relationships, constraints
                                                 |
                                     conceptual/internal mapping
   Internal level                   Physical storage: files, indexes,
                                    blocks, compression
```

| Level | Describes | Who uses it |
|---|---|---|
| **External (view)** | Part of the database a user group sees | End users |
| **Conceptual (logical)** | Whole database: entities, attributes, relationships, constraints | DBA, designers |
| **Internal (physical)** | How data is stored: files, indexes, access paths | DBA, DBMS |

**Data independence** = changing one level without changing the level above:
- **Physical data independence:** change the internal schema (add an index, move files) without changing the conceptual schema. **Easier** to achieve.
- **Logical data independence:** change the conceptual schema (add a column or table) without changing external views or programs. **Harder** to achieve.

📝 Schema = the **design** (changes rarely, the "intension"). Instance = the **data at a moment** (changes constantly, the "extension").

### 1.5 Data models

| Model | Structure | Example |
|---|---|---|
| Hierarchical | Tree (parent–child, 1:N only) | IBM IMS |
| Network | Graph (records linked by sets, M:N possible) | IDMS (CODASYL) |
| **Relational** | Tables (relations) | Oracle, MySQL (E. F. **Codd, 1970**) |
| Object-oriented / object-relational | Objects with methods | PostgreSQL (object-relational) |
| ER model | Conceptual design diagrams | Used for design, not storage |
| NoSQL | Key-value, document, column-family, graph | MongoDB, Cassandra |

📝 Codd also published **12 rules** (numbered 0–12, so 13 in total) that define a fully relational DBMS, e.g. the information rule (all data in tables) and the guaranteed-access rule (table + primary key + column reaches any value).

### 1.6 DBMS languages and components

- **DDL** (define structure) · **DML** (manipulate data) · **DCL** (control access) · **TCL** (control transactions). DML can be **procedural** (say how: relational algebra) or **non-procedural/declarative** (say what: SQL).
- **Components:** query processor (DDL interpreter, DML compiler, **query optimiser**), storage manager (buffer manager, file manager, authorisation and integrity manager, transaction manager), disk storage (data files, data dictionary, indexes).
- **Architectures:** 1-tier (DB on the user's machine) · **2-tier** (client application talks directly to the DB server) · **3-tier** (client → application server → DB server; used in online banking).

---

## 🟠 2. ER model

### 2.1 Building blocks

The **Entity-Relationship model** (Peter **Chen, 1976**) describes data at the conceptual level.

- **Entity:** a real-world object that can be distinguished (a customer, an account). **Entity set:** all entities of the same type.
- **Attribute:** a property of an entity.
- **Relationship:** an association between entities (Customer *holds* Account).

| Attribute type | Meaning | Example | ER symbol |
|---|---|---|---|
| Simple (atomic) | Cannot be divided | Age | Ellipse |
| **Composite** | Made of sub-parts | Name → first, last | Ellipse with sub-ellipses |
| Single-valued | One value | Date of birth | Ellipse |
| **Multivalued** | Many values | Phone numbers | **Double ellipse** |
| **Derived** | Computed from others | Age (from DOB) | **Dashed ellipse** |
| **Key** | Uniquely identifies | Account number | **Underlined** |

| ER symbol | Meaning |
|---|---|
| Rectangle | Strong entity |
| **Double rectangle** | **Weak entity** |
| Diamond | Relationship |
| **Double diamond** | Identifying relationship (of a weak entity) |
| Double line | Total participation |
| Dashed underline | Partial key (discriminator) of a weak entity |

### 2.2 Cardinality and participation

- **Cardinality (mapping) ratio:** 1:1 (person–passport), 1:N (branch–accounts), M:N (customer–account, since joint accounts exist).
- **Participation:** **total** (every entity must take part, double line: every loan must belong to a branch) or **partial** (single line: not every customer has a loan).
- **Degree of a relationship:** unary/recursive (employee *manages* employee), binary (most common), ternary (supplier–part–project).

### 2.3 Weak entities

A **weak entity** has no key of its own; it is identified by its **owner (strong) entity's key + its own partial key**. It always has **total participation** in an identifying relationship.\
Example: `Instalment` (instalment_no 1, 2, 3 …) of a `Loan`: key = (loan_id, instalment_no). Dependents of an employee is the textbook example.

### 2.4 Extended ER (EER) features

- **Generalisation** (bottom-up): combine common features of `SavingsAccount` and `CurrentAccount` into `Account`.
- **Specialisation** (top-down): split `Account` into sub-types. Constraints: **disjoint** vs **overlapping**, **total** vs **partial**.
- **Inheritance:** sub-types inherit the super-type's attributes and relationships ("is-a").
- **Aggregation:** treat a relationship as an entity so it can take part in another relationship (e.g. the *works-on* relationship of employee and project is monitored by a manager).

### 2.5 ER-to-relational mapping

| ER construct | Becomes |
|---|---|
| Strong entity | A table; its key becomes the primary key |
| Weak entity | A table with owner's key + partial key as the primary key; owner's key is also a foreign key |
| 1:1 relationship | Foreign key on either side (preferably the total-participation side) |
| **1:N relationship** | **Foreign key on the N side** |
| **M:N relationship** | **A new table** with both keys (composite primary key) + relationship attributes |
| Multivalued attribute | A separate table (entity key + value) |
| Composite attribute | Only its simple components are stored |
| Derived attribute | Usually not stored |

📝 **Minimum tables** for two entities with an M:N relationship = **3**; with a 1:N relationship = **2**.

---

## 🔴 3. Relational model, keys and integrity constraints

### 3.1 Terminology

| Formal term | Common term |
|---|---|
| Relation | Table |
| Tuple | Row / record |
| Attribute | Column / field |
| Domain | Set of allowed values of an attribute |
| **Degree** | **Number of attributes (columns)** |
| **Cardinality** | **Number of tuples (rows)** |
| Relation schema | Table name + attributes: `Account(acc_no, branch, balance)` |

**Properties of a relation:** rows are unique (no duplicate tuples), order of rows and columns does not matter, each cell holds one atomic value.

### 3.2 Keys

| Key | Meaning | Example in `Customer(cust_id, nid, email, name, phone)` |
|---|---|---|
| **Super key** | Any set of attributes that uniquely identifies a row | {cust_id}, {cust_id, name}, {nid, email} … |
| **Candidate key** | A **minimal** super key (remove any attribute and it stops being unique) | {cust_id}, {nid}, {email} |
| **Primary key** | The candidate key chosen by the designer; **unique + NOT NULL**; only one per table | cust_id |
| **Alternate (secondary) key** | Candidate keys not chosen as primary | nid, email |
| **Foreign key** | Attribute(s) referring to the primary (or unique) key of another (or the same) table | `Account.cust_id → Customer.cust_id` |
| **Composite key** | Key of two or more attributes | (loan_id, instalment_no) |
| **Surrogate key** | System-generated value with no business meaning | auto-increment `id` |
| Natural key | Real-world identifier | NID number |
| Unique key | Unique values, but **NULL allowed** (one or more, depending on the DBMS) | email |

**Prime attribute:** belongs to at least one candidate key. **Non-prime attribute:** belongs to none.

📝 **Counting super keys:** a relation with n attributes where one attribute A is the only candidate key has **2ⁿ⁻¹** super keys (A plus any subset of the other n − 1). Example: R(A, B, C, D) with key A → 2³ = **8** super keys.\
With two single-attribute candidate keys A and B in n attributes: super keys = 2ⁿ⁻¹ + 2ⁿ⁻¹ − 2ⁿ⁻² (inclusion–exclusion). For n = 4: 8 + 8 − 4 = **12**.

### 3.3 Integrity constraints

| Constraint | Rule |
|---|---|
| **Domain** | Each value comes from the attribute's domain (type, range: `CHECK (balance >= 0)`) |
| **Key / uniqueness** | No two rows have the same key value |
| **Entity integrity** | **Primary key cannot be NULL** |
| **Referential integrity** | A foreign key value must **match an existing primary key** value in the referenced table **or be NULL** |
| NOT NULL | Column must have a value |
| User-defined / business rules | Triggers, assertions (e.g. withdrawal ≤ balance + overdraft limit) |

**What happens when a referenced row is deleted or updated:**

| Option | Effect on the child rows |
|---|---|
| `ON DELETE RESTRICT` / `NO ACTION` | Reject the delete (default) |
| `ON DELETE CASCADE` | Delete the child rows too |
| `ON DELETE SET NULL` | Set the foreign key to NULL |
| `ON DELETE SET DEFAULT` | Set the foreign key to its default |

📝 A foreign key **may be NULL** and **may repeat** (many accounts can belong to one customer). It may also refer to its own table (`manager_id → emp_id`, a self-referencing key).

---

## 🟠 4. Relational algebra and calculus

### 4.1 Operators

**Relational algebra** is a **procedural** query language: each operation takes relations and returns a relation (closure property). SQL is built on it.

| Operator | Symbol | Type | Does | SQL equivalent |
|---|---|---|---|---|
| **Select** | σ | Unary | Picks **rows** that satisfy a condition | `WHERE` |
| **Project** | π | Unary | Picks **columns** (removes duplicates) | `SELECT DISTINCT col` |
| Rename | ρ | Unary | Renames relation/attributes | `AS` |
| **Union** | ∪ | Binary, set | Rows in either (duplicates removed) | `UNION` |
| **Set difference** | − | Binary, set | Rows in the first but not the second | `EXCEPT` / `MINUS` |
| **Cartesian product** | × | Binary | Every row of R with every row of S | `CROSS JOIN` |
| Intersection | ∩ | Derived | Rows in both: R ∩ S = R − (R − S) | `INTERSECT` |
| **Natural join** | ⋈ | Derived | Product + equality on common attributes + remove duplicate column | `NATURAL JOIN` |
| Theta join | ⋈θ | Derived | Product + any condition θ | `JOIN … ON` |
| **Division** | ÷ | Derived | "For **all**" queries | Double `NOT EXISTS` |

📝 **Fundamental (basic) operators: σ, π, ∪, −, ×, ρ** (six). Join, intersection and division can be derived from them.\
**Union compatibility:** ∪, ∩ and − need both relations to have the **same number of attributes** with **compatible domains**.

### 4.2 Size rules (📝 numericals)

If R has r rows and m columns, S has s rows and n columns:

| Operation | Rows in result | Columns |
|---|---|---|
| R × S | r × s | m + n |
| R ∪ S | max(r, s) to r + s | m (= n) |
| R ∩ S | 0 to min(r, s) | m |
| R − S | 0 to r | m |
| R ⋈ S (natural) | 0 to r × s | m + n − (common attributes) |
| σ(R) | 0 to r | m |
| π(R) | 1 to r (duplicates removed) | chosen columns |

Example: R has 10 rows, S has 5 rows → R × S has **50** rows.

### 4.3 Examples

Tables: `Account(acc_no, cust_id, branch, balance)`, `Customer(cust_id, name, city)`

- Accounts with balance above 1 lakh: **σ** balance > 100000 (Account)
- Names of all customers: **π** name (Customer)
- Names of customers in Dhaka with an account in the Motijheel branch:\
  π name (σ city = 'Dhaka' ∧ branch = 'Motijheel' (Customer ⋈ Account))
- **Division:** customers who have accounts in **every** branch: π cust_id, branch (Account) ÷ π branch (Branch)

### 4.4 Joins in relational algebra

- **Equi-join:** theta join where θ uses only `=`.
- **Natural join:** equi-join on **all** common attribute names, keeping one copy of each.
- **Outer joins** (⟕ left, ⟖ right, ⟗ full) keep unmatched rows and pad with NULL.
- **Semi-join** (⋉): rows of R that have a match in S (only R's columns).

### 4.5 Relational calculus

**Relational calculus** is **non-procedural**: it says **what** to retrieve, not how.
- **Tuple relational calculus (TRC):** `{ t | t ∈ Account ∧ t.balance > 100000 }`
- **Domain relational calculus (DRC):** variables range over attribute values: `{ <a, b> | ∃ c (<a, c, b> ∈ R) }`

📝 **Codd's theorem:** relational algebra and **safe** relational calculus have the **same expressive power**. A language with at least this power is called **relationally complete**.

---

## 🔴 5. SQL: commands, constraints and queries

### 5.1 Command categories

**SQL (Structured Query Language)** was developed at IBM (originally SEQUEL, 1970s) and standardised by ANSI (1986) and ISO.

| Category | Commands | Notes |
|---|---|---|
| **DDL** (Data Definition) | CREATE, ALTER, DROP, **TRUNCATE**, RENAME, COMMENT | Auto-commit in most DBMSs (Oracle, MySQL) |
| **DML** (Data Manipulation) | **SELECT**, INSERT, UPDATE, DELETE, MERGE | Can be rolled back |
| **DCL** (Data Control) | **GRANT**, **REVOKE** | Privileges |
| **TCL** (Transaction Control) | **COMMIT**, **ROLLBACK**, **SAVEPOINT**, SET TRANSACTION | |

📝 Some books put SELECT in a separate **DQL** (Data Query Language) category.

### 5.2 DDL with constraints

```sql
CREATE TABLE Branch (
    branch_id   INT          PRIMARY KEY,
    branch_name VARCHAR(50)  NOT NULL UNIQUE,
    city        VARCHAR(30)  DEFAULT 'Dhaka'
);

CREATE TABLE Account (
    acc_no     CHAR(13)      PRIMARY KEY,
    branch_id  INT           NOT NULL,
    balance    DECIMAL(15,2) CHECK (balance >= 0),
    opened_on  DATE,
    FOREIGN KEY (branch_id) REFERENCES Branch(branch_id) ON DELETE RESTRICT
);

ALTER TABLE Account ADD acc_type VARCHAR(10);
ALTER TABLE Account DROP COLUMN opened_on;
```

| Data type | Use |
|---|---|
| `CHAR(n)` | **Fixed** length (padded with spaces): account numbers, codes |
| `VARCHAR(n)` | **Variable** length up to n: names |
| `INT`, `BIGINT`, `SMALLINT` | Integers |
| `DECIMAL(p, s)` / `NUMERIC` | Exact numbers (p digits, s after the point): **use for money** |
| `FLOAT`, `REAL` | Approximate numbers: never for money (rounding errors) |
| `DATE`, `TIME`, `TIMESTAMP` | Dates and times |
| `BLOB` / `CLOB` | Large binary / character objects |

### 5.3 DELETE vs TRUNCATE vs DROP

| Basis | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| Type | **DML** | **DDL** | **DDL** |
| Removes | Selected rows (`WHERE` allowed) | All rows | Rows **and the table structure** |
| Rollback | Yes | Usually no (auto-commit) | No |
| Triggers fire | Yes | No | No |
| Speed | Slow (row by row, logged) | Fast (deallocates pages) | Fast |
| Identity/auto-increment counter | Kept | Reset | Gone |

### 5.4 DML examples

```sql
INSERT INTO Branch (branch_id, branch_name) VALUES (1, 'Motijheel');
UPDATE Account SET balance = balance * 1.05 WHERE acc_type = 'SAVINGS';
DELETE FROM Account WHERE balance = 0;
```

📝 An `UPDATE` or `DELETE` **without `WHERE`** affects **every row**.

### 5.5 The SELECT statement

```sql
SELECT   [DISTINCT] column_list        -- 5
FROM     table_list                    -- 1
WHERE    row_condition                 -- 2
GROUP BY grouping_columns              -- 3
HAVING   group_condition               -- 4
ORDER BY column [ASC | DESC]           -- 6
LIMIT    n;                            -- 7 (SQL Server: TOP n; Oracle: FETCH FIRST n ROWS)
```

📝 **Logical execution order:** FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT. That is why a column alias defined in SELECT **cannot be used in WHERE** but **can** be used in ORDER BY.

**Operators:**

| Operator | Example | Meaning |
|---|---|---|
| `BETWEEN … AND` | `salary BETWEEN 30000 AND 50000` | **Inclusive** of both ends |
| `IN` | `dept_id IN (10, 20)` | Any value in the list |
| `LIKE` | `name LIKE 'Ra%'` · `name LIKE '_a%'` | `%` = any number of characters (including 0); `_` = exactly one character |
| `IS NULL` / `IS NOT NULL` | `manager_id IS NULL` | The only correct NULL test |
| `AND`, `OR`, `NOT` | | NOT > AND > OR in precedence |
| `ANY` / `ALL` | `salary > ALL (SELECT …)` | Compare with every / at least one value of a subquery |

### 5.6 Aggregate functions and NULL

Sample table used in sections 5 and 6:

**Employee**

| emp_id | name | dept_id | salary | manager_id |
|---|---|---|---|---|
| 1 | Rahim | 10 | 50000 | NULL |
| 2 | Karim | 20 | 40000 | 1 |
| 3 | Salma | 10 | 60000 | 1 |
| 4 | Nadia | NULL | 35000 | 2 |
| 5 | Tanvir | 20 | 40000 | 2 |

**Department**

| dept_id | dept_name |
|---|---|
| 10 | IT |
| 20 | Accounts |
| 30 | HR |

| Query | Result | Why |
|---|---|---|
| `SELECT COUNT(*) FROM Employee` | **5** | Counts all rows |
| `SELECT COUNT(dept_id) FROM Employee` | **4** | `COUNT(col)` **skips NULLs** |
| `SELECT COUNT(DISTINCT salary) FROM Employee` | **4** | 40000 counted once |
| `SELECT SUM(salary), AVG(salary) FROM Employee` | 225000, **45000** | |
| `SELECT COUNT(*) FROM Employee WHERE dept_id = NULL` | **0** | `= NULL` is never true; use `IS NULL` |

**NULL rules (📝):**
- NULL means "unknown" or "not applicable"; it is not zero and not an empty string.
- Any arithmetic with NULL gives NULL (`5 + NULL = NULL`). Any comparison with NULL gives **UNKNOWN**, and WHERE keeps only TRUE rows.
- Aggregates (SUM, AVG, MIN, MAX, COUNT(col)) **ignore NULLs**; `COUNT(*)` does not.
- `GROUP BY` puts all NULLs into **one group**. `COALESCE(x, 0)` / `IFNULL` / `NVL` replace NULL with a value.

### 5.7 GROUP BY and HAVING

```sql
SELECT dept_id, COUNT(*) AS staff, AVG(salary) AS avg_sal
FROM Employee
GROUP BY dept_id;
```

| dept_id | staff | avg_sal |
|---|---|---|
| NULL | 1 | 35000 |
| 10 | 2 | 55000 |
| 20 | 2 | 40000 |

```sql
SELECT dept_id, AVG(salary)
FROM Employee
GROUP BY dept_id
HAVING AVG(salary) > 45000;      -- result: dept 10 only (55000)
```

| WHERE | HAVING |
|---|---|
| Filters **rows before grouping** | Filters **groups after aggregation** |
| Cannot use aggregate functions | Can use `COUNT`, `SUM`, `AVG` … |
| Used with SELECT, UPDATE, DELETE | Used with SELECT (normally with GROUP BY) |

📝 **Rule:** every non-aggregated column in the SELECT list must appear in the GROUP BY.

### 5.8 Set operations

| Operation | Result |
|---|---|
| `UNION` | Rows from both queries, **duplicates removed** |
| `UNION ALL` | Rows from both, **duplicates kept** (faster, no sort) |
| `INTERSECT` | Rows common to both |
| `EXCEPT` (`MINUS` in Oracle) | Rows in the first, not in the second |

Example: `SELECT dept_id FROM Employee UNION SELECT dept_id FROM Department` → **4** rows (NULL, 10, 20, 30); with `UNION ALL` → **8** rows.

### 5.9 DCL and TCL

```sql
GRANT SELECT, UPDATE ON Account TO teller_role;
GRANT SELECT ON Account TO auditor WITH GRANT OPTION;   -- auditor may grant it onward
REVOKE UPDATE ON Account FROM teller_role;

BEGIN;                                                    -- start a transaction
UPDATE Account SET balance = balance - 5000 WHERE acc_no = 'A1';
SAVEPOINT after_debit;
UPDATE Account SET balance = balance + 5000 WHERE acc_no = 'B1';
ROLLBACK TO after_debit;   -- undoes only the credit
COMMIT;                    -- makes the remaining work permanent
```

---

## 🔴 6. SQL: joins, subqueries, views and classic queries

### 6.1 Joins

```
   INNER JOIN           LEFT JOIN            RIGHT JOIN           FULL OUTER JOIN
    (  A ( ∩ ) B  )     ( A A ( ∩ ) B )      ( A ( ∩ ) B B )      ( A A ( ∩ ) B B )
     only matches       all of A + matches   all of B + matches   everything
```

```sql
SELECT e.name, d.dept_name
FROM Employee e INNER JOIN Department d ON e.dept_id = d.dept_id;
```

| Join (Employee ⋈ Department) | Rows | Which rows |
|---|---|---|
| **INNER JOIN** | **4** | Rahim-IT, Karim-Accounts, Salma-IT, Tanvir-Accounts |
| **LEFT JOIN** | **5** | The 4 above + Nadia-NULL (no department) |
| **RIGHT JOIN** | **5** | The 4 above + NULL-HR (no employee) |
| **FULL OUTER JOIN** | **6** | All of the above |
| **CROSS JOIN** | **15** | 5 × 3, every combination |

- **Self join:** a table joined with itself (employee with manager).
- **Natural join:** joins automatically on all columns with the same name.
- **Equi-join** uses `=`; **non-equi join** uses `<`, `>`, `BETWEEN` (e.g. salary grade tables).
- **Anti-join** (rows without a match): `LEFT JOIN … WHERE right.key IS NULL`.

```sql
-- Departments that have no employee (anti-join)
SELECT d.dept_name
FROM Department d LEFT JOIN Employee e ON d.dept_id = e.dept_id
WHERE e.emp_id IS NULL;                    -- result: HR
```

### 6.2 Subqueries

- **Single-row subquery:** returns one value; used with `=`, `<`, `>`.
- **Multi-row subquery:** used with `IN`, `ANY`, `ALL`, `EXISTS`.
- **Correlated subquery:** refers to a column of the outer query, so it runs **once per outer row**.

```sql
-- Employees who earn more than the average of their own department (correlated)
SELECT name FROM Employee e1
WHERE salary > (SELECT AVG(salary) FROM Employee e2
                WHERE e2.dept_id = e1.dept_id);          -- result: Salma
```

| IN | EXISTS |
|---|---|
| Compares a value with the list the subquery returns | Only checks whether the subquery returns **any row** (TRUE/FALSE) |
| Subquery usually runs once | Usually correlated; stops at the first match |
| **NOT IN fails if the list contains a NULL** | NOT EXISTS is NULL-safe |

📝 **The NOT IN trap:**
```sql
SELECT name FROM Employee
WHERE emp_id NOT IN (SELECT manager_id FROM Employee);   -- returns NO rows!
```
The subquery returns (NULL, 1, 1, 2, 2). `x NOT IN (…, NULL)` is never TRUE, so nothing is returned. The `NOT EXISTS` version correctly returns the non-managers Salma, Nadia and Tanvir.

### 6.3 Classic exam queries (all verified on the sample tables)

```sql
-- 1. Second-highest salary                                   → 50000
SELECT MAX(salary) FROM Employee
WHERE salary < (SELECT MAX(salary) FROM Employee);

-- 2. N-th highest salary (here N = 2) with LIMIT/OFFSET        → 50000
SELECT DISTINCT salary FROM Employee
ORDER BY salary DESC LIMIT 1 OFFSET 1;                       -- OFFSET N-1

-- 3. Employees who earn more than their manager (self join)  → Salma
SELECT e.name
FROM Employee e JOIN Employee m ON e.manager_id = m.emp_id
WHERE e.salary > m.salary;

-- 4. Duplicate values                                         → 40000 (2 times)
SELECT salary, COUNT(*) FROM Employee
GROUP BY salary HAVING COUNT(*) > 1;

-- 5. Departments with more than 5 employees
SELECT dept_id, COUNT(*) FROM Employee
GROUP BY dept_id HAVING COUNT(*) > 5;

-- 6. Highest salary in each department
SELECT dept_id, MAX(salary) FROM Employee GROUP BY dept_id;

-- 7. Names starting with 'S' and exactly 5 letters            → Salma
SELECT name FROM Employee WHERE name LIKE 'S____';
```

### 6.4 Window (analytic) functions

Window functions compute a value for **each row** using a group of related rows, **without collapsing** the rows (unlike GROUP BY).

```sql
SELECT name, salary,
       ROW_NUMBER() OVER (ORDER BY salary DESC) AS rn,
       RANK()       OVER (ORDER BY salary DESC) AS rnk,
       DENSE_RANK() OVER (ORDER BY salary DESC) AS drnk
FROM Employee;
```

| name | salary | ROW_NUMBER | RANK | DENSE_RANK |
|---|---|---|---|---|
| Salma | 60000 | 1 | 1 | 1 |
| Rahim | 50000 | 2 | 2 | 2 |
| Karim | 40000 | 3 | 3 | 3 |
| Tanvir | 40000 | 4 | **3** | **3** |
| Nadia | 35000 | 5 | **5** (gap) | **4** (no gap) |

📝 `RANK` leaves **gaps** after ties; `DENSE_RANK` does **not**; `ROW_NUMBER` always gives unique numbers. `PARTITION BY dept_id` restarts the numbering for each department.

### 6.5 Views

A **view** is a **virtual table** defined by a stored query; it stores no data of its own (except a materialised view).

```sql
CREATE VIEW TellerView AS
SELECT acc_no, branch_id, balance FROM Account;   -- hides other columns
```

**Uses:** security (show only some rows/columns), simplicity (hide complex joins), logical data independence.\
**Updatable view:** generally only if it is based on **one table**, has no `DISTINCT`, `GROUP BY`, aggregates or set operations, and includes all NOT NULL columns. `WITH CHECK OPTION` stops updates that would make a row disappear from the view.

| View | Materialised view |
|---|---|
| Query runs every time | Result is **stored physically** |
| Always current | Must be **refreshed** |
| No storage | Uses storage |
| Good for security/simplicity | Good for heavy reports (data warehouses) |

### 6.6 Stored procedures, functions, triggers, cursors

- **Stored procedure:** named, precompiled SQL block stored in the DB; called with `CALL`/`EXEC`. Can return zero or many values through parameters; can run DML and transaction commands. Benefits: speed, less network traffic, security (users get EXECUTE, not table access).
- **Function:** must **return a value**, can be used inside a SELECT; normally no transaction control.
- **Trigger:** code that runs **automatically** on an event (`BEFORE`/`AFTER` `INSERT`/`UPDATE`/`DELETE`), row-level or statement-level. Bank uses: audit trail of balance changes, preventing deletion of transaction history.
- **Cursor:** lets a program process a query result **one row at a time** (DECLARE → OPEN → FETCH → CLOSE). **Implicit** cursors are created for every DML; **explicit** cursors are declared by the programmer.
- **PL/SQL** (Oracle) and **T-SQL** (SQL Server) are procedural extensions of SQL.

```sql
CREATE TRIGGER audit_balance
AFTER UPDATE OF balance ON Account
FOR EACH ROW
INSERT INTO Balance_Audit(acc_no, old_bal, new_bal, changed_at)
VALUES (OLD.acc_no, OLD.balance, NEW.balance, CURRENT_TIMESTAMP);
```

---

## 🔴 7. Functional dependencies

### 7.1 Definition

A **functional dependency (FD)** X → Y holds if any two rows that agree on X **must** agree on Y ("X determines Y").\
Example: `acc_no → balance`, `nid → name`. `name → nid` does **not** hold (two people can share a name).

- **Trivial FD:** Y ⊆ X (e.g. AB → A). **Non-trivial:** Y ⊄ X. **Completely non-trivial:** X ∩ Y = ∅.
- **Full FD:** Y depends on the whole of X, not on any proper subset.
- **Partial FD:** Y depends on **part of a composite key** (causes 2NF violations).
- **Transitive FD:** X → Y and Y → Z, so X → Z through Y (causes 3NF violations).
- **Multivalued dependency (MVD)** X →→ Y: X determines a **set** of Y values independent of other attributes (causes 4NF violations).

### 7.2 Armstrong's axioms

| Rule | Statement |
|---|---|
| **Reflexivity** | If Y ⊆ X, then X → Y |
| **Augmentation** | If X → Y, then XZ → YZ |
| **Transitivity** | If X → Y and Y → Z, then X → Z |
| Union (derived) | If X → Y and X → Z, then X → YZ |
| Decomposition (derived) | If X → YZ, then X → Y and X → Z |
| Pseudo-transitivity (derived) | If X → Y and WY → Z, then WX → Z |

The axioms are **sound** (derive only valid FDs) and **complete** (derive all of them). F⁺ = **closure of F** = all FDs implied by F.

### 7.3 Attribute closure and candidate keys

**Attribute closure X⁺:** the set of all attributes that X determines. **X is a super key if X⁺ contains all attributes.**

**Algorithm:** start with X⁺ = X; repeatedly, for each FD L → R with L ⊆ X⁺, add R; stop when nothing changes.

**Worked example 1:** R(A, B, C, D, E), F = {A → B, B → C, CD → E}\
**Step 1:** attributes never on a right-hand side must be in **every** key: A and D.\
**Step 2:** (AD)⁺ = {A, D} → add B (A → B) → add C (B → C) → add E (CD → E) = {A, B, C, D, E} = all.\
**Answer:** **AD** is the only candidate key. Prime attributes: A, D.

**Worked example 2:** R(A, B, C, D), F = {AB → C, C → D, D → A}\
B is never on a right-hand side → B is in every key. B⁺ = {B}, not enough.\
(AB)⁺ = {A, B, C, D} ✓ · (BC)⁺ = {B, C, D, A} ✓ · (BD)⁺ = {B, D, A, C} ✓\
**Candidate keys: AB, BC, BD.** Every attribute is prime.

**Shortcut:** if an attribute appears only on the left side (or nowhere), it is in every key; if it appears only on the right side, it is in no key.

### 7.4 Canonical (minimal) cover

A **canonical cover** Fc is a simplified, equivalent set of FDs with: single attributes on the right, no extraneous attributes on the left, and no redundant FDs. It is used for 3NF synthesis.

**Example:** F = {A → BC, B → C, A → B, AB → C}
1. Split right sides: A → B, A → C, B → C, A → B, AB → C.
2. In AB → C, B is extraneous (A → B already, so A → C) → becomes A → C.
3. A → C is redundant (A → B and B → C give it). Remove duplicates.

**Fc = {A → B, B → C}.**

### 7.5 Equivalence of FD sets

F and G are **equivalent** if every FD of F follows from G and every FD of G follows from F (check with attribute closures).

---

## 🔴 8. Normalisation

### 8.1 Why normalise: anomalies

**Normalisation** decomposes tables to **reduce redundancy** and remove **anomalies**. Consider:

| emp_id | name | dept_id | dept_name | dept_head |
|---|---|---|---|---|
| 1 | Rahim | 10 | IT | Hasan |
| 2 | Karim | 20 | Accounts | Rina |
| 3 | Salma | 10 | IT | Hasan |

- **Insertion anomaly:** cannot add a new department (HR) until it has an employee.
- **Deletion anomaly:** deleting Karim (the only Accounts employee) loses the Accounts department's details.
- **Update anomaly:** changing IT's head means updating many rows; missing one causes inconsistency.

### 8.2 Normal forms

| Form | Condition | Removes |
|---|---|---|
| **1NF** | Every cell holds an **atomic** (single) value; no repeating groups; each row unique | Multivalued and composite cells |
| **2NF** | 1NF + **no partial dependency** (no non-prime attribute depends on **part** of a candidate key) | Partial dependency |
| **3NF** | 2NF + **no transitive dependency**. Formal: for every non-trivial X → A, **X is a super key or A is prime** | Transitive dependency |
| **BCNF** | For every non-trivial X → A, **X is a super key** | All FD-based redundancy |
| **4NF** | BCNF + no non-trivial **multivalued dependency** | MVD redundancy |
| **5NF (PJNF)** | No **join dependency** that is not implied by candidate keys | Join dependency |

📝 Each form includes the previous one: **5NF ⊂ 4NF ⊂ BCNF ⊂ 3NF ⊂ 2NF ⊂ 1NF**. Every BCNF table is in 3NF, but not every 3NF table is in BCNF.\
📝 A table whose candidate keys are all **single attributes** cannot have a partial dependency, so if it is in 1NF it is automatically in **2NF**. A table with **only two attributes** is always in **BCNF**.

### 8.3 Worked decomposition: 1NF → 3NF

**Unnormalised** (repeating group of courses in one cell):

| student_id | student_name | courses |
|---|---|---|
| S1 | Rahim | CSE101, CSE102 |

**1NF:** one value per cell → `Enrolment(student_id, student_name, course_id, course_name, instructor, instructor_phone, grade)`\
FDs: student_id → student_name · course_id → course_name, instructor · instructor → instructor_phone · {student_id, course_id} → grade\
Candidate key: **{student_id, course_id}**.

**2NF:** remove partial dependencies (attributes depending on only student_id or only course_id):
- `Student(student_id, student_name)`
- `Course(course_id, course_name, instructor, instructor_phone)`
- `Result(student_id, course_id, grade)`

**3NF:** `Course` has a transitive dependency course_id → instructor → instructor_phone, so split it:
- `Course(course_id, course_name, instructor)`
- `Instructor(instructor, instructor_phone)`

Final 3NF schema: **Student, Course, Instructor, Result** (4 tables).

### 8.4 3NF but not BCNF

**Classic example:** R(student, course, teacher); each teacher teaches one course (teacher → course); each student takes a course from one teacher ({student, course} → teacher).\
Candidate keys: {student, course} and {student, teacher}. All three attributes are prime.\
teacher → course: teacher is **not** a super key, but course **is prime** → allowed in 3NF, violates **BCNF**.\
BCNF decomposition: (teacher, course) and (student, teacher). It is lossless, but the FD {student, course} → teacher is **no longer preserved** in a single table.

📝 **Trade-off:** decomposition into **3NF** is always possible **lossless and dependency-preserving**; **BCNF** is always possible **lossless** but **not always dependency-preserving**.

### 8.5 Properties of a good decomposition

- **Lossless join (non-additive):** joining the decomposed tables gives back exactly the original, with no spurious rows. **Test for R into R1, R2:** R1 ∩ R2 → R1 **or** R1 ∩ R2 → R2 (the common attributes form a key of at least one part).\
  Example: R(A, B, C), F = {B → C}, decompose into R1(A, B), R2(B, C): R1 ∩ R2 = B, and B → C means B is a key of R2 → **lossless**.
- **Dependency preservation:** every FD can be checked inside one of the decomposed tables (no join needed).

### 8.6 Finding the highest normal form (exam method)

1. Find all candidate keys and mark prime attributes.
2. For each FD X → A: if X is a super key → fine for BCNF.
3. Otherwise, if A is prime → violates BCNF but fine for 3NF.
4. Otherwise, if X is a **proper part of a candidate key** → **partial** dependency → only **1NF**.
5. Otherwise (X is a non-key set) → **transitive** dependency → **2NF**, not 3NF.

**Example:** R(A, B, C, D, E), F = {A → B, B → C, CD → E}, key AD (from 7.3).\
A → B: A is part of the key AD and B is non-prime → partial dependency → **R is in 1NF only**.

### 8.7 4NF and 5NF

- **MVD example:** `Employee(emp, skill, language)`: an employee's skills and languages are independent. Each combination must be stored, causing redundancy. emp →→ skill and emp →→ language → decompose into (emp, skill) and (emp, language) → **4NF**.
- **5NF:** a table that can only be rebuilt losslessly by joining **three or more** projections (e.g. agent–company–product rules).

### 8.8 Denormalisation

**Denormalisation** deliberately adds redundancy (pre-joined tables, stored totals) to make **reads faster**, accepting extra storage and update cost. Common in **data warehouses** (star schema) and reporting systems; OLTP systems such as core banking stay normalised.

---

## 🔴 9. Transactions and ACID

### 9.1 What a transaction is

A **transaction** is a logical unit of work: a sequence of operations that must succeed or fail **as a whole**. Example: transfer Tk 5,000 from account A to B:

```
read(A); A = A - 5000; write(A);
read(B); B = B + 5000; write(B);
commit;
```

If the system crashes after `write(A)` but before `write(B)`, Tk 5,000 would vanish without atomicity.

### 9.2 ACID properties

| Property | Meaning | Transfer example | Ensured by |
|---|---|---|---|
| **Atomicity** | All operations happen or none do | Both debit and credit, or neither | **Recovery manager** (undo log) |
| **Consistency** | A transaction moves the DB from one valid state to another | A + B is the same before and after | Integrity constraints + correct application code |
| **Isolation** | Concurrent transactions do not see each other's partial results; the result equals some serial order | A balance enquiry does not see A debited but B not yet credited | **Concurrency control** (locks, MVCC) |
| **Durability** | Once committed, changes survive crashes | After "transfer successful", a power cut does not undo it | **Recovery manager** (redo log, write-ahead logging) |

### 9.3 Transaction states

```
                       last statement               commit record
   begin ---> ACTIVE -------------------> PARTIALLY ----------------> COMMITTED ---> TERMINATED
                |        executed         COMMITTED   written to disk                    ^
                | error                       |                                          |
                v                             | failure (e.g. cannot write to disk)      |
              FAILED <------------------------+                                          |
                |                                                                        |
                | rollback (undo all changes)                                            |
                v                                                                        |
              ABORTED --------------------- restart or kill ----------------------------+
```

- **Partially committed:** the last statement has run, but changes may still be only in memory.
- **Aborted:** rolled back; the DB is restored to its state before the transaction. The system can **restart** it (if the failure was not a logic error) or **kill** it.

### 9.4 Concurrency problems (anomalies)

| Problem | What happens | Example |
|---|---|---|
| **Lost update** (W-W) | Two transactions update the same item; one update overwrites the other | T1 and T2 both read balance 1000; T1 writes 900, T2 writes 1200; T1's withdrawal is lost |
| **Dirty read** (W-R, uncommitted dependency) | T2 reads data written by T1, which later **rolls back** | T2 reads a balance T1 changed, T1 aborts, T2 used a value that never existed |
| **Non-repeatable read** (R-W) | T1 reads an item twice and gets **different values** because T2 updated it in between | Balance 1000 at first read, 800 at second |
| **Phantom read** | T1 re-runs a query and **new rows appear** (or disappear) because T2 inserted/deleted rows | `COUNT(*)` of accounts changes between two reads |
| Incorrect summary | An aggregate is computed while another transaction updates some of the items | Branch total includes half of a transfer |

### 9.5 Isolation levels (SQL standard)

| Isolation level | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| **Read Uncommitted** | Possible | Possible | Possible |
| **Read Committed** | Prevented | Possible | Possible |
| **Repeatable Read** | Prevented | Prevented | Possible |
| **Serializable** | Prevented | Prevented | Prevented |

📝 Higher isolation = more correctness but less concurrency. **Read Committed** is the default in Oracle, PostgreSQL and SQL Server; MySQL InnoDB defaults to **Repeatable Read**. Money transfers need Serializable behaviour (or explicit locking) on the accounts involved.

---

## 🟠 10. Schedules and serializability

### 10.1 Schedules

A **schedule** is the order in which the operations of concurrent transactions are executed.
- **Serial schedule:** one transaction runs completely before the next starts. Always correct but slow.
- **Non-serial (concurrent) schedule:** operations interleave. Correct only if it is **serializable**: its effect equals some serial schedule.

Notation: R1(A) = T1 reads A, W2(B) = T2 writes B, C1 = T1 commits.

### 10.2 Conflict serializability

Two operations **conflict** if they belong to **different transactions**, access the **same item**, and **at least one is a write**: R-W, W-R or W-W (R-R never conflicts).

**Precedence (serialisation) graph test:**
1. One node per transaction.
2. For each conflicting pair where Ti's operation comes first, draw an edge **Ti → Tj**.
3. **No cycle → conflict serializable**; the serial order is any **topological order** of the graph. A cycle → not conflict serializable.

**Example 1:** S = R1(A) W1(A) R2(A) W2(A) R1(B) W1(B) R2(B) W2(B)\
Conflicts on A: W1(A) before R2(A) → T1 → T2. On B: W1(B) before R2(B) → T1 → T2.\
Graph T1 → T2, no cycle → **conflict serializable**, equivalent to **T1, T2**.

**Example 2:** S = R1(A) R2(A) W1(A) W2(A)\
R1(A) before W2(A) → T1 → T2. R2(A) before W1(A) → T2 → T1. **Cycle** → **not** conflict serializable (this is the lost-update pattern).

### 10.3 View serializability

A schedule is **view serializable** if it is view-equivalent to a serial schedule: same **initial reads**, same **reads-from** relationships, and same **final writes**.\
📝 Every conflict-serializable schedule is view serializable, but not the reverse. A view-serializable schedule that is not conflict serializable always contains a **blind write** (a write without a prior read).\
Example: R1(A) W2(A) W1(A) W3(A) is not conflict serializable (T1 ⇄ T2), but it is view-equivalent to T1, T2, T3 because T3 makes the final write anyway.\
Testing view serializability is **NP-complete**, so DBMSs enforce conflict serializability.

### 10.4 Recoverability

| Schedule type | Rule | Problem avoided |
|---|---|---|
| **Recoverable** | If T2 reads data written by T1, **T1 commits before T2 commits** | Committed transaction depending on an aborted one |
| **Cascadeless (ACA)** | Transactions read only **committed** data | **Cascading rollback** (one abort forcing many) |
| **Strict** | No transaction reads **or writes** an item until the last writer commits or aborts | Simplifies recovery (undo just restores before-images) |

**Non-recoverable example:** W1(A) R2(A) C2 … A1: T2 has committed a value from T1, which then aborts; T2 cannot be undone.\
📝 **Strict ⊂ Cascadeless ⊂ Recoverable.**

---

## 🟠 11. Concurrency control

### 11.1 Lock-based protocols

| Lock | Allows | Compatible with |
|---|---|---|
| **Shared (S)** | Read | Other S locks |
| **Exclusive (X)** | Read and write | Nothing |

| Held \ Requested | S | X |
|---|---|---|
| **S** | ✅ Granted | ❌ Wait |
| **X** | ❌ Wait | ❌ Wait |

**Two-Phase Locking (2PL):**
- **Growing phase:** the transaction may acquire locks but not release any.
- **Shrinking phase:** it may release locks but not acquire any.
- The point of the last lock acquired is the **lock point**; transactions are serialised in lock-point order.

| Variant | Rule | Guarantees |
|---|---|---|
| **Basic 2PL** | Two phases | **Conflict serializability**; but **deadlocks** and **cascading rollbacks** possible |
| **Strict 2PL** | Hold all **X locks** until commit/abort | + Cascadeless, strict schedules (used by most DBMSs) |
| **Rigorous 2PL** | Hold **all** locks (S and X) until commit/abort | + Serialisation order = commit order |
| **Conservative (static) 2PL** | Acquire **all locks before starting** | + **Deadlock-free** (but low concurrency) |

📝 2PL ensures serializability but **does not prevent deadlock** (except the conservative version).

**Lock granularity:** database → table → page → row. Fine granularity (row) = more concurrency, more overhead. **Intention locks** (IS, IX, SIX) on higher levels show that a transaction holds locks lower down (multiple-granularity locking). **Lock escalation** turns many row locks into one table lock.

### 11.2 Timestamp-ordering protocol

Each transaction gets a timestamp TS(Ti) when it starts (older = smaller). Each item X keeps **R-TS(X)** and **W-TS(X)** (largest timestamps that read/wrote it).

- **Ti reads X:** if TS(Ti) < W-TS(X) → a younger transaction already overwrote X → **roll back Ti**. Otherwise read and set R-TS(X) = max(R-TS(X), TS(Ti)).
- **Ti writes X:** if TS(Ti) < R-TS(X) or TS(Ti) < W-TS(X) → **roll back Ti**. Otherwise write and set W-TS(X) = TS(Ti).
- **Thomas write rule:** if TS(Ti) < W-TS(X) (but not < R-TS(X)), simply **ignore** the obsolete write instead of rolling back. This allows some view-serializable schedules.

📝 Timestamp ordering is **deadlock-free** (no waiting), but may cause **starvation** and cascading rollbacks.

### 11.3 Optimistic (validation-based) and MVCC

- **Optimistic concurrency control:** three phases: **read** (work on private copies) → **validation** (check for conflicts at commit) → **write**. Best when conflicts are rare.
- **MVCC (Multi-Version Concurrency Control):** writers create **new versions**; readers see a consistent **snapshot** and are never blocked by writers. Used by **Oracle, PostgreSQL, MySQL InnoDB**. **Snapshot isolation** is based on it.

### 11.4 Deadlock handling

**Deadlock:** T1 holds a lock on A and waits for B; T2 holds B and waits for A.

**Prevention with timestamps (older = smaller timestamp):**

| Scheme | Older Ti requests an item held by younger Tj | Younger Ti requests an item held by older Tj | Style |
|---|---|---|---|
| **Wait-Die** | Older **waits** | Younger **dies** (rolled back, restarted with the **same** timestamp) | Non-preemptive |
| **Wound-Wait** | Older **wounds** (aborts) the younger holder | Younger **waits** | Preemptive |

📝 Memory aid: in both schemes the **older transaction never dies**, so starvation is avoided because a restarted transaction keeps its original timestamp and eventually becomes the oldest.

- **Timeout:** abort a transaction that waits longer than a limit.
- **Detection:** build a **wait-for graph** (Ti → Tj if Ti waits for Tj); a **cycle = deadlock**. Recovery: choose a **victim** (least work done, fewest locks) and roll it back.

---

## 🟢 12. Recovery

### 12.1 Types of failure

- **Transaction failure:** logical error (invalid input) or system error (deadlock victim).
- **System crash:** power or OS failure; main memory lost, disk intact.
- **Disk (media) failure:** disk contents lost → restore from **backup** and archived logs.

### 12.2 Log-based recovery

The **log** (journal) records every change: `<T1 start>`, `<T1, A, old value, new value>`, `<T1 commit>`, `<T1 abort>`.

- **Write-Ahead Logging (WAL):** the log record for a change must reach stable storage **before** the changed data page is written to disk, and all log records of a transaction must be on disk before it commits.
- **UNDO** (uses old values) reverses uncommitted transactions → **atomicity**. **REDO** (uses new values) re-applies committed transactions → **durability**.

| Technique | When data reaches disk | Needs UNDO? | Needs REDO? |
|---|---|---|---|
| **Deferred update** (NO-UNDO/REDO) | Only after commit | No | Yes |
| **Immediate update** (UNDO/REDO) | Possibly before commit | Yes | Yes |

**After a crash:** transactions with `<start>` and `<commit>` in the log → **REDO**; transactions with `<start>` but no `<commit>`/`<abort>` → **UNDO**.

### 12.3 Checkpoints

Without checkpoints, recovery would scan the whole log. A **checkpoint** periodically flushes log records and modified buffers to disk and writes `<checkpoint L>` (L = active transactions). After a crash, only transactions active at or after the last checkpoint need attention.

**Example:** checkpoint at time tc, crash at tf.
- T1 committed before tc → **nothing to do**.
- T2 started before tc and committed before tf → **REDO**.
- T3 started after tc and committed before tf → **REDO**.
- T4 started before tc, not committed at tf → **UNDO**.
- T5 started after tc, not committed at tf → **UNDO**.

### 12.4 ARIES and shadow paging

- **ARIES** (Algorithm for Recovery and Isolation Exploiting Semantics, IBM): three phases **Analysis → Redo → Undo**; uses **LSNs** (log sequence numbers), "repeats history" during redo, and logs undo actions with compensation log records (CLRs). Used in Db2 and SQL Server.
- **Shadow paging:** keeps two page tables: the **shadow** (old, unchanged) and the **current** one. On commit, the current table replaces the shadow atomically; on abort, the shadow is kept. **No log needed**, but causes data fragmentation and needs garbage collection.

### 12.5 Backups

- **Full** (everything) · **incremental** (changes since the last backup) · **differential** (changes since the last full backup). Details and RPO/RTO are in `12_Cloud_Notes`.
- **Hot (online) backup:** taken while the DB is running. **Cold (offline):** DB shut down.
- **Point-in-time recovery:** restore a backup, then replay archived logs up to a chosen moment (e.g. just before an erroneous batch job).

---

## 🟠 13. Indexing, file organisation and query processing

### 13.1 File organisation

| Organisation | How records are stored | Good for |
|---|---|---|
| **Heap (unordered)** | Appended in insertion order | Fast insert; search is linear |
| **Sequential (sorted)** | Sorted on a key | Range queries, ordered output |
| **Hashed** | Location computed by a hash function on the key | **Equality search** (`=`) |
| **Clustered** | Related records of different tables stored together | Frequent joins |

**Blocking factor (bfr)** = ⌊block size / record size⌋ = records per block.

### 13.2 Index types

An **index** is an auxiliary structure (key → pointer) that speeds up searches, like the index of a book. It costs storage and slows down INSERT/UPDATE/DELETE.

| Type | Description |
|---|---|
| **Primary index** | On the **ordering key** field of a sorted file; one entry per block (sparse) |
| **Clustering index** | On a non-key ordering field (data sorted on it); one entry per distinct value |
| **Secondary index** | On a non-ordering field; **dense**; many allowed per table |
| **Dense index** | An entry for **every** search-key value/record |
| **Sparse index** | Entries for only **some** records (one per block); needs the data sorted |
| **Multilevel index** | Index on the index (outer levels small enough for memory) |
| **Clustered index** (SQL Server/MySQL term) | Rows are physically stored in index order; **only one per table** (usually the primary key) |
| **Non-clustered index** | Separate structure pointing to rows; many per table |
| Composite index | On several columns; useful only if the query uses the **leftmost** column(s) |
| Bitmap index | One bit-vector per value; great for **low-cardinality** columns (gender, status) in warehouses |

📝 A table can have **at most one primary/clustered index** (data can be sorted only one way), but **many secondary/non-clustered** indexes.

**Block-access numerical (classic):** 30,000 records, record size 100 bytes, block size 1,024 bytes, key 9 bytes, block pointer 6 bytes.\
bfr = ⌊1024 / 100⌋ = 10 → data blocks = 30,000 / 10 = **3,000**.\
Binary search on the sorted data file: ⌈log₂ 3000⌉ = **12** block accesses.\
Primary index entry = 9 + 6 = 15 bytes → index bfr = ⌊1024 / 15⌋ = 68 → index blocks = ⌈3000 / 68⌉ = 45.\
Binary search on the index = ⌈log₂ 45⌉ = 6, plus 1 data block = **7** block accesses.

### 13.3 B-tree and B+ tree

Both are **balanced, multi-way search trees** designed to minimise disk accesses (each node = one disk block). All leaves are at the **same level**.

**B-tree of order m (maximum m children):**
- Every node has at most **m children** and **m − 1 keys**.
- Every internal node except the root has at least **⌈m/2⌉ children** (⌈m/2⌉ − 1 keys).
- Root has at least 2 children (if it is not a leaf).
- Inserts that overflow a node **split** it and push the middle key up; the tree grows **at the root**.

| Basis | B-tree | B+ tree |
|---|---|---|
| Data pointers | In **all** nodes | **Only in leaf** nodes |
| Internal nodes | Keys + data pointers | Keys only (routing), so **higher fan-out** |
| Duplicate keys | Each key once | Internal keys repeated in leaves |
| Leaf linking | No | **Leaves linked** in a list |
| Range queries | Slow (tree traversal) | **Fast** (follow leaf links) |
| Search for one key | Can stop early at an internal node | Always goes to a leaf (uniform cost) |
| Use | Some file systems | **Almost all DBMS indexes** |

**Order calculation (📝 numerical):** block size 512 bytes, key 10 bytes, block pointer 6 bytes.\
B+ tree internal node of order p: p pointers + (p − 1) keys ≤ 512 → 6p + 10(p − 1) ≤ 512 → 16p ≤ 522 → **p = 32**.\
Leaf node with record pointers of 6 bytes and one next-leaf pointer: 16k + 6 ≤ 512 → **k = 31** keys per leaf.

**Height bound:** a B+ tree of order p with n keys has height about log_⌈p/2⌉(n); with fan-out in the hundreds, **3–4 levels** index millions of rows.

### 13.4 Hashing in databases

- **Static hashing:** fixed number of buckets; h(key) = key mod number of buckets. Overflow handled with **overflow chains**. Performance degrades as the file grows.
- **Dynamic hashing:** the number of buckets grows:
  - **Extendible hashing:** a **directory** of 2^d pointers (d = global depth); a full bucket splits and the directory doubles if needed.
  - **Linear hashing:** buckets split one at a time in a fixed order; no directory.
- Hash indexes support **equality** search (`=`) only, **not range** queries.

### 13.5 Query processing and optimisation

**Steps:** parsing and translation (SQL → relational algebra) → **optimisation** (choose the cheapest plan) → evaluation (execute the plan).

- **Heuristic rules:** perform **selection (σ) and projection (π) as early as possible** (push them down), combine × with σ into a join, do the most selective joins first.
- **Cost-based optimisation:** estimates cost (mainly **disk I/O**) from statistics (row counts, distinct values, histograms).
- **Join algorithms:** nested-loop (simple, works always), block nested-loop, **index nested-loop**, **sort-merge** (inputs sorted on the join key), **hash join** (equi-joins on large tables).
- `EXPLAIN` / `EXPLAIN PLAN` shows the plan the optimiser chose.

---

## 🟢 14. Distributed databases, NoSQL and database security

### 14.1 Distributed databases

A **distributed database** stores data at several sites connected by a network but appears as **one** database to the user (**distribution transparency**).

- **Fragmentation:** **horizontal** (rows split, e.g. accounts by division: Dhaka rows at the Dhaka site) · **vertical** (columns split; each fragment keeps the key) · **mixed**.
- **Replication:** copies at several sites → better availability and read speed, harder updates (synchronous vs asynchronous replication).
- **Two-Phase Commit (2PC):** the coordinator asks all sites "**prepare**" (phase 1, voting); if **all** vote yes it sends "**commit**", otherwise "**abort**" (phase 2, decision). Guarantees atomicity across sites but **blocks** if the coordinator fails. 3PC reduces blocking.
- **Homogeneous** (same DBMS everywhere) vs **heterogeneous** (different DBMSs).

### 14.2 CAP theorem and BASE

**CAP theorem (Brewer):** a distributed system can guarantee at most **two** of:
- **Consistency:** every read sees the latest write.
- **Availability:** every request gets a response.
- **Partition tolerance:** the system keeps working when network messages are lost.

Because network partitions cannot be ruled out, real systems choose **CP** (consistency first: HBase, MongoDB by default, banking ledgers) or **AP** (availability first: Cassandra, DynamoDB).

| ACID (relational) | BASE (many NoSQL) |
|---|---|
| Atomic, Consistent, Isolated, Durable | **B**asically **A**vailable, **S**oft state, **E**ventual consistency |
| Strong consistency | Eventual consistency |
| Vertical scaling (bigger server) | **Horizontal scaling** (more servers, sharding) |

### 14.3 NoSQL databases

| Type | Data model | Examples | Typical use |
|---|---|---|---|
| **Key-value** | Key → value | Redis, DynamoDB | Caching, sessions |
| **Document** | JSON/BSON documents | **MongoDB**, CouchDB | Product catalogues, user profiles |
| **Column-family (wide-column)** | Rows with flexible column families | **Cassandra**, HBase | Time series, huge write loads |
| **Graph** | Nodes + edges | **Neo4j** | Fraud rings, social networks |

- **Sharding:** splitting data horizontally across servers by a shard key.
- **NewSQL** (Google Spanner, CockroachDB): SQL + ACID with horizontal scaling.
- Big Data tools (Hadoop, Spark) and data warehousing (OLTP vs OLAP, star schema, ETL) are covered in `11_EmergingTech_Notes`.

### 14.4 Database security

- **Authentication** (who connects) and **authorisation** (`GRANT`/`REVOKE` privileges, **roles**). Apply **least privilege**: application accounts should not be DBA.
- **Views** hide sensitive columns; **row-level security** restricts rows (a branch sees only its own accounts).
- **Encryption:** **TDE** (Transparent Data Encryption) for data at rest; TLS for data in transit; column encryption or tokenisation for card numbers and NIDs.
- **Auditing:** log who changed what (triggers, DB audit features); essential for bank inspection.
- **SQL injection:** use **parameterised queries/prepared statements** (details in `06_Security_Notes`).
- **Statistical database security:** prevent inferring individual values from aggregate queries.
- **Backups, DR replication** (Oracle Data Guard), and separation of duties for DBAs.

---

## ⚠️ 15. Exam traps and quick revision

### Exam traps

1. Every primary key is a candidate key, but not every candidate key is the primary key.
2. A **foreign key can be NULL** and can repeat; a primary key can do neither.
3. **TRUNCATE is DDL**, DELETE is DML; TRUNCATE cannot normally be rolled back and does not fire triggers.
4. `WHERE COUNT(*) > 5` is invalid: aggregate conditions go in **HAVING**.
5. `= NULL` never matches: use `IS NULL`. `COUNT(*)` counts NULL rows, `COUNT(col)` does not.
6. `NOT IN` with a subquery that returns a NULL returns **no rows**; use `NOT EXISTS`.
7. `BETWEEN` is **inclusive** at both ends. In `LIKE`, `_` is exactly one character.
8. `UNION` removes duplicates; `UNION ALL` keeps them.
9. Degree = number of **columns**; cardinality = number of **rows**.
10. A 1NF table whose keys are all single attributes is automatically **2NF**; a two-attribute table is always **BCNF**.
11. 3NF decomposition is always lossless **and** dependency-preserving; BCNF may **lose** dependency preservation.
12. 2PL guarantees conflict serializability but **not** freedom from deadlock (only conservative 2PL is deadlock-free).
13. Wait-Die: **older waits, younger dies**. Wound-Wait: **older wounds, younger waits**.
14. A precedence graph with a **cycle** means not conflict serializable.
15. **Atomicity and durability** come from the recovery manager; **isolation** from concurrency control.
16. B+ tree stores data pointers **only in leaves** and links the leaves → best for range queries.
17. Only **one clustered** index per table; many non-clustered.
18. Physical data independence is **easier** than logical data independence.
19. Relational algebra is **procedural**; relational calculus and SQL are **declarative**.
20. RANK leaves gaps after ties; DENSE_RANK does not.

### Quick revision table

| Topic | Remember |
|---|---|
| Three levels | External (views) · Conceptual (logical) · Internal (physical) |
| Keys | Super ⊇ Candidate (minimal) ⊇ Primary (unique + NOT NULL) |
| Integrity | Entity: PK not NULL · Referential: FK matches a PK or is NULL |
| Basic algebra ops | σ π ∪ − × ρ |
| SQL order | FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY |
| SQL categories | DDL (CREATE, ALTER, DROP, TRUNCATE) · DML (SELECT, INSERT, UPDATE, DELETE) · DCL (GRANT, REVOKE) · TCL (COMMIT, ROLLBACK, SAVEPOINT) |
| Normal forms | 1NF atomic · 2NF no partial · 3NF no transitive · BCNF every determinant a super key · 4NF no MVD |
| Lossless test | R1 ∩ R2 is a key of R1 or of R2 |
| ACID | Atomicity (undo) · Consistency · Isolation (locks) · Durability (redo) |
| Isolation levels | RU → RC (no dirty) → RR (no non-repeatable) → Serializable (no phantom) |
| Serializability | Precedence graph acyclic ⇒ conflict serializable |
| Recovery | Committed → REDO · uncommitted → UNDO · WAL: log before data |
| CAP | Pick 2 of Consistency, Availability, Partition tolerance |
