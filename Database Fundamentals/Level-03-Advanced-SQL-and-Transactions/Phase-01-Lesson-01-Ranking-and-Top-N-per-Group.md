# 03.01.01 · Ranking and Top N per Group

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Relational-Design-and-Querying/Phase-03-Lesson-03-Project-02-Customer-Statement.md) · [Next Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-01-Lesson-02-Window-Frames-and-LAG.md)

**⬜ Not Started** · 2 h · Intermediate to advanced · Interview priority **High**

**Prerequisite** — Project 02 Customer Statement  
**Phase** — Analytical SQL

## The question to answer

**How do you get one latest order per customer?**

Window functions compute over related rows while preserving detail. PARTITION BY restarts calculation by customer. ROW_NUMBER assigns a position, RANK leaves gaps after ties and DENSE_RANK closes them.

## Learning objectives

- Explain how to trace the rows in a calculation.
- Demonstrate the result below and defend your answer to “How would you keep customers with no orders in a latest-order query?”

## How it works

Order within each partition by date and then a unique ID for repeatability. Filter positions one query layer later because WHERE logically precedes window evaluation. The window sort does not guarantee final display order.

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
WITH r AS (SELECT id,customer_id,ROW_NUMBER() OVER(PARTITION BY customer_id ORDER BY placed DESC,id DESC) AS rn FROM orders_lab) SELECT id FROM r WHERE rn=1 ORDER BY id;
```

### Check your prediction

Expect 2 and 4. Rank amounts 80,40,40,20 descending without an ID tie breaker. RANK yields 1,2,2,4 and DENSE_RANK gives 1,2,2,3.

### Failure modes and trade-offs

Adding ID to the ranking order breaks business ties. Separate the ranking key from the presentation order when ties should survive.

## Interview practice

### 30 seconds · How do you get one latest order per customer?

Window functions compute over related rows while preserving detail. PARTITION BY restarts calculation by customer.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**How would you keep customers with no orders in a latest-order query?**

Rank orders first and left join the ranked results with rn=1 in ON. Placing that condition in WHERE removes the unmatched customers.

### Five minutes · Design review

**Scenario** — Produce ranked order histories and prove the behavior of ties.

**Sample design answer** — I would ask whether ties are valuable business information. For a leaderboard I would preserve shared positions, while a resume cursor needs a unique order. I would test both on equal amounts and on an account with no purchases.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. Adding ID to the ranking order breaks business ties. |
| 3–4 min | Compare a second approach using what you learned about ranking and value functions. |
| 4–5 min | Say how you would translate window syntax to T-SQL and identify one result that would change your decision. |

## Independent assignment

Return every joint highest order per customer. Expect IDs 1,2,3. Propose a supporting key order.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Replace ROW_NUMBER with `DENSE_RANK() OVER(PARTITION BY customer_id ORDER BY amount DESC)`. Keep pos=1. Rows 1 and 2 tie for customer 1. Row 3 wins for customer 2. A candidate key order for an index is customer_id followed by amount descending.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 3.5. Window Functions](https://www.postgresql.org/docs/current/tutorial-window.html) · 8 min

Focus on **partitions and frames**. For interviews, be ready to trace the rows in a calculation.

### 🟡 Recommended Reading

[PostgreSQL 19: 9.23. Window Functions](https://www.postgresql.org/docs/current/functions-window.html) · 12 min

Focus on **ranking and value functions**. For interviews, be ready to predict ties and frame boundaries.

### 🟢 Advanced and Optional Reading

[OVER Clause (Transact-SQL) - SQL Server](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-over-clause-transact-sql) · 18 min

Focus on **PARTITION BY and ROWS**. For interviews, be ready to translate window syntax to T-SQL.

## Revision and progress

**Recall cue** — How would you keep customers with no orders in a latest-order query?  
**Key point** — Rank orders first and left join the ranked results with rn=1 in ON.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Relational-Design-and-Querying/Phase-03-Lesson-03-Project-02-Customer-Statement.md) · [Next Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-01-Lesson-02-Window-Frames-and-LAG.md)
