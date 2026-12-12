[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-06-Delivery-and-Interviews/Phase-03-Lesson-01-Coding-round-algorithms-and-tradeoffs.md) · [Next Lesson →](../Level-06-Delivery-and-Interviews/Phase-04-Lesson-01-System-design-and-experience-interview.md)

# 46 · Production incident interview

**Level 06 / Phase 03 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Coding round algorithms and tradeoffs |
| Time including practice | 5 hours |
| Difficulty | Advanced and applied |
| Interview importance | High |

## Learning objective

**What would you do first if checkout latency tripled?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

Triage separates immediate impact reduction from causal investigation. Define the affected population, onset and last known good state. Form competing hypotheses with different observable predictions. Preserve evidence before changing the system when safe.

## How it works

Compare release cohorts → inspect error rate and saturation → trace slow requests → mitigate the smallest affected component → verify recovery → write corrective actions. A rollback is appropriate only when data formats remain compatible.


## Prediction and implementation

Read the diagram or sample observations from left to right. Predict the outcome before reading the explanation.

```text
Synthetic five-minute windows
Version   RPS    p99     SQL calls/request   CPU
A         100    210ms   2                   42%
B         100    890ms   32                  44%
```

**Expected behavior** — Version B issues 30 additional SQL calls per request, about 3000 extra calls per second for its cohort. N+1 loading is plausible. Query fingerprints and trace spans can distinguish it from retries.

## Production scenario and troubleshooting

Restarting the database destroys useful evidence and affects healthy clients. Compare traffic mix and query shapes. Reduce exposure to B, verify tail latency and check that queues drain before declaring recovery.

## Practical assignment

Give a 60-second stakeholder update with impact, mitigation, uncertainty and next update time. Write a blameless timeline and a test limiting SQL commands per checkout. Name evidence that would disprove N+1.

## Interview rehearsal and assessment

**Opening question** — What would you do first if checkout latency tripled?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — How do you respond when rollback does not help?

**Sample answer** — Re-evaluate the timeline, common dependencies and traffic mix. Check whether existing work is still draining. Communicate current evidence and the next discriminating test without assigning blame.

## Reading plan

### 🔴 Mandatory Reading

[.NET observability with OpenTelemetry](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/observability-with-otel) · 12 min for selected material

Focus on **What is observability?**. Use the terminology to answer in an interview — What would you do first if checkout latency tripled?

### 🟡 Recommended Reading

[Efficient Querying](https://learn.microsoft.com/en-us/ef/core/performance/efficient-querying) · 10 min for selected material

Focus on **Project only properties you need**. Connect the reading to this follow-up in an interview — How do you respond when rollback does not help?

### 🟢 Advanced and Optional Reading

[Architecture strategies for safe deployment practices](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/safe-deployments) · 15 min for selected material

Focus on **Adopt a progressive exposure model**. Use the source to evaluate this design concern in an interview — Restarting the database destroys useful evidence and affects healthy clients.

## Quick revision

- Triage separates immediate impact reduction from causal investigation.
- Version B issues 30 additional SQL calls per request, about 3000 extra calls per second for its cohort.
- Restarting the database destroys useful evidence and affects healthy clients.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-06-Delivery-and-Interviews/Phase-03-Lesson-01-Coding-round-algorithms-and-tradeoffs.md) · [Next Lesson →](../Level-06-Delivery-and-Interviews/Phase-04-Lesson-01-System-design-and-experience-interview.md)
