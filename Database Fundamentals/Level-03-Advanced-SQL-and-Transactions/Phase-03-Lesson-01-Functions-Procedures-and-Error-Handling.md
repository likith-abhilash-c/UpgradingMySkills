# 03.03.01 · Functions Procedures and Error Handling

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-02-Lesson-03-Locks-Blocking-and-Deadlocks.md) · [Next Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-03-Lesson-02-Triggers-and-Audit-Trails.md)

**⬜ Not Started** · 2 h · Intermediate to advanced · Interview priority **High**

**Prerequisite** — Locks Blocking and Deadlocks  
**Phase** — Database programming

## The question to answer

**When should a business operation be a stored procedure?**

Functions compute values or relations for use in expressions. Procedures expose callable operations. Transaction control, return conventions and error semantics vary by engine.

## Learning objectives

- Explain how to plan rollback and error propagation.
- Demonstrate the result below and defend your answer to “Why check the affected count before another statement?”

## How it works

For a payment transition require pending state and exactly one affected row. In T-SQL TRY transfers eligible failures to CATCH. XACT_STATE distinguishes absent, committable and doomed transactions. THROW preserves the caught error.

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
-- SQL Server, own transaction only
SET XACT_ABORT ON;
BEGIN TRY
 BEGIN TRANSACTION;
 UPDATE orders_lab SET state='paid' WHERE id=2 AND state='pending';
 IF @@ROWCOUNT<>1 THROW 50001,'Invalid transition',1;
 COMMIT;
END TRY
BEGIN CATCH
 IF XACT_STATE()<>0 ROLLBACK;
 THROW;
END CATCH;
```

### Check your prediction

First run succeeds. A repeat throws 50001. Package the block in CREATE OR ALTER PROCEDURE dbo.PayOrder @id int AS ... using @id for 2.

### Failure modes and trade-offs

An unconditional rollback inside a nested procedure can undo caller work. Define who owns the transaction and capture row counts immediately.

## Interview practice

### 30 seconds · When should a business operation be a stored procedure?

Functions compute values or relations for use in expressions. Procedures expose callable operations.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Why check the affected count before another statement?**

In T-SQL many statements reset @@ROWCOUNT. Test or save it immediately after the statement whose effect matters.

### Five minutes · Design review

**Scenario** — Package a validated state transition and demonstrate duplicate protection.

**Sample design answer** — I would expose one controlled transition to paid, reject unexpected prior state and save the request outcome. If an audit insert fails I need an explicit decision on whether payment state may commit. I would test that decision with an induced failure.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. An unconditional rollback inside a nested procedure can undo caller work. |
| 3–4 min | Compare a second approach using what you learned about parameters and procedure creation. |
| 4–5 min | Say how you would predict transaction survival and identify one result that would change your decision. |

## Independent assignment

Write a pure fee calculation separately. Compare testing it with testing a procedure that changes state. Include a missing ID test.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

A pure calculation such as `SELECT CAST(100.00*0.025 AS decimal(12,2));` returns 2.50 without writes. For PayOrder test success, replay and ID 999. On failure check that the caller receives an error and that no unintended transaction remains open.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[TRY...CATCH (Transact-SQL) - SQL Server](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/try-catch-transact-sql) · 8 min

Focus on **CATCH and uncommittable transactions**. For interviews, be ready to plan rollback and error propagation.

### 🟡 Recommended Reading

[Create a stored procedure - SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/stored-procedures/create-a-stored-procedure) · 12 min

Focus on **parameters and procedure creation**. For interviews, be ready to package a repeatable database operation.

### 🟢 Advanced and Optional Reading

[SET XACT_ABORT (Transact-SQL) - SQL Server](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-xact-abort-transact-sql) · 18 min

Focus on **runtime errors and THROW**. For interviews, be ready to predict transaction survival.

## Revision and progress

**Recall cue** — Why check the affected count before another statement?  
**Key point** — In T-SQL many statements reset @@ROWCOUNT.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-02-Lesson-03-Locks-Blocking-and-Deadlocks.md) · [Next Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-03-Lesson-02-Triggers-and-Audit-Trails.md)
