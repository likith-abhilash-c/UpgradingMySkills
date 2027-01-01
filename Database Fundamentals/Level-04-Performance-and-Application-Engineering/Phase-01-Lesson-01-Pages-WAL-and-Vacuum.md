# 04.01.01 · Pages WAL and Vacuum

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-03-Lesson-03-Project-03-Idempotent-Checkout.md) · [Next Lesson](../Level-04-Performance-and-Application-Engineering/Phase-01-Lesson-02-B-Trees-Heaps-and-Clustering.md)

**⬜ Not Started** · 2 h · Advanced · Interview priority **Core**

**Prerequisite** — Project 03 Idempotent Checkout  
**Phase** — Storage and access paths

## The question to answer

**Why can disk use remain high after deleting rows?**

An engine moves data in pages. PostgreSQL heap pages contain tuple versions and item pointers. Old versions can remain necessary to snapshots. Write-ahead logging records recovery information before affected pages reach durable storage.

## Learning objectives

- Explain how to trace a tuple location.
- Demonstrate the result below and defend your answer to “Why can a read-only reporting transaction delay cleanup?”

## How it works

A change creates log records and dirties cached pages. Under normal synchronous local commit the relevant log is flushed before acknowledgement. A checkpoint limits recovery work. Vacuum makes eligible dead space reusable. Long snapshots can delay cleanup.

```mermaid
flowchart LR
Change --> WAL --> DurableLog
Change --> Buffer --> DataPage
```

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

Select and execute each statement individually in autocommit mode.

Predict the outcome before execution.

```sql
-- PostgreSQL
SELECT pg_relation_size('orders_lab') AS heap_bytes,pg_total_relation_size('orders_lab') AS total_bytes;
VACUUM (ANALYZE) orders_lab;
```

### Check your prediction

Run VACUUM as a separate autocommit command. Compare sizes before and after. Total includes indexes and can exceed heap bytes. Shrinkage is not guaranteed.

### Failure modes and trade-offs

VACUUM FULL rewrites the table and requires a strong lock. Routine vacuum and ANALYZE solve different problems. SQL Server has its own storage and cleanup mechanisms.

## Interview practice

### 30 seconds · Why can disk use remain high after deleting rows?

An engine moves data in pages. PostgreSQL heap pages contain tuple versions and item pointers.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Why can a read-only reporting transaction delay cleanup?**

Its snapshot may still need old tuple versions. Track transaction age and split long reports only if weaker cross-page consistency is acceptable.

### Five minutes · Design review

**Scenario** — Compare pages read, index size and write overhead on a scaled fixture.

**Sample design answer** — I would measure the reads for a rare order and for the whole ledger. The same index can help the first and waste work for the second. I would then measure insert cost and index bytes before accepting a proposed covering index.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. VACUUM FULL rewrites the table and requires a strong lock. |
| 3–4 min | Compare a second approach using what you learned about log before data. |
| 4–5 min | Say how you would explain cleanup delays and identify one result that would change your decision. |

## Independent assignment

Draw crash recovery after commit but before a data page is flushed. Explain why a log without a valid recovery base is insufficient.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

At crash time the page on disk may still show the old value. Recovery starts from a consistent base and replays the required durable log records. A transaction without a commit is not made visible merely because some changes reached disk.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 66.6. Database Page Layout](https://www.postgresql.org/docs/current/storage-page-layout.html) · 8 min

Focus on **page header and item identifiers**. For interviews, be ready to trace a tuple location.

### 🟡 Recommended Reading

[PostgreSQL 19: 28.3. Write-Ahead Logging (WAL)](https://www.postgresql.org/docs/current/wal-intro.html) · 12 min

Focus on **log before data**. For interviews, be ready to explain crash durability.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 24.1. Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html) · 18 min

Focus on **space recovery and visibility**. For interviews, be ready to explain cleanup delays.

## Revision and progress

**Recall cue** — Why can a read-only reporting transaction delay cleanup?  
**Key point** — Its snapshot may still need old tuple versions.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-03-Lesson-03-Project-03-Idempotent-Checkout.md) · [Next Lesson](../Level-04-Performance-and-Application-Engineering/Phase-01-Lesson-02-B-Trees-Heaps-and-Clustering.md)
