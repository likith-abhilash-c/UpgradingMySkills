[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-14-Lesson-02-Federated-CI-and-safe-releases.md) · [Next lesson →](Phase-15-Lesson-02-Reliability-targets-and-load-testing.md)

# 29 · Azure Monitor tracing and KQL

Level 04 · Phase 15 · Observability and reliability  
⬜ Not started · 4 hours including practice · Advanced · Interview priority **Essential**

**Before starting** — [Federated CI and safe releases](Phase-14-Lesson-02-Federated-CI-and-safe-releases.md)

## Engineering problem

One checkout takes eight seconds while aggregate CPU looks normal. How do you locate the delay?

**Learning objective** — Connect a failed request to a downstream operation. Demonstrate your answer with the exercise below.

## How it works

Metrics summarize numerical time series. Logs store queryable records. A trace connects spans belonging to one operation. Application Insights can ingest OpenTelemetry signals. A request span can contain multiple overlapping dependency spans, so summing durations can overstate elapsed time.

```mermaid
flowchart TD
    0["Incoming trace context"]
    0 --> 1["request span"]
    1 --> 2["dependency spans"]
    2 --> 3["workspace"]
    3 --> 4["query"]
```

**Trace in words** — Incoming trace context → request span → dependency spans → workspace → query

## Decision and trade-offs

A percentile describes a distribution. A trace explains an example. Sampling reduces ingestion but may obscure rare cases. Use low-cardinality dimensions for metrics and keep request identifiers in access-controlled traces.



## Practical assignment

Run the synthetic KQL in a Log Analytics query editor or calculate manually. Then adapt it to workspace AppRequests using TimeGenerated, DurationMs and Success. Compare the slowest operation to its AppDependencies by OperationId. Check table names for your query scope.

```kusto
datatable(ms:long, ok:bool)[100,true, 200,true, 8000,false]
| summarize calls=count(), failed=countif(ok == false), slowest=max(ms)
```

<details>
<summary>Check your result and explain any difference</summary>

The synthetic set has three calls, one failure and a maximum of 8000 ms. If two parallel dependencies take six seconds each, a request can still finish in eight seconds. Draw the critical path from timestamps.

</details>

## Interview practice

### 30 seconds · When would you use traces over metrics?

Metrics show the scale and timing of a problem. A trace follows a representative request across boundaries and helps locate time spent waiting. I compare several traces before generalizing.

### Two minutes · Why would expected telemetry be missing?

Check time range, workspace, ingestion delay, sampling and context propagation across queues. Inspect collection settings before increasing volume. Remove personal data and credentials from telemetry at source.

**Expand the answer.** A percentile describes a distribution. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — Metrics show the scale and timing of a problem.
- **Minutes 2–3** — Walk from **Incoming trace context** to **query**. Pause at **dependency spans** and describe the effect of its failure or omission.
- **Minute 4** — The synthetic set has three calls, one failure and a maximum of 8000 ms.
- **Minute 5** — Remove personal data and credentials from telemetry at source. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Introduction to Application Insights - OpenTelemetry observability](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview) · 15 min for selected material

Focus on **Application Insights Experiences**. Interview goal — Connect a failed request to a downstream operation.

### 🟡 Recommended reading

[Get started with log queries in Azure Monitor Logs](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/get-started-queries) · 12 min for selected material

Focus on **Structure a query**. Interview goal — Build a filtered and grouped investigation query.

### 🟢 Advanced and optional reading

[Azure Monitor overview](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/overview) · 20 min for selected material

Focus on **Monitor your applications**. Interview goal — Choose signals for platform and application diagnosis.

## Revision and evidence

**Recall without notes** — When would you use traces over metrics? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-14-Lesson-02-Federated-CI-and-safe-releases.md) · [Next lesson →](Phase-15-Lesson-02-Reliability-targets-and-load-testing.md)
