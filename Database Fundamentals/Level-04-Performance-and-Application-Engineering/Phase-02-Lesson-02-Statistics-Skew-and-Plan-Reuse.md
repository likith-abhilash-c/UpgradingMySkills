# 04.02.02 · Statistics Skew and Plan Reuse

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Performance-and-Application-Engineering/Phase-02-Lesson-01-Execution-Plans-and-Join-Algorithms.md) · [Next Lesson](../Level-04-Performance-and-Application-Engineering/Phase-02-Lesson-03-Monitoring-Waits-and-Regression-Triage.md)

**⬜ Not Started** · 2 h · Advanced · Interview priority **High**

**Prerequisite** — Execution Plans and Join Algorithms  
**Phase** — Execution plans and diagnostics

## The question to answer

**Why is the same query fast for one customer and slow for another?**

Statistics summarize distributions. Estimates influence access paths, join order and memory choices. A cached plan can fit common parameters poorly when data is skewed.

## Learning objectives

- Explain how to recognize skew and dependence.
- Demonstrate the result below and defend your answer to “How does skew differ from correlation?”

## How it works

A histogram describes ranges and frequent values describe concentrations. Correlated filters can defeat independent estimates. PostgreSQL prepared statements can use custom or generic plans. SQL Server can compile using observed parameter values and may support variants.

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

For scale testing, create a separate copy with a new primary key per generated row. In PostgreSQL, after the four seed rows, run the following once. Record results on the original four rows first.

```sql
INSERT INTO orders_lab(id,customer_id,amount,state,placed)
SELECT n, CASE WHEN n<=99000 THEN 1 ELSE 2 END,
       n+100, CASE WHEN n%100=0 THEN 'paid' ELSE 'pending' END,
       DATE '2026-01-01' + (n%31)
FROM generate_series(5,100000) AS g(n);
ANALYZE orders_lab;
```

Predict the outcome before execution.

```sql
-- PostgreSQL
ANALYZE orders_lab;
PREPARE lookup_lab(int) AS SELECT * FROM orders_lab WHERE customer_id=$1;
EXPLAIN EXECUTE lookup_lab(1);
EXPLAIN EXECUTE lookup_lab(3);
```

### Check your prediction

One customer returns two rows and the other none. Build a 99 percent heavy customer in the scale lab. Compare estimated and actual rows for both cases.

### Failure modes and trade-offs

Refreshing statistics cannot make every parameter share an ideal plan. Avoid clearing a production cache to test a single query.

## Interview practice

### 30 seconds · Why is the same query fast for one customer and slow for another?

Statistics summarize distributions. Estimates influence access paths, join order and memory choices.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**How does skew differ from correlation?**

Skew means one value is unusually frequent. Correlation means one attribute predicts another. A city and postcode filter may be much less selective together than independence suggests.

### Five minutes · Design review

**Scenario** — Write an incident report with a baseline, competing hypotheses and measured results.

**Sample design answer** — I would line up the release time with plan history and request mix. If only one large account slowed, I would compare estimated and actual rows for that account and a typical one. If all requests wait on one writer, I would investigate transaction age first.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. Refreshing statistics cannot make every parameter share an ideal plan. |
| 3–4 min | Compare a second approach using what you learned about generic and custom plans. |
| 4–5 min | Say how you would test a regression hypothesis and identify one result that would change your decision. |

## Independent assignment

Compare planning overhead and execution cost for repeated rare and common parameters. Record what would justify changing reuse behavior.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Use the same session for PREPARE and EXECUTE. On the larger sample compare customer 1 with 2. Record plan type, actual rows, buffers and time. An empty customer 3 is a useful control. Retest with a fresh prepared statement after changing the data distribution.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 14.2. Statistics Used by the Planner](https://www.postgresql.org/docs/current/planner-stats.html) · 8 min

Focus on **single-column and extended statistics**. For interviews, be ready to recognize skew and dependence.

### 🟡 Recommended Reading

[PostgreSQL 19: PREPARE](https://www.postgresql.org/docs/current/sql-prepare.html) · 12 min

Focus on **generic and custom plans**. For interviews, be ready to explain parameter-sensitive choices.

### 🟢 Advanced and Optional Reading

[Monitor Performance by Using the Query Store - SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store) · 18 min

Focus on **regressed queries and plan history**. For interviews, be ready to test a regression hypothesis.

## Revision and progress

**Recall cue** — How does skew differ from correlation?  
**Key point** — Skew means one value is unusually frequent.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Performance-and-Application-Engineering/Phase-02-Lesson-01-Execution-Plans-and-Join-Algorithms.md) · [Next Lesson](../Level-04-Performance-and-Application-Engineering/Phase-02-Lesson-03-Monitoring-Waits-and-Regression-Triage.md)
