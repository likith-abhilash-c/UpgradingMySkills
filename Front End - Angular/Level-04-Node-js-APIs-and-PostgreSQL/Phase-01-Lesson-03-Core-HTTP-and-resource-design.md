# 04.01.03 · Core HTTP and resource design

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-02-Node-event-loop-and-worker-pool.md) · [Next Lesson](Phase-01-Lesson-04-Streams-backpressure-and-exports.md)

**⬜ Not Started** · Intermediate to advanced · 5 h including practice · High interview priority

**Prerequisite** — [Node event loop and worker pool](Phase-01-Lesson-02-Node-event-loop-and-worker-pool.md)

## The problem

The Angular client needs a predictable list endpoint.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Ticket service**.

## How it works

A Node HTTP server invokes a listener for each request.

IncomingMessage is readable and ServerResponse is writable. The request target includes the query. Choose a method and resource before parsing input. GET reads, POST can create, PUT usually replaces and PATCH applies a partial change. Idempotence describes repeated intended effects, independent of identical responses.

## Worked example

Use a scratch Node.js .mjs file. Install any imported third-party package in the exercise project.

```js
import {createServer} from 'node:http';
createServer((req,res)=>{
 const url=new URL(req.url,'http://localhost');
 const ok=req.method==='GET' && url.pathname==='/tickets';
 res.writeHead(ok?200:404,{'Content-Type':'application/json'});
 res.end(JSON.stringify(ok?[]:{error:'missing'}));
}).listen(3000,'127.0.0.1');
```

### Predict, then check

Run server.mjs and visit http://127.0.0.1:3000/tickets?open=1 locally. The path matches and returns []. Unknown paths return a structured 404. The minimal example also treats wrong methods as missing.

## Troubleshooting drill

A hanging client often means a branch never ended its response. Log method, route, status and finish events. Distinguish a known path with unsupported method using 405 and Allow.

## Practical assignment · Ticket service

Add /health and GET /tickets/7. Define success, missing and unsupported-method responses. Verify with a browser and a local HTTP client. Document what a future POST must return.

## Interview rehearsal

**When would you return 201 versus 202?**

**30 seconds** — 201 represents creation and can include Location. 202 acknowledges accepted work still pending and should expose a way to check progress.

**Two-minute answer outline** — I match the method and normalized pathname before reading a body. Each branch needs an explicit response and completion. The query string should influence filtering without becoming part of the route name.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would define method semantics and error envelopes with the UI team. I would add request size and time limits, test client disconnects and measure completed responses separately from started requests.

**Interviewer follow-up** — Why can a second DELETE return a different status and remain idempotent?

## Reading path

- **🔴 Mandatory reading** · [HTTP](https://nodejs.org/api/http.html) · 15 min
  - Focus on server and response. For interviews, be ready to finish an exchange.

- **🟡 Recommended reading** · [Overview of HTTP - HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview) · 12 min
  - Focus on messages and clients. For interviews, be ready to trace a complete exchange.

- **🟢 Advanced and optional reading** · [HTTP response status codes - HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status) · 20 min
  - Focus on status families. For interviews, be ready to classify failures.

## Quick revision and self-check

> A Node HTTP server invokes a listener for each request. 201 represents creation and can include Location. 202 acknowledges accepted work still pending and should expose a way to check progress.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-02-Node-event-loop-and-worker-pool.md) · [Next Lesson](Phase-01-Lesson-04-Streams-backpressure-and-exports.md)
