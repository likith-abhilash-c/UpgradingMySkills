[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-03-Runtime-and-Concurrency/Phase-02-Lesson-02-Races-locks-and-bounded-parallelism.md) · [Next Lesson →](../Level-03-Runtime-and-Concurrency/Phase-03-Lesson-02-Worker-queues-and-backpressure.md)

# 21 · Dependency injection and lifetimes

**Level 03 / Phase 03 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Races locks and bounded parallelism |
| Time including practice | 4 hours |
| Difficulty | Intermediate to advanced |
| Interview importance | High |

## Learning objective

**Why can a singleton accidentally retain request state?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

Dependency inversion lets high-level code request a capability. A container constructs the graph. Transient services are created per resolution, scoped services once per scope and singletons once per root provider for a given registration.

## How it works

Register factories → create scope → resolve graph → reuse scoped instances → dispose scope. A singleton capturing a scoped object can extend its effective lifetime or fail scope validation.


## Prediction and implementation

Use dotnet new web in a fresh directory. Replace Program.cs, run dotnet run and use the listening address printed by the host. Predict the outcome before reading the explanation.

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<Stamp>();
var app = builder.Build();
app.MapGet("/", (Stamp a, Stamp b) => a.Id == b.Id);
app.Run();
sealed class Stamp { public Guid Id { get; } = Guid.NewGuid(); }
```

**Expected behavior** — A GET to / returns true. Both parameters resolve within one HTTP request. Return a.Id instead and compare two requests to observe distinct scopes.

## Production scenario and troubleshooting

A hosted singleton processing jobs must create a scope per unit of work when using scoped repositories. Avoid building a second provider during registration or manually disposing container-owned services.

## Practical assignment

Compare transient and singleton registrations using both experiments. Draw the construction graph and show which instance owns each disposable dependency.

## Interview rehearsal and assessment

**Opening question** — Why can a singleton accidentally retain request state?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — What changes when a worker handles ten jobs concurrently?

**Sample answer** — Create separate scopes for independent jobs, particularly for DbContext. Bound concurrency against connection capacity and finish all work before disposing its scope.

## Reading plan

### 🔴 Mandatory Reading

[.NET dependency injection](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/overview) · 12 min for selected material

Focus on **Constructor injection behavior**. Use the terminology to answer in an interview — Why can a singleton accidentally retain request state?

### 🟡 Recommended Reading

[Dependency injection guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines) · 10 min for selected material

Focus on **Design services for dependency injection**. Connect the reading to this follow-up in an interview — What changes when a worker handles ten jobs concurrently?

### 🟢 Advanced and Optional Reading

[Worker services in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/workers) · 15 min for selected material

Focus on **Hosted Service extensibility**. Use the source to evaluate this design concern in an interview — A hosted singleton processing jobs must create a scope per unit of work when using scoped repositories.

## Quick revision

- Dependency inversion lets high-level code request a capability.
- A GET to / returns true.
- A hosted singleton processing jobs must create a scope per unit of work when using scoped repositories.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-03-Runtime-and-Concurrency/Phase-02-Lesson-02-Races-locks-and-bounded-parallelism.md) · [Next Lesson →](../Level-03-Runtime-and-Concurrency/Phase-03-Lesson-02-Worker-queues-and-backpressure.md)
