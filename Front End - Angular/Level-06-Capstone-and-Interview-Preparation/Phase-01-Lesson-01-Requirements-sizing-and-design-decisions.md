# 06.01.01 · Requirements sizing and design decisions

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Engineering-and-Architecture/Phase-03-Lesson-06-Containers-CI-and-safe-rollout.md) · [Next Lesson](Phase-01-Lesson-02-Vertical-slice-and-data-model.md)

**⬜ Not Started** · Advanced synthesis · 10 h including practice · High interview priority

**Prerequisite** — [Containers CI and safe rollout](../Level-05-Enterprise-Engineering-and-Architecture/Phase-03-Lesson-06-Containers-CI-and-safe-rollout.md)

## The problem

A support manager needs safe triage across organizations. Agents must never silently overwrite another agent's decision.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **DeskOps capstone**.

## How it works

Clarify users, permissions, workload and failure tolerance before drawing components.

Assume a training workload of 100 organizations with 20 active agents each. Each agent refreshes once per 30 seconds and makes two edits per minute. Convert rates into peak estimates separately for reads and writes. State the burst multiplier, retention and measurement environment. Numbers in a design exercise are hypotheses.

## Worked example

Use a scratch Node.js .mjs file. Install any imported third-party package in the exercise project.

```js
const agents=100*20;
const reads=agents/30, writes=agents*2/60;
console.log(Math.ceil(reads),Math.ceil(writes),Math.ceil((reads+writes)*3));
```

### Predict, then check

The model gives about 67 reads and 67 writes per second and a combined threefold burst of 400 requests per second. A 10 KB read response at 200 reads per second is roughly 2 MB/s excluding overhead. Test only on an authorized, isolated environment within local limits.

## Troubleshooting drill

Average traffic hides synchronized refreshes and skewed tenants. Model a hot organization and add jitter. Avoid claiming benchmark capacity from arithmetic. Record hardware, dataset and concurrency alongside results.

## Practical assignment · DeskOps capstone

Write a one-page specification. Include agent, supervisor and auditor roles, list, search, assign, close, history and retry. Set provisional p95 read under 400 ms at 10 local concurrent users with 10,000 synthetic rows. Draw components, trust boundaries, data retention and three explicit exclusions.

## Interview rehearsal

**Why start with one API deployable?**

**30 seconds** — The principal workflow needs transactional consistency and the operating team is small. A modular API and a separate relay keep the design testable. I would reconsider extraction after measuring scaling and ownership friction.

**Two-minute answer outline** — I turn human activity into request rates and state how bursty I expect it to be. A rate estimate is a sizing hypothesis. A test with a known dataset can challenge it.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would trace a close under peak traffic, identify the consistency requirement and model connection use. I would prioritize tenant isolation and durable history before considering read replicas or service extraction.

**Interviewer follow-up** — How would long polling change your capacity model?

## Reading path

- **🔴 Mandatory reading** · [Google SRE service level objectives](https://sre.google/sre-book/service-level-objectives/) · 15 min
  - Focus on indicator selection. For interviews, be ready to define a measurable target.

- **🟡 Recommended reading** · [Monolith First](https://martinfowler.com/bliki/MonolithFirst.html) · 12 min
  - Focus on service boundaries. For interviews, be ready to defend deployment choices.

- **🟢 Advanced and optional reading** · [Angular style guide](https://angular.dev/style-guide) · 20 min
  - Focus on feature organization. For interviews, be ready to locate ownership.

## Quick revision and self-check

> Clarify users, permissions, workload and failure tolerance before drawing components. The principal workflow needs transactional consistency and the operating team is small. A modular API and a separate relay keep the design testable. I would reconsider extraction after measuring scaling and ownership friction.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Engineering-and-Architecture/Phase-03-Lesson-06-Containers-CI-and-safe-rollout.md) · [Next Lesson](Phase-01-Lesson-02-Vertical-slice-and-data-model.md)
