[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-18-Lesson-01-Transactional-outbox-and-replay.md) · [Next lesson →](Phase-19-Lesson-01-Recovery-targets-backups-and-failover.md)

# 36 · Saga design and compensation

Level 05 · Phase 18 · Distributed business workflows  
⬜ Not started · 5 hours including practice · Advanced design · Interview priority **High**

**Before starting** — [Transactional outbox and replay](Phase-18-Lesson-01-Transactional-outbox-and-replay.md)

## Engineering problem

Inventory is reserved and payment approved but shipping fails. Can one database rollback fix the whole order?

**Learning objective** — Compare centralized coordination with event-driven compensation. Demonstrate your answer with the exercise below.

## How it works

A saga chains local commits. Each participant owns its state and publishes a result or reports to an orchestrator. A compensating command performs a business correction. It can fail and might not restore the exact original state. A pivot is the point after which forward recovery becomes preferable.

```mermaid
flowchart TD
    0["Reserve stock"]
    0 --> 1["authorize payment"]
    1 --> 2["request shipment"]
    2 --> 3["confirm or compensate"]
```

**Trace in words** — Reserve stock → authorize payment → request shipment → confirm or compensate

## Decision and trade-offs

Choreography reacts to events with less centralized control but makes a long path harder to trace. Orchestration makes explicit state and deadlines easier to inspect but adds a coordinator that needs durable recovery.



## Practical assignment

Create states for reserved, authorized, dispatch pending, shipped and cancellation pending. Simulate a shipping timeout with an unknown outcome. Query shipment status before deciding. Model a declined shipment and a failed reversal. Attach a stable command ID to each step.



<details>
<summary>Check your result and explain any difference</summary>

Confirm unknown status before retrying or compensating. For definite rejection void the authorization and release stock. Persist incomplete reversals for retry or manual resolution. A shipped item requires a returns process.

</details>

## Interview practice

### 30 seconds · Why is compensation different from rollback?

Committed work may already be visible to customers or external systems. A compensating action creates a new business outcome. It needs its own identity, retries, monitoring and escalation path.

### Two minutes · How do concurrent requests see partial work?

Expose pending state and enforce conditional transitions or reservations. Reject stale versions. Monitor time spent in each state and restrict reversal authority. Trace the saga ID across services without recording payment details.

**Expand the answer.** Choreography reacts to events with less centralized control but makes a long path harder to trace. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — Committed work may already be visible to customers or external systems.
- **Minutes 2–3** — Walk from **Reserve stock** to **confirm or compensate**. Pause at **request shipment** and describe the effect of its failure or omission.
- **Minute 4** — Confirm unknown status before retrying or compensating.
- **Minute 5** — Trace the saga ID across services without recording payment details. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Saga distributed transactions pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga) · 15 min for selected material

Focus on **Solution**. Interview goal — Compare centralized coordination with event-driven compensation.

### 🟡 Recommended reading

[Design interservice communication for microservices](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/interservice-communication) · 12 min for selected material

Focus on **Challenges**. Interview goal — Choose synchronous or asynchronous interaction at a service boundary.

### 🟢 Advanced and optional reading

[Asynchronous Request-Reply pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/asynchronous-request-reply) · 20 min for selected material

Focus on **Context and problem**. Interview goal — Design an accepted response and a status endpoint.

## Revision and evidence

**Recall without notes** — Why is compensation different from rollback? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-18-Lesson-01-Transactional-outbox-and-replay.md) · [Next lesson →](Phase-19-Lesson-01-Recovery-targets-backups-and-failover.md)
