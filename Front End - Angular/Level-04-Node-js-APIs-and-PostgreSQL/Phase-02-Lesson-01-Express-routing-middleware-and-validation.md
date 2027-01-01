# 04.02.01 · Express routing middleware and validation

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-04-Streams-backpressure-and-exports.md) · [Next Lesson](Phase-02-Lesson-02-Node-tests-and-API-contracts.md)

**⬜ Not Started** · Intermediate to advanced · 5 h including practice · High interview priority

**Prerequisite** — [Streams backpressure and exports](Phase-01-Lesson-04-Streams-backpressure-and-exports.md)

## The problem

The service must reject invalid titles and return a stable error shape.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Ticket service**.

## How it works

Express matches middleware in registration order.

A handler responds or passes control with next. Routers group paths. Body parsing populates untrusted input. In Express 5 rejected promises returned by handlers enter the error chain. Error middleware has four arguments. Detached callbacks still need explicit error handling.

## Worked example

Use a scratch Node.js .mjs file. Install any imported third-party package in the exercise project.

```js
import express from 'express';
const app=express();
app.use(express.json({limit:'16kb'}));
app.post('/tickets',(req,res)=>{
 const title=req.body?.title;
 if(typeof title!=='string' || !title.trim() || title.length>120)
   return res.status(422).json({code:'INVALID_TITLE'});
 res.status(200).json({preview:title.trim()});
});
app.use((err,req,res,next)=>{
 if(res.headersSent) return next(err);
 const status=[400,413,415].includes(err.status)?err.status:500;
 res.status(status).json({code:status===500?'INTERNAL':'BAD_BODY'});
});
export default app;
```

### Predict, then check

Install express@5 inside api. Save as app.mjs and import into a separate entry file calling app.listen(3000,'127.0.0.1'). This preview validates without persistence. A valid body returns trimmed text. Malformed JSON fails before the route.

## Troubleshooting drill

Headers already sent often indicates missing return after a response. Trace control flow and keep one response owner. Do not return stack traces. Place a final unmatched-route handler after routers.

## Practical assignment · Ticket service

Split router, validation and application service. Add tests for blank title, oversized JSON and malformed input. Change preview to a create operation only once storage is available.

## Interview rehearsal

**Where should business rules live?**

**30 seconds** — The route translates HTTP into a command. A service enforces allowed transitions and calls storage. Error mapping stays at the transport boundary.

**Two-minute answer outline** — Middleware order defines which requests are parsed and validated. I would reproduce malformed JSON separately from a well-formed body that fails a domain rule.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would put transport checks at the route, authorization in the use case and structural invariants in storage. A single error mapper would return stable client codes and correlate internal diagnostics without leaking details.

**Interviewer follow-up** — What if an error occurs after response headers are sent?

## Reading path

- **🔴 Mandatory reading** · [Routing · Express.js](https://expressjs.com/en/guide/routing.html) · 15 min
  - Focus on route methods. For interviews, be ready to map an endpoint.

- **🟡 Recommended reading** · [Error Handling · Express.js](https://expressjs.com/en/guide/error-handling.html) · 12 min
  - Focus on promise rejection. For interviews, be ready to route errors consistently.

- **🟢 Advanced and optional reading** · [Production Best Practices: Security · Express.js](https://expressjs.com/en/advanced/best-practice-security.html) · 20 min
  - Focus on production checklist. For interviews, be ready to protect API boundaries.

## Quick revision and self-check

> Express matches middleware in registration order. The route translates HTTP into a command. A service enforces allowed transitions and calls storage. Error mapping stays at the transport boundary.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-04-Streams-backpressure-and-exports.md) · [Next Lesson](Phase-02-Lesson-02-Node-tests-and-API-contracts.md)
