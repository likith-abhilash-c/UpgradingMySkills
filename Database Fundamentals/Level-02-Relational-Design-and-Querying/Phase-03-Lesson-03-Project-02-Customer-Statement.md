# 02.03.03 · Project 02 Customer Statement

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Relational-Design-and-Querying/Phase-03-Lesson-02-Views-and-Common-Table-Expressions.md) · [Next Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-01-Lesson-01-Ranking-and-Top-N-per-Group.md)

**⬜ Not Started** · 5 h · Intermediate · Interview priority **High**

**Prerequisite** — Views and Common Table Expressions  
**Phase** — Reporting features

## The question to answer

**How do you prove a customer statement is complete?**

A statement connects a customer roster to order detail while preserving empty accounts. Reconciliation compares the report with an independent computation at the source grain.

## Learning objectives

- Explain how to predict intermediate cardinality.
- Demonstrate the result below and defend your answer to “What reconciliation detects the wrong customer receiving a payment?”

## How it works

Support wants one row per customer with paid count, paid value and unpaid exposure. Cancelled purchases have no exposure. Aggregate each category before joining additional one-to-many data.

```mermaid
flowchart LR
Customers --> LeftJoin
Orders --> LeftJoin --> GroupByBuyer --> Statement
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

Predict the outcome before execution. Keep scripts, synthetic inputs and observed results under version control. Exclude credentials and database dumps.

```sql
SELECT c.id,COUNT(CASE WHEN o.state='paid' THEN 1 END) AS paid_count,SUM(CASE WHEN o.state='paid' THEN o.amount ELSE 0 END) AS paid,SUM(CASE WHEN o.state='pending' THEN o.amount ELSE 0 END) AS pending FROM customers_lab c LEFT JOIN orders_lab o ON o.customer_id=c.id GROUP BY c.id ORDER BY c.id;
```

### Check your prediction

Expect (1,1,40,40), (2,1,80,0), (3,0,0,0). Independently sum paid source rows. Both paths must give 120.

### Failure modes and trade-offs

Joining raw payment attempts before summing duplicates order amounts. A report should define treatment of failed attempts explicitly.

## Interview practice

### 30 seconds · How do you prove a customer statement is complete?

A statement connects a customer roster to order detail while preserving empty accounts. Reconciliation compares the report with an independent computation at the source grain.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**What reconciliation detects the wrong customer receiving a payment?**

The grand total remains unchanged. Compare grouped values by customer and trace the mismatched order IDs to their source keys.

### Five minutes · Design review

**Scenario** — Build a reusable reporting interface with clear date and grain contracts.

**Sample design answer** — Support needs current detail while finance may accept yesterday's snapshot. I would share a definition of paid status, expose the refresh time and reconcile the snapshot against the same cutoff. A live query run later is a poor comparison.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. Joining raw payment attempts before summing duplicates order amounts. |
| 3–4 min | Compare a second approach using what you learned about count, sum and empty inputs. |
| 4–5 min | Say how you would explain interface stability and identify one result that would change your decision. |

## Project deliverables and acceptance

Deliver an ER diagram, reporting view, reconciliation query and regression fixture with a repeated payment attempt. Restrict the view to required columns.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Store attempts (1,failed) and (1,succeeded) for order 1. Joining both to its order would add 40 twice. Reduce attempts to one successful order key with EXISTS before joining or compute attempts in a separate aggregate. The statement must still show 120 paid.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 7.2. Table Expressions](https://www.postgresql.org/docs/current/queries-table-expressions.html) · 8 min

Focus on **joined tables, WHERE and grouping**. For interviews, be ready to predict intermediate cardinality.

### 🟡 Recommended Reading

[PostgreSQL 19: 9.22. Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html) · 12 min

Focus on **count, sum and empty inputs**. For interviews, be ready to reconcile totals with nulls.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 3.2. Views](https://www.postgresql.org/docs/current/tutorial-views.html) · 18 min

Focus on **view definitions**. For interviews, be ready to explain interface stability.

## Revision and progress

**Recall cue** — What reconciliation detects the wrong customer receiving a payment?  
**Key point** — The grand total remains unchanged.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Relational-Design-and-Querying/Phase-03-Lesson-02-Views-and-Common-Table-Expressions.md) · [Next Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-01-Lesson-01-Ranking-and-Top-N-per-Group.md)
