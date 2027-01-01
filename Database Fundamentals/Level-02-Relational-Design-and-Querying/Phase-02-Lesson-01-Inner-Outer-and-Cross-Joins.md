# 02.02.01 · Inner Outer and Cross Joins

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Relational-Design-and-Querying/Phase-01-Lesson-03-Schema-Migrations-and-Defaults.md) · [Next Lesson](../Level-02-Relational-Design-and-Querying/Phase-02-Lesson-02-Grouping-Aggregates-and-HAVING.md)

**⬜ Not Started** · 1.5 h · Intermediate · Interview priority **High**

**Prerequisite** — Schema Migrations and Defaults  
**Phase** — Combining and reducing rows

## The question to answer

**Why did customers with no paid orders disappear?**

An inner join emits matching pairs. A left join preserves unmatched left rows with nulls. A cross join emits every pair. Right and full joins change which unmatched sides survive.

## Learning objectives

- Explain how to trace unmatched rows.
- Demonstrate the result below and defend your answer to “How does a self join work?”

## How it works

For each buyer, the ON predicate determines eligible orders. If none qualify, the outer join contributes a null-extended row. A later WHERE condition on the right side can remove that row.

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
SELECT c.id,o.id AS paid_id FROM customers_lab c LEFT JOIN orders_lab o ON o.customer_id=c.id AND o.state='paid' ORDER BY c.id;
```

### Check your prediction

Expect (1,1), (2,3), (3,NULL). Move the state predicate into WHERE to see customer 3 disappear.

### Failure modes and trade-offs

Matching m rows to n rows for one key produces m times n pairs. DISTINCT can hide evidence of an incomplete join key.

## Interview practice

### 30 seconds · Why did customers with no paid orders disappear?

An inner join emits matching pairs. A left join preserves unmatched left rows with nulls.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**How does a self join work?**

Two aliases represent distinct roles of the same relation. Join employee.manager_id to manager.id and use a left join to preserve a top-level employee.

### Five minutes · Design review

**Scenario** — Reconcile totals before and after joins and account for customers with no activity.

**Sample design answer** — I would start at customer grain and calculate paid order totals separately from refunds. One order with two attempts and three refunds can produce six joined rows. I would reconcile each child relation at order grain before calculating the customer balance.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. Matching m rows to n rows for one key produces m times n pairs. |
| 3–4 min | Compare a second approach using what you learned about joined tables, WHERE and grouping. |
| 4–5 min | Say how you would predict cardinality and order and identify one result that would change your decision. |

## Independent assignment

Compare the twelve cross-product pairs with the four inner matches. Add a second paid order and predict the left join count.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

A cross join gives 3 × 4 rows. Every order has a parent, so the inner join produces four. Another paid order for customer 1 gives that customer two matches, customer 2 one match and customer 3 one null-extended row, four rows total.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 2.6. Joins Between Tables](https://www.postgresql.org/docs/current/tutorial-join.html) · 8 min

Focus on **outer and self joins**. For interviews, be ready to trace unmatched rows.

### 🟡 Recommended Reading

[PostgreSQL 19: 7.2. Table Expressions](https://www.postgresql.org/docs/current/queries-table-expressions.html) · 12 min

Focus on **joined tables, WHERE and grouping**. For interviews, be ready to predict intermediate cardinality.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: SELECT](https://www.postgresql.org/docs/current/sql-select.html) · 18 min

Focus on **logical processing and sorting**. For interviews, be ready to predict cardinality and order.

## Revision and progress

**Recall cue** — How does a self join work?  
**Key point** — Two aliases represent distinct roles of the same relation.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Relational-Design-and-Querying/Phase-01-Lesson-03-Schema-Migrations-and-Defaults.md) · [Next Lesson](../Level-02-Relational-Design-and-Querying/Phase-02-Lesson-02-Grouping-Aggregates-and-HAVING.md)
