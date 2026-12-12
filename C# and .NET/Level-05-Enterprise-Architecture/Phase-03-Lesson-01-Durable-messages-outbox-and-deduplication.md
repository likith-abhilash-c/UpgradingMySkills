[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-05-Enterprise-Architecture/Phase-02-Lesson-02-Caching-and-overload-control.md) · [Next Lesson →](../Level-05-Enterprise-Architecture/Phase-03-Lesson-02-Sagas-and-compensation.md)

# 37 · Durable messages outbox and deduplication

**Level 05 / Phase 03 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Caching and overload control |
| Time including practice | 5 hours |
| Difficulty | Advanced |
| Interview importance | High |

## Learning objective

**How can a committed order lose its event?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

A database commit and a broker publish are separate actions. A transactional outbox stores the event alongside business changes in the same local transaction. A relay publishes committed rows. A consumer inbox records processed message identities.

## How it works

Commit order plus event → relay claims event → publish and await broker confirmation → mark sent → consumer commits deduplication key with its effect → acknowledge. Crashes can repeat delivery at several boundaries.


## Prediction and implementation

Use an isolated SQL Server lab. Supply the named tables and parameters where referenced. Predict the outcome before reading the explanation.

```sql
CREATE TABLE Outbox (
 EventId uniqueidentifier PRIMARY KEY, OrderId bigint NOT NULL,
 Payload nvarchar(max) NOT NULL, SentUtc datetime2 NULL);
CREATE TABLE Inbox (
 Consumer varchar(64) NOT NULL, EventId uniqueidentifier NOT NULL,
 PRIMARY KEY (Consumer,EventId));
```

**Expected behavior** — A duplicate event cannot insert the same inbox key twice for the same consumer. Different subscribers can each process it once. The tables alone provide no publication or processing guarantee.

## Production scenario and troubleshooting

A crash after publishing but before marking sent creates a duplicate. Record the inbox key and local update atomically. For external effects pass a stable idempotency key or reconcile. Quarantine repeatedly failing messages.

## Practical assignment

Build a relay with a bounded lease for competing workers. Terminate it after confirmation, restart and demonstrate two deliveries with one local effect. Alert on oldest unsent age and document replay.

## Interview rehearsal and assessment

**Opening question** — How can a committed order lose its event?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Is exactly-once delivery required?

**Sample answer** — A duplicate-tolerant consumer can achieve one committed local effect with repeated delivery. The guarantee stops at the transaction boundary. External providers must participate through idempotency or reconciliation.

## Reading plan

### 🔴 Mandatory Reading

[Implement the Transactional Outbox pattern by using Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos) · 12 min for selected material

Focus on **Event handling: Creation and publication**. Use the terminology to answer in an interview — How can a committed order lose its event?

### 🟡 Recommended Reading

[Using Transactions](https://learn.microsoft.com/en-us/ef/core/saving/transactions) · 10 min for selected material

Focus on **Default transaction behavior**. Connect the reading to this follow-up in an interview — Is exactly-once delivery required?

### 🟢 Advanced and Optional Reading

[Competing Consumers pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/competing-consumers) · 15 min for selected material

Focus on **Context and problem**. Use the source to evaluate this design concern in an interview — A crash after publishing but before marking sent creates a duplicate.

## Quick revision

- A database commit and a broker publish are separate actions.
- A duplicate event cannot insert the same inbox key twice for the same consumer.
- A crash after publishing but before marking sent creates a duplicate.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-05-Enterprise-Architecture/Phase-02-Lesson-02-Caching-and-overload-control.md) · [Next Lesson →](../Level-05-Enterprise-Architecture/Phase-03-Lesson-02-Sagas-and-compensation.md)
