[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-15-Lesson-01-Azure-Monitor-tracing-and-KQL.md) · [Next lesson →](Phase-16-Lesson-01-Retries-timeouts-and-circuit-breakers.md)

# 30 · Reliability targets and load testing

Level 04 · Phase 15 · Observability and reliability  
⬜ Not started · 4 hours including practice · Advanced · Interview priority **High**

**Before starting** — [Azure Monitor tracing and KQL](Phase-15-Lesson-01-Azure-Monitor-tracing-and-KQL.md)

## Engineering problem

Can a service meet a 99.9 percent success target and still feel unusable?

**Learning objective** — Define the denominator and window for a customer target. Demonstrate your answer with the exercise below.

## How it works

A service level indicator is a measured ratio or distribution. An objective sets its target and window. A contractual agreement defines external commitments and remedies. An error budget is the allowed amount of poor service under a chosen indicator. Define eligible requests and exclusions before counting.

```mermaid
flowchart TD
    0["Eligible traffic"]
    0 --> 1["good event predicate"]
    1 --> 2["window aggregation"]
    2 --> 3["budget remaining"]
    3 --> 4["release decision"]
```

**Trace in words** — Eligible traffic → good event predicate → window aggregation → budget remaining → release decision

## Decision and trade-offs

A success-only measure misses slow responses. A combined measure can require both correct status and completion within 500 ms. Request budgets and time budgets differ when traffic is uneven.



## Practical assignment

For 200000 eligible requests, mark 120 failed and 100 slow with 30 overlapping. Calculate a 99.9 percent combined budget. Plan baseline, gradual ramp, spike and sustained tests in a lab with synthetic data and a stop threshold.

```python
eligible = 200000
bad = 120 + 100 - 30
print(1 - bad/eligible, eligible//1000 - bad)
```

<details>
<summary>Check your result and explain any difference</summary>

There are 190 distinct bad events and 200 allowed. Ten remain. Success alone would hide 70 additional misses. Report throughput, high percentiles, error rate and saturation over the same window.

</details>

## Interview practice

### 30 seconds · What is an error budget for?

It turns a reliability goal into a finite allowance of bad events. I use the remaining allowance and recent burn rate to guide rollout risk. The definition of a good event has to reflect the customer experience.

### Two minutes · Would you release a risky feature today?

With 95 percent consumed, compare remaining time and current burn. Delay nonessential risk or use a tightly controlled rollout with automatic stop conditions. Keep test traffic within authorized capacity.

**Expand the answer.** A success-only measure misses slow responses. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — It turns a reliability goal into a finite allowance of bad events.
- **Minutes 2–3** — Walk from **Eligible traffic** to **release decision**. Pause at **window aggregation** and describe the effect of its failure or omission.
- **Minute 4** — There are 190 distinct bad events and 200 allowed.
- **Minute 5** — Keep test traffic within authorized capacity. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Architecture strategies for defining reliability targets](https://learn.microsoft.com/en-us/azure/well-architected/reliability/metrics) · 15 min for selected material

Focus on **Set availability objectives**. Interview goal — Define the denominator and window for a customer target.

### 🟡 Recommended reading

[Architecture strategies for performance testing](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/performance-test) · 12 min for selected material

Focus on **Set measurable goals for your performance tests**. Interview goal — Select representative workloads and stop conditions.

### 🟢 Advanced and optional reading

[Architecture strategies for safe deployment practices](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/safe-deployments) · 20 min for selected material

Focus on **Ensure safety and consistency of deployments**. Interview goal — Select release gates and evidence for a rollback.

## Revision and evidence

**Recall without notes** — What is an error budget for? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-15-Lesson-01-Azure-Monitor-tracing-and-KQL.md) · [Next lesson →](Phase-16-Lesson-01-Retries-timeouts-and-circuit-breakers.md)
