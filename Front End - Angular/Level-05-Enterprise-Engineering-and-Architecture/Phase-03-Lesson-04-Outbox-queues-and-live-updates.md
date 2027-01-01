# 05.03.04 · Outbox queues and live updates

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-03-Lesson-03-Retries-idempotency-and-deadlines.md) · [Next Lesson](Phase-03-Lesson-05-Observability-and-incident-response.md)

**⬜ Not Started** · Advanced · 6 h including practice · High interview priority

**Prerequisite** — [Retries idempotency and deadlines](Phase-03-Lesson-03-Retries-idempotency-and-deadlines.md)

## The problem

A committed closure sometimes produces no notification.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Production readiness lab**.

## How it works

Writing the database and publishing to a broker independently creates a dual-write gap.

Insert an outbox event in the same transaction as the domain change. A relay publishes committed events and records progress. A crash after publish can duplicate delivery. Consumers deduplicate event IDs transactionally with their local effect. SSE carries one-way browser notifications. WebSockets suit bidirectional exchanges.

## Worked example

Use a disposable PostgreSQL database. Run dependent examples after the schema lesson.

```sql
CREATE TABLE outbox(event_id uuid PRIMARY KEY, tenant_id bigint NOT NULL,
 ticket_id bigint NOT NULL, version integer NOT NULL,
 payload jsonb NOT NULL, published_at timestamptz,
 UNIQUE(tenant_id,ticket_id,version));
```

### Predict, then check

The sample permits one event per ticket version. Insert only after a successful versioned write in the same transaction. A relay polls unpublished rows. Partition by aggregate when order matters. Include event type in uniqueness if multiple events per version are legal.

## Troubleshooting drill

Queue depth alone hides an old stuck event. Track oldest pending age, retries and dead letters. An external email send needs its own deduplication or reconciliation. A local processed table alone cannot guarantee exactly one remote action.

## Practical assignment · Production readiness lab

Simulate relay failure after publishing. Deliver the same event twice and assert one consumer-side state change. Send an authorized SSE invalidation, reconnect and refresh the authoritative record. Sketch a compensating action for a failed multi-service workflow.

## Interview rehearsal

**What is the difference between an outbox and a saga?**

**30 seconds** — An outbox couples a local change to durable publication intent. A saga coordinates several local transactions and compensations. They can be combined.

**Two-minute answer outline** — The outbox removes the gap between commit and recording publication intent. It leaves a smaller operational problem. The relay can publish twice if it crashes before recording success.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would give each event an identity and aggregate version, guard consumer state changes with a uniqueness constraint and use provider deduplication for remote effects. I would monitor oldest unpublished age and rehearse replay.

**Interviewer follow-up** — How would a consumer handle version seven arriving before version six?

## Reading path

- **🔴 Mandatory reading** · [Pattern: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html) · 15 min
  - Focus on relay and duplicates. For interviews, be ready to explain delivery guarantees.

- **🟡 Recommended reading** · [Using server-sent events - Web APIs](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events) · 12 min
  - Focus on event stream format. For interviews, be ready to recover live views.

- **🟢 Advanced and optional reading** · [Pattern: Saga](https://microservices.io/patterns/data/saga.html) · 20 min
  - Focus on compensation. For interviews, be ready to manage distributed failures.

## Quick revision and self-check

> Writing the database and publishing to a broker independently creates a dual-write gap. An outbox couples a local change to durable publication intent. A saga coordinates several local transactions and compensations. They can be combined.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-03-Lesson-03-Retries-idempotency-and-deadlines.md) · [Next Lesson](Phase-03-Lesson-05-Observability-and-incident-response.md)
