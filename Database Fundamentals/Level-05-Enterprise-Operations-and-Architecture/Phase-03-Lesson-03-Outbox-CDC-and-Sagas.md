# 05.03.03 · Outbox CDC and Sagas

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-03-Lesson-02-Caching-CQRS-and-Read-Models.md) · [Next Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-01-Lesson-01-Relational-Document-and-Key-Value-Stores.md)

**⬜ Not Started** · 2.5 h · Advanced · Interview priority **High**

**Prerequisite** — Caching CQRS and Read Models  
**Phase** — Scale and distributed workflows

## The question to answer

**How do you commit an order and reliably notify shipping?**

A transactional outbox stores an event with the business change in one local transaction. Change data capture (CDC) reads committed changes. A saga coordinates local steps and compensations across services.

## Learning objectives

- Explain how to draw relay failure windows.
- Demonstrate the result below and defend your answer to “What if events arrive in reverse order?”

## How it works

A relay publishes pending events. If it crashes after publishing but before recording success it can publish again. A consumer records the event ID and its local effect atomically. Partition ordering by aggregate and track versions. A compensation is a new business action.

```mermaid
flowchart LR
OrderTx --> Outbox --> Relay --> Broker --> Consumer --> Receipt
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
CREATE TABLE events_lab(event_id int PRIMARY KEY,order_id int,kind text);
BEGIN;
WITH changed AS (UPDATE orders_lab SET state='paid' WHERE id=2 AND state='pending' RETURNING id) INSERT INTO events_lab SELECT 201,id,'paid' FROM changed;
COMMIT;
```

### Check your prediction

Repeat the transaction. Only one event should exist. Next simulate two deliveries of 201 and design a unique consumer receipt for each subscribing service.

### Failure modes and trade-offs

Outbox durability cannot guarantee exactly-once remote effects. A shipping failure after payment may require refund approval. Monitor oldest pending event and replication retention.

## Interview practice

### 30 seconds · How do you commit an order and reliably notify shipping?

A transactional outbox stores an event with the business change in one local transaction. Change data capture (CDC) reads committed changes.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**What if events arrive in reverse order?**

Carry aggregate versions. Ignore stale versions for replacement snapshots, but buffer or recover missing predecessors for delta events. Alert on prolonged gaps.

### Five minutes · Design review

**Scenario** — Trace one order across partitions, replicas, cache and asynchronous consumers.

**Sample design answer** — I would keep stock decisions on one authoritative path and let the dashboard lag. The relay may redeliver after a crash, so the consumer needs a durable receipt. I would alarm on the oldest pending event and expose projection age.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. Outbox durability cannot guarantee exactly-once remote effects. |
| 3–4 min | Compare a second approach using what you learned about choreography and orchestration. |
| 4–5 min | Say how you would describe committed change propagation and identify one result that would change your decision. |

## Independent assignment

Draw order, inventory and billing steps. Specify compensation for reservation success followed by payment rejection and a manual path when compensation fails.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Reserve stock, request payment and release stock on a definite decline. On timeout keep the attempt pending until reconciled. If release fails, enqueue a durable retry with the reservation ID and escalate after the retry limit. Never issue a second independent charge to resolve uncertainty.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[Transactional outbox pattern - AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) · 8 min

Focus on **dual writes and duplicate messages**. For interviews, be ready to draw relay failure windows.

### 🟡 Recommended Reading

[Saga Design Pattern - Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga) · 12 min

Focus on **choreography and orchestration**. For interviews, be ready to design a compensation path.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: Chapter 29. Logical Replication](https://www.postgresql.org/docs/current/logical-replication.html) · 18 min

Focus on **publications and subscriptions**. For interviews, be ready to describe committed change propagation.

## Revision and progress

**Recall cue** — What if events arrive in reverse order?  
**Key point** — Carry aggregate versions.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-03-Lesson-02-Caching-CQRS-and-Read-Models.md) · [Next Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-01-Lesson-01-Relational-Document-and-Key-Value-Stores.md)
