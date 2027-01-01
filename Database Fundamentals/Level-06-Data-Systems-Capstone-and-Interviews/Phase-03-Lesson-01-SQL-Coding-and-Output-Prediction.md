# 06.03.01 · SQL Coding and Output Prediction

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-02-Lesson-03-Project-07C-Deployment-and-Operations.md) · [Next Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-03-Lesson-02-Production-Debugging-Interview.md)

**⬜ Not Started** · 2 h · Advanced · Interview priority **High**

**Prerequisite** — Project 07C Deployment and Operations  
**Phase** — Technical interview circuit

## The question to answer

**How do you return the second distinct highest amount and every tied order?**

Clarify whether second means second row or second distinct value. Ranking distinct value groups retains ties. Define the result for fewer than two distinct values.

## Learning objectives

- Explain how to predict ties and frame boundaries.
- Demonstrate the result below and defend your answer to “Can you solve the second value without windows?”

## How it works

Compute a dense rank in descending amount order and filter in an outer query. For a per-customer problem partition by customer. Exclude unknown amounts explicitly when the source permits nulls.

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
WITH ranked AS (SELECT id,amount,DENSE_RANK() OVER(ORDER BY amount DESC) AS pos FROM orders_lab WHERE amount IS NOT NULL) SELECT id,amount FROM ranked WHERE pos=2 ORDER BY id;
```

### Check your prediction

Expect (1,40),(2,40). Change DENSE_RANK to ROW_NUMBER and explain the unstable single winner. With two tied highest values RANK skips 2.

### Failure modes and trade-offs

A LIMIT or TOP solution commonly returns only one tied row. Distinct before selecting the complete row can lose identity.

## Interview practice

### 30 seconds · How do you return the second distinct highest amount and every tied order?

Clarify whether second means second row or second distinct value. Ranking distinct value groups retains ties.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Can you solve the second value without windows?**

Find MAX(amount) below the global maximum and select all rows equal to it. With fewer than two distinct known amounts the inner result is NULL and no row qualifies.

### Five minutes · Design review

**Scenario** — Complete timed SQL, incident and design interviews with an evidence-based self-review.

**Sample design answer** — I would state which facts I observed, which assumptions I introduced and how I could falsify my diagnosis. In a portfolio review I would show the data generator and the failed test before the fix. For employer work I would describe only my own contribution.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. A LIMIT or TOP solution commonly returns only one tied row. |
| 3–4 min | Compare a second approach using what you learned about PARTITION BY and ROWS. |
| 4–5 min | Say how you would explain anti-join null behavior and identify one result that would change your decision. |

## Independent assignment

Use 25 minutes to solve top two per group, customers without paid orders and a rolling total. Include empty input and ties. Score one point each for grain, correctness, edge cases, explanation and plan.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Top two distinct amounts per customer yield all four seed orders. The only customer with no paid order is 3. An ID-ordered running total ends at 180. Removing cancelled orders changes that last result to 160.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 9.23. Window Functions](https://www.postgresql.org/docs/current/functions-window.html) · 8 min

Focus on **ranking and value functions**. For interviews, be ready to predict ties and frame boundaries.

### 🟡 Recommended Reading

[OVER Clause (Transact-SQL) - SQL Server](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-over-clause-transact-sql) · 12 min

Focus on **PARTITION BY and ROWS**. For interviews, be ready to translate window syntax to T-SQL.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 9.25. Subquery Expressions](https://www.postgresql.org/docs/current/functions-subquery.html) · 18 min

Focus on **EXISTS and NOT IN**. For interviews, be ready to explain anti-join null behavior.

## Revision and progress

**Recall cue** — Can you solve the second value without windows?  
**Key point** — Find MAX(amount) below the global maximum and select all rows equal to it.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-02-Lesson-03-Project-07C-Deployment-and-Operations.md) · [Next Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-03-Lesson-02-Production-Debugging-Interview.md)
