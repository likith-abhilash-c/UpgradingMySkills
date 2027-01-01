# 06.01.02 · Vertical slice and data model

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-01-Requirements-sizing-and-design-decisions.md) · [Next Lesson](Phase-01-Lesson-03-Resilient-UI-and-integration-evidence.md)

**⬜ Not Started** · Advanced synthesis · 10 h including practice · High interview priority

**Prerequisite** — [Requirements sizing and design decisions](Phase-01-Lesson-01-Requirements-sizing-and-design-decisions.md)

## The problem

Prove one signed-in agent can close one authorized ticket with durable history.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **DeskOps capstone**.

## How it works

Build one path through UI, HTTP, policy, service, repository and database before broadening scope.

Use tenant and ticket ID together throughout. Model agent membership independently of identity. Store append-only transition history with actor, version and timestamp. Use an expected version in the command and return the canonical updated record. Keep tenant resolution server-side.

## Worked example

Use a disposable PostgreSQL database. Run dependent examples after the schema lesson.

```sql
CREATE TABLE work_item(tenant bigint, id bigint, version int NOT NULL DEFAULT 0,
 title text NOT NULL, state text NOT NULL CHECK(state IN ('open','closed')),
 PRIMARY KEY(tenant,id));
CREATE TABLE history(tenant bigint, item bigint, version int, actor bigint NOT NULL,
 changed_at timestamptz NOT NULL DEFAULT now(), action text NOT NULL,
 PRIMARY KEY(tenant,item,version),
 FOREIGN KEY(tenant,item) REFERENCES work_item(tenant,id));
```

### Predict, then check

The composite foreign key prevents history referring to a ticket only present in another tenant. The history key allows one transition per version. Add membership constraints, write privileges and an append-only policy. Schema alone does not authorize an actor.

## Troubleshooting drill

A service that reads authorization in one transaction and writes later may use stale policy. Define consistency for revoked membership. Include scope and version in the write and roll back if history or outbox insertion fails.

## Practical assignment · DeskOps capstone

Implement GET /api/tickets, GET /api/tickets/:id and POST /api/tickets/:id/close with a version body. Seed Alpha and Beta with overlapping IDs. Verify one 200, one stale 409, inaccessible data hidden and one history row after concurrent close.

## Interview rehearsal

**Why keep history separate from current state?**

**30 seconds** — The list needs an efficient current projection while audits need ordered changes. Writing both together prevents drift. Rebuilding all state from events would add replay and schema-evolution costs that this requirement does not demand.

**Two-minute answer outline** — The record and its history share a tenant-scoped identity. I update only the expected version and insert history only for the resulting version. Either the whole transition commits or neither change survives.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would demonstrate a successful close, a stale tab and a denied tenant. I would trace each through policy, SQL and response mapping, then inspect the audit and event rows. My evidence is the repeatable fixture and test output.

**Interviewer follow-up** — What if membership is revoked between reading and updating?

## Reading path

- **🔴 Mandatory reading** · [Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) · 15 min
  - Focus on foreign keys and checks. For interviews, be ready to preserve invariants.

- **🟡 Recommended reading** · [node-postgres queries](https://node-postgres.com/features/queries) · 12 min
  - Focus on parameters. For interviews, be ready to separate SQL from data.

- **🟢 Advanced and optional reading** · [Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) · 20 min
  - Focus on policies and roles. For interviews, be ready to test isolation.

## Quick revision and self-check

> Build one path through UI, HTTP, policy, service, repository and database before broadening scope. The list needs an efficient current projection while audits need ordered changes. Writing both together prevents drift. Rebuilding all state from events would add replay and schema-evolution costs that this requirement does not demand.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-01-Requirements-sizing-and-design-decisions.md) · [Next Lesson](Phase-01-Lesson-03-Resilient-UI-and-integration-evidence.md)
