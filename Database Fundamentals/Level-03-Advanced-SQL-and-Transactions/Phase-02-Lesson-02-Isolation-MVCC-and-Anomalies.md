# 03.02.02 · Isolation MVCC and Anomalies

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-02-Lesson-01-ACID-Transactions-and-Savepoints.md) · [Next Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-02-Lesson-03-Locks-Blocking-and-Deadlocks.md)

**⬜ Not Started** · 2 h · Intermediate to advanced · Interview priority **High**

**Prerequisite** — ACID Transactions and Savepoints  
**Phase** — Correctness under concurrency

## The question to answer

**Can two reads in one transaction disagree?**

Multi-version concurrency control lets a reader see eligible row versions under a snapshot. Read Committed in PostgreSQL obtains a fresh snapshot per statement. Repeatable Read normally retains one snapshot after its first data statement.

## Learning objectives

- Explain how to choose a retry boundary.
- Demonstrate the result below and defend your answer to “Is a phantom the same as a lost update?”

## How it works

A dirty read sees uncommitted data. A nonrepeatable read observes a changed row. A phantom changes predicate membership. Snapshot isolation can permit write skew when disjoint updates jointly violate an invariant. Serializable isolation can abort a conflicting transaction to preserve a serial explanation.

## Guided lab

### Starting data

Use a fresh, private practice database for this exercise. Run this once if the tables are absent. For repeat practice use a fresh copy. Shared-session experiments need both connections pointing to the **same committed tables**. One row represents one order in a single currency.

```sql
CREATE TABLE customers_lab(id int PRIMARY KEY);
CREATE TABLE orders_lab(
 id int PRIMARY KEY,
 customer_id int NOT NULL REFERENCES customers_lab(id),
 amount decimal(12,2) NOT NULL CHECK(amount>=0),
 state varchar(12) NOT NULL,
 placed date NOT NULL
);
INSERT INTO customers_lab(id) VALUES (1),(2),(3);
INSERT INTO orders_lab(id,customer_id,amount,state,placed) VALUES
 (1,1,40,'paid','20260101'),
 (2,1,40,'pending','20260102'),
 (3,2,80,'paid','20260103'),
 (4,2,20,'cancelled','20260104');
```

In A run BEGIN and the first SELECT only. In B run the UPDATE. Return to A for the final SELECT and ROLLBACK. End any open transaction before repeating.

Use two connections and execute one labeled section at a time.

```sql
-- PostgreSQL A
BEGIN ISOLATION LEVEL READ COMMITTED;
SELECT amount FROM orders_lab WHERE id=1;
-- B in a separate connection, autocommit
UPDATE orders_lab SET amount=41 WHERE id=1;
-- A again
SELECT amount FROM orders_lab WHERE id=1;
ROLLBACK;
```

### Check your prediction

A sees 40 then 41. Reset B to 40 before repeating with REPEATABLE READ. A then sees 40 twice. A's rollback cannot undo B's commit.

### Failure modes and trade-offs

SQL Server READ COMMITTED behavior depends on READ_COMMITTED_SNAPSHOT. Inspect database options before predicting blocking. NOLOCK permits inconsistent results.

## Interview practice

### 30 seconds · Can two reads in one transaction disagree?

Multi-version concurrency control lets a reader see eligible row versions under a snapshot. Read Committed in PostgreSQL obtains a fresh snapshot per statement.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Is a phantom the same as a lost update?**

A phantom changes which rows qualify on a repeat predicate read. A lost update overwrites a prior change, often after stale application-side arithmetic.

### Five minutes · Design review

**Scenario** — Construct a two-session timeline and recover from one rejected operation.

**Sample design answer** — With one unit left I would combine the availability test and decrement in one write. The other caller must observe zero affected rows or handle a retryable conflict. I would also test rollback of the first caller so the waiter can take the released stock.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. SQL Server READ COMMITTED behavior depends on READ_COMMITTED_SNAPSHOT. |
| 3–4 min | Compare a second approach using what you learned about snapshot visibility. |
| 4–5 min | Say how you would compare snapshot and locking readers and identify one result that would change your decision. |

## Independent assignment

Sketch two on-call staff each reading two active staff and disabling their own row. Explain a shared lock target or serializable retry.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

A reads two on-call staff and B reads the same two. A disables Alice and B disables Bob. Disjoint writes can leave zero staff. Lock the same roster row before checking the count at Read Committed, or use Serializable and re-evaluate the entire rule on retry.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 13.2. Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html) · 8 min

Focus on **isolation table and serialization failures**. For interviews, be ready to choose a retry boundary.

### 🟡 Recommended Reading

[PostgreSQL 19: 13.1. Introduction](https://www.postgresql.org/docs/current/mvcc-intro.html) · 12 min

Focus on **snapshot visibility**. For interviews, be ready to explain concurrent reads.

### 🟢 Advanced and Optional Reading

[Transaction Locking and Row Versioning Guide - SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide) · 18 min

Focus on **isolation and row versioning**. For interviews, be ready to compare snapshot and locking readers.

## Revision and progress

**Recall cue** — Is a phantom the same as a lost update?  
**Key point** — A phantom changes which rows qualify on a repeat predicate read.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-02-Lesson-01-ACID-Transactions-and-Savepoints.md) · [Next Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-02-Lesson-03-Locks-Blocking-and-Deadlocks.md)
