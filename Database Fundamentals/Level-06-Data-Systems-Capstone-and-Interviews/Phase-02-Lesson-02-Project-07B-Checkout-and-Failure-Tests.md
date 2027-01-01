# 06.02.02 · Project 07B Checkout and Failure Tests

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-02-Lesson-01-Project-07A-Domain-and-API-Design.md) · [Next Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-02-Lesson-03-Project-07C-Deployment-and-Operations.md)

**⬜ Not Started** · 16 h · Advanced · Interview priority **High**

**Prerequisite** — Project 07A Domain and API Design  
**Phase** — Capstone order platform

## The question to answer

**Where is the linearization point for the final unit of stock?**

A conditional update arbitrates a contested row. A successful commit makes the associated order and reservation durable together. Until commit the winner may still roll back.

## Learning objectives

- Explain how to choose a retry boundary.
- Demonstrate the result below and defend your answer to “What if the payment provider times out?”

## How it works

Validate positive quantities. Claim the request key, lock inventory in stable SKU order, decrement conditionally and require one affected row per item. Write header, lines and an event before commit. Retry serialization failures as whole units. On an ambiguous commit look up the request before repeating.

```mermaid
flowchart LR
Claim --> Reserve --> Commit --> Relay --> Payment
Payment -->|failure| Compensation
```

## Guided lab

Use the empty inventory table from milestone A. Commit the starting insert before opening the two competing transactions.

Predict the outcome before execution. Keep scripts, synthetic inputs and observed results under version control. Exclude credentials and database dumps.

```sql
-- PostgreSQL, after milestone A in a clean lab
INSERT INTO inventory_final VALUES(1,7,1);
BEGIN;
UPDATE inventory_final SET available=available-1 WHERE tenant=1 AND sku=7 AND available>=1 RETURNING available;
COMMIT;
```

### Check your prediction

Use PostgreSQL Read Committed. Pause A before commit. Run the transaction in B without the insert. B waits and then updates zero rows after A commits at Read Committed. With A rollback, B can succeed.

### Failure modes and trade-offs

This isolated statement tests contention only. The full service must abort on a missing row and undo previous item reservations. Never store raw payment credentials.

## Interview practice

### 30 seconds · Where is the linearization point for the final unit of stock?

A conditional update arbitrates a contested row. A successful commit makes the associated order and reservation durable together.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**What if the payment provider times out?**

Persist a pending attempt with a stable provider key. Reconcile provider status before retrying or releasing inventory. Distinguish unknown outcomes from explicit declines.

### Five minutes · Design review

**Scenario** — Complete one deployable portfolio project across the next three milestones.

**Sample design answer** — I would scope request keys and inventory by merchant. In one local transaction I would claim the key, reserve in stable order and record an event. Provider reconciliation handles ambiguous payment outcomes. I would stop deployment on any duplicate order or tenant leak.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. This isolated statement tests contention only. |
| 3–4 min | Compare a second approach using what you learned about dual writes and duplicate messages. |
| 4–5 min | Say how you would bound duplicate side effects and identify one result that would change your decision. |

## Project deliverables and acceptance

Implement the full path and automate last-unit contention, duplicate key, lost response, second-item failure and duplicate event delivery. Require one durable order and one logical downstream effect.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

To test rollback reserve SKU 7 then request an unavailable SKU 8 in the same transaction. Abort. The first balance must be restored, with zero order events. On a successful replay return the original order ID without a second decrement.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 13.2. Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html) · 8 min

Focus on **isolation table and serialization failures**. For interviews, be ready to choose a retry boundary.

### 🟡 Recommended Reading

[Transactional outbox pattern - AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) · 12 min

Focus on **dual writes and duplicate messages**. For interviews, be ready to draw relay failure windows.

### 🟢 Advanced and Optional Reading

[Retry Pattern - Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · 18 min

Focus on **idempotency and retry limits**. For interviews, be ready to bound duplicate side effects.

## Revision and progress

**Recall cue** — What if the payment provider times out?  
**Key point** — Persist a pending attempt with a stable provider key.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-02-Lesson-01-Project-07A-Domain-and-API-Design.md) · [Next Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-02-Lesson-03-Project-07C-Deployment-and-Operations.md)
