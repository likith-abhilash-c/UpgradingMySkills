# Level 04 · Node.js APIs and PostgreSQL

[Master Index](../00-Start-Here.md) · [First lesson](Phase-01-Lesson-01-Node-modules-configuration-and-files.md)

**Intermediate to advanced** · 45 hours · 0 / 9 completed · ⬜ Not Started

**Prerequisites** — Level 03 HTTP contracts and JavaScript promises.

## Learning objective

Implement and test a persistent ticket API with explicit failure semantics.

## Project · Ticket service

Create, list and close tickets with validated inputs, database constraints and a repeatable integration test.

```text
HTTP -> Express route -> use case -> PostgreSQL transaction -> JSON
```

Develop the project incrementally through the assignments below. Keep a runnable checkpoint at each phase boundary.

**Acceptance test** — Use a disposable migrated database. Test malformed JSON, missing rows, concurrent updates and audit rollback.

## Phase 01 · Node runtime

- [ ] [01 · Node modules configuration and files](Phase-01-Lesson-01-Node-modules-configuration-and-files.md) · ⬜ Not Started · 5 h · High interview priority
- [ ] [02 · Node event loop and worker pool](Phase-01-Lesson-02-Node-event-loop-and-worker-pool.md) · ⬜ Not Started · 5 h · High interview priority
- [ ] [03 · Core HTTP and resource design](Phase-01-Lesson-03-Core-HTTP-and-resource-design.md) · ⬜ Not Started · 5 h · High interview priority
- [ ] [04 · Streams backpressure and exports](Phase-01-Lesson-04-Streams-backpressure-and-exports.md) · ⬜ Not Started · 5 h · Medium interview priority

**Phase demonstration** — Compare readFile and pipeline on a generated nonprivate fixture. Record peak memory, elapsed time and behavior on missing input. Explain how a paged database reader would feed a stream.

## Phase 02 · API implementation

- [ ] [01 · Express routing middleware and validation](Phase-02-Lesson-01-Express-routing-middleware-and-validation.md) · ⬜ Not Started · 5 h · High interview priority
- [ ] [02 · Node tests and API contracts](Phase-02-Lesson-02-Node-tests-and-API-contracts.md) · ⬜ Not Started · 5 h · High interview priority

**Phase demonstration** — Write a small OpenAPI contract for POST /tickets. Include valid and invalid examples. Test both, deliberately change a field and observe which test catches it. Include an unexpected dependency failure.

## Phase 03 · Relational data

- [ ] [01 · Schema keys joins and constraints](Phase-03-Lesson-01-Schema-keys-joins-and-constraints.md) · ⬜ Not Started · 5 h · High interview priority
- [ ] [02 · Parameterized queries and pagination](Phase-03-Lesson-02-Parameterized-queries-and-pagination.md) · ⬜ Not Started · 5 h · High interview priority
- [ ] [03 · Transactions concurrency and query plans](Phase-03-Lesson-03-Transactions-concurrency-and-query-plans.md) · ⬜ Not Started · 5 h · High interview priority

**Phase demonstration** — Finish the service. Add an audit table and commit the change and audit together. Run two requests with version zero. Expect one success, one conflict and one audit. Force audit failure and verify rollback. Compare a (status,id) index on representative fixtures.

## Interview readiness · unassessed

- [ ] Does streaming guarantee low memory? [Review the answer](Phase-01-Lesson-04-Streams-backpressure-and-exports.md)
- [ ] When do you replace a database with a fake? [Review the answer](Phase-02-Lesson-02-Node-tests-and-API-contracts.md)
- [ ] How do you handle a stale edit? [Review the answer](Phase-03-Lesson-03-Transactions-concurrency-and-query-plans.md)

- [ ] Demonstrate the project acceptance test and explain one failed approach.
- [ ] Explain what you owned, what a teammate would review and what remains untested.

Score each question 0 for unable, 1 for a definition or 2 for a correct explanation with evidence. Revisit any score below 2 before the mock round. Track project completion separately in the master index.

[Master Index](../00-Start-Here.md)
