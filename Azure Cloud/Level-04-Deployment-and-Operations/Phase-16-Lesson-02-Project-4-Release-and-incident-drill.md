[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-16-Lesson-01-Retries-timeouts-and-circuit-breakers.md) · [Next lesson →](../Level-05-Enterprise-Architecture-and-Interviews/Phase-17-Lesson-01-Landing-zones-and-Azure-Policy.md)

# 32 · Project 4 Release and incident drill

Level 04 · Phase 16 · Failure containment  
⬜ Not started · 10 hours including practice · Advanced · Interview priority **High**

**Before starting** — [Retries timeouts and circuit breakers](Phase-16-Lesson-01-Retries-timeouts-and-circuit-breakers.md)

## Engineering problem

A new revision serves 10 percent of orders. Customers see errors although the global dashboard stays green.

**Learning objective** — Select release gates and evidence for a rollback. Demonstrate your answer with the exercise below.

## How it works

A progressive rollout limits exposure while comparing a candidate with a stable control. A useful release gate combines minimum traffic, latency and error criteria. A rollback runbook names the decision maker, reversible operation, verification and communication cadence.

```mermaid
flowchart TD
    0["Build once"]
    0 --> 1["stage"]
    1 --> 2["canary"]
    2 --> 3["compare by version"]
    3 --> 4["promote or restore"]
    4 --> 5["verify"]
```

**Trace in words** — Build once → stage → canary → compare by version → promote or restore → verify

## Decision and trade-offs

A canary detects production-specific failures but small samples are noisy. A full switch is simpler but exposes everyone. Avoid simultaneous infrastructure and schema changes when diagnosing release effects.



## Practical assignment

Use 9000 stable calls with 18 failures and 1000 candidate calls with 30 failures. Stop if the candidate exceeds 1 percent after 500 requests. Write a query, plot a timeline and simulate restoring traffic. Add a runbook for a failed database migration and redact customer details.

```kusto
datatable(revision:string, calls:long, failures:long)
["stable",9000,18,"candidate",1000,30]
| extend percent=100.0*failures/calls
| extend halt=calls>=500 and percent>1.0
```

<details>
<summary>Check your result and explain any difference</summary>

Stable is 0.2 percent and candidate 3 percent. Aggregate is 0.48 percent. Stop the rollout, route to compatible code and verify fresh windows. Submit the gate, incident timeline, recovery evidence and prevention task with an owner.

</details>

## Interview practice

### 30 seconds · Why inspect the candidate separately?

Most traffic still goes to the old version. A severe regression can disappear in aggregate metrics. I compare like-for-like requests and require enough candidate traffic to judge the signal.

### Two minutes · What if errors remain after routing back?

Confirm version traffic and drain in-flight work. Check shared configuration, database changes and downstream saturation. Preserve timestamps and distinguish measured observations from hypotheses in the incident report.

**Expand the answer.** A canary detects production-specific failures but small samples are noisy. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — Most traffic still goes to the old version.
- **Minutes 2–3** — Walk from **Build once** to **verify**. Pause at **compare by version** and describe the effect of its failure or omission.
- **Minute 4** — Stable is 0.2 percent and candidate 3 percent.
- **Minute 5** — Preserve timestamps and distinguish measured observations from hypotheses in the incident report. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Architecture strategies for safe deployment practices](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/safe-deployments) · 15 min for selected material

Focus on **Ensure safety and consistency of deployments**. Interview goal — Select release gates and evidence for a rollback.

### 🟡 Recommended reading

[Introduction to Application Insights - OpenTelemetry observability](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview) · 12 min for selected material

Focus on **Application Insights Experiences**. Interview goal — Connect a failed request to a downstream operation.

### 🟢 Advanced and optional reading

[Architecture strategies for defining reliability targets](https://learn.microsoft.com/en-us/azure/well-architected/reliability/metrics) · 20 min for selected material

Focus on **Set availability objectives**. Interview goal — Define the denominator and window for a customer target.

## Revision and evidence

**Recall without notes** — Why inspect the candidate separately? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-16-Lesson-01-Retries-timeouts-and-circuit-breakers.md) · [Next lesson →](../Level-05-Enterprise-Architecture-and-Interviews/Phase-17-Lesson-01-Landing-zones-and-Azure-Policy.md)
