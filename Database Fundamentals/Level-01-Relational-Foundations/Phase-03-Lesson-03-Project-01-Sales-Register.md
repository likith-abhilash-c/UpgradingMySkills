# 01.03.03 · Project 01 Sales Register

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Relational-Foundations/Phase-03-Lesson-02-Filtering-Sorting-and-Paging.md) · [Next Lesson](../Level-02-Relational-Design-and-Querying/Phase-01-Lesson-01-ER-Models-and-Cardinality.md)

**⬜ Not Started** · 3 h · Beginner · Interview priority **High**

**Prerequisite** — Filtering Sorting and Paging  
**Phase** — Writing and reading SQL

## The question to answer

**What makes a daily sales figure auditable?**

Define the population, unit and boundary before summing. A paid order contributes its recorded amount once to the order-date report.

## Learning objectives

- Explain how to trace projected rows.
- Demonstrate the result below and defend your answer to “Why might finance report a different January figure?”

## How it works

Operations wants a list of paid purchases by order date. Use one currency, exclude cancelled and pending rows, and define the start as inclusive and the end as exclusive. Preserve the detail so finance can reproduce a total.

```mermaid
flowchart LR
Orders --> DateFilter --> PaidOnly --> Detail --> Reconciliation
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
SELECT id,amount FROM orders_lab WHERE state='paid' AND placed >= '20260101' AND placed < '20260201' ORDER BY id;
```

### Check your prediction

Expect IDs 1 and 3 totalling 120. Add a paid February 1 order and confirm January stays 120.

### Failure modes and trade-offs

The order date cannot answer when cash settled. A separate payment timestamp is needed. A final-day midnight cutoff can drop almost a day of timestamp data.

## Interview practice

### 30 seconds · What makes a daily sales figure auditable?

Define the population, unit and boundary before summing. A paid order contributes its recorded amount once to the order-date report.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Why might finance report a different January figure?**

An order placed on January 31 may settle in February. Reconcile by order ID and event timestamp before assuming the arithmetic is wrong.

### Five minutes · Design review

**Scenario** — Produce a reproducible sales register with safe edits and deterministic output.

**Sample design answer** — My report contracts specify order date, inclusive start, exclusive end and currency. To investigate a mismatch I would first compare included IDs, then amounts. A second report based on settlement date could disagree legitimately.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. The order date cannot answer when cash settled. |
| 3–4 min | Compare a second approach using what you learned about date arithmetic and time zones. |
| 4–5 min | Say how you would explain alias visibility and identify one result that would change your decision. |

## Project deliverables and acceptance

Deliver schema, seed, report and three boundary tests. Require unique IDs, no personal fields and the same output on both engines.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Use a paid order on January 1, a pending order on January 31 and a paid order on February 1. Only the first belongs to January paid orders. Reconcile with `SELECT SUM(amount) FROM orders_lab WHERE state='paid' AND placed>='20260101' AND placed<'20260201';` on the original fixture before adding cases.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 2.5. Querying a Table](https://www.postgresql.org/docs/current/tutorial-select.html) · 8 min

Focus on **expressions and filtering**. For interviews, be ready to trace projected rows.

### 🟡 Recommended Reading

[PostgreSQL 19: 9.9. Date/Time Functions and Operators](https://www.postgresql.org/docs/current/functions-datetime.html) · 12 min

Focus on **date arithmetic and time zones**. For interviews, be ready to choose report boundaries.

### 🟢 Advanced and Optional Reading

[SELECT (Transact-SQL) - SQL Server](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-transact-sql) · 18 min

Focus on **logical processing order**. For interviews, be ready to explain alias visibility.

## Revision and progress

**Recall cue** — Why might finance report a different January figure?  
**Key point** — An order placed on January 31 may settle in February.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Relational-Foundations/Phase-03-Lesson-02-Filtering-Sorting-and-Paging.md) · [Next Lesson](../Level-02-Relational-Design-and-Querying/Phase-01-Lesson-01-ER-Models-and-Cardinality.md)
