# 02.03.02 · Views and Common Table Expressions

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Relational-Design-and-Querying/Phase-03-Lesson-01-Expressions-Strings-and-Dates.md) · [Next Lesson](../Level-02-Relational-Design-and-Querying/Phase-03-Lesson-03-Project-02-Customer-Statement.md)

**⬜ Not Started** · 1.5 h · Intermediate · Interview priority **High**

**Prerequisite** — Expressions Strings and Dates  
**Phase** — Reporting features

## The question to answer

**Does naming a query save its result?**

A common table expression names a relation within a statement. A regular view stores a query definition for reuse. A materialized view persists result rows and needs a freshness policy.

## Learning objectives

- Explain how to explain interface stability.
- Demonstrate the result below and defend your answer to “When is a temporary table useful?”

## How it works

A planner can inline eligible expressions or materialize intermediate results. A regular view follows base data under transaction visibility rules. Use explicit columns as an interface and inspect the actual plan for repeated work.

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

In SSMS select and execute only the view definition first. Execute the remaining query as a second batch.

Predict the outcome before execution.

```sql
CREATE VIEW paid_lab AS SELECT id,customer_id,amount FROM orders_lab WHERE state='paid';
-- Run the following separately in SSMS
WITH totals AS (SELECT customer_id,SUM(amount) AS n FROM paid_lab GROUP BY customer_id) SELECT * FROM totals WHERE n>=50;
```

### Check your prediction

Run CREATE VIEW as its own batch. The second statement returns customer 2 with 80. Change order 2 to paid and re-run to include customer 1.

### Failure modes and trade-offs

A CTE is scoped to the next statement. A view alone cannot promise output order or fast execution.

## Interview practice

### 30 seconds · Does naming a query save its result?

A common table expression names a relation within a statement. A regular view stores a query definition for reuse.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**When is a temporary table useful?**

A multi-step report can materialize a costly intermediate result, index it and inspect its row count. The extra writes and lifetime management must be justified by reuse.

### Five minutes · Design review

**Scenario** — Build a reusable reporting interface with clear date and grain contracts.

**Sample design answer** — Support needs current detail while finance may accept yesterday's snapshot. I would share a definition of paid status, expose the refresh time and reconcile the snapshot against the same cutoff. A live query run later is a poor comparison.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. A CTE is scoped to the next statement. |
| 3–4 min | Compare a second approach using what you learned about recursion and materialization. |
| 4–5 min | Say how you would state when results become stale and identify one result that would change your decision. |

## Independent assignment

Compare the plan to a derived table. Specify when a nightly snapshot would violate a support team's freshness target.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Use `SELECT customer_id,SUM(amount) FROM (SELECT customer_id,amount FROM orders_lab WHERE state='paid') AS p GROUP BY customer_id HAVING SUM(amount)>=50;`. Expect the same qualifying group. Compare actual plans before attributing a speed difference to syntax.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 3.2. Views](https://www.postgresql.org/docs/current/tutorial-views.html) · 8 min

Focus on **view definitions**. For interviews, be ready to explain interface stability.

### 🟡 Recommended Reading

[PostgreSQL 19: 7.8. WITH Queries (Common Table Expressions)](https://www.postgresql.org/docs/current/queries-with.html) · 12 min

Focus on **recursion and materialization**. For interviews, be ready to distinguish evaluation from naming.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: CREATE MATERIALIZED VIEW](https://www.postgresql.org/docs/current/sql-creatematerializedview.html) · 18 min

Focus on **stored query results**. For interviews, be ready to state when results become stale.

## Revision and progress

**Recall cue** — When is a temporary table useful?  
**Key point** — A multi-step report can materialize a costly intermediate result, index it and inspect its row count.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Relational-Design-and-Querying/Phase-03-Lesson-01-Expressions-Strings-and-Dates.md) · [Next Lesson](../Level-02-Relational-Design-and-Querying/Phase-03-Lesson-03-Project-02-Customer-Statement.md)
