[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-06-Delivery-and-Interviews/Phase-04-Lesson-01-System-design-and-experience-interview.md) · [Next Lesson · final review →](00-Level-Guide.md)

# 48 · Project 6 Dispatch capstone

**Level 06 / Phase 04 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | System design and experience interview |
| Time including practice | 40 hours |
| Difficulty | Advanced and applied |
| Interview importance | Portfolio and design round |

## Learning objective

**Can you demonstrate correctness through a crash and redeploy?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

Build a tenant-aware fulfilment platform for a small retailer. Customers submit orders, retry safely and inspect status. Operators diagnose delayed work and replay failed deliveries. Start with a modular ASP.NET Core API, SQL Server and a separately runnable .NET worker.

## How it works

Validate identity and request → commit order, lines, request key and outbox atomically → deliver asynchronously → apply one local fulfilment effect per event → expose status → observe completion and reconcile gaps.

## Architecture and release contract

```mermaid
flowchart LR
  C[Client] --> A[Orders API]
  A --> D[(SQL Server)]
  D --> R[Outbox relay]
  R --> Q[Durable queue]
  Q --> W[Worker]
  W --> D
  A --> T[Telemetry]
  W --> T
```

| Relation | Key and rule |
|---|---|
| Orders | Global Id, TenantId, Status, Version and CreatedUtc. Make TenantId plus Id unique for composite references. |
| OrderLines | OrderId plus LineNo. Positive quantity and a fixed decimal unit price. |
| Requests | TenantId plus RequestKey. Reference the order within the same tenant. |
| Stock | TenantId plus SKU. Enforce a nonnegative balance with a check and atomic update. |
| Outbox and Inbox | Stable EventId. Include Consumer in the inbox primary key. |
| Fulfilments | Unique OrderId and a completion timestamp. |

### Build in four increments

1. **8 h** — Define POST /orders and GET /orders/{id}, validate tenant claims and return a Location for a committed pending order. Reject reused keys with different bodies.
2. **12 h** — Commit stock changes, order, lines and event together. Add a worker with bounded parallelism. Acknowledge only after the inbox and fulfilment transaction commits. Terminate the worker at this boundary.
3. **10 h** — Test migrations from an empty and previous schema. Use synthetic tenants and a restricted database identity. Trace a request through a message correlation identifier. Reconcile submitted IDs against final effects.
4. **10 h** — Publish separate Linux images, run a local deployment with an isolated database and broker, add CI gates and rehearse rolling back an application image against the expanded schema.

### Lab targets to test

Use a repeatable ten-minute run at 20 new requests per second after warm-up. Start with p95 acceptance below 300 ms, fewer than 1% unexpected errors and 99% completion within 30 seconds in steady state. Record hardware, payload, concurrency and actual measurements. These are proposed learning targets. Report a miss with a hypothesis and retest. Run the worker outage separately and report time to drain. Require zero cross-tenant reads and zero duplicate business effects in both trials.

### Interview debrief

Show one trace, one failed hypothesis, one verified improvement and one unresolved limitation. Explain how to handle multiple shipments by replacing the one-order constraint with an appropriate shipment identity. Keep production and lab claims clearly separated.

## Prediction and implementation

Use an isolated SQL Server lab. Supply the named tables and parameters where referenced. Predict the outcome before reading the explanation.

```sql
SELECT o.Id, COUNT(f.OrderId) AS Effects
FROM Orders o LEFT JOIN Fulfilments f ON f.OrderId=o.Id
WHERE o.Status='Completed'
GROUP BY o.Id HAVING COUNT(f.OrderId) <> 1;
```

**Expected behavior** — Expect no rows when every completed order has exactly one fulfilment. Also reconcile submitted IDs against stored orders and check overdue Pending rows. An empty database could otherwise pass this check.

## Production scenario and troubleshooting

A unique event key alone cannot prevent two different events fulfilling one order. Add a unique business constraint on Fulfilments.OrderId for this one-shipment model. Test tenant isolation, concurrent stock changes and recovery after acknowledgement loss.

## Practical assignment

Submit the repository, reproducible setup, architecture decisions, API contract, migrations, tests, traces, runbook and a five-minute demo. Demonstrate duplicate requests, worker termination, replay and a backward-compatible release. Report measured results and unmet targets honestly.

## Interview rehearsal and assessment

**Opening question** — Can you demonstrate correctness through a crash and redeploy?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — What would block release despite passing unit tests?

**Sample answer** — A failed restore rehearsal, an unverified tenant boundary, missing replay protection or unresolved reconciliation gaps can each violate a stated requirement. Demonstrate the failing scenario and define the evidence needed to clear it.

## Reading plan

### 🔴 Mandatory Reading

[Integration tests in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/test/integration-tests?view=aspnetcore-11.0) · 12 min for selected material

Focus on **ASP.NET Core integration tests**. Use the terminology to answer in an interview — Can you demonstrate correctness through a crash and redeploy?

### 🟡 Recommended Reading

[Architecture strategies for defining reliability targets](https://learn.microsoft.com/en-us/azure/well-architected/reliability/metrics) · 10 min for selected material

Focus on **Set the correctness SLO**. Connect the reading to this follow-up in an interview — What would block release despite passing unit tests?

### 🟢 Advanced and Optional Reading

[Architecture strategies for safe deployment practices](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/safe-deployments) · 15 min for selected material

Focus on **Adopt a progressive exposure model**. Use the source to evaluate this design concern in an interview — A unique event key alone cannot prevent two different events fulfilling one order.

## Quick revision

- Build a tenant-aware fulfilment platform for a small retailer.
- Expect no rows when every completed order has exactly one fulfilment.
- A unique event key alone cannot prevent two different events fulfilling one order.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-06-Delivery-and-Interviews/Phase-04-Lesson-01-System-design-and-experience-interview.md) · [Next Lesson · final review →](00-Level-Guide.md)
