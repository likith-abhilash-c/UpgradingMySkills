[Master Index](../00-Start-Here.md) · [First lesson](Phase-01-Lesson-01-SOLID-and-modular-boundaries.md) · [Project](Phase-04-Lesson-02-Project-5-Reliable-fulfilment.md)

# Level 05 · Enterprise Architecture

Defend service boundaries, reason about partial failure and recover asynchronous work without duplicate effects.

**Prerequisite** — [Project 4 Tenant order API](../Level-04-Web-APIs-and-Data/Phase-04-Lesson-02-Project-4-Tenant-order-API.md)

**Plan** — Advanced · 57 hours including 22 project hours · 0/8 lessons · 0/8 assignments · 0/1 projects

### Phase 01 · Boundaries and domain design

- [ ] ⬜ Not Started [33 · SOLID and modular boundaries](Phase-01-Lesson-01-SOLID-and-modular-boundaries.md) · 5 h
- [ ] ⬜ Not Started [34 · Domain models aggregates and CQRS](Phase-01-Lesson-02-Domain-models-aggregates-and-CQRS.md) · 5 h

**Practice checkpoint** — Add Draft, Confirmed and Cancelled states. Define a transition table and test every cell. Design a summary projection and show how a version check rejects an older update.

### Phase 02 · Resilience and caching

- [ ] ⬜ Not Started [35 · HTTP clients timeouts and retries](Phase-02-Lesson-01-HTTP-clients-timeouts-and-retries.md) · 5 h
- [ ] ⬜ Not Started [36 · Caching and overload control](Phase-02-Lesson-02-Caching-and-overload-control.md) · 5 h

**Practice checkpoint** — Simulate 50 simultaneous cold reads. Count origin calls before and after coalescing. Test a tenant change, an expired price and a 429 response under overload. Compare local and distributed storage.

### Phase 03 · Distributed consistency

- [ ] ⬜ Not Started [37 · Durable messages outbox and deduplication](Phase-03-Lesson-01-Durable-messages-outbox-and-deduplication.md) · 5 h
- [ ] ⬜ Not Started [38 · Sagas and compensation](Phase-03-Lesson-02-Sagas-and-compensation.md) · 5 h

**Practice checkpoint** — Draw happy, declined, delayed and duplicate responses. Deliver the same release command twice and assert stock returns once. Describe how to recover if compensation itself fails.

### Phase 04 · Telemetry and fulfilment

- [ ] ⬜ Not Started [39 · Observability and incident diagnosis](Phase-04-Lesson-01-Observability-and-incident-diagnosis.md) · 5 h
- [ ] ⬜ Not Started [40 · Project 5 Reliable fulfilment](Phase-04-Lesson-02-Project-5-Reliable-fulfilment.md) · 22 h

**Practice checkpoint** — Extend Project 4 with a durable broker or SQL queue, relay and idempotent consumer. Pause delivery for 60 seconds, submit 100 orders and resume. Prove 100 unique effects, zero missing IDs and a drained queue. Include a replay runbook.

## Interview readiness assessment

Explain how a publish-confirmation crash leads to duplicate delivery and show why the second effect is suppressed.

- [ ] Explain the decision in 30 seconds using your own words.
- [ ] Trace the mechanism in two minutes and predict a changed input.
- [ ] Defend a trade-off for five minutes using test evidence.
- [ ] Demonstrate the project and reproduce one failure safely.

Score one point per demonstrated skill. At 0–1 revisit the examples, at 2–3 repeat the missing drills, at 4 schedule a delayed mock. Unassessed until attempted.
