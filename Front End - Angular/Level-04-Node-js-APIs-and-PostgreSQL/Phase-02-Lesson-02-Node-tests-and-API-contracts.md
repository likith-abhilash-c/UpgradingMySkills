# 04.02.02 · Node tests and API contracts

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-01-Express-routing-middleware-and-validation.md) · [Next Lesson](Phase-03-Lesson-01-Schema-keys-joins-and-constraints.md)

**⬜ Not Started** · Intermediate to advanced · 5 h including practice · High interview priority

**Prerequisite** — [Express routing middleware and validation](Phase-02-Lesson-01-Express-routing-middleware-and-validation.md)

## The problem

A status change breaks the UI even though the service still starts.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Ticket service**.

## How it works

A contract covers method, path, headers, body, status and failure semantics.

A unit test checks one decision. An integration test starts an app on an ephemeral local port and observes serialized responses. A contract fixture can be shared with client tests. Keep server startup separate from import for deterministic teardown.

## Worked example

Use a scratch Node.js .mjs file. Install any imported third-party package in the exercise project.

```js
import test from 'node:test';
import assert from 'node:assert/strict';
import {once} from 'node:events';
import app from './app.mjs';
test('rejects blank title',async t=>{
 const server=app.listen(0,'127.0.0.1');
 t.after(()=>new Promise(resolve=>server.close(resolve)));
 await once(server,'listening');
 const r=await fetch('http://127.0.0.1:'+server.address().port+'/tickets',{
 method:'POST',headers:{'Content-Type':'application/json'},body:'{"title":" "}'});
 assert.equal(r.status,422);
 assert.deepEqual(await r.json(),{code:'INVALID_TITLE'});
});
```

### Predict, then check

Save as api.test.mjs beside app.mjs and run node --test. Port zero asks the OS for a free port. Cleanup runs after the test. Both status and body must match.

## Troubleshooting drill

Tests hanging after assertions can indicate listeners, timers or pools still open. Close resources explicitly and isolate fixture state between cases.

## Practical assignment · Ticket service

Write a small OpenAPI contract for POST /tickets. Include valid and invalid examples. Test both, deliberately change a field and observe which test catches it. Include an unexpected dependency failure.

## Interview rehearsal

**When do you replace a database with a fake?**

**30 seconds** — A fake is useful to force a specific service branch. Real integration tests are still needed for constraints, transactions and driver behavior.

**Two-minute answer outline** — I start the real application on an ephemeral port, send a serialized request and assert status and body. That catches middleware ordering defects that a direct function call misses.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would keep an executable contract shared with the UI, exercise database behavior against disposable PostgreSQL and isolate data between parallel tests. I would verify cleanup even after assertion failures.

**Interviewer follow-up** — How would you test a database timeout deterministically?

## Reading path

- **🔴 Mandatory reading** · [Test runner](https://nodejs.org/api/test.html) · 15 min
  - Focus on test context. For interviews, be ready to release fixtures.

- **🟡 Recommended reading** · [HTTP](https://nodejs.org/api/http.html) · 12 min
  - Focus on server and response. For interviews, be ready to finish an exchange.

- **🟢 Advanced and optional reading** · [Error Handling · Express.js](https://expressjs.com/en/guide/error-handling.html) · 20 min
  - Focus on promise rejection. For interviews, be ready to route errors consistently.

## Quick revision and self-check

> A contract covers method, path, headers, body, status and failure semantics. A fake is useful to force a specific service branch. Real integration tests are still needed for constraints, transactions and driver behavior.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-01-Express-routing-middleware-and-validation.md) · [Next Lesson](Phase-03-Lesson-01-Schema-keys-joins-and-constraints.md)
