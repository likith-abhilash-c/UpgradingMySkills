# 02.02.03 · Subqueries EXISTS and Set Operations

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Relational-Design-and-Querying/Phase-02-Lesson-02-Grouping-Aggregates-and-HAVING.md) · [Next Lesson](../Level-02-Relational-Design-and-Querying/Phase-03-Lesson-01-Expressions-Strings-and-Dates.md)

**⬜ Not Started** · 1.5 h · Intermediate · Interview priority **High**

**Prerequisite** — Grouping Aggregates and HAVING  
**Phase** — Combining and reducing rows

## The question to answer

**How do you find a customer without orders when an import may contain NULL?**

EXISTS tests for any matching row. A correlated subquery refers to the outer row. NOT EXISTS retains rows with no match. A scalar subquery must return at most one row.

## Learning objectives

- Explain how to explain anti-join null behavior.
- Demonstrate the result below and defend your answer to “Can a scalar subquery return no rows?”

## How it works

NOT IN compares against every value. With a null in the list and no match, the result can be unknown. EXCEPT subtracts distinct rows. INTERSECT retains common rows. UNION removes duplicates and UNION ALL preserves them.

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
SELECT c.id FROM customers_lab c WHERE NOT EXISTS (SELECT 1 FROM orders_lab o WHERE o.customer_id=c.id);
```

### Check your prediction

Expect 3. Compare with WHERE c.id NOT IN (1,2,NULL) which yields no rows. Try SELECT id FROM customers_lab EXCEPT SELECT customer_id FROM orders_lab.

### Failure modes and trade-offs

A correlated expression describes semantics. The optimizer may implement it as an anti join. Check the plan before assuming repeated scans.

## Interview practice

### 30 seconds · How do you find a customer without orders when an import may contain NULL?

EXISTS tests for any matching row. A correlated subquery refers to the outer row.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Can a scalar subquery return no rows?**

It produces a null scalar for zero rows. More than one row raises an error in these engines. Aggregating only to suppress the error can conceal ambiguous business rules.

### Five minutes · Design review

**Scenario** — Reconcile totals before and after joins and account for customers with no activity.

**Sample design answer** — I would start at customer grain and calculate paid order totals separately from refunds. One order with two attempts and three refunds can produce six joined rows. I would reconcile each child relation at order grain before calculating the customer balance.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. A correlated expression describes semantics. |
| 3–4 min | Compare a second approach using what you learned about ALL and duplicate removal. |
| 4–5 min | Say how you would compare estimates with observations and identify one result that would change your decision. |

## Independent assignment

Use UNION ALL to append two copies of the order IDs and predict eight rows. Replace it with UNION and explain four.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

`SELECT id FROM orders_lab UNION ALL SELECT id FROM orders_lab;` emits each ID twice. Removing ALL deduplicates entire output tuples, not an implicit primary key. Include a different source label on each side and all eight tuples become distinct.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 9.25. Subquery Expressions](https://www.postgresql.org/docs/current/functions-subquery.html) · 8 min

Focus on **EXISTS and NOT IN**. For interviews, be ready to explain anti-join null behavior.

### 🟡 Recommended Reading

[PostgreSQL 19: 7.4. Combining Queries (UNION, INTERSECT, EXCEPT)](https://www.postgresql.org/docs/current/queries-union.html) · 12 min

Focus on **ALL and duplicate removal**. For interviews, be ready to predict set multiplicity.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 14.1. Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) · 18 min

Focus on **scan nodes, loops and actual execution**. For interviews, be ready to compare estimates with observations.

## Revision and progress

**Recall cue** — Can a scalar subquery return no rows?  
**Key point** — It produces a null scalar for zero rows.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Relational-Design-and-Querying/Phase-02-Lesson-02-Grouping-Aggregates-and-HAVING.md) · [Next Lesson](../Level-02-Relational-Design-and-Querying/Phase-03-Lesson-01-Expressions-Strings-and-Dates.md)
