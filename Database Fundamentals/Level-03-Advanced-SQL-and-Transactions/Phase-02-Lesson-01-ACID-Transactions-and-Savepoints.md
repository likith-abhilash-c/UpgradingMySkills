# 03.02.01 · ACID Transactions and Savepoints

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-01-Lesson-03-Recursive-Queries-and-Hierarchies.md) · [Next Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-02-Lesson-02-Isolation-MVCC-and-Anomalies.md)

**⬜ Not Started** · 2 h · Intermediate to advanced · Interview priority **High**

**Prerequisite** — Recursive Queries and Hierarchies  
**Phase** — Correctness under concurrency

## The question to answer

**Which changes survive a partial rollback?**

Atomicity groups writes, consistency concerns invariants, isolation limits concurrent observations and durability protects acknowledged commits under the configured guarantees.

## Learning objectives

- Explain how to describe a failure boundary.
- Demonstrate the result below and defend your answer to “What if the acknowledgement is lost after commit?”

## How it works

A transaction begins, changes rows and either commits or aborts. A savepoint marks a position inside it. Rolling back to that position undoes later work. The outer transaction can still abort everything.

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

Predict the outcome before execution.

```sql
-- PostgreSQL
BEGIN;
UPDATE orders_lab SET state='paid' WHERE id=2;
SAVEPOINT price_check;
UPDATE orders_lab SET amount=0 WHERE id=2;
ROLLBACK TO price_check;
SELECT state,amount FROM orders_lab WHERE id=2;
ROLLBACK;
```

### Check your prediction

Inside the transaction expect paid and 40. After final rollback expect pending and 40. SQL Server uses BEGIN TRANSACTION and SAVE TRANSACTION name.

### Failure modes and trade-offs

A rolled-back database transaction cannot unsend an email. Sequence numbers may have gaps. Keep network calls outside long-held transactions.

## Interview practice

### 30 seconds · Which changes survive a partial rollback?

Atomicity groups writes, consistency concerns invariants, isolation limits concurrent observations and durability protects acknowledged commits under the configured guarantees. 

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**What if the acknowledgement is lost after commit?**

The client is uncertain. Reconnect and query by a durable request key before retrying. A blind repeat risks applying the change twice.

### Five minutes · Design review

**Scenario** — Construct a two-session timeline and recover from one rejected operation.

**Sample design answer** — With one unit left I would combine the availability test and decrement in one write. The other caller must observe zero affected rows or handle a retryable conflict. I would also test rollback of the first caller so the waiter can take the released stock.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. A rolled-back database transaction cannot unsend an email. |
| 3–4 min | Compare a second approach using what you learned about examples and release behavior. |
| 4–5 min | Say how you would explain identity gaps and identify one result that would change your decision. |

## Independent assignment

Design an order and inventory transaction. Show which failure should cancel the whole purchase and which optional write can be skipped.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

A rejected stock reservation must undo the new order header and all lines. A failed optional gift-message insert could roll back to a savepoint if the business permits checkout without it. Commit only after verifying the reservation count.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 3.4. Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html) · 8 min

Focus on **atomicity and rollback**. For interviews, be ready to describe a failure boundary.

### 🟡 Recommended Reading

[PostgreSQL 19: SAVEPOINT](https://www.postgresql.org/docs/current/sql-savepoint.html) · 12 min

Focus on **examples and release behavior**. For interviews, be ready to undo one part of a transaction.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 9.18. Sequence Manipulation Functions](https://www.postgresql.org/docs/current/functions-sequence.html) · 18 min

Focus on **nextval and rollback**. For interviews, be ready to explain identity gaps.

## Revision and progress

**Recall cue** — What if the acknowledgement is lost after commit?  
**Key point** — The client is uncertain.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-01-Lesson-03-Recursive-Queries-and-Hierarchies.md) · [Next Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-02-Lesson-02-Isolation-MVCC-and-Anomalies.md)
