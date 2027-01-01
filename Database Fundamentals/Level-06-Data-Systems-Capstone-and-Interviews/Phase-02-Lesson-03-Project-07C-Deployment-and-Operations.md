# 06.02.03 · Project 07C Deployment and Operations

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-02-Lesson-02-Project-07B-Checkout-and-Failure-Tests.md) · [Next Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-03-Lesson-01-SQL-Coding-and-Output-Prediction.md)

**⬜ Not Started** · 10 h · Advanced · Interview priority **High**

**Prerequisite** — Project 07B Checkout and Failure Tests  
**Phase** — Capstone order platform

## The question to answer

**What would make your checkout project ready for a staged release?**

A release needs reproducible schema changes, a least-privileged runtime, measured behavior and a rehearsed recovery path. Define stop criteria before traffic arrives.

## Learning objectives

- Explain how to choose an actionable signal.
- Demonstrate the result below and defend your answer to “What should trigger rollout reversal?”

## How it works

Build a clean test database in CI. Apply migrations, load synthetic data and run correctness tests. Deploy a compatible service to a small traffic slice. Compare latency, error rate, lock waits and oldest outbox age. Expand only within the agreed budget.

```mermaid
flowchart LR
CI --> Migration --> Canary --> Observe --> Expand
Observe -->|breach| Rollback
```

## Guided lab

Continue with the committed result of milestone B.

Predict the outcome before execution. Keep scripts, synthetic inputs and observed results under version control. Exclude credentials and database dumps.

```sql
SELECT tenant,MIN(available) AS lowest,SUM(available) AS remaining FROM inventory_final GROUP BY tenant;
```

### Check your prediction

After the single-unit success expect tenant 1 with minimum and sum zero. Compare opening stock plus replenishment minus successful reservations against remaining units by SKU.

### Failure modes and trade-offs

A nonnegative total cannot prove per-order correctness. Compare receipts, reservations and events by key. Application rollback may still need the expanded schema.

## Interview practice

### 30 seconds · What would make your checkout project ready for a staged release?

A release needs reproducible schema changes, a least-privileged runtime, measured behavior and a rehearsed recovery path. Define stop criteria before traffic arrives.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**What should trigger rollout reversal?**

Use predeclared windows and thresholds. A confirmed cross-tenant exposure or duplicate charge warrants immediate containment even if latency is healthy.

### Five minutes · Design review

**Scenario** — Complete one deployable portfolio project across the next three milestones.

**Sample design answer** — I would scope request keys and inventory by merchant. In one local transaction I would claim the key, reserve in stable order and record an event. Provider reconciliation handles ambiguous payment outcomes. I would stop deployment on any duplicate order or tenant leak.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. A nonnegative total cannot prove per-order correctness. |
| 3–4 min | Compare a second approach using what you learned about functional health checks. |
| 4–5 min | Say how you would plan an isolated verification and identify one result that would change your decision. |

## Project deliverables and acceptance

Submit setup instructions, architecture diagram, sanitized test output, measured load report, alert thresholds, rollback sequence and a restore rehearsal. Document missed targets explicitly.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

A release decision should include a cold start, a sustained workload and a failure drill. Compare the measured p95 to 300 ms and projection age to 60 seconds. Show failed gates as failed, even if functional tests pass.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[Best Practices for Monitoring and Diagnostics - Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/best-practices/monitoring) · 8 min

Focus on **telemetry and diagnostics**. For interviews, be ready to choose an actionable signal.

### 🟡 Recommended Reading

[Health Endpoint Monitoring Pattern - Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/health-endpoint-monitoring) · 12 min

Focus on **functional health checks**. For interviews, be ready to prove service recovery.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html) · 18 min

Focus on **archive selection and error handling**. For interviews, be ready to plan an isolated verification.

## Revision and progress

**Recall cue** — What should trigger rollout reversal?  
**Key point** — Use predeclared windows and thresholds.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-02-Lesson-02-Project-07B-Checkout-and-Failure-Tests.md) · [Next Lesson](../Level-06-Data-Systems-Capstone-and-Interviews/Phase-03-Lesson-01-SQL-Coding-and-Output-Prediction.md)
