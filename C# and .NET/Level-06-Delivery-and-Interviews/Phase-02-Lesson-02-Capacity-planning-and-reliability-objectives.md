[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-06-Delivery-and-Interviews/Phase-02-Lesson-01-CI-delivery-and-safe-migrations.md) · [Next Lesson →](../Level-06-Delivery-and-Interviews/Phase-03-Lesson-01-Coding-round-algorithms-and-tradeoffs.md)

# 44 · Capacity planning and reliability objectives

**Level 06 / Phase 02 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | CI delivery and safe migrations |
| Time including practice | 5 hours |
| Difficulty | Advanced and applied |
| Interview importance | High |

## Learning objective

**How many requests can the design sustain?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

An indicator measures observed service behavior. An objective defines a target over a window. An error budget is the permitted bad fraction. Little’s law relates average in-flight work to throughput times average time in a stable system.

## How it works

Define eligible requests → classify good responses → measure fraction → calculate budget → estimate average concurrency → load test to locate saturation. Use a separate objective for asynchronous completion.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
double rate = 200, meanSeconds = .15;
decimal goodTarget = .999m;
Console.WriteLine(rate * meanSeconds);
Console.WriteLine(1000000m * (1m - goodTarget));
```

**Expected behavior** — 30 average requests in flight and 1000 allowed bad events per million eligible requests. The concurrency estimate uses a mean. Substituting p99 does not produce a valid average.

## Production scenario and troubleshooting

A fast 202 can conceal an hour-long backlog. Define completion latency separately. If arrivals exceed processing by 20 per second for five minutes, the queue gains 6000 items. Scaling consumers may simply move saturation to SQL.

## Practical assignment

Design a ramp test from 50 to 300 requests per second using synthetic input. Define stop conditions for queue age and errors. Compute drain time for 6000 items at a net drain of 40 per second and verify 150 seconds.

## Interview rehearsal and assessment

**Opening question** — How many requests can the design sustain?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — How do you set an availability target?

**Sample answer** — Start with customer harm and dependency constraints. Define eligible operations and exclusions in advance. A target above a mandatory dependency may require fallbacks, redundancy or a changed service promise.

## Reading plan

### 🔴 Mandatory Reading

[Architecture strategies for defining reliability targets](https://learn.microsoft.com/en-us/azure/well-architected/reliability/metrics) · 12 min for selected material

Focus on **Set availability objectives**. Use the terminology to answer in an interview — How many requests can the design sustain?

### 🟡 Recommended Reading

[Queue-Based Load Leveling pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling) · 10 min for selected material

Focus on **Workload design**. Connect the reading to this follow-up in an interview — How do you set an availability target?

### 🟢 Advanced and Optional Reading

[Creating metrics](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/metrics-instrumentation) · 15 min for selected material

Focus on **Test custom metrics**. Use the source to evaluate this design concern in an interview — A fast 202 can conceal an hour-long backlog.

## Quick revision

- An indicator measures observed service behavior.
- 30 average requests in flight and 1000 allowed bad events per million eligible requests.
- A fast 202 can conceal an hour-long backlog.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-06-Delivery-and-Interviews/Phase-02-Lesson-01-CI-delivery-and-safe-migrations.md) · [Next Lesson →](../Level-06-Delivery-and-Interviews/Phase-03-Lesson-01-Coding-round-algorithms-and-tradeoffs.md)
