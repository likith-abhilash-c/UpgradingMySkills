# 04.03.03 · Transactions concurrency and query plans

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-03-Lesson-02-Parameterized-queries-and-pagination.md) · [Next Lesson](../Level-05-Enterprise-Engineering-and-Architecture/Phase-01-Lesson-01-Change-detection-OnPush-and-zoneless-Angular.md)

**⬜ Not Started** · Intermediate to advanced · 5 h including practice · High interview priority

**Prerequisite** — [Parameterized queries and pagination](Phase-03-Lesson-02-Parameterized-queries-and-pagination.md)

## The problem

Two agents close the same version and both expect an audit entry.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Ticket service**.

## How it works

A transaction groups statements into one commit or rollback.

Use one checked-out client for the entire unit of work and release it in finally. Optimistic concurrency includes an expected version in the write predicate. A competing update changes the version, so a later stale write affects no row. A query plan reveals scans, joins and estimates. Indexes speed selected reads at a storage and write cost.

## Worked example

Use a disposable PostgreSQL database. Run dependent examples after the schema lesson.

```sql
BEGIN;
UPDATE ticket SET status='closed', version=version+1
 WHERE id=1 AND version=0 AND status='open' RETURNING id,version;
ROLLBACK;
EXPLAIN SELECT id FROM ticket WHERE status='open' ORDER BY id LIMIT 20;
```

### Predict, then check

With an open row 1 at version zero the update returns version one. Rollback restores zero. EXPLAIN shows a proposed plan. A small table can favor a sequential scan. EXPLAIN ANALYZE executes the statement.

## Troubleshooting drill

Using pool.query separately for BEGIN and UPDATE can switch sessions. Trace connection identity. Check affected rows before auditing. Distinguish missing or inaccessible records from permitted stale edits without leaking data.

## Practical assignment · Ticket service

Finish the service. Add an audit table and commit the change and audit together. Run two requests with version zero. Expect one success, one conflict and one audit. Force audit failure and verify rollback. Compare a (status,id) index on representative fixtures.

## Interview rehearsal

**How do you handle a stale edit?**

**30 seconds** — For a body version conflict I return 409 and let the user reload or reconcile. A failed HTTP If-Match condition instead maps to 412. Blind retry could overwrite another user's work.

**Two-minute answer outline** — The expected version is part of the update, so the database decides whether the command still applies. Only a successful change earns an audit row. Both writes must commit together.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would coordinate two independent connections reading the same version and prove that one loses. Then I would force an audit failure and verify rollback. I would track conflict frequency before considering stronger locking.

**Interviewer follow-up** — How does a slow external call inside the transaction affect the pool?

## Reading path

- **🔴 Mandatory reading** · [Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html) · 15 min
  - Focus on BEGIN and rollback. For interviews, be ready to keep writes atomic.

- **🟡 Recommended reading** · [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) · 12 min
  - Focus on scan types. For interviews, be ready to read a plan.

- **🟢 Advanced and optional reading** · [node-postgres queries](https://node-postgres.com/features/queries) · 20 min
  - Focus on parameters. For interviews, be ready to separate SQL from data.

- **🟢 Advanced and optional reading** · [Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html) · 15 min
  - Focus on read committed. For interviews, be ready to reason about concurrent updates.

## Quick revision and self-check

> A transaction groups statements into one commit or rollback. For a body version conflict I return 409 and let the user reload or reconcile. A failed HTTP If-Match condition instead maps to 412. Blind retry could overwrite another user's work.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-03-Lesson-02-Parameterized-queries-and-pagination.md) · [Next Lesson](../Level-05-Enterprise-Engineering-and-Architecture/Phase-01-Lesson-01-Change-detection-OnPush-and-zoneless-Angular.md)
