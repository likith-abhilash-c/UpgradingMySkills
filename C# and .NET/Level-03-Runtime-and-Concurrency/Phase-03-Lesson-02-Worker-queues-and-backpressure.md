[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-03-Runtime-and-Concurrency/Phase-03-Lesson-01-Dependency-injection-and-lifetimes.md) · [Next Lesson →](../Level-03-Runtime-and-Concurrency/Phase-04-Lesson-01-Diagnostics-CPU-and-retained-memory.md)

# 22 · Worker queues and backpressure

**Level 03 / Phase 03 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Dependency injection and lifetimes |
| Time including practice | 4 hours |
| Difficulty | Intermediate to advanced |
| Interview importance | High |

## Learning objective

**What happens when producers outrun consumers?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

A Channel<T> connects asynchronous producers and readers in a process. A bounded buffer limits queued items. With wait mode a full buffer delays writes, pushing the capacity constraint back to producers.

## How it works

Write first item → second write waits → read frees space → pending write finishes → complete writer → drain remaining items. Completion and empty state have different meanings.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
using System.Threading.Channels;
var queue = Channel.CreateBounded<int>(1);
await queue.Writer.WriteAsync(7);
var second = queue.Writer.WriteAsync(8);
Console.WriteLine(second.IsCompleted);
Console.WriteLine(await queue.Reader.ReadAsync());
await second;
queue.Writer.Complete();
await foreach (var x in queue.Reader.ReadAllAsync()) Console.WriteLine(x);
```

**Expected behavior** — False, 7, 8. Awaiting the second write before starting a reader in this single flow would stall indefinitely.

## Production scenario and troubleshooting

In-memory queues lose pending work on process exit. Use a durable broker for accepted orders that must survive restart. Monitor queue age and rejected writes alongside depth.

## Practical assignment

Build a BackgroundService reader that receives a stopping token. Simulate a slow sink, cap the queue at ten and verify a cancelled producer exits without leaking a blocked task.

## Interview rehearsal and assessment

**Opening question** — What happens when producers outrun consumers?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — How should a telemetry queue differ from an order queue?

**Sample answer** — A sampled metric feed may tolerate deliberate drop with a counter. A confirmed order needs durable storage or explicit rejection. Select overflow behavior from the loss budget.

## Reading plan

### 🔴 Mandatory Reading

[System.Threading.Channels library](https://learn.microsoft.com/en-us/dotnet/core/extensions/channels) · 12 min for selected material

Focus on **Multiple producers and consumers**. Use the terminology to answer in an interview — What happens when producers outrun consumers?

### 🟡 Recommended Reading

[Worker services in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/workers) · 10 min for selected material

Focus on **Worker Service template**. Connect the reading to this follow-up in an interview — How should a telemetry queue differ from an order queue?

### 🟢 Advanced and Optional Reading

[Queue-Based Load Leveling pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling) · 15 min for selected material

Focus on **Context and problem**. Use the source to evaluate this design concern in an interview — In-memory queues lose pending work on process exit.

## Quick revision

- A Channel<T> connects asynchronous producers and readers in a process.
- False, 7, 8.
- In-memory queues lose pending work on process exit.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-03-Runtime-and-Concurrency/Phase-03-Lesson-01-Dependency-injection-and-lifetimes.md) · [Next Lesson →](../Level-03-Runtime-and-Concurrency/Phase-04-Lesson-01-Diagnostics-CPU-and-retained-memory.md)
