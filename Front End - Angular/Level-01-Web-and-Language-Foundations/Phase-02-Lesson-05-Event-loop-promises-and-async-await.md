# 01.02.05 · Event loop promises and async await

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-04-Collections-and-interview-algorithms.md) · [Next Lesson](Phase-02-Lesson-06-Fetch-JSON-and-error-boundaries.md)

**⬜ Not Started** · Beginner · 3 h including practice · High interview priority

**Prerequisite** — [Collections and interview algorithms](Phase-02-Lesson-04-Collections-and-interview-algorithms.md)

## The problem

A spinner never paints during a large calculation.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Ticket inbox**.

## How it works

A JavaScript job runs to completion on its agent.

Host APIs arrange future work. A settled promise queues reactions as microtasks. At a browser microtask checkpoint queued reactions drain before the next task. await suspends its async function and schedules continuation through promises. Rendering gets opportunities between work. A long synchronous loop or endless microtasks can starve it.

## Worked example

Use a modern browser console or a scratch JavaScript module.

```js
console.log('A');
setTimeout(() => console.log('B'), 0);
Promise.resolve().then(() => console.log('C'));
console.log('D');
```

### Predict, then check

In a browser the order is A D C B. Timer delay is a minimum scheduling threshold. A resolved promise still runs its handler asynchronously.

## Troubleshooting drill

await Promise.resolve() inside a CPU loop can keep the microtask queue busy. Use a performance trace to identify long tasks. Split work across tasks or move heavy computation to a worker.

## Practical assignment · Ticket inbox

Predict the result after adding a nested then printing E inside C. Verify C E precede B. Compare sequential awaits with Promise.all for independent operations and handle one rejection.

## Interview rehearsal

**Does Promise.all cancel siblings on failure?**

**30 seconds** — It rejects when an input rejects. Work already started can continue. Where supported I pass an AbortSignal and decide which operations are safe to cancel.

**Two-minute answer outline** — A timer schedules future work. A promise reaction scheduled in the same task runs at the microtask checkpoint. Neither interrupts the current stack. That explains why synchronous logs appear first.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would draw the main thread over time and mark opportunities to render. If splitting work into promise callbacks still starves rendering, I would yield across tasks or send expensive computation to a worker and measure input latency.

**Interviewer follow-up** — Can an endless chain of resolved promises delay a timer?

## Reading path

- **🔴 Mandatory reading** · [JavaScript execution model - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model) · 15 min
  - Focus on jobs and run-to-completion. For interviews, be ready to predict scheduling.

- **🟡 Recommended reading** · [Using promises - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises) · 12 min
  - Focus on chaining and rejection. For interviews, be ready to explain async failure paths.

- **🟢 Advanced and optional reading** · [Using the Fetch API - Web APIs](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) · 20 min
  - Focus on response handling. For interviews, be ready to separate HTTP errors from network rejection.

## Quick revision and self-check

> A JavaScript job runs to completion on its agent. It rejects when an input rejects. Work already started can continue. Where supported I pass an AbortSignal and decide which operations are safe to cancel.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-04-Collections-and-interview-algorithms.md) · [Next Lesson](Phase-02-Lesson-06-Fetch-JSON-and-error-boundaries.md)
