[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-03-Runtime-and-Concurrency/Phase-01-Lesson-02-Async-await-and-continuations.md) · [Next Lesson →](../Level-03-Runtime-and-Concurrency/Phase-02-Lesson-02-Races-locks-and-bounded-parallelism.md)

# 19 · Cancellation deadlines and fan out

**Level 03 / Phase 02 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Async await and continuations |
| Time including practice | 4 hours |
| Difficulty | Intermediate to advanced |
| Interview importance | High |

## Learning objective

**Does cancelling one task stop its siblings?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

Cancellation is cooperative. A CancellationTokenSource requests termination and its token lets consumers observe that request. Task.WhenAll produces a task that completes after every input has settled. It supplies no concurrency limit.

## How it works

Create shared token → start operations → signal cancellation → participating operations observe it → await aggregate task. A fault takes precedence over cancellation in the aggregate state.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
using var source = new CancellationTokenSource();
var work = Task.WhenAll(Task.Delay(5000, source.Token), Task.CompletedTask);
source.Cancel();
try { await work; }
catch (OperationCanceledException) { Console.WriteLine(work.Status); }
```

**Expected behavior** — Normally Canceled, since the delay is cancelled and the other task succeeded. A completed task cannot be retroactively cancelled.

## Production scenario and troubleshooting

A request timeout can expire after a payment has committed. Treat an uncertain result as requiring reconciliation. Propagate the caller token and distinguish it from a local deadline using a linked source.

## Practical assignment

Add a faulted task to the group. Verify Faulted, inspect work.Exception.InnerExceptions and explain why catching just the exception from await can hide additional failures.

## Interview rehearsal and assessment

**Opening question** — Does cancelling one task stop its siblings?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — What if one task never honors cancellation?

**Sample answer** — The aggregate can remain incomplete. A bounded wait can free the caller but the underlying operation may continue. Give the operation its own timeout and observe eventual faults.

## Reading plan

### 🔴 Mandatory Reading

[Task cancellation](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/task-cancellation) · 12 min for selected material

Focus on **Opening cancellation example and task status**. Use the terminology to answer in an interview — Does cancelling one task stop its siblings?

### 🟡 Recommended Reading

[Task-based asynchronous programming](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/task-based-asynchronous-programming) · 10 min for selected material

Focus on **Task.WhenAll**. Connect the reading to this follow-up in an interview — What if one task never honors cancellation?

### 🟢 Advanced and Optional Reading

[Asynchronous programming with async and await](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/) · 15 min for selected material

Focus on **Don&#x27;t block, await instead**. Use the source to evaluate this design concern in an interview — A request timeout can expire after a payment has committed.

## Quick revision

- Cancellation is cooperative.
- Normally Canceled, since the delay is cancelled and the other task succeeded.
- A request timeout can expire after a payment has committed.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-03-Runtime-and-Concurrency/Phase-01-Lesson-02-Async-await-and-continuations.md) · [Next Lesson →](../Level-03-Runtime-and-Concurrency/Phase-02-Lesson-02-Races-locks-and-bounded-parallelism.md)
