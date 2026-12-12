[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-03-Runtime-and-Concurrency/Phase-01-Lesson-01-Managed-memory-and-resource-ownership.md) · [Next Lesson →](../Level-03-Runtime-and-Concurrency/Phase-02-Lesson-01-Cancellation-deadlines-and-fan-out.md)

# 18 · Async await and continuations

**Level 03 / Phase 01 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Managed memory and resource ownership |
| Time including practice | 4 hours |
| Difficulty | Intermediate to advanced |
| Interview importance | High |

## Learning objective

**Does awaiting network I/O occupy a dedicated thread?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

Task<T> represents eventual completion. An async method runs synchronously until it reaches an incomplete await. The compiler records state and schedules continuation work when the awaited operation finishes. Waiting on an existing asynchronous API needs no dedicated blocked worker.

## How it works

Call method → execute initial code → encounter unfinished task → return control → complete task → resume and observe result or exception. Already completed tasks can continue inline.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
var gate = new TaskCompletionSource<int>(TaskCreationOptions.RunContinuationsAsynchronously);
var pending = Double(gate.Task);
Console.WriteLine(pending.IsCompleted);
gate.SetResult(4);
Console.WriteLine(await pending);
static async Task<int> Double(Task<int> input) => 2 * await input;
```

**Expected behavior** — False then 8. The gate makes the suspension deterministic. No thread ordering assumption is required.

## Production scenario and troubleshooting

Blocking with Result under load can starve the thread pool. CPU-bound work still consumes CPU when wrapped in Task.Run. Keep request I/O asynchronous through the call chain.

## Practical assignment

Replace SetResult with SetException and catch the exception around await. Compare with Task.FromResult(4) and explain why that version can finish before the caller checks IsCompleted.

## Interview rehearsal and assessment

**Opening question** — Does awaiting network I/O occupy a dedicated thread?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Does ConfigureAwait(false) create a new thread?

**Sample answer** — It avoids requesting the captured context for that await. It does not force a switch. ASP.NET Core normally lacks a request synchronization context. Independent library code should avoid assumptions about thread identity.

## Reading plan

### 🔴 Mandatory Reading

[Asynchronous programming with async and await](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/) · 12 min for selected material

Focus on **Async/await vs ContinueWith**. Use the terminology to answer in an interview — Does awaiting network I/O occupy a dedicated thread?

### 🟡 Recommended Reading

[Task-based asynchronous programming](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/task-based-asynchronous-programming) · 10 min for selected material

Focus on **Creating task continuations**. Connect the reading to this follow-up in an interview — Does ConfigureAwait(false) create a new thread?

### 🟢 Advanced and Optional Reading

[Potential Pitfalls in Data and Task Parallelism](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/potential-pitfalls-in-data-and-task-parallelism) · 15 min for selected material

Focus on **Avoid Calls to Non-Thread-Safe Methods**. Use the source to evaluate this design concern in an interview — Blocking with Result under load can starve the thread pool.

## Quick revision

- Task<T> represents eventual completion.
- False then 8.
- Blocking with Result under load can starve the thread pool.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-03-Runtime-and-Concurrency/Phase-01-Lesson-01-Managed-memory-and-resource-ownership.md) · [Next Lesson →](../Level-03-Runtime-and-Concurrency/Phase-02-Lesson-01-Cancellation-deadlines-and-fan-out.md)
