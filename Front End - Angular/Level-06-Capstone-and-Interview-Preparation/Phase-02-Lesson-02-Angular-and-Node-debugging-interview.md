# 06.02.02 · Angular and Node debugging interview

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-01-JavaScript-and-TypeScript-coding-screen.md) · [Next Lesson](Phase-02-Lesson-03-System-design-and-experience-interview.md)

**⬜ Not Started** · Advanced synthesis · 4 h including practice · High interview priority

**Prerequisite** — [JavaScript and TypeScript coding screen](Phase-02-Lesson-01-JavaScript-and-TypeScript-coding-screen.md)

## The problem

Search p95 rose from 300 ms to 1.8 s in a fictional release. Where do you begin?

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **DeskOps capstone**.

## How it works

Treat the report as an observation.

Confirm the time range, affected route, percentile, device mix, release and sample size. Separate input delay, debounce, queueing, network, database and render time. Durations can overlap. Use correlated spans from one request to identify the critical path and compare against a baseline. Never sum unrelated p95 values.

## Worked example

Read this diagram or trace from left to right.

```text
Example trace in milliseconds from keystroke
0 input → 250 request starts → 310 API receives
330 pool wait begins → 1530 acquired → 1570 query ends
1630 response received → 1800 list painted
```

### Predict, then check

The pool wait alone is 1200 ms. Query execution is 40 ms and browser work after response is 170 ms. Investigate connection retention, concurrency and long transactions before adding indexes or changing detection strategy.

## Troubleshooting drill

Increasing pool size blindly can overload the database. Compare checked-out clients, request fan-out and transaction duration. Confirm release in finally after rollback and look for an introduced slow external call inside a transaction.

## Practical assignment · DeskOps capstone

Run a 25-minute mock incident. Propose two competing hypotheses, a discriminator, immediate mitigation and a regression test. Repeat with a fast API and a long main-thread task. Give a one-minute stakeholder update using observed facts only.

## Interview rehearsal

**How do you prove a fix?**

**30 seconds** — Repeat the same workload, compare latency distributions and saturation, verify error rates and correctness, then watch a limited rollout. I keep a rollback trigger and document remaining uncertainty.

**Two-minute answer outline** — The 1.2-second acquisition delay dominates this example. I would compare checkout duration, open transactions and request fan-out before treating 40 milliseconds of SQL as the bottleneck.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would scope impact, compare with a known baseline, mitigate with a reversible change and validate both latency and correctness. I would also check whether faster requests merely moved contention to another component.

**Interviewer follow-up** — What evidence would rule out connection leakage?

## Reading path

- **🔴 Mandatory reading** · [Performance](https://angular.dev/best-practices/runtime-performance) · 15 min
  - Focus on profiling. For interviews, be ready to isolate expensive checks.

- **🟡 Recommended reading** · [Don't Block the Event Loop (or the Worker Pool)](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop) · 12 min
  - Focus on long callbacks. For interviews, be ready to diagnose stalled requests.

- **🟢 Advanced and optional reading** · [Traces](https://opentelemetry.io/docs/concepts/signals/traces/) · 20 min
  - Focus on spans and context. For interviews, be ready to correlate requests.

## Quick revision and self-check

> Treat the report as an observation. Repeat the same workload, compare latency distributions and saturation, verify error rates and correctness, then watch a limited rollout. I keep a rollback trigger and document remaining uncertainty.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-01-JavaScript-and-TypeScript-coding-screen.md) · [Next Lesson](Phase-02-Lesson-03-System-design-and-experience-interview.md)
