# 04.03.02 · Connection Pools ORM and N Plus One

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Performance-and-Application-Engineering/Phase-03-Lesson-01-Parameters-Permissions-and-Injection-Prevention.md) · [Next Lesson](../Level-04-Performance-and-Application-Engineering/Phase-03-Lesson-03-Project-04-Performance-Investigation.md)

**⬜ Not Started** · 2 h · Advanced · Interview priority **High**

**Prerequisite** — Parameters Permissions and Injection Prevention  
**Phase** — Application integration

## The question to answer

**Why can a page with ten orders issue eleven queries?**

An object-relational mapper can load parent records once and lazily fetch each child collection. Connection pooling reuses physical sessions and reduces connection setup cost. It cannot remove extra round trips.

## Learning objectives

- Explain how to calculate connection demand.
- Demonstrate the result below and defend your answer to “How can lazy loading survive a fast database plan?”

## How it works

A request borrows a connection, executes work, consumes results and releases it. Ten child lookups add ten network waits. Batch keys or project only required columns. Joining multiple collections can multiply payload size.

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
SELECT c.id,o.id AS order_id FROM customers_lab c LEFT JOIN orders_lab o ON c.id=o.customer_id ORDER BY c.id,o.id;
```

### Check your prediction

Expect five rows representing three customers. Compare one joined query with two batched queries and four lazy queries for this roster.

### Failure modes and trade-offs

Eight application replicas each allowing 30 connections may request 240 sessions. Reserve capacity for maintenance. Clean transaction and tenant state before reuse.

## Interview practice

### 30 seconds · Why can a page with ten orders issue eleven queries?

An object-relational mapper can load parent records once and lazily fetch each child collection. Connection pooling reuses physical sessions and reduces connection setup cost.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**How can lazy loading survive a fast database plan?**

Each indexed lookup may be cheap, while hundreds of client round trips dominate end-to-end time. Trace statement count per request and bytes transferred.

### Five minutes · Design review

**Scenario** — Review a data access change for input handling, connection lifetime and latency.

**Sample design answer** — I would trace a complete page load, counting queries and time waiting for a connection. If one query per child dominates, I would batch the keys, preserve authorization filters and compare both response bytes and tail latency.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. Eight application replicas each allowing 30 connections may request 240 sessions. |
| 3–4 min | Compare a second approach using what you learned about max_connections and reserved slots. |
| 4–5 min | Say how you would trace unmatched rows and identify one result that would change your decision. |

## Independent assignment

Given 100 requests per second holding connections for 50 ms, estimate five concurrent leases on average. Explain why peaks and queues require measurement.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Average leases equal 100 × 0.050 = 5. If hold time doubles under contention, the same throughput needs ten average leases. Instrument acquisition latency and queue timeouts before increasing the cap.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[SQL Server Connection Pooling - ADO.NET](https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/sql-server-connection-pooling) · 8 min

Focus on **pool creation and release**. For interviews, be ready to calculate connection demand.

### 🟡 Recommended Reading

[PostgreSQL 19: 19.3. Connections and Authentication](https://www.postgresql.org/docs/current/runtime-config-connection.html) · 12 min

Focus on **max_connections and reserved slots**. For interviews, be ready to budget session capacity.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 2.6. Joins Between Tables](https://www.postgresql.org/docs/current/tutorial-join.html) · 18 min

Focus on **outer and self joins**. For interviews, be ready to trace unmatched rows.

## Revision and progress

**Recall cue** — How can lazy loading survive a fast database plan?  
**Key point** — Each indexed lookup may be cheap, while hundreds of client round trips dominate end-to-end time.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Performance-and-Application-Engineering/Phase-03-Lesson-01-Parameters-Permissions-and-Injection-Prevention.md) · [Next Lesson](../Level-04-Performance-and-Application-Engineering/Phase-03-Lesson-03-Project-04-Performance-Investigation.md)
