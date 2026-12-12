[Master Index](../00-Start-Here.md) · [First lesson](Phase-01-Lesson-01-HTTP-routing-and-middleware.md) · [Project](Phase-04-Lesson-02-Project-4-Tenant-order-API.md)

# Level 04 · Web APIs and Data

Trace an authenticated request through SQL, inspect queries and protect a write from concurrent retries.

**Prerequisite** — [Project 3 Bounded import worker](../Level-03-Runtime-and-Concurrency/Phase-04-Lesson-02-Project-3-Bounded-import-worker.md)

**Plan** — Intermediate to advanced · 53 hours including 18 project hours · 0/8 lessons · 0/8 assignments · 0/1 projects

### Phase 01 · HTTP request pipeline

- [ ] ⬜ Not Started [25 · HTTP routing and middleware](Phase-01-Lesson-01-HTTP-routing-and-middleware.md) · 5 h
- [ ] ⬜ Not Started [26 · Contracts validation and OpenAPI](Phase-01-Lesson-02-Contracts-validation-and-OpenAPI.md) · 5 h

**Practice checkpoint** — Add an upper bound, a typed response record and OpenAPI response metadata. Test malformed JSON separately from zero units. Compare the equivalent controller action using ActionResult<T>.

### Phase 02 · Identity and relational data

- [ ] ⬜ Not Started [27 · Identity policies and resource access](Phase-02-Lesson-01-Identity-policies-and-resource-access.md) · 5 h
- [ ] ⬜ Not Started [28 · Relational modelling and joins](Phase-02-Lesson-02-Relational-modelling-and-joins.md) · 5 h

**Practice checkpoint** — Add two payments for order 1. Demonstrate the inflated line total of 50, then fix it with separate grouped subqueries. Draw keys for Orders, Lines and Payments and choose decimal precision.

### Phase 03 · Persistence and performance

- [ ] ⬜ Not Started [29 · EF Core mapping and migrations](Phase-03-Lesson-01-EF-Core-mapping-and-migrations.md) · 5 h
- [ ] ⬜ Not Started [30 · Query plans indexes and pagination](Phase-03-Lesson-02-Query-plans-indexes-and-pagination.md) · 5 h

**Practice checkpoint** — Seed skewed tenant sizes. Compare offset and cursor pagination with logical reads. Capture the plan before and after a composite index. Prove there are no repeats across three pages on fixed data.

### Phase 04 · Consistency and API delivery

- [ ] ⬜ Not Started [31 · Transactions and optimistic concurrency](Phase-04-Lesson-01-Transactions-and-optimistic-concurrency.md) · 5 h
- [ ] ⬜ Not Started [32 · Project 4 Tenant order API](Phase-04-Lesson-02-Project-4-Tenant-order-API.md) · 18 h

**Practice checkpoint** — Deliver POST and GET endpoints with OpenAPI, migrations and WebApplicationFactory tests on isolated SQL Server. Send ten concurrent identical requests and prove one order. Require 409 on changed content, tenant isolation and a clean database rebuild.

## Interview readiness assessment

Trace a cross-tenant request, distinguish authorization from concurrency and demonstrate the database constraint that wins a race.

- [ ] Explain the decision in 30 seconds using your own words.
- [ ] Trace the mechanism in two minutes and predict a changed input.
- [ ] Defend a trade-off for five minutes using test evidence.
- [ ] Demonstrate the project and reproduce one failure safely.

Score one point per demonstrated skill. At 0–1 revisit the examples, at 2–3 repeat the missing drills, at 4 schedule a delayed mock. Unassessed until attempted.
