# 41 · Runner isolation and capacity

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-02-Lesson-01-Large-repositories-and-recovery.md) · [Next Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-02-Lesson-03-REST-pagination-and-GitHub-Apps.md)

**Level 05 · Phase 02 · Scale and integration**  
⬜ Not Started · 100 minutes · Advanced · Interview importance **Very high**

**Prerequisites** — Complete [40 · Large repositories and recovery](Phase-02-Lesson-01-Large-repositories-and-recovery.md).

## Learning objective

Be ready to answer **Are 48 workers a latency guarantee?** Demonstrate your reasoning in the context of *A platform design for twenty engineering teams*.

## How it works

A self-hosted runner executes job-controlled code on infrastructure the organization manages. Groups limit eligible repositories. Labels select capabilities. Ephemeral workers reduce retained state. Actions Runner Controller can orchestrate runner scale sets on Kubernetes, adding a cluster operations burden.

```text
scheduler → permitted group → ephemeral worker → scoped network → teardown
```

## Worked example

```text
Arrivals 12 jobs per minute × mean 3 minutes = 36 busy workers on average
At a target of 75 percent utilization, start testing 48 workers.
Separate public checks, internal builds and release jobs.
```

### Hands-on assignment

Build a capacity sheet with 2x peak traffic, a concurrency budget and a queue-time objective. Compare hosted runners with a private pool for internal-only integration tests. Exercise a stuck worker scenario and specify log export before teardown.

### Troubleshooting

Rising queue time with idle workers suggests group access, label mismatch or limits. If busy, inspect duration and arrival rates. Never route arbitrary fork builds to a privileged persistent worker to clear the queue.

## Interview practice

**30 seconds · Are 48 workers a latency guarantee?**

No. The calculation assumes steady averages. Tail duration, bursts, startup time and service limits affect waiting. Load-test arrival patterns and watch p95 queue time before committing capacity.

**Two minutes · Average load is fine but releases wait behind slow tests. What would you change?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Measure waiting by job class and identify which labels compete. Reserve a small protected pool for trusted releases, cap low-priority concurrency and test peak arrivals. Track the cost of idle capacity against the release objective.

</details>

**Five minutes · Design follow-up**

Size the platform for larger repositories and peak build demand. Which bottleneck would you measure first and why?

Draw the flow above in the context of *A platform design for twenty engineering teams*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Self-hosted runners](https://docs.github.com/en/actions/concepts/runners/self-hosted-runners) · 10 min
  - Focus on Self-hosted runners. Use the documented behavior to answer “Are 48 workers a latency guarantee?”
- **🟡 Recommended reading** · [Runner groups](https://docs.github.com/en/actions/concepts/runners/runner-groups) · 8 min
  - Focus on About runner groups. Identify the assumption in this case that the reference helps test — Average load is fine but releases wait behind slow tests. What would you change?
- **🟢 Advanced and optional reading** · [Actions Runner Controller](https://docs.github.com/en/actions/concepts/runners/actions-runner-controller) · 12 min
  - Focus on About Actions Runner Controller and Actions Runner Controller components. Find one limit or prerequisite relevant to Runner isolation and capacity and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — The calculation assumes steady averages.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-02-Lesson-01-Large-repositories-and-recovery.md) · [Next Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-02-Lesson-03-REST-pagination-and-GitHub-Apps.md)
