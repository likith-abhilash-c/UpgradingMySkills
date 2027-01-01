# 05.03.01 · Feature boundaries and modular monoliths

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-03-Tenant-isolation-and-policy-tests.md) · [Next Lesson](Phase-03-Lesson-02-Caching-validators-and-freshness.md)

**⬜ Not Started** · Advanced · 6 h including practice · High interview priority

**Prerequisite** — [Tenant isolation and policy tests](Phase-02-Lesson-03-Tenant-isolation-and-policy-tests.md)

## The problem

Three teams change the same shared service for unrelated features.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Production readiness lab**.

## How it works

Start with business capabilities such as tickets, identity and notifications.

In a modular monolith these modules deploy together while keeping public interfaces and owned storage. Dependency inversion places a port at the use case and supplies infrastructure adapters externally. Separate services add network failure, deployment independence and distributed data ownership. A monorepo describes source layout independently of runtime boundaries.

## Worked example

Use a strict TypeScript scratch file. The example models the relevant contract independently of a full application.

```ts
interface TicketWriter {close(id:number,expected:number):Promise<boolean>}
class CloseTicket {
 constructor(private readonly store:TicketWriter){}
 async run(id:number,v:number){
  return await this.store.close(id,v) ? 'closed' : 'conflict';
 }
}
```

### Predict, then check

A test double can return false to exercise the conflict path without HTTP. The example assumes a previously authorized, tenant-scoped store and a known record. The database adapter owns atomic comparison.

## Troubleshooting drill

A shared folder containing domain logic becomes a hidden dependency hub. Draw imports and check cycles. Keep Angular features behind route entry points and API modules behind narrow exported operations.

## Practical assignment · Production readiness lab

Draw a context and container diagram. Split one workflow into route, use case and adapter. Add a dependency rule preventing UI imports in the domain. Write a decision record comparing a modular monolith, services and independently deployed micro-frontends.

## Interview rehearsal

**When would you extract notifications?**

**30 seconds** — When independent load, deployment or ownership justifies operational cost. First define event contracts, failure handling, data ownership and monitoring. A folder boundary alone does not require a network.

**Two-minute answer outline** — I can separate use cases from infrastructure inside one process. A port lets the domain describe the operation while an adapter owns SQL. That boundary can be tested before any service extraction.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would map transaction boundaries, deployment frequency and team ownership. If notifications need independent scaling, I would introduce a versioned event contract and failure monitoring before separating deployment.

**Interviewer follow-up** — How would you stop two internal modules from becoming cyclically dependent?

## Reading path

- **🔴 Mandatory reading** · [Angular style guide](https://angular.dev/style-guide) · 15 min
  - Focus on feature organization. For interviews, be ready to locate ownership.

- **🟡 Recommended reading** · [Monolith First](https://martinfowler.com/bliki/MonolithFirst.html) · 12 min
  - Focus on service boundaries. For interviews, be ready to defend deployment choices.

- **🟢 Advanced and optional reading** · [Creating Libraries](https://angular.dev/tools/libraries/creating-libraries) · 20 min
  - Focus on public API. For interviews, be ready to define a stable library.

## Quick revision and self-check

> Start with business capabilities such as tickets, identity and notifications. When independent load, deployment or ownership justifies operational cost. First define event contracts, failure handling, data ownership and monitoring. A folder boundary alone does not require a network.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-03-Tenant-isolation-and-policy-tests.md) · [Next Lesson](Phase-03-Lesson-02-Caching-validators-and-freshness.md)
