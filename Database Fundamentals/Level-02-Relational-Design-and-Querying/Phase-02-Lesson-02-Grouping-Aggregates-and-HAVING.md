# 02.02.02 · Grouping Aggregates and HAVING

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Relational-Design-and-Querying/Phase-02-Lesson-01-Inner-Outer-and-Cross-Joins.md) · [Next Lesson](../Level-02-Relational-Design-and-Querying/Phase-02-Lesson-03-Subqueries-EXISTS-and-Set-Operations.md)

**⬜ Not Started** · 1.5 h · Intermediate · Interview priority **High**

**Prerequisite** — Inner Outer and Cross Joins  
**Phase** — Combining and reducing rows

## The question to answer

**Why do COUNT(*) and COUNT(order_id) disagree?**

GROUP BY sets result grain. Aggregates consume each group. COUNT(expression) ignores nulls. HAVING filters completed groups.

## Learning objectives

- Explain how to place filters correctly.
- Demonstrate the result below and defend your answer to “Why compute an average from totals and counts?”

## How it works

A left join supplies a row even for an empty customer. SUM of all nulls is NULL. Convert to zero only when the business defines an empty total as zero. WHERE can reduce input before grouping.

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
SELECT c.id,COUNT(*) AS joined,COUNT(o.id) AS purchases,COALESCE(SUM(o.amount),0) AS total FROM customers_lab c LEFT JOIN orders_lab o ON c.id=o.customer_id GROUP BY c.id ORDER BY c.id;
```

### Check your prediction

Expect (1,2,2,80), (2,2,2,100), (3,1,0,0). Add HAVING COUNT(o.id)>1 and keep the first two.

### Failure modes and trade-offs

SUM(DISTINCT amount) collapses equal purchases. Pre-aggregate independent child tables to order grain before combining lines and refunds.

## Interview practice

### 30 seconds · Why do COUNT(*) and COUNT(order_id) disagree?

GROUP BY sets result grain. Aggregates consume each group.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Why compute an average from totals and counts?**

An average of group averages gives equal weight to groups of different sizes. Two sales of 10 and one sale of 100 average 40 overall, while the two group averages average 55.

### Five minutes · Design review

**Scenario** — Reconcile totals before and after joins and account for customers with no activity.

**Sample design answer** — I would start at customer grain and calculate paid order totals separately from refunds. One order with two attempts and three refunds can produce six joined rows. I would reconcile each child relation at order grain before calculating the customer balance.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. SUM(DISTINCT amount) collapses equal purchases. |
| 3–4 min | Compare a second approach using what you learned about count, sum and empty inputs. |
| 4–5 min | Say how you would predict intermediate cardinality and identify one result that would change your decision. |

## Independent assignment

Report paid and pending amounts in separate columns with SUM(CASE WHEN ... THEN amount ELSE 0 END). Reconcile overall paid value 120.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Use `SUM(CASE WHEN state='paid' THEN amount ELSE 0 END)` and a second expression for pending, grouped by customer_id. Paid totals are 40 and 80. Pending totals are 40 and 0. A roster left join also returns zero for the third customer.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 2.7. Aggregate Functions](https://www.postgresql.org/docs/current/tutorial-agg.html) · 8 min

Focus on **WHERE and HAVING**. For interviews, be ready to place filters correctly.

### 🟡 Recommended Reading

[PostgreSQL 19: 9.22. Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html) · 12 min

Focus on **count, sum and empty inputs**. For interviews, be ready to reconcile totals with nulls.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 7.2. Table Expressions](https://www.postgresql.org/docs/current/queries-table-expressions.html) · 18 min

Focus on **joined tables, WHERE and grouping**. For interviews, be ready to predict intermediate cardinality.

## Revision and progress

**Recall cue** — Why compute an average from totals and counts?  
**Key point** — An average of group averages gives equal weight to groups of different sizes.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Relational-Design-and-Querying/Phase-02-Lesson-01-Inner-Outer-and-Cross-Joins.md) · [Next Lesson](../Level-02-Relational-Design-and-Querying/Phase-02-Lesson-03-Subqueries-EXISTS-and-Set-Operations.md)
