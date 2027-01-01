# 04.01.02 · Node event loop and worker pool

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-01-Node-modules-configuration-and-files.md) · [Next Lesson](Phase-01-Lesson-03-Core-HTTP-and-resource-design.md)

**⬜ Not Started** · Intermediate to advanced · 5 h including practice · High interview priority

**Prerequisite** — [Node modules configuration and files](Phase-01-Lesson-01-Node-modules-configuration-and-files.md)

## The problem

One expensive export slows unrelated requests.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Ticket service**.

## How it works

Node runs JavaScript callbacks on an event loop per isolate.

The OS handles much network readiness. libuv uses a limited worker pool for operations including many filesystem calls and some crypto. A long JavaScript callback monopolizes the loop even inside an async function. Worker threads run JavaScript in separate isolates and incur startup and data-transfer costs.

## Worked example

Use a scratch Node.js .mjs file. Install any imported third-party package in the exercise project.

```js
import {performance} from 'node:perf_hooks';
const start=performance.now();
setTimeout(()=>console.log(Math.round(performance.now()-start)),0);
while(performance.now()-start<40) { /* local timing demonstration */ }
```

### Predict, then check

In a scratch .mjs process the timer runs after roughly 40 ms or longer. The loop occupied the JavaScript thread. Exact timing depends on scheduling. Do not place this demonstration in a request handler.

## Troubleshooting drill

High event-loop delay plus CPU suggests expensive JS. Normal loop delay with slow file work can suggest pool saturation. Compare profiles and downstream timing before changing concurrency.

## Practical assignment · Ticket service

Compare a timer during asynchronous readFile and a synchronous calculation. Run the calculation in a reusable worker and record responsiveness and end-to-end cost for small and larger inputs.

## Interview rehearsal

**Does adding async fix CPU blocking?**

**30 seconds** — Synchronous work still executes on the calling thread. I bound input, optimize the algorithm and use a bounded worker pool for justified CPU work.

**Two-minute answer outline** — Awaiting disk I/O gives other callbacks a chance to run. Parsing the resulting large JSON string still consumes the JavaScript thread. I measure those steps separately.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would bound input size, inspect event-loop delay and collect a CPU profile. If parsing dominates, I would compare streaming with a bounded worker pool and account for transfer and queueing time.

**Interviewer follow-up** — Can a worker pool increase tail latency?

## Reading path

- **🔴 Mandatory reading** · [Don't Block the Event Loop (or the Worker Pool)](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop) · 15 min
  - Focus on long callbacks. For interviews, be ready to diagnose stalled requests.

- **🟡 Recommended reading** · [Worker threads](https://nodejs.org/api/worker_threads.html) · 12 min
  - Focus on worker pool example. For interviews, be ready to weigh transfer overhead.

- **🟢 Advanced and optional reading** · [JavaScript execution model - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model) · 20 min
  - Focus on jobs and run-to-completion. For interviews, be ready to predict scheduling.

## Quick revision and self-check

> Node runs JavaScript callbacks on an event loop per isolate. Synchronous work still executes on the calling thread. I bound input, optimize the algorithm and use a bounded worker pool for justified CPU work.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-01-Node-modules-configuration-and-files.md) · [Next Lesson](Phase-01-Lesson-03-Core-HTTP-and-resource-design.md)
