# 53 · System design and scale interview

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-03-Lesson-01-Git-debugging-interview-lab.md) · [Next Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-03-Lesson-03-Portfolio-defense-and-behavioral-interview.md)

**Level 06 · Phase 03 · Interview and portfolio defense**  
⬜ Not Started · 120 minutes · Advanced · Interview importance **Very high**

**Prerequisites** — Complete [52 · Git debugging interview lab](Phase-03-Lesson-01-Git-debugging-interview-lab.md).

## Learning objective

Be ready to answer **When would you keep the synchronous design?** Demonstrate your reasoning in the context of *Release Ledger, a service for tracing tested artifacts*.

## How it works

Start with throughput, trust boundaries, consistency and recovery requirements. A queue absorbs bursts but adds lag and replay operations. A shared transactional database can replace a local single-writer design as concurrency grows. Keep repository authorization in the read path and partition by measured load.

```text
many installations → verified ingress → durable queue → worker pool → database → authorized query API
```

## Worked example

```text
Peak arrival 100 events/s for 120 s
Worker pool handles 70 events/s, normal arrival 40/s
Backlog growth 30/s × 120 s = 3600 events
Drain time 3600 / (70 - 40) = 120 s
```

### Hands-on assignment

Draw a ten-minute design for 500 repositories. Explain how to handle duplicates, a noisy tenant and temporary API limits. Calculate the impact of halving worker capacity after the peak. Define alarms for oldest event, errors and reconciliation gaps. Defend one simpler alternative.

### Troubleshooting

With 35 events/s capacity and 40/s incoming, backlog grows by five per second. More retries worsen load. Bound retries, isolate affected tenants and protect downstream quotas before scaling workers.

## Interview practice

**30 seconds · When would you keep the synchronous design?**

When peak writes fit measured capacity, caller timeouts allow durable commit and retry ownership is clear. I introduce a queue when burst absorption or downstream isolation justifies its lag and operational cost.

**Two minutes · The interviewer halves the latency budget and forbids a new database. What do you investigate?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Break time into ingress, queue wait, SQL and response. Inspect query plans and lock duration. Batch safe work or add an index only where measurements justify it. Explain which durability or freshness requirements prevent further shortcuts.

</details>

**Five minutes · Design follow-up**

Defend a real decision from your lab under a changed reliability or cost constraint. Explain which parts you tested and which require more evidence.

Draw the flow above in the context of *Release Ledger, a service for tracing tested artifacts*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Best practices for creating a GitHub App](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/best-practices-for-creating-a-github-app) · 10 min
  - Focus on Select the minimum permissions required and Stay under the rate limit. Use the documented behavior to answer “When would you keep the synchronous design?”
- **🟡 Recommended reading** · [Rate limits for the REST API](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api) · 8 min
  - Focus on About primary rate limits and About secondary rate limits. Identify the assumption in this case that the reference helps test — The interviewer halves the latency budget and forbids a new database. What do you investigate?
- **🟢 Advanced and optional reading** · [Actions Runner Controller](https://docs.github.com/en/actions/concepts/runners/actions-runner-controller) · 12 min
  - Focus on About Actions Runner Controller and Actions Runner Controller components. Find one limit or prerequisite relevant to System design and scale interview and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — When peak writes fit measured capacity, caller timeouts allow durable commit and retry ownership is clear.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-03-Lesson-01-Git-debugging-interview-lab.md) · [Next Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-03-Lesson-03-Portfolio-defense-and-behavioral-interview.md)
