[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-02-Object-Design-and-Testing/Phase-04-Lesson-02-Project-2-Pricing-library.md) · [Next Lesson →](../Level-03-Runtime-and-Concurrency/Phase-01-Lesson-02-Async-await-and-continuations.md)

# 17 · Managed memory and resource ownership

**Level 03 / Phase 01 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Project 2 Pricing library |
| Time including practice | 4 hours |
| Difficulty | Intermediate to advanced |
| Interview importance | High |

## Learning objective

**Why might a disposed object still occupy memory?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

The garbage collector reclaims unreachable managed objects. Roots include live references in executing code and static fields. IDisposable expresses a cleanup contract for resources such as handles. These lifetimes can end at different times.

## How it works

Allocate object → acquire resource → leave using scope → Dispose runs even on exceptional exit → a later collection may reclaim unreachable storage. Surviving objects can move into older generations.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
var stream = new MemoryStream();
using (stream) { stream.WriteByte(65); }
Console.WriteLine(stream.CanWrite);
Console.WriteLine(stream.ToArray().Length);
```

**Expected behavior** — False then 1. MemoryStream explicitly allows ToArray after closing. Other streams can reject operations after disposal.

## Production scenario and troubleshooting

A static cache can retain disposed objects indefinitely. Trace references from roots to surviving instances. Repeated forced GC adds pauses and cannot free reachable entries. Use await using for asynchronous cleanup.

## Practical assignment

Throw inside a using block and inspect CanWrite in a catch. Add retained buffers to a bounded test list and compare live references before and after Clear. Explain why process memory may stay high.

## Interview rehearsal and assessment

**Opening question** — Why might a disposed object still occupy memory?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Is a finalizer a substitute for Dispose?

**Sample answer** — Its timing is unpredictable and finalization adds work. Prefer SafeHandle for native handles and deterministic cleanup for owned resources. Span<T> offers a temporary view over contiguous data, while Memory<T> can span an asynchronous boundary with explicit ownership.

## Reading plan

### 🔴 Mandatory Reading

[Fundamentals of garbage collection](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals) · 12 min for selected material

Focus on **Fundamentals of memory**. Use the terminology to answer in an interview — Why might a disposed object still occupy memory?

### 🟡 Recommended Reading

[Using objects that implement IDisposable](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/using-objects) · 10 min for selected material

Focus on **Try/finally block**. Connect the reading to this follow-up in an interview — Is a finalizer a substitute for Dispose?

### 🟢 Advanced and Optional Reading

[Debug a memory leak in .NET](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/debug-memory-leak) · 15 min for selected material

Focus on **Examine managed memory usage**. Use the source to evaluate this design concern in an interview — A static cache can retain disposed objects indefinitely.

## Quick revision

- The garbage collector reclaims unreachable managed objects.
- False then 1.
- A static cache can retain disposed objects indefinitely.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-02-Object-Design-and-Testing/Phase-04-Lesson-02-Project-2-Pricing-library.md) · [Next Lesson →](../Level-03-Runtime-and-Concurrency/Phase-01-Lesson-02-Async-await-and-continuations.md)
