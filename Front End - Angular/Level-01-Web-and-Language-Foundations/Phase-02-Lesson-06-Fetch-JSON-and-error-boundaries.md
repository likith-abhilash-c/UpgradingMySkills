# 01.02.06 · Fetch JSON and error boundaries

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-05-Event-loop-promises-and-async-await.md) · [Next Lesson](../Level-02-TypeScript-and-Angular-Essentials/Phase-01-Lesson-01-Git-npm-and-modules.md)

**⬜ Not Started** · Beginner · 3 h including practice · High interview priority

**Prerequisite** — [Event loop promises and async await](Phase-02-Lesson-05-Event-loop-promises-and-async-await.md)

## The problem

A 404 response enters the success branch.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Ticket inbox**.

## How it works

fetch resolves to response metadata when headers arrive.

Network failures can reject, while HTTP errors normally resolve. Response.ok covers 200 through 299. Reading the body is asynchronous and generally single use. JSON decoding proves syntax only. Validate the expected shape before rendering.

## Worked example

Use a modern browser console or a scratch JavaScript module.

```js
async function tickets(url, signal) {
  const r = await fetch(url, {signal});
  if (!r.ok) throw Error('HTTP '+r.status);
  const rows = await r.json();
  if (!Array.isArray(rows)) throw Error('Expected list');
  return rows;
}
tickets('data:application/json,[]').then(console.log).catch(console.error);
```

### Predict, then check

The inline data URL produces an empty array. An object instead triggers the shape check. A 204 would need an explicit contract because it carries no JSON body.

## Troubleshooting drill

Unexpected token < often means HTML arrived. Inspect type and raw response. Distinguish AbortError from a user-visible failure when a new search replaces an old one.

## Practical assignment · Ticket inbox

Finish the inbox with loading, empty, populated and error views. Use data URLs for [], malformed JSON and two rows. Render with textContent. Add a retry control and cancel superseded requests.

## Interview rehearsal

**How do you avoid a late result replacing a newer search?**

**30 seconds** — Abort the previous request and check a monotonically increasing request ID before committing results, including in finally blocks that clear loading.

**Two-minute answer outline** — I separate transport, HTTP, decoding and schema failures. Each yields different evidence. An intentional cancellation is a fifth outcome and usually needs no error banner.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would let one owner manage the current request, guard every state transition by request identity and make retry explicit. I would force reversed completion order and verify the correct data and loading indicator together.

**Interviewer follow-up** — What should happen when a successful response has no body?

## Reading path

- **🔴 Mandatory reading** · [Using the Fetch API - Web APIs](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) · 15 min
  - Focus on response handling. For interviews, be ready to separate HTTP errors from network rejection.

- **🟡 Recommended reading** · [HTTP response status codes - HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status) · 12 min
  - Focus on status families. For interviews, be ready to classify failures.

- **🟢 Advanced and optional reading** · [Using promises - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises) · 20 min
  - Focus on chaining and rejection. For interviews, be ready to explain async failure paths.

## Quick revision and self-check

> fetch resolves to response metadata when headers arrive. Abort the previous request and check a monotonically increasing request ID before committing results, including in finally blocks that clear loading.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-05-Event-loop-promises-and-async-await.md) · [Next Lesson](../Level-02-TypeScript-and-Angular-Essentials/Phase-01-Lesson-01-Git-npm-and-modules.md)
