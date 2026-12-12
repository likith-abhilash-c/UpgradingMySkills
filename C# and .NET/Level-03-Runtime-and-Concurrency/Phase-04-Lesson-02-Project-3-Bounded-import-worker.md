[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-03-Runtime-and-Concurrency/Phase-04-Lesson-01-Diagnostics-CPU-and-retained-memory.md) · [Next Lesson →](../Level-04-Web-APIs-and-Data/Phase-01-Lesson-01-HTTP-routing-and-middleware.md)

# 24 · Project 3 Bounded import worker

**Level 03 / Phase 04 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Diagnostics CPU and retained memory |
| Time including practice | 12 hours |
| Difficulty | Intermediate to advanced |
| Interview importance | Portfolio and design round |

## Learning objective

**How do you guarantee a finite import terminates?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

Import a finite batch of synthetic order IDs with limited parallelism. Distinguish accepted, processed and rejected counts. Assign one component responsibility for completing the stream so readers can finish.

## How it works

Producer → bounded queue → two independent consumers → thread-safe result collection → join → reconcile. Start readers before filling a bounded queue to avoid circular waiting.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
using System.Threading.Channels;
var q = Channel.CreateBounded<int>(4);
int done = 0;
async Task Read() { await foreach (var id in q.Reader.ReadAllAsync())
    if (id > 0) Interlocked.Increment(ref done); }
var readers = Task.WhenAll(Read(), Read());
for (int i = 0; i <= 100; i++) await q.Writer.WriteAsync(i);
q.Writer.Complete();
await readers;
Console.WriteLine(done);
```

**Expected behavior** — 100 valid items from 101 inputs. Reader distribution is unspecified. The aggregate count alone cannot reveal a duplicate paired with a missing ID.

## Production scenario and troubleshooting

If readers fail while the producer waits, the pipeline can hang. Cancel peer operations on failure, propagate the error and complete the writer in finally. Decide explicitly whether shutdown drains or abandons queued work.

## Practical assignment

Ship a worker with configurable capacity and structured logs. Verify each ID 1–100 appears once, zero is rejected, a reader fault ends the run within a test deadline and memory stays bounded as inputs increase.

## Interview rehearsal and assessment

**Opening question** — How do you guarantee a finite import terminates?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — How do you preserve order with two consumers?

**Sample answer** — Completion order can differ from read order. Partition by business key and serialize within each partition, or sequence results explicitly with bounded buffering for missing positions.

## Reading plan

### 🔴 Mandatory Reading

[System.Threading.Channels library](https://learn.microsoft.com/en-us/dotnet/core/extensions/channels) · 12 min for selected material

Focus on **Bounded channels**. Use the terminology to answer in an interview — How do you guarantee a finite import terminates?

### 🟡 Recommended Reading

[Worker services in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/workers) · 10 min for selected material

Focus on **Worker Service template**. Connect the reading to this follow-up in an interview — How do you preserve order with two consumers?

### 🟢 Advanced and Optional Reading

[Logging in C# and .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/logging/overview) · 15 min for selected material

Focus on **Create logs in Main**. Use the source to evaluate this design concern in an interview — If readers fail while the producer waits, the pipeline can hang.

## Quick revision

- Import a finite batch of synthetic order IDs with limited parallelism.
- 100 valid items from 101 inputs.
- If readers fail while the producer waits, the pipeline can hang.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-03-Runtime-and-Concurrency/Phase-04-Lesson-01-Diagnostics-CPU-and-retained-memory.md) · [Next Lesson →](../Level-04-Web-APIs-and-Data/Phase-01-Lesson-01-HTTP-routing-and-middleware.md)
