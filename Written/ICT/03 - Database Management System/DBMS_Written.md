# 🗄️ Database Management System: Written Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis (from `wholesyllabus.png`, Topic 3):** Primary Key, Foreign Key, Candidate Key · Super Key, Normalization (1NF, 2NF, 3NF, BCNF) · Functional Dependency, ER Diagram · SQL Queries, JOIN, Subquery · GROUP BY, HAVING, Aggregate Functions · Views, Indexing, Transactions, ACID · Serializability, Deadlock · B-Tree, B+ Tree
> (Reference texts: Silberschatz, Korth & Sudarshan *Database System Concepts*; Elmasri & Navathe *Fundamentals of Database Systems*; Ramakrishnan & Gehrke *Database Management Systems*)
>
> **How to use:** Written-exam bank: Part B has full model answers, Part C is the night-before cheat sheet. This topic's MCQs (old Part A) now live in `Preliminary/ICT/05 - Database Management System/DBMS_MCQ.md`.
>
> ⭐ = very frequently asked  |  🧮 = numerical / trace problem (written exam favourite)  |  📜 = asked in a previous exam (source in brackets)

---

## 📑 Table of Contents

- [Part B: Written & Problem-Solving Questions](#part-b-written--problem-solving-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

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

### Q16. ⭐⭐⭐ 📜 Given Account_Info(Acc_no, Acc_name, Balance, Branch_name, Branch_city, Assets), decompose it, identify the primary and foreign keys, and state the normal form. *(BB AD ICT 2025 written)*

**Functional dependencies (stated assumptions):**\
Acc_no → Acc_name, Balance, Branch_name (each account belongs to one branch)\
Branch_name → Branch_city, Assets (each branch has one city and one asset value)

**Candidate key:** Acc_no⁺ = {Acc_no, Acc_name, Balance, Branch_name, Branch_city, Assets} → **Acc_no** is the key.

**Normal form of the original table:**
- **1NF:** yes (atomic values).
- **2NF:** yes. The key is a single attribute, so no partial dependency is possible.
- **3NF:** **no**. Acc_no → Branch_name → Branch_city, Assets is a **transitive dependency** (a non-key attribute determines other non-key attributes).
- So the original table is in **2NF**. Problems: branch data repeats for every account (update anomaly); a new branch cannot be stored until it has an account (insertion anomaly); deleting a branch's last account loses the branch (deletion anomaly).

**Decomposition:**

```
 Account(Acc_no, Acc_name, Balance, Branch_name)        Branch(Branch_name, Branch_city, Assets)
         ------                    ===========  -------------------------> -----------
         PK                        FK                                      PK
```

| Table | Primary key | Foreign key |
|---|---|---|
| **Account**(Acc_no, Acc_name, Balance, Branch_name) | **Acc_no** | **Branch_name** → Branch(Branch_name) |
| **Branch**(Branch_name, Branch_city, Assets) | **Branch_name** | – |

**Result:** both tables are in **3NF** (and **BCNF**, since every determinant is a key). The decomposition is **lossless** (the common attribute Branch_name is the key of Branch) and **dependency-preserving** (each FD lies inside one table).

```sql
CREATE TABLE Branch (
    Branch_name  VARCHAR(40) PRIMARY KEY,
    Branch_city  VARCHAR(30),
    Assets       DECIMAL(18,2)
);
CREATE TABLE Account (
    Acc_no       CHAR(13) PRIMARY KEY,
    Acc_name     VARCHAR(60) NOT NULL,
    Balance      DECIMAL(15,2) CHECK (Balance >= 0),
    Branch_name  VARCHAR(40) REFERENCES Branch(Branch_name)
);
```

(The exam's schema listed Acc_name but no account number. Introduce Acc_no as the key and say so, since a name cannot identify an account uniquely.)

---

### Q17. ⭐⭐ 🧮 📜 Movies(mid, title, year), People(pid, name), Genres(gid, genre), HasRole(pid, mid, role), HasGenre(gid, mid). Write SQL to return the number of movies that are romantic comedies. *(BB Assistant Programmer 2023 written)*

**Case 1: "romantic comedy" is one genre value.**

```sql
SELECT COUNT(DISTINCT m.mid) AS romcom_count
FROM Movies m
JOIN HasGenre hg ON hg.mid = m.mid
JOIN Genres  g  ON g.gid  = hg.gid
WHERE g.genre = 'romantic comedy';
```

**Case 2: a romantic comedy is a movie tagged with both "romance" and "comedy"** (the more realistic design):

```sql
SELECT COUNT(*) AS romcom_count
FROM (
    SELECT hg.mid
    FROM HasGenre hg
    JOIN Genres g ON g.gid = hg.gid
    WHERE g.genre IN ('romance', 'comedy')
    GROUP BY hg.mid
    HAVING COUNT(DISTINCT g.genre) = 2
) AS t;
```

Equivalent with `EXISTS`: count movies m where a romance tag **and** a comedy tag exist for m. A plain `WHERE genre = 'romance' AND genre = 'comedy'` returns nothing, because one row cannot hold two values.

**Related queries often asked on this schema:**

```sql
-- Number of roles played by each person
SELECT p.name, COUNT(*) AS roles
FROM People p JOIN HasRole r ON r.pid = p.pid
GROUP BY p.pid, p.name;

-- Titles of movies released after 2010 with their genres
SELECT m.title, g.genre
FROM Movies m
JOIN HasGenre hg ON hg.mid = m.mid
JOIN Genres g ON g.gid = hg.gid
WHERE m.year > 2010;
```

All queries were run on sample data in SQLite. On sample data where movies 1 and 4 have both tags, Case 2 returns **2**.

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
