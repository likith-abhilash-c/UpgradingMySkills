# 05.03.02 · Caching validators and freshness

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-03-Lesson-01-Feature-boundaries-and-modular-monoliths.md) · [Next Lesson](Phase-03-Lesson-03-Retries-idempotency-and-deadlines.md)

**⬜ Not Started** · Advanced · 6 h including practice · High interview priority

**Prerequisite** — [Feature boundaries and modular monoliths](Phase-03-Lesson-01-Feature-boundaries-and-modular-monoliths.md)

## The problem

Customers see an old badge after closing a ticket.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Production readiness lab**.

## How it works

A cache key selects a stored representation.

Freshness controls reuse without validation. An ETag identifies a version of a representation. If-None-Match allows revalidation. A 304 tells the client to reuse its stored body. private limits shared reuse, no-cache requires validation and no-store instructs caches not to store the response. Application memory caches need their own invalidation.

## Worked example

Read this as a wire-format illustration. Blank lines separate sections or exchanges.

```http
HTTP/1.1 200 OK
Cache-Control: private, no-cache
ETag: "public-help-v3"

GET /help HTTP/1.1
If-None-Match: "public-help-v3"
```

### Predict, then check

These selected headers illustrate two exchanges. When content is unchanged, the server can answer 304 without a body. A changed representation needs a new tag and payload. Sensitive tickets may warrant no-store.

## Troubleshooting drill

An HTTP cache purge does not clear a signal store or a replayed observable. Compare Network with application state, verify the tenant and filters in keys and clear private state on logout.

## Practical assignment · Production readiness lab

Implement a public help validator. Record bytes for cold, unchanged and updated requests. Separately invalidate the affected list after a successful save and prove account switching cannot reuse private entries.

## Interview rehearsal

**How would you avoid a cache stampede?**

**30 seconds** — Coalesce identical concurrent fills within an authorized scope, spread expirations and cap refresh concurrency. Serve stale data only where the business permits it.

**Two-minute answer outline** — A stored response can be stale yet still useful for validation. The client sends a validator and a matching server representation allows reuse without retransmitting the body.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would classify assets, public data and private records separately. I would define representation keys, invalidation on mutation and logout handling. I would trace the source of a stale response before changing TTLs.

**Interviewer follow-up** — Can a private response be stored by the user's own browser?

## Reading path

- **🔴 Mandatory reading** · [HTTP caching - HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching) · 15 min
  - Focus on validation. For interviews, be ready to distinguish fresh and stale data.

- **🟡 Recommended reading** · [Making requests](https://angular.dev/guide/http/making-requests) · 12 min
  - Focus on request observables. For interviews, be ready to identify when work starts.

- **🟢 Advanced and optional reading** · [OWASP Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · 20 min
  - Focus on deny by default. For interviews, be ready to enforce per-resource permissions.

## Quick revision and self-check

> A cache key selects a stored representation. Coalesce identical concurrent fills within an authorized scope, spread expirations and cap refresh concurrency. Serve stale data only where the business permits it.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-03-Lesson-01-Feature-boundaries-and-modular-monoliths.md) · [Next Lesson](Phase-03-Lesson-03-Retries-idempotency-and-deadlines.md)
