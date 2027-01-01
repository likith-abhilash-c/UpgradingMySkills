# 03.01.02 · Window Frames and LAG

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-01-Lesson-01-Ranking-and-Top-N-per-Group.md) · [Next Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-01-Lesson-03-Recursive-Queries-and-Hierarchies.md)

**⬜ Not Started** · 2 h · Intermediate to advanced · Interview priority **High**

**Prerequisite** — Ranking and Top N per Group  
**Phase** — Analytical SQL

## The question to answer

**Why do running totals sometimes jump by two rows?**

A partition defines eligible rows. A frame chooses which eligible rows feed a frame-sensitive calculation for the current row. LAG reads an earlier position in partition order.

## Learning objectives

- Explain how to predict ties and frame boundaries.
- Demonstrate the result below and defend your answer to “Can two ordering clauses disagree?”

## How it works

With ORDER BY, the usual default frame includes peers through the current ordering value. ROWS counts physical positions in the specified order. A unique order makes intermediate balances reproducible.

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
SELECT id,LAG(amount) OVER(ORDER BY id) AS prior,SUM(amount) OVER(ORDER BY id ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running FROM orders_lab ORDER BY id;
```

### Check your prediction

Running totals are 40,80,160,180. The first prior value is NULL. Order SUM by amount alone without an explicit frame and both 40s share 100.

### Failure modes and trade-offs

LAST_VALUE often returns the current frame end. For the final partition value specify UNBOUNDED FOLLOWING and a deterministic order.

## Interview practice

### 30 seconds · Why do running totals sometimes jump by two rows?

A partition defines eligible rows. A frame chooses which eligible rows feed a frame-sensitive calculation for the current row.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Can two ordering clauses disagree?**

Yes. OVER determines calculation sequence and the final ORDER BY determines display. A descending display can show a balance calculated from oldest to newest.

### Five minutes · Design review

**Scenario** — Produce ranked order histories and prove the behavior of ties.

**Sample design answer** — I would ask whether ties are valuable business information. For a leaderboard I would preserve shared positions, while a resume cursor needs a unique order. I would test both on equal amounts and on an account with no purchases.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. LAST_VALUE often returns the current frame end. |
| 3–4 min | Compare a second approach using what you learned about partitions and frames. |
| 4–5 min | Say how you would translate window syntax to T-SQL and identify one result that would change your decision. |

## Independent assignment

Compute a two-order moving average with ROWS BETWEEN 1 PRECEDING AND CURRENT ROW. Explain why the first average is 40.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

`AVG(amount) OVER(ORDER BY id ROWS BETWEEN 1 PRECEDING AND CURRENT ROW)` gives 40, 40, 60 and 50. The first frame contains only one observation. Division by a hard-coded two would incorrectly halve the opening value.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 9.23. Window Functions](https://www.postgresql.org/docs/current/functions-window.html) · 8 min

Focus on **ranking and value functions**. For interviews, be ready to predict ties and frame boundaries.

### 🟡 Recommended Reading

[PostgreSQL 19: 3.5. Window Functions](https://www.postgresql.org/docs/current/tutorial-window.html) · 12 min

Focus on **partitions and frames**. For interviews, be ready to trace the rows in a calculation.

### 🟢 Advanced and Optional Reading

[OVER Clause (Transact-SQL) - SQL Server](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-over-clause-transact-sql) · 18 min

Focus on **PARTITION BY and ROWS**. For interviews, be ready to translate window syntax to T-SQL.

## Revision and progress

**Recall cue** — Can two ordering clauses disagree?  
**Key point** — Yes.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-01-Lesson-01-Ranking-and-Top-N-per-Group.md) · [Next Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-01-Lesson-03-Recursive-Queries-and-Hierarchies.md)
