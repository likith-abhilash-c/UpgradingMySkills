[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-05-Enterprise-Architecture/Phase-01-Lesson-02-Domain-models-aggregates-and-CQRS.md) · [Next Lesson →](../Level-05-Enterprise-Architecture/Phase-02-Lesson-02-Caching-and-overload-control.md)

# 35 · HTTP clients timeouts and retries

**Level 05 / Phase 02 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Domain models aggregates and CQRS |
| Time including practice | 5 hours |
| Difficulty | Advanced |
| Interview importance | High |

## Learning objective

**When does a retry make an outage worse?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

HttpClient uses handlers that pool connections. Reuse clients with appropriate connection lifetime or use factory-managed handlers. A retry repeats an operation. A circuit breaker temporarily rejects calls after failures. A deadline bounds the caller’s wait.

## How it works

Allocate total budget → attempt → classify failure → apply bounded jittered delay if safe → retry within remaining budget. An open circuit fails fast and a half-open probe tests recovery.


## Prediction and implementation

Integration fragment. Supply the surrounding application services, model and imports described here. Predict the outcome before reading the explanation.

```csharp
// Requires Microsoft.Extensions.Http.Resilience
builder.Services.AddHttpClient("catalog", client =>
    client.BaseAddress = new Uri("https://catalog.example/"))
    .AddStandardResilienceHandler(options =>
        options.Retry.DisableForUnsafeHttpMethods());
```

**Expected behavior** — A named client uses a resilience pipeline. Unsafe methods are excluded from automatic retry here. The example hostname is reserved. Use a local stub for experiments.

## Production scenario and troubleshooting

Three layers with three attempts each can generate 27 downstream calls. Retry at one deliberate layer. Honor throttling signals and verify business idempotency even when a method appears safe.

## Practical assignment

Stub a 503 followed by success for GET. Compare with POST under the same fault. Record outgoing attempts and elapsed time. Explain what to do when a payment response disappears after commit.

## Interview rehearsal and assessment

**Opening question** — When does a retry make an outage worse?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Should a circuit breaker replace a timeout?

**Sample answer** — They answer different questions. A timeout bounds a single wait. A breaker suppresses further attempts during a pattern of failure. The first few failing calls still need time limits.

## Reading plan

### 🔴 Mandatory Reading

[Build resilient HTTP apps: Key development patterns](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience) · 12 min for selected material

Focus on **Add resilience to an HTTP client**. Use the terminology to answer in an interview — When does a retry make an outage worse?

### 🟡 Recommended Reading

[Guidelines for using HttpClient](https://learn.microsoft.com/en-us/dotnet/fundamentals/networking/http/httpclient-guidelines) · 10 min for selected material

Focus on **Resilience with static clients**. Connect the reading to this follow-up in an interview — Should a circuit breaker replace a timeout?

### 🟢 Advanced and Optional Reading

[Circuit Breaker pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker) · 15 min for selected material

Focus on **Flow C: Half-Open state**. Use the source to evaluate this design concern in an interview — Three layers with three attempts each can generate 27 downstream calls.

## Quick revision

- HttpClient uses handlers that pool connections.
- A named client uses a resilience pipeline.
- Three layers with three attempts each can generate 27 downstream calls.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-05-Enterprise-Architecture/Phase-01-Lesson-02-Domain-models-aggregates-and-CQRS.md) · [Next Lesson →](../Level-05-Enterprise-Architecture/Phase-02-Lesson-02-Caching-and-overload-control.md)
