# 05.03.03 · Retries idempotency and deadlines

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-03-Lesson-02-Caching-validators-and-freshness.md) · [Next Lesson](Phase-03-Lesson-04-Outbox-queues-and-live-updates.md)

**⬜ Not Started** · Advanced · 6 h including practice · High interview priority

**Prerequisite** — [Caching validators and freshness](Phase-03-Lesson-02-Caching-validators-and-freshness.md)

## The problem

A create request times out after commit. The browser offers Retry.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Production readiness lab**.

## How it works

A timeout proves the caller stopped waiting.

The operation may have committed. An idempotency key names one logical command across attempts. Atomically reserve a key scoped to tenant, actor and operation, bind it to a payload digest and retain the outcome. Reuse the outcome for matching retries and reject conflicting reuse. Exponential backoff with jitter spreads retries.

## Worked example

Use a scratch Node.js .mjs file. Install any imported third-party package in the exercise project.

```js
function delay(attempt, random=Math.random){
 const cap=Math.min(2000,100*2**attempt);
 return Math.floor(random()*cap);
}
console.log(delay(3,()=>0.5));
```

### Predict, then check

The deterministic result is 400 ms. This calculates a delay only. A retry policy also checks remaining deadline, retryable status, Retry-After, cancellation and maximum attempts.

## Troubleshooting drill

Retries at several layers multiply load. Trace physical attempts per logical command. A key generated on every attempt defeats deduplication. A short retention period can reopen duplicate creation.

## Practical assignment · Production readiness lab

Use a unique scoped key in PostgreSQL. Simulate a lost response after commit and replay the same body. Assert one ticket and the original result. Retry with different content and expect conflict. Bound total elapsed time.

## Interview rehearsal

**Should validation errors be retried?**

**30 seconds** — Repeating the same invalid body cannot fix it. I reserve retries for transient failures where repeated effects are safe and a deadline remains.

**Two-minute answer outline** — The timeout leaves the result uncertain. I reuse the original key and verify that the server associates it with the same authorized operation and payload. A new key would describe another command.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would put deduplication and domain changes in one transaction, define how concurrent duplicates wait or receive an in-progress response and retain results through the retry window. I would measure retries per command.

**Interviewer follow-up** — What if the same key arrives with a different payload?

## Reading path

- **🔴 Mandatory reading** · [Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) · 15 min
  - Focus on jitter and budgets. For interviews, be ready to bound retries.

- **🟡 Recommended reading** · [Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html) · 12 min
  - Focus on BEGIN and rollback. For interviews, be ready to keep writes atomic.

- **🟢 Advanced and optional reading** · [HTTP response status codes - HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status) · 20 min
  - Focus on status families. For interviews, be ready to classify failures.

## Quick revision and self-check

> A timeout proves the caller stopped waiting. Repeating the same invalid body cannot fix it. I reserve retries for transient failures where repeated effects are safe and a deadline remains.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-03-Lesson-02-Caching-validators-and-freshness.md) · [Next Lesson](Phase-03-Lesson-04-Outbox-queues-and-live-updates.md)
