# 03.02.03 · Locks Blocking and Deadlocks

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-02-Lesson-02-Isolation-MVCC-and-Anomalies.md) · [Next Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-03-Lesson-01-Functions-Procedures-and-Error-Handling.md)

**⬜ Not Started** · 2 h · Intermediate to advanced · Interview priority **High**

**Prerequisite** — Isolation MVCC and Anomalies  
**Phase** — Correctness under concurrency

## The question to answer

**What distinguishes a slow lock wait from a deadlock?**

Blocking is waiting for an incompatible lock. A deadlock is a cycle of dependencies where each participant needs another to release a resource.

## Learning objectives

- Explain how to draw a wait cycle.
- Demonstrate the result below and defend your answer to “Can a single UPDATE deadlock?”

## How it works

A holds row 1 and B holds row 2. A requests row 2 and waits. B requests row 1, closing the cycle. The engine selects a victim to break it. Record statements, resources and transaction order before changing code.

```mermaid
flowchart LR
A -->|waits for row 2| B
B -->|waits for row 1| A
```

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

Use two connections and execute one labeled section at a time.

```sql
-- PostgreSQL, separate sessions on the same committed fixture
-- A
BEGIN; SELECT id FROM orders_lab WHERE id=1 FOR UPDATE;
-- B
BEGIN; SELECT id FROM orders_lab WHERE id=2 FOR UPDATE;
-- A
SELECT id FROM orders_lab WHERE id=2 FOR UPDATE;
-- B
SELECT id FROM orders_lab WHERE id=1 FOR UPDATE;
```

### Check your prediction

Run one marked block at a time. Expect one deadlock error. ROLLBACK in both sessions promptly. Repeat acquiring 1 first in both, ending A before continuing B.

### Failure modes and trade-offs

A longer timeout cannot remove a cycle. Retry the entire aborted transaction with bounded backoff. Keep lock ordering consistent and transactions short.

## Interview practice

### 30 seconds · What distinguishes a slow lock wait from a deadlock?

Blocking is waiting for an incompatible lock. A deadlock is a cycle of dependencies where each participant needs another to release a resource.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Can a single UPDATE deadlock?**

Yes. It may touch several keys, indexes and referenced objects. Concurrent plans can acquire overlapping resources in different orders.

### Five minutes · Design review

**Scenario** — Construct a two-session timeline and recover from one rejected operation.

**Sample design answer** — With one unit left I would combine the availability test and decrement in one write. The other caller must observe zero affected rows or handle a retryable conflict. I would also test rollback of the first caller so the waiter can take the released stock.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. A longer timeout cannot remove a cycle. |
| 3–4 min | Compare a second approach using what you learned about deadlock graphs and prevention. |
| 4–5 min | Say how you would compare snapshot and locking readers and identify one result that would change your decision. |

## Independent assignment

Draw a wait graph, label the victim from observed output and explain why victim choice cannot be assumed.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

The cycle is A → B for row 2 and B → A for row 1. Once a victim aborts, release both transactions. Sorting IDs on every path reduces this cycle. Other tables and indexes can introduce additional dependencies.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 13.3. Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html) · 8 min

Focus on **row locks and deadlocks**. For interviews, be ready to draw a wait cycle.

### 🟡 Recommended Reading

[Deadlocks Guide - SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide) · 12 min

Focus on **deadlock graphs and prevention**. For interviews, be ready to identify a cyclic dependency.

### 🟢 Advanced and Optional Reading

[Transaction Locking and Row Versioning Guide - SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide) · 18 min

Focus on **isolation and row versioning**. For interviews, be ready to compare snapshot and locking readers.

## Revision and progress

**Recall cue** — Can a single UPDATE deadlock?  
**Key point** — Yes.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-02-Lesson-02-Isolation-MVCC-and-Anomalies.md) · [Next Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-03-Lesson-01-Functions-Procedures-and-Error-Handling.md)
