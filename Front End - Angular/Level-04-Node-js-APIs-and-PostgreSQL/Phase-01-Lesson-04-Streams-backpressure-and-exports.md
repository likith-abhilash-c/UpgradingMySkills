# 04.01.04 · Streams backpressure and exports

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-03-Core-HTTP-and-resource-design.md) · [Next Lesson](Phase-02-Lesson-01-Express-routing-middleware-and-validation.md)

**⬜ Not Started** · Intermediate to advanced · 5 h including practice · Medium interview priority

**Prerequisite** — [Core HTTP and resource design](Phase-01-Lesson-03-Core-HTTP-and-resource-design.md)

## The problem

A CSV export exhausts memory as the queue grows.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Ticket service**.

## How it works

A readable produces chunks, a transform changes them and a writable consumes them.

If write returns false, the producer should wait for drain. highWaterMark is a buffering threshold, not a strict process memory ceiling. pipeline coordinates flow, errors and cleanup. Whole-file buffering scales with payload size and concurrent users.

## Worked example

Use a scratch Node.js .mjs file. Install any imported third-party package in the exercise project.

```js
import {createReadStream,createWriteStream} from 'node:fs';
import {pipeline} from 'node:stream/promises';
import {createGzip} from 'node:zlib';
await pipeline(createReadStream('tickets.json'),createGzip(),
 createWriteStream('tickets.json.gz',{flags:'wx'}));
```

### Predict, then check

Run beside the fixture with an unused output name. The promise fulfills after the chain finishes. A second run fails safely if the file already exists. Decompress and compare content to verify integrity.

## Troubleshooting drill

Listening only to data while launching asynchronous writes can build an unbounded backlog. Inspect resident memory and queue sizes with a deliberately slow local consumer. Partial output may require cleanup.

## Practical assignment · Ticket service

Compare readFile and pipeline on a generated nonprivate fixture. Record peak memory, elapsed time and behavior on missing input. Explain how a paged database reader would feed a stream.

## Interview rehearsal

**Does streaming guarantee low memory?**

**30 seconds** — Only when every stage respects demand and bounds internal buffers. A transform accumulating every row defeats streaming.

**Two-minute answer outline** — Backpressure is a signal from a slow consumer. When a write reports congestion, the producer pauses until capacity returns. Buffering all rows before the stream starts removes most of the benefit.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would page the database, transform rows incrementally and stream through a bounded pipeline. I would propagate disconnects, release the cursor and measure memory under multiple slow exports.

**Interviewer follow-up** — What happens to an incomplete file after a failed pipeline?

## Reading path

- **🔴 Mandatory reading** · [Stream](https://nodejs.org/api/stream.html) · 15 min
  - Focus on pipeline and buffering. For interviews, be ready to manage slow sinks.

- **🟡 Recommended reading** · [File system](https://nodejs.org/api/fs.html) · 12 min
  - Focus on promise API. For interviews, be ready to read files asynchronously.

- **🟢 Advanced and optional reading** · [Don't Block the Event Loop (or the Worker Pool)](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop) · 20 min
  - Focus on long callbacks. For interviews, be ready to diagnose stalled requests.

## Quick revision and self-check

> A readable produces chunks, a transform changes them and a writable consumes them. Only when every stage respects demand and bounds internal buffers. A transform accumulating every row defeats streaming.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-03-Core-HTTP-and-resource-design.md) · [Next Lesson](Phase-02-Lesson-01-Express-routing-middleware-and-validation.md)
