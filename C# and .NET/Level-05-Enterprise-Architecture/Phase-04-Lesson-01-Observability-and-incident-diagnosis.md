[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-05-Enterprise-Architecture/Phase-03-Lesson-02-Sagas-and-compensation.md) · [Next Lesson →](../Level-05-Enterprise-Architecture/Phase-04-Lesson-02-Project-5-Reliable-fulfilment.md)

# 39 · Observability and incident diagnosis

**Level 05 / Phase 04 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Sagas and compensation |
| Time including practice | 5 hours |
| Difficulty | Advanced |
| Interview importance | High |

## Learning objective

**How do you find the source of rising p99 latency?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

Logs describe discrete events. Metrics aggregate measurements. Traces connect spans along a request path. The 99th percentile is the value at or below which approximately 99 percent of observations fall. High-cardinality tags can overwhelm a metrics backend.

## How it works

Start request span → propagate trace context → time dependencies → record histogram → compare percentiles, traffic and errors → inspect representative traces. Correlation narrows a hypothesis without proving causation.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
using System.Diagnostics.Metrics;
using var meter = new Meter("Dispatch");
var duration = meter.CreateHistogram<double>("order.duration", "ms");
duration.Record(42, new KeyValuePair<string,object?>("outcome","ok"));
```

**Expected behavior** — No console output. The instrument records a measurement for listeners. Configure an OpenTelemetry meter subscription and exporter to collect it. A single observation cannot describe the tail.

## Production scenario and troubleshooting

An average hides a small slow cohort. Compare dependency spans against connection pool and queue pressure. Avoid customer IDs as metric dimensions and redact sensitive log fields. Use trace IDs for individual investigations.

## Practical assignment

Create a test route with one slow request in twenty. Capture p50 and p99 under a repeatable load. Correlate a slow trace with a dependency, change the delay and compare again.

## Interview rehearsal and assessment

**Opening question** — How do you find the source of rising p99 latency?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Can we average per-host p99 values?

**Sample answer** — Percentiles are nonlinear. Aggregate compatible histogram buckets across hosts and compute the percentile from the combined distribution. Inspect individual hosts separately for skew.

## Reading plan

### 🔴 Mandatory Reading

[.NET observability with OpenTelemetry](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/observability-with-otel) · 12 min for selected material

Focus on **What is observability?**. Use the terminology to answer in an interview — How do you find the source of rising p99 latency?

### 🟡 Recommended Reading

[Creating metrics](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/metrics-instrumentation) · 10 min for selected material

Focus on **Test without dependency injection**. Connect the reading to this follow-up in an interview — Can we average per-host p99 values?

### 🟢 Advanced and Optional Reading

[Logging in C# and .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/logging/overview) · 15 min for selected material

Focus on **Create logs in Main**. Use the source to evaluate this design concern in an interview — An average hides a small slow cohort.

## Quick revision

- Logs describe discrete events.
- No console output.
- An average hides a small slow cohort.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-05-Enterprise-Architecture/Phase-03-Lesson-02-Sagas-and-compensation.md) · [Next Lesson →](../Level-05-Enterprise-Architecture/Phase-04-Lesson-02-Project-5-Reliable-fulfilment.md)
