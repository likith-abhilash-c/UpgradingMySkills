[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-03-Runtime-and-Concurrency/Phase-02-Lesson-01-Cancellation-deadlines-and-fan-out.md) · [Next Lesson →](../Level-03-Runtime-and-Concurrency/Phase-03-Lesson-01-Dependency-injection-and-lifetimes.md)

# 20 · Races locks and bounded parallelism

**Level 03 / Phase 02 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Cancellation deadlines and fan out |
| Time including practice | 4 hours |
| Difficulty | Intermediate to advanced |
| Interview importance | High |

## Learning objective

**Why can two successful increments lose data?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

An increment reads, computes and writes. Two callers can read the same old value. Mutual exclusion serializes a critical section. Atomic operations cover individual updates while a multi-field invariant may require a shared lock.

## How it works

Both read 7 → both compute 8 → both store 8. Locking the entire sequence forces the next read to see the previous update. Every participant must use the same gate.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
object gate = new();
int total = 0;
Parallel.For(0, 10000, i => { lock (gate) { total++; } });
Console.WriteLine(total);
```

**Expected behavior** — 10000. Removing the lock may still give 10000 on some runs. One successful execution cannot establish safety.

## Production scenario and troubleshooting

Never await inside lock. For asynchronous concurrency limits use SemaphoreSlim.WaitAsync and release in finally after acquiring. A process-local gate offers no cross-replica coordination.

## Practical assignment

Compare the lock with Interlocked.Increment. Then limit ten delayed tasks to three concurrent holders. Record peak active operations and prove exceptions release permits.

## Interview rehearsal and assessment

**Opening question** — Why can two successful increments lose data?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Can two individually safe dictionary calls form a race?

**Sample answer** — Yes. A check followed by an insert is a compound decision. Use TryAdd for one atomic insertion. A GetOrAdd factory may execute more than once, so keep it free of irreversible effects.

## Reading plan

### 🔴 Mandatory Reading

[The lock statement - ensure exclusive access to a shared resource](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/lock) · 12 min for selected material

Focus on **Guidelines**. Use the terminology to answer in an interview — Why can two successful increments lose data?

### 🟡 Recommended Reading

[Potential Pitfalls in Data and Task Parallelism](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/potential-pitfalls-in-data-and-task-parallelism) · 10 min for selected material

Focus on **Avoid Writing to Shared Memory Locations**. Connect the reading to this follow-up in an interview — Can two individually safe dictionary calls form a race?

### 🟢 Advanced and Optional Reading

[Thread-safe collections](https://learn.microsoft.com/en-us/dotnet/standard/collections/thread-safe/) · 15 min for selected material

Focus on **Fine-grained locking and lock-free mechanisms**. Use the source to evaluate this design concern in an interview — Never await inside lock.

## Quick revision

- An increment reads, computes and writes.
- 10000.
- Never await inside lock.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-03-Runtime-and-Concurrency/Phase-02-Lesson-01-Cancellation-deadlines-and-fan-out.md) · [Next Lesson →](../Level-03-Runtime-and-Concurrency/Phase-03-Lesson-01-Dependency-injection-and-lifetimes.md)
