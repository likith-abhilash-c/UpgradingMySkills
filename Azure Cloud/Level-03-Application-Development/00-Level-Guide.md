[Master index](../00-Start-Here.md)

# Level 03 · Application Development

Intermediate · 40 hours · 0/8 completed

**Outcome** — Build an asynchronous application with durable state and safe retries.

**Prerequisites** — Know HTTP requests, Python functions and basic SQL SELECT and INSERT. Review the health app first.

## Sequence and objectives

### Phase 09 · Durable storage

- [ ] ⬜ 17 · [Blob Storage and object lifecycles](Phase-09-Lesson-01-Blob-Storage-and-object-lifecycles.md) · 4 h
- [ ] ⬜ 18 · [Azure SQL and transactional integrity](Phase-09-Lesson-02-Azure-SQL-and-transactional-integrity.md) · 4 h

Map Python client setup to object creation and retrieval. Compare purchasing and compute options with demand patterns.

### Phase 10 · Distributed data

- [ ] ⬜ 19 · [Cosmos DB partitioning and consistency](Phase-10-Lesson-01-Cosmos-DB-partitioning-and-consistency.md) · 4 h
- [ ] ⬜ 20 · [Cache aside and invalidation](Phase-10-Lesson-02-Cache-aside-and-invalidation.md) · 4 h

Predict routing and skew for a candidate key. Identify stale reads and cache fill races.

### Phase 11 · Events and background work

- [ ] ⬜ 21 · [Functions triggers and bindings](Phase-11-Lesson-01-Functions-triggers-and-bindings.md) · 4 h
- [ ] ⬜ 22 · [Service Bus delivery and dead letters](Phase-11-Lesson-02-Service-Bus-delivery-and-dead-letters.md) · 4 h

Identify the invocation source and separate binding responsibilities. Explain why an acknowledged business effect can be delivered again.

### Phase 12 · API integration

- [ ] ⬜ 23 · [API Management and token validation](Phase-12-Lesson-01-API-Management-and-token-validation.md) · 4 h
- [ ] ⬜ 24 · [Project 3 Reliable receipt worker](Phase-12-Lesson-02-Project-3-Reliable-receipt-worker.md) · 12 h

Separate gateway policy from backend business checks. Design an accepted response and a status endpoint.

## Practical evidence

- [ ] [Blob Storage and object lifecycles](Phase-09-Lesson-01-Blob-Storage-and-object-lifecycles.md) — The first read matches the bytes.
- [ ] [Azure SQL and transactional integrity](Phase-09-Lesson-02-Azure-SQL-and-transactional-integrity.md) — Only one order from the first two attempts succeeds.
- [ ] [Cosmos DB partitioning and consistency](Phase-10-Lesson-01-Cosmos-DB-partitioning-and-consistency.md) — A month suffix does little for a same-day spike.
- [ ] [Cache aside and invalidation](Phase-10-Lesson-02-Cache-aside-and-invalidation.md) — The simple example prints 10 then 12.
- [ ] [Functions triggers and bindings](Phase-11-Lesson-01-Functions-triggers-and-bindings.md) — Missing input returns 400 and valid input returns 200.
- [ ] [Service Bus delivery and dead letters](Phase-11-Lesson-02-Service-Bus-delivery-and-dead-letters.md) — The second worker can receive before the first finishes.
- [ ] [API Management and token validation](Phase-12-Lesson-01-API-Management-and-token-validation.md) — Reject missing or invalid credentials with 401.
- [ ] [Project 3 Reliable receipt worker](Phase-12-Lesson-02-Project-3-Reliable-receipt-worker.md) — Accept one job and one receipt after repeated requests, a visible pending state after interruption and no cross-tenant reads.

## Interview readiness · unassessed

Answer without notes. Score each 0 for missing, 1 for prompted and 2 for independent with evidence. Revisit any zero. Target 7/8.

- [ ] What if the upload succeeds and the database write fails? [Review answer](Phase-09-Lesson-01-Blob-Storage-and-object-lifecycles.md)
- [ ] How do you investigate a stale order immediately after creation? [Review answer](Phase-10-Lesson-01-Cosmos-DB-partitioning-and-consistency.md)
- [ ] Does a successful invocation guarantee exactly one receipt? [Review answer](Phase-11-Lesson-01-Functions-triggers-and-bindings.md)
- [ ] How do you limit a noisy customer? [Review answer](Phase-12-Lesson-01-API-Management-and-token-validation.md)
