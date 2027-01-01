# 04.02.01 · Execution Plans and Join Algorithms

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Performance-and-Application-Engineering/Phase-01-Lesson-03-Composite-Covering-and-Partial-Indexes.md) · [Next Lesson](../Level-04-Performance-and-Application-Engineering/Phase-02-Lesson-02-Statistics-Skew-and-Plan-Reuse.md)

**⬜ Not Started** · 2 h · Advanced · Interview priority **High**

**Prerequisite** — Composite Covering and Partial Indexes  
**Phase** — Execution plans and diagnostics

## The question to answer

**How do you read a plan without guessing from the largest percentage?**

A plan is a tree of physical operations. Estimates describe expected cardinality and cost. Runtime counters expose rows, loops, reads and spills. Costs are engine-specific units.

## Learning objectives

- Explain how to compare estimates with observations.
- Demonstrate the result below and defend your answer to “What does a loop node with 10 rows and 500 loops imply?”

## How it works

Read scans into joins and then aggregates. Nested loops repeat an inner path per outer row. Hash joins build a lookup and probe it. Merge joins consume ordered inputs. A spill moves work to temporary storage when memory is insufficient.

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
EXPLAIN (ANALYZE,BUFFERS) SELECT c.id,SUM(o.amount) FROM customers_lab c JOIN orders_lab o ON c.id=o.customer_id GROUP BY c.id;
```

### Check your prediction

Locate the two input scans and two output groups. Multiply average rows by loops for repeated nodes. In SSMS enable Include Actual Execution Plan and run just SELECT.

### Failure modes and trade-offs

ANALYZE executes the command. Never treat a modifying statement as a harmless estimate. Parent time includes child work, so summing all nodes double counts.

## Interview practice

### 30 seconds · How do you read a plan without guessing from the largest percentage?

A plan is a tree of physical operations. Estimates describe expected cardinality and cost.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**What does a loop node with 10 rows and 500 loops imply?**

In PostgreSQL actual rows are reported per execution on average. The node emitted about 5000 rows in total. Check whether the parent expected so many probes.

### Five minutes · Design review

**Scenario** — Write an incident report with a baseline, competing hypotheses and measured results.

**Sample design answer** — I would line up the release time with plan history and request mix. If only one large account slowed, I would compare estimated and actual rows for that account and a typical one. If all requests wait on one writer, I would investigate transaction age first.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. ANALYZE executes the command. |
| 3–4 min | Compare a second approach using what you learned about runtime execution information. |
| 4–5 min | Say how you would choose safe diagnostic options and identify one result that would change your decision. |

## Independent assignment

Compare a selective lookup with a full report. Name the first node where observed cardinality diverges materially and propose a test.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Trace the first scan, compare estimated and actual rows, then check join output. If the scan is accurate and the join estimate diverges, inspect duplicate keys and correlation before tuning memory. A spill alone does not identify the cause of a bad estimate.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 14.1. Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) · 8 min

Focus on **scan nodes, loops and actual execution**. For interviews, be ready to compare estimates with observations.

### 🟡 Recommended Reading

[Display an Actual Execution Plan - SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/performance/display-an-actual-execution-plan) · 12 min

Focus on **runtime execution information**. For interviews, be ready to compare actual and estimated rows.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html) · 18 min

Focus on **ANALYZE and BUFFERS**. For interviews, be ready to choose safe diagnostic options.

## Revision and progress

**Recall cue** — What does a loop node with 10 rows and 500 loops imply?  
**Key point** — In PostgreSQL actual rows are reported per execution on average.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Performance-and-Application-Engineering/Phase-01-Lesson-03-Composite-Covering-and-Partial-Indexes.md) · [Next Lesson](../Level-04-Performance-and-Application-Engineering/Phase-02-Lesson-02-Statistics-Skew-and-Plan-Reuse.md)
