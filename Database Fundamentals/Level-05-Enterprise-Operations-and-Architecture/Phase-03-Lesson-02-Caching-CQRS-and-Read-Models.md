# 05.03.02 · Caching CQRS and Read Models

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-03-Lesson-01-Partitioning-Sharding-and-Consistency.md) · [Next Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-03-Lesson-03-Outbox-CDC-and-Sagas.md)

**⬜ Not Started** · 2.5 h · Advanced · Interview priority **High**

**Prerequisite** — Partitioning Sharding and Consistency  
**Phase** — Scale and distributed workflows

## The question to answer

**How do you keep a fast dashboard without promising immediate freshness?**

Cache-aside reads cache first, falls back to the store and populates on a miss. CQRS separates read and write models. A materialized projection precomputes a query result.

## Learning objectives

- Explain how to trace a stale cache read.
- Demonstrate the result below and defend your answer to “What if the cache becomes unavailable?”

## How it works

After commit, invalidate or refresh affected keys. A concurrent miss can repopulate an old value after invalidation. Version keys, bound expiry, coalesce concurrent misses and measure age. Include tenant and visibility scope in the key.

```mermaid
flowchart LR
Client --> Cache
Cache -->|miss| Database --> Fill --> Cache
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

Predict the outcome before execution.

```sql
-- PostgreSQL
CREATE MATERIALIZED VIEW revenue_lab AS SELECT SUM(amount) AS paid FROM orders_lab WHERE state='paid';
UPDATE orders_lab SET state='paid' WHERE id=2;
SELECT * FROM revenue_lab;
REFRESH MATERIALIZED VIEW revenue_lab;
SELECT * FROM revenue_lab;
```

### Check your prediction

Expect 120 before refresh and 160 afterwards. The dashboard can tolerate a defined delay. Checkout must validate available stock at the authoritative write path.

### Failure modes and trade-offs

A ten-minute TTL cannot alone guarantee ten-minute freshness when a stale replica feeds the cache. Refresh can block readers. Plan fallback capacity.

## Interview practice

### 30 seconds · How do you keep a fast dashboard without promising immediate freshness?

Cache-aside reads cache first, falls back to the store and populates on a miss. CQRS separates read and write models.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**What if the cache becomes unavailable?**

Use bounded fallback and coalesce equivalent requests. Shed optional work if the writer lacks capacity. An unlimited fallback can turn a cache incident into a full outage.

### Five minutes · Design review

**Scenario** — Trace one order across partitions, replicas, cache and asynchronous consumers.

**Sample design answer** — I would keep stock decisions on one authoritative path and let the dashboard lag. The relay may redeliver after a crash, so the consumer needs a durable receipt. I would alarm on the oldest pending event and expose projection age.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. A ten-minute TTL cannot alone guarantee ten-minute freshness when a stale replica feeds the cache. |
| 3–4 min | Compare a second approach using what you learned about separate read and write stores. |
| 4–5 min | Say how you would plan refresh availability and identify one result that would change your decision. |

## Independent assignment

Draw the stale refill race. Specify a freshness indicator, bypass path and behavior during cache outage.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

A miss reads old value V1. A writer commits V2 and invalidates the cache. The delayed miss writes V1 afterward. Require a generation check against the current version before publishing the fill, or bypass cache for confirmation reads.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[Cache-Aside Pattern - Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside) · 8 min

Focus on **expiration and invalidation**. For interviews, be ready to trace a stale cache read.

### 🟡 Recommended Reading

[CQRS Pattern - Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs) · 12 min

Focus on **separate read and write stores**. For interviews, be ready to describe projection lag.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: REFRESH MATERIALIZED VIEW](https://www.postgresql.org/docs/current/sql-refreshmaterializedview.html) · 18 min

Focus on **CONCURRENTLY requirements**. For interviews, be ready to plan refresh availability.

## Revision and progress

**Recall cue** — What if the cache becomes unavailable?  
**Key point** — Use bounded fallback and coalesce equivalent requests.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-03-Lesson-01-Partitioning-Sharding-and-Consistency.md) · [Next Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-03-Lesson-03-Outbox-CDC-and-Sagas.md)
