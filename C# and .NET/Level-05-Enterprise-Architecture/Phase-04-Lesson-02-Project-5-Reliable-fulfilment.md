[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-05-Enterprise-Architecture/Phase-04-Lesson-01-Observability-and-incident-diagnosis.md) · [Next Lesson →](../Level-06-Delivery-and-Interviews/Phase-01-Lesson-01-Configuration-and-secret-handling.md)

# 40 · Project 5 Reliable fulfilment

**Level 05 / Phase 04 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Observability and incident diagnosis |
| Time including practice | 22 hours |
| Difficulty | Advanced |
| Interview importance | Portfolio and design round |

## Learning objective

**What evidence would justify a durable queue?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

The order API should accept work while a fulfilment dependency is temporarily offline. Define acceptance as a committed order and outbox row. A durable relay and consumer separate HTTP latency from completion time.

## How it works

POST → SQL order plus outbox → relay → broker → inbox plus fulfilment record → status query. A competing consumer handles one job while separate subscriptions support independent downstream reactions.


## Prediction and implementation

Use an isolated SQL Server lab. Supply the named tables and parameters where referenced. Predict the outcome before reading the explanation.

```sql
SELECT COUNT(*) AS Pending,
       MIN(CreatedUtc) AS OldestPending
FROM Outbox WHERE SentUtc IS NULL;
-- Add CreatedUtc datetime2 NOT NULL DEFAULT SYSUTCDATETIME() to the design
```

**Expected behavior** — An empty outbox backlog returns zero and a null oldest timestamp. A growing age signals delayed dispatch even when the web API remains fast. Broker backlog requires a second measurement.

## Production scenario and troubleshooting

A relay can be healthy while a consumer is down. Track sent, consumed and completed milestones separately. Limit payload size, version event contracts and avoid secrets in dead-letter records.

## Practical assignment

Extend Project 4 with a durable broker or SQL queue, relay and idempotent consumer. Pause delivery for 60 seconds, submit 100 orders and resume. Prove 100 unique effects, zero missing IDs and a drained queue. Include a replay runbook.

## Interview rehearsal and assessment

**Opening question** — What evidence would justify a durable queue?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — How do you replay a poison message safely?

**Sample answer** — Record the original event ID, schema and failure reason. Correct the cause, replay a small controlled batch and verify deduplication and business counts before widening.

## Reading plan

### 🔴 Mandatory Reading

[Queue-Based Load Leveling pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling) · 12 min for selected material

Focus on **Context and problem**. Use the terminology to answer in an interview — What evidence would justify a durable queue?

### 🟡 Recommended Reading

[Competing Consumers pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/competing-consumers) · 10 min for selected material

Focus on **Context and problem**. Connect the reading to this follow-up in an interview — How do you replay a poison message safely?

### 🟢 Advanced and Optional Reading

[Publisher-Subscriber pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/publisher-subscriber) · 15 min for selected material

Focus on **Context and problem**. Use the source to evaluate this design concern in an interview — A relay can be healthy while a consumer is down.

## Quick revision

- The order API should accept work while a fulfilment dependency is temporarily offline.
- An empty outbox backlog returns zero and a null oldest timestamp.
- A relay can be healthy while a consumer is down.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-05-Enterprise-Architecture/Phase-04-Lesson-01-Observability-and-incident-diagnosis.md) · [Next Lesson →](../Level-06-Delivery-and-Interviews/Phase-01-Lesson-01-Configuration-and-secret-handling.md)
