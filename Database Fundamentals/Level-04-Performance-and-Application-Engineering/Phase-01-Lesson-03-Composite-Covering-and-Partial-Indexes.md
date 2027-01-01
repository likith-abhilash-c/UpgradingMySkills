# 04.01.03 · Composite Covering and Partial Indexes

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Performance-and-Application-Engineering/Phase-01-Lesson-02-B-Trees-Heaps-and-Clustering.md) · [Next Lesson](../Level-04-Performance-and-Application-Engineering/Phase-02-Lesson-01-Execution-Plans-and-Join-Algorithms.md)

**⬜ Not Started** · 2 h · Advanced · Interview priority **High**

**Prerequisite** — B Trees Heaps and Clustering  
**Phase** — Storage and access paths

## The question to answer

**How do you support recent paid orders for one customer?**

Order key columns around equality, range and ordering requirements. An included column supplies payload without participating in tree ordering. A partial index retains only rows satisfying a predicate.

## Learning objectives

- Explain how to choose column order.
- Demonstrate the result below and defend your answer to “Can a key on (customer, date) serve date alone?”

## How it works

A customer equality narrows the key interval. Descending time and ID supply the requested order. Restricting entries to paid rows reduces index size if paid is selective. PostgreSQL index-only scans can still visit the heap for visibility.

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
CREATE INDEX paid_recent ON orders_lab(customer_id,placed DESC,id DESC) INCLUDE(amount) WHERE state='paid';
EXPLAIN (ANALYZE,BUFFERS) SELECT id,amount FROM orders_lab WHERE state='paid' AND customer_id=1 ORDER BY placed DESC,id DESC LIMIT 5;
```

### Check your prediction

The result query returns ID 1 and 40. Compare plans with and without the state filter. Only the first implies the partial predicate.

### Failure modes and trade-offs

A generic parameterized predicate may prevent proof of implication. Extra indexes amplify updates. SQL Server calls a similar structure a filtered index.

## Interview practice

### 30 seconds · How do you support recent paid orders for one customer?

Order key columns around equality, range and ordering requirements. An included column supplies payload without participating in tree ordering.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Can a key on (customer, date) serve date alone?**

It may be scanned or benefit from engine-specific optimizations. Dates for different customers are separated, so a single narrow date range across all customers is harder to isolate.

### Five minutes · Design review

**Scenario** — Compare pages read, index size and write overhead on a scaled fixture.

**Sample design answer** — I would measure the reads for a rare order and for the whole ledger. The same index can help the first and waste work for the second. I would then measure insert cost and index bytes before accepting a proposed covering index.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. A generic parameterized predicate may prevent proof of implication. |
| 3–4 min | Compare a second approach using what you learned about predicate implication. |
| 4–5 min | Say how you would explain remaining heap visits and identify one result that would change your decision. |

## Independent assignment

Measure load time and index size before and after adding the index. Explain whether rare reads justify the write cost.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Run `SELECT pg_relation_size('paid_recent');` on PostgreSQL. Compare equal-sized inserts on two identical copies differing only in the index. Paid rows add entries. Pending rows enter the index when their state changes to paid. Report the paid fraction with the timings.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 11.3. Multicolumn Indexes](https://www.postgresql.org/docs/current/indexes-multicolumn.html) · 8 min

Focus on **leading equality and range conditions**. For interviews, be ready to choose column order.

### 🟡 Recommended Reading

[PostgreSQL 19: 11.8. Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html) · 12 min

Focus on **predicate implication**. For interviews, be ready to explain when an index is eligible.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 11.9. Index-Only Scans and Covering Indexes](https://www.postgresql.org/docs/current/indexes-index-only-scans.html) · 18 min

Focus on **visibility map and INCLUDE**. For interviews, be ready to explain remaining heap visits.

## Revision and progress

**Recall cue** — Can a key on (customer, date) serve date alone?  
**Key point** — It may be scanned or benefit from engine-specific optimizations.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Performance-and-Application-Engineering/Phase-01-Lesson-02-B-Trees-Heaps-and-Clustering.md) · [Next Lesson](../Level-04-Performance-and-Application-Engineering/Phase-02-Lesson-01-Execution-Plans-and-Join-Algorithms.md)
