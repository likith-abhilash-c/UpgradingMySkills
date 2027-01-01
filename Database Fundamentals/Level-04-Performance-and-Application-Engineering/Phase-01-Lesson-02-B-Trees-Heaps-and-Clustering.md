# 04.01.02 · B Trees Heaps and Clustering

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Performance-and-Application-Engineering/Phase-01-Lesson-01-Pages-WAL-and-Vacuum.md) · [Next Lesson](../Level-04-Performance-and-Application-Engineering/Phase-01-Lesson-03-Composite-Covering-and-Partial-Indexes.md)

**⬜ Not Started** · 2 h · Advanced · Interview priority **High**

**Prerequisite** — Pages WAL and Vacuum  
**Phase** — Storage and access paths

## The question to answer

**Why might a full scan beat an index seek?**

A B-tree narrows a search through ordered separator keys to a leaf. The leaf locates rows or supplies data directly. Following many scattered references can cost more than scanning once.

## Learning objectives

- Explain how to match an index to a predicate.
- Demonstrate the result below and defend your answer to “Why is a wide random clustering key expensive?”

## How it works

A PostgreSQL B-tree normally points to heap tuples. SQL Server clustered index leaves contain data rows. Its nonclustered index uses a clustered key or heap locator. Wider keys increase page pressure. Repeated searches benefit from cached upper levels.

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
CREATE INDEX amount_lab ON orders_lab(amount);
EXPLAIN SELECT * FROM orders_lab WHERE amount=80;
```

### Check your prediction

A sequential scan is reasonable for four rows. Repeat on a scaled fixture with a rare value. Compare estimated rows and access paths rather than forcing a particular plan.

### Failure modes and trade-offs

An index does not imply sorted output. A SQL Server primary key can be nonclustered. PostgreSQL CLUSTER is a one-time physical rewrite.

## Interview practice

### 30 seconds · Why might a full scan beat an index seek?

A B-tree narrows a search through ordered separator keys to a leaf. The leaf locates rows or supplies data directly.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Why is a wide random clustering key expensive?**

It expands many nonclustered locators and can increase page splits on insertion. Measure fragmentation and write volume before changing a working key.

### Five minutes · Design review

**Scenario** — Compare pages read, index size and write overhead on a scaled fixture.

**Sample design answer** — I would measure the reads for a rare order and for the whole ledger. The same index can help the first and waste work for the second. I would then measure insert cost and index bytes before accepting a proposed covering index.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. An index does not imply sorted output. |
| 3–4 min | Compare a second approach using what you learned about clustered and nonclustered structures. |
| 4–5 min | Say how you would justify maintenance overhead and identify one result that would change your decision. |

## Independent assignment

Sketch three leaf pages and locate the range 40 through 80. Contrast equality-only hashing and ordered range access.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Use leaves [10,20], [40,40] and [70,80,90]. Descend to the first 40, scan through 80 and stop before 90. An equality hash can locate a single value but offers no natural successor traversal.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 11.2. Index Types](https://www.postgresql.org/docs/current/indexes-types.html) · 8 min

Focus on **B-tree and hash operators**. For interviews, be ready to match an index to a predicate.

### 🟡 Recommended Reading

[Index Architecture and Design Guide - SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide) · 12 min

Focus on **clustered and nonclustered structures**. For interviews, be ready to identify the row locator.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 11.1. Introduction](https://www.postgresql.org/docs/current/indexes-intro.html) · 18 min

Focus on **lookup and update cost**. For interviews, be ready to justify maintenance overhead.

## Revision and progress

**Recall cue** — Why is a wide random clustering key expensive?  
**Key point** — It expands many nonclustered locators and can increase page splits on insertion.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Performance-and-Application-Engineering/Phase-01-Lesson-01-Pages-WAL-and-Vacuum.md) · [Next Lesson](../Level-04-Performance-and-Application-Engineering/Phase-01-Lesson-03-Composite-Covering-and-Partial-Indexes.md)
