[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-03-Runtime-and-Concurrency/Phase-03-Lesson-02-Worker-queues-and-backpressure.md) · [Next Lesson →](../Level-03-Runtime-and-Concurrency/Phase-04-Lesson-02-Project-3-Bounded-import-worker.md)

# 23 · Diagnostics CPU and retained memory

**Level 03 / Phase 04 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Worker queues and backpressure |
| Time including practice | 4 hours |
| Difficulty | Intermediate to advanced |
| Interview importance | High |

## Learning objective

**How do you separate a leak from a high allocation rate?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

Allocation rate measures newly allocated bytes over time. Live heap size reflects surviving objects at observation points. CPU profiles attribute execution samples to stacks. A rising working set alone cannot establish retention.

## How it works

Collect a baseline → apply repeatable traffic → compare CPU, GC and heap behavior → inspect hot stacks or retaining roots → change one cause → repeat under equal load.


## Prediction and implementation

Use PowerShell in a practice directory. Predict the outcome before reading the explanation.

```powershell
dotnet tool install --global dotnet-counters
dotnet-counters ps
# Replace 1234 with your own lab process ID
dotnet-counters monitor --process-id 1234 --counters System.Runtime
```

**Expected behavior** — A live process produces runtime measurements. Compare the direction of memory after collections across several equivalent load cycles. If the command already exists, skip installation.

## Production scenario and troubleshooting

A growing queue may explain both high memory and latency. Check throughput and backlog before changing GC settings. Dumps can contain credentials and personal data. Use synthetic traffic and protect captures.

## Practical assignment

Run a lab loop retaining a fixed number of byte arrays, then a capped version. Report the input rate, observed trend and evidence that would falsify your diagnosis. Stop before memory pressure affects other apps.

## Interview rehearsal and assessment

**Opening question** — How do you separate a leak from a high allocation rate?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — How would you distinguish high CPU from thread starvation?

**Sample answer** — Compare CPU saturation, thread-pool queue length, completed work rate and stacks. Blocking waits with spare CPU point toward starvation. Sustained hot compute frames suggest CPU work.

## Reading plan

### 🔴 Mandatory Reading

[Investigate performance counters (dotnet-counters)](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-counters) · 12 min for selected material

Focus on **dotnet-counters collect**. Use the terminology to answer in an interview — How do you separate a leak from a high allocation rate?

### 🟡 Recommended Reading

[Debug high CPU usage in .NET Core](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/debug-highcpu) · 10 min for selected material

Focus on **Analyzing High CPU Data with Visual Studio**. Connect the reading to this follow-up in an interview — How would you distinguish high CPU from thread starvation?

### 🟢 Advanced and Optional Reading

[Debug ThreadPool starvation](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/debug-threadpool-starvation) · 15 min for selected material

Focus on **Detect ThreadPool starvation**. Use the source to evaluate this design concern in an interview — A growing queue may explain both high memory and latency.

## Quick revision

- Allocation rate measures newly allocated bytes over time.
- A live process produces runtime measurements.
- A growing queue may explain both high memory and latency.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-03-Runtime-and-Concurrency/Phase-03-Lesson-02-Worker-queues-and-backpressure.md) · [Next Lesson →](../Level-03-Runtime-and-Concurrency/Phase-04-Lesson-02-Project-3-Bounded-import-worker.md)
