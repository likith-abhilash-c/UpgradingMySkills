# 03.03.03 · Project 03 Idempotent Checkout

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-03-Lesson-02-Triggers-and-Audit-Trails.md) · [Next Lesson](../Level-04-Performance-and-Application-Engineering/Phase-01-Lesson-01-Pages-WAL-and-Vacuum.md)

**⬜ Not Started** · 7 h · Intermediate to advanced · Interview priority **High**

**Prerequisite** — Triggers and Audit Trails  
**Phase** — Database programming

## The question to answer

**How do you prevent double reservation after a lost response?**

Idempotency means repeating the same logical request preserves the intended effect. A unique request key arbitrates concurrent attempts. Store the payload identity and result for replay.

## Learning objectives

- Explain how to distinguish a new claim from replay.
- Demonstrate the result below and defend your answer to “How long should a request key live?”

## How it works

Within a transaction claim the key, reserve stock conditionally and persist a receipt. Commit before returning success. On a duplicate, read the saved receipt and compare payloads. Reject reuse for a different order. Roll back the claim if stock fails unless failure replay is explicitly required.

```mermaid
flowchart LR
Request --> Claim --> Reserve --> Receipt --> Commit
Claim -->|duplicate| VerifyPayload --> Replay
```

## Guided lab

Predict the outcome before execution. Keep scripts, synthetic inputs and observed results under version control. Exclude credentials and database dumps.

```sql
-- PostgreSQL
CREATE TABLE stock_lab(sku int PRIMARY KEY,n int CHECK(n>=0));
INSERT INTO stock_lab VALUES(7,1);
CREATE TABLE claims_lab(k text PRIMARY KEY,sku int NOT NULL);
WITH won AS (INSERT INTO claims_lab VALUES('req1',7) ON CONFLICT DO NOTHING RETURNING sku) UPDATE stock_lab s SET n=n-1 FROM won WHERE s.sku=won.sku AND n>0 RETURNING s.n;
```

### Check your prediction

Repeat only the WITH statement. First returns 0 stock, second returns no row. Try a fresh key on empty stock and observe the incomplete claim in this minimal demonstration.

### Failure modes and trade-offs

Zero rows has multiple meanings. Split claim and reservation into separate commands in one transaction to distinguish duplicate from insufficient stock. A key alone cannot deduplicate a remote charge.

## Interview practice

### 30 seconds · How do you prevent double reservation after a lost response?

Idempotency means repeating the same logical request preserves the intended effect. A unique request key arbitrates concurrent attempts.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**How long should a request key live?**

Cover the maximum retry and replay window plus operational delays. If a permanent duplicate is unacceptable, enforce a lasting business identifier too.

### Five minutes · Design review

**Scenario** — Package a validated state transition and demonstrate duplicate protection.

**Sample design answer** — I would expose one controlled transition to paid, reject unexpected prior state and save the request outcome. If an audit insert fails I need an explicit decision on whether payment state may commit. I would test that decision with an induced failure.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. Zero rows has multiple meanings. |
| 3–4 min | Compare a second approach using what you learned about isolation table and serialization failures. |
| 4–5 min | Say how you would bound duplicate side effects and identify one result that would change your decision. |

## Project deliverables and acceptance

Deliver the corrected transaction, receipt lookup and two-client test. Require one success for the last unit, identical replay, conflict on changed SKU and no orphan claims.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Claim the key with INSERT ... ON CONFLICT DO NOTHING RETURNING k. If no key returns, look up the saved receipt and compare payload. Otherwise update stock with n>0. On zero matches roll back, including the claim. On success save a receipt and commit. Two different keys competing for one unit must leave only the winning claim.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: INSERT](https://www.postgresql.org/docs/current/sql-insert.html) · 8 min

Focus on **ON CONFLICT and RETURNING**. For interviews, be ready to distinguish a new claim from replay.

### 🟡 Recommended Reading

[PostgreSQL 19: 13.2. Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html) · 12 min

Focus on **isolation table and serialization failures**. For interviews, be ready to choose a retry boundary.

### 🟢 Advanced and Optional Reading

[Retry Pattern - Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · 18 min

Focus on **idempotency and retry limits**. For interviews, be ready to bound duplicate side effects.

## Revision and progress

**Recall cue** — How long should a request key live?  
**Key point** — Cover the maximum retry and replay window plus operational delays.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-03-Lesson-02-Triggers-and-Audit-Trails.md) · [Next Lesson](../Level-04-Performance-and-Application-Engineering/Phase-01-Lesson-01-Pages-WAL-and-Vacuum.md)
