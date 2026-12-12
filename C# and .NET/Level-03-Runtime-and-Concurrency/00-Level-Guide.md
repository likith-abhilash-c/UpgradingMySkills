[Master Index](../00-Start-Here.md) · [First lesson](Phase-01-Lesson-01-Managed-memory-and-resource-ownership.md) · [Project](Phase-04-Lesson-02-Project-3-Bounded-import-worker.md)

# Level 03 · Runtime and Concurrency

Explain resource ownership, coordinate asynchronous work and diagnose failure under pressure.

**Prerequisite** — [Project 2 Pricing library](../Level-02-Object-Design-and-Testing/Phase-04-Lesson-02-Project-2-Pricing-library.md)

**Plan** — Intermediate to advanced · 40 hours including 12 project hours · 0/8 lessons · 0/8 assignments · 0/1 projects

### Phase 01 · Runtime and tasks

- [ ] ⬜ Not Started [17 · Managed memory and resource ownership](Phase-01-Lesson-01-Managed-memory-and-resource-ownership.md) · 4 h
- [ ] ⬜ Not Started [18 · Async await and continuations](Phase-01-Lesson-02-Async-await-and-continuations.md) · 4 h

**Practice checkpoint** — Replace SetResult with SetException and catch the exception around await. Compare with Task.FromResult(4) and explain why that version can finish before the caller checks IsCompleted.

### Phase 02 · Coordination and races

- [ ] ⬜ Not Started [19 · Cancellation deadlines and fan out](Phase-02-Lesson-01-Cancellation-deadlines-and-fan-out.md) · 4 h
- [ ] ⬜ Not Started [20 · Races locks and bounded parallelism](Phase-02-Lesson-02-Races-locks-and-bounded-parallelism.md) · 4 h

**Practice checkpoint** — Compare the lock with Interlocked.Increment. Then limit ten delayed tasks to three concurrent holders. Record peak active operations and prove exceptions release permits.

### Phase 03 · Service lifetimes and queues

- [ ] ⬜ Not Started [21 · Dependency injection and lifetimes](Phase-03-Lesson-01-Dependency-injection-and-lifetimes.md) · 4 h
- [ ] ⬜ Not Started [22 · Worker queues and backpressure](Phase-03-Lesson-02-Worker-queues-and-backpressure.md) · 4 h

**Practice checkpoint** — Build a BackgroundService reader that receives a stopping token. Simulate a slow sink, cap the queue at ten and verify a cancelled producer exits without leaking a blocked task.

### Phase 04 · Diagnosis and import

- [ ] ⬜ Not Started [23 · Diagnostics CPU and retained memory](Phase-04-Lesson-01-Diagnostics-CPU-and-retained-memory.md) · 4 h
- [ ] ⬜ Not Started [24 · Project 3 Bounded import worker](Phase-04-Lesson-02-Project-3-Bounded-import-worker.md) · 12 h

**Practice checkpoint** — Ship a worker with configurable capacity and structured logs. Verify each ID 1–100 appears once, zero is rejected, a reader fault ends the run within a test deadline and memory stays bounded as inputs increase.

## Interview readiness assessment

Draw an await continuation and diagnose a stalled producer with a full queue and no healthy consumer.

- [ ] Explain the decision in 30 seconds using your own words.
- [ ] Trace the mechanism in two minutes and predict a changed input.
- [ ] Defend a trade-off for five minutes using test evidence.
- [ ] Demonstrate the project and reproduce one failure safely.

Score one point per demonstrated skill. At 0–1 revisit the examples, at 2–3 repeat the missing drills, at 4 schedule a delayed mock. Unassessed until attempted.
