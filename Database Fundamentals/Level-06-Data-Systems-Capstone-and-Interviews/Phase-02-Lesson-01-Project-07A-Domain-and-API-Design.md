# 06.02.01 · Project 07A Domain and API Design

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-01-Lesson-03-Project-06-Incremental-Revenue-Mart.md) · [Next Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-02-Lesson-02-Project-07B-Checkout-and-Failure-Tests.md)

**⬜ Not Started** · 8 h · Advanced · Interview priority **High**

**Prerequisite** — Project 06 Incremental Revenue Mart  
**Phase** — Capstone order platform

## The question to answer

**How would you design a checkout service for multiple merchants?**

Translate requirements into invariants before choosing infrastructure. Every request is scoped to one merchant. Each request key maps to one payload and receipt. Inventory never becomes negative. Each paid order has one recorded transition.

## Learning objectives

- Explain how to define a retryable request contract.
- Demonstrate the result below and defend your answer to “How do you choose between a modular service and multiple writers?”

## How it works

Assume 100 checkouts per second at peak, p95 below 300 ms for local reservation and dashboard lag under 60 seconds. These are lab targets. Start with one relational writer, a bounded connection pool, a worker and a separate reporting projection. Keep payment provider calls outside locks.

```mermaid
flowchart LR
Client --> API --> Pool --> Writer
Writer --> Inventory
Writer --> Outbox --> Relay --> Worker --> Dashboard
```

## Guided lab

Predict the outcome before execution. Keep scripts, synthetic inputs and observed results under version control. Exclude credentials and database dumps.

```sql
CREATE TABLE inventory_final(tenant int,sku int,available int NOT NULL CHECK(available>=0),PRIMARY KEY(tenant,sku));
CREATE TABLE request_final(tenant int,k varchar(64),payload_hash varchar(128) NOT NULL,order_id int NOT NULL,PRIMARY KEY(tenant,k),UNIQUE(tenant,order_id));
```

### Check your prediction

Insert the same key for two tenants and expect success. Reuse it in one tenant for a different hash and expect a conflict. Derive tenant from authenticated context.

### Failure modes and trade-offs

Hash canonical input including quantity, currency and items. A client-supplied tenant cannot be trusted. Agree whether failed requests can be replayed.

## Interview practice

### 30 seconds · How would you design a checkout service for multiple merchants?

Translate requirements into invariants before choosing infrastructure. Every request is scoped to one merchant.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**How do you choose between a modular service and multiple writers?**

Start with the smallest boundary that preserves local invariants. Split ownership when scaling or team autonomy justifies event delivery, reconciliation and compensation overhead.

### Five minutes · Design review

**Scenario** — Complete one deployable portfolio project across the next three milestones.

**Sample design answer** — I would scope request keys and inventory by merchant. In one local transaction I would claim the key, reserve in stable order and record an event. Provider reconciliation handles ambiguous payment outcomes. I would stop deployment on any duplicate order or tenant leak.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. Hash canonical input including quantity, currency and items. |
| 3–4 min | Compare a second approach using what you learned about check, unique, primary and foreign keys. |
| 4–5 min | Say how you would distinguish read filtering from write enforcement and identify one result that would change your decision. |

## Project deliverables and acceptance

Deliver ERD, API contract and migration. Include tenant-qualified order header, lines, attempts, outbox and consumer receipts. Define success, replay, mismatch and out-of-stock responses.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

A first successful POST can return 201 with a receipt. A matching replay returns the stored receipt. Reuse with a different payload returns 409. For an unavailable item document whether the rejection is final or retryable. Scope receipt lookup by authenticated tenant.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[Web API Design Best Practices - Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design) · 8 min

Focus on **resource operations and response codes**. For interviews, be ready to define a retryable request contract.

### 🟡 Recommended Reading

[PostgreSQL 19: 5.5. Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) · 12 min

Focus on **check, unique, primary and foreign keys**. For interviews, be ready to choose a constraint for each invariant.

### 🟢 Advanced and Optional Reading

[Row-Level Security - SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/security/row-level-security) · 18 min

Focus on **filter and block predicates**. For interviews, be ready to distinguish read filtering from write enforcement.

## Revision and progress

**Recall cue** — How do you choose between a modular service and multiple writers?  
**Key point** — Start with the smallest boundary that preserves local invariants.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-01-Lesson-03-Project-06-Incremental-Revenue-Mart.md) · [Next Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-02-Lesson-02-Project-07B-Checkout-and-Failure-Tests.md)
