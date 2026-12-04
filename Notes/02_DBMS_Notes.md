# 🗄️ Database Management System: Revision Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **2 of 12** · 🔴 **P1** · about **6–8 of 70** Preliminary MCQs; SQL queries and normalisation are written-exam favourites.\
> **Practice:** `Preliminary/ICT/05 - Database Management System/DBMS_MCQ` · **Written:** `Written/ICT/03 - Database Management System/DBMS_Written`\
> **Key:** 🔴 P1 = must know · 🟠 P2 = know well · 🟢 P3 = quick read

---

## 🔴 1. Keys and integrity

| Key | Meaning |
|---|---|
| **Super key** | Any set of attributes that uniquely identifies a row |
| **Candidate key** | A **minimal** super key (no attribute can be removed) |
| **Primary key** | The candidate key chosen; **unique + NOT NULL**; one per table |
| **Alternate key** | Candidate keys not chosen as primary |
| **Foreign key** | Attribute referring to the primary key of another (or the same) table |
| **Composite key** | Key made of two or more attributes |
| **Surrogate key** | System-generated key (auto-increment ID) with no business meaning |

**Entity integrity:** primary key cannot be NULL. **Referential integrity:** a foreign key value must match an existing primary key or be NULL (`ON DELETE CASCADE / SET NULL / RESTRICT`).\
**Prime attribute:** part of some candidate key.

## 🔴 2. Normalisation

| Form | Rule | Removes |
|---|---|---|
| **1NF** | Atomic values; no repeating groups | Multi-valued cells |
| **2NF** | 1NF + no **partial** dependency (non-prime attribute on part of a composite key) | Partial dependency |
| **3NF** | 2NF + no **transitive** dependency. For every X → A: X is a super key **or** A is prime | Transitive dependency |
| **BCNF** | For every X → A: **X is a super key** | All anomalies from FDs |
| **4NF** | BCNF + no multi-valued dependency | MVD |
| **5NF** | No join dependency | Join dependency |

**Order:** BCNF ⊂ 3NF ⊂ 2NF ⊂ 1NF (every BCNF table is in 3NF, not the reverse). Goal: remove insertion, deletion and update anomalies.

**Finding the candidate key (attribute closure):**\
R(A, B, C, D), F = {A → B, B → C, C → D}\
A⁺ = {A, B, C, D} = all attributes → **A is the candidate key**.\
Transitive A → B → C exists, so R is in **2NF but not 3NF**.

**3NF but not BCNF (classic):** R(A, B, C), F = {AB → C, C → B}\
Candidate keys: AB and AC. In C → B, C is not a super key, but B is prime → **3NF, not BCNF**.

**Armstrong's axioms:** reflexivity, augmentation, transitivity (derived: union, decomposition, pseudo-transitivity).

## 🔴 3. SQL

| Category | Commands |
|---|---|
| **DDL** | CREATE, ALTER, DROP, TRUNCATE, RENAME (auto-commit) |
| **DML** | SELECT, INSERT, UPDATE, DELETE |
| **DCL** | GRANT, REVOKE |
| **TCL** | COMMIT, ROLLBACK, SAVEPOINT |

**Logical execution order:** FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT.\
**WHERE** filters rows before grouping; **HAVING** filters groups after aggregation (can use `COUNT`, `SUM`).

| | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| Type | DML | DDL | DDL |
| Removes | Selected rows (WHERE allowed) | All rows | Table + structure |
| Rollback | Yes | Usually no | No |
| Triggers fire | Yes | No | No |

**JOINs:** INNER (matching rows only) · LEFT (all left + matches) · RIGHT · FULL OUTER · CROSS (m × n rows) · SELF join.

```sql
-- Second-highest salary
SELECT MAX(salary) FROM Employee
WHERE salary < (SELECT MAX(salary) FROM Employee);

-- Departments with more than 5 employees
SELECT dept_id, COUNT(*) FROM Employee
GROUP BY dept_id HAVING COUNT(*) > 5;
```

**NULL rules:** `x = NULL` is never true → use `IS NULL`. `COUNT(*)` counts all rows; `COUNT(col)` skips NULLs. Aggregates (SUM, AVG) ignore NULLs.\
**UNION** removes duplicates; **UNION ALL** keeps them (faster). **LIKE:** `%` = any length, `_` = one character.

## 🔴 4. Transactions: ACID and isolation

| Property | Meaning | Ensured by |
|---|---|---|
| **Atomicity** | All or nothing | Undo log / recovery manager |
| **Consistency** | Valid state → valid state | Constraints, application |
| **Isolation** | Concurrent transactions don't interfere | Concurrency control (locks) |
| **Durability** | Committed data survives crashes | Redo log, write-ahead logging |

| Isolation level | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| Read Uncommitted | Possible | Possible | Possible |
| Read Committed | ✗ | Possible | Possible |
| Repeatable Read | ✗ | ✗ | Possible |
| Serializable | ✗ | ✗ | ✗ |

**Transaction states:** Active → Partially committed → Committed, or Active → Failed → Aborted.

## 🟠 5. Concurrency control

- **Conflict:** two operations on the same item from different transactions, at least one a **write** (R-W, W-R, W-W).
- **Conflict serializable** ⇔ the **precedence graph has no cycle**.
- **2PL:** growing phase (only acquire locks) then shrinking phase (only release) → guarantees conflict serializability, but **not** deadlock freedom. **Strict 2PL** holds write locks until commit → no cascading rollback.
- **Locks:** Shared (S, read; many allowed) and Exclusive (X, write; only one).
- **Deadlock prevention (timestamps):** **Wait-Die:** older waits, younger dies. **Wound-Wait:** older wounds (aborts) younger, younger waits.

## 🟠 6. Indexing and relational algebra

- **Clustered (primary) index:** sorts the data itself; **one per table**. **Non-clustered (secondary):** separate structure; many allowed.
- **Dense index:** entry for every record. **Sparse:** entry for some records (needs sorted data).
- **B+ tree:** all data pointers in leaves; leaves are linked → fast **range queries**. B-tree stores data in internal nodes too.
- **Relational algebra:** σ select (rows) · π project (columns) · ⋈ join · × Cartesian product · ∪ union · − difference · ∩ intersection · ρ rename · ÷ division ("for all" queries).

## 🟢 7. ER model and architecture

- **ER symbols:** rectangle = entity · double rectangle = weak entity · ellipse = attribute · double ellipse = multivalued · dashed ellipse = derived · diamond = relationship · underline = key.
- **Cardinality:** 1:1, 1:N, M:N (an M:N relationship needs its own table).
- **Three-schema architecture:** external (views) · conceptual (logical) · internal (physical). **Logical data independence** (change conceptual without changing views) is harder than **physical** data independence.
- **Recovery:** write-ahead logging (log before data), checkpoints, deferred vs immediate update, shadow paging.
- **CAP theorem (distributed):** only 2 of Consistency, Availability, Partition tolerance.

## ⚠️ Exam traps

- A primary key is a candidate key, but a candidate key need not be the primary key.
- A foreign key **can** be NULL and can repeat.
- TRUNCATE is **DDL**, DELETE is **DML**.
- `WHERE COUNT(*) > 5` is invalid: aggregates go in **HAVING**.
- A table with a single-attribute key and no partial dependencies is automatically in 2NF.
- 2PL ensures serializability but can still **deadlock**.
