[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-11-Lesson-01-Functions-triggers-and-bindings.md) · [Next lesson →](Phase-12-Lesson-01-API-Management-and-token-validation.md)

# 22 · Service Bus delivery and dead letters

Level 03 · Phase 11 · Events and background work  
⬜ Not started · 4 hours including practice · Intermediate · Interview priority **Essential**

**Before starting** — [Functions triggers and bindings](Phase-11-Lesson-01-Functions-triggers-and-bindings.md)

## Engineering problem

An order message is processed twice after a slow database call. Did the broker lose it?

**Learning objective** — Explain why an acknowledged business effect can be delivered again. Demonstrate your answer with the exercise below.

## How it works

In peek-lock mode a receiver temporarily owns a message. Complete settles it after processing. Abandon releases it for redelivery. Lock expiry can allow another consumer to act. A dead-letter queue holds messages requiring investigation. Receive-and-delete trades recovery for fewer operations.

```mermaid
flowchart TD
    0["Sender"]
    0 --> 1["queue"]
    1 --> 2["locked delivery"]
    2 --> 3["durable effect"]
    3 --> 4["complete"]
```

**Trace in words** — Sender → queue → locked delivery → durable effect → complete

## Decision and trade-offs

A queue distributes work between competing consumers. A topic creates independent subscription deliveries. Event Grid suits event notification and Event Hubs suits partitioned streams with replay. Choose by consumer requirements and recovery model.



## Practical assignment

Draw a 30-second lock and a 45-second write without renewal. Add a second worker at second 31. Trace both commits. Add a unique event key inside the transaction. Classify invalid schema and temporary database unavailability separately.



<details>
<summary>Check your result and explain any difference</summary>

The second worker can receive before the first finishes. A unique durable key permits one effect. Renew locks when appropriate and bound processing. Quarantine invalid payloads with a sanitized reason and replay only after correction.

</details>

## Interview practice

### 30 seconds · Does a queue guarantee a single business effect?

A locked delivery can be repeated if the worker loses its lock or acknowledgement. I commit the event key with the effect and settle afterward. I test a crash between those steps.

### Two minutes · Why can a large prefetch hurt throughput?

Messages can spend lock time waiting locally. Compare lock loss, queue age and processing duration. Limit concurrent work to downstream capacity. Give receivers only required data actions.

**Expand the answer.** A queue distributes work between competing consumers. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — A locked delivery can be repeated if the worker loses its lock or acknowledgement.
- **Minutes 2–3** — Walk from **Sender** to **complete**. Pause at **locked delivery** and describe the effect of its failure or omission.
- **Minute 4** — The second worker can receive before the first finishes.
- **Minute 5** — Give receivers only required data actions. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Message transfers, locks, and settlement](https://learn.microsoft.com/en-us/azure/service-bus-messaging/message-transfers-locks-settlement) · 15 min for selected material

Focus on **PeekLock**. Interview goal — Explain why an acknowledged business effect can be delivered again.

### 🟡 Recommended reading

[Service Bus queues, topics, and subscriptions](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-queues-topics-subscriptions) · 12 min for selected material

Focus on **Choose between queues and topics**. Interview goal — Predict which consumers receive independent copies.

### 🟢 Advanced and optional reading

[Overview of Service Bus dead-letter queues](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-dead-letter-queues) · 20 min for selected material

Focus on **The dead-letter queue**. Interview goal — Describe the path for undeliverable work and safe replay.

## Revision and evidence

**Recall without notes** — Does a queue guarantee a single business effect? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-11-Lesson-01-Functions-triggers-and-bindings.md) · [Next lesson →](Phase-12-Lesson-01-API-Management-and-token-validation.md)
