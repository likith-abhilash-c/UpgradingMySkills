# 05.03.05 · Observability and incident response

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-03-Lesson-04-Outbox-queues-and-live-updates.md) · [Next Lesson](Phase-03-Lesson-06-Containers-CI-and-safe-rollout.md)

**⬜ Not Started** · Advanced · 6 h including practice · High interview priority

**Prerequisite** — [Outbox queues and live updates](Phase-03-Lesson-04-Outbox-queues-and-live-updates.md)

## The problem

The dashboard looks healthy while a minority of saves time out.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Production readiness lab**.

## How it works

Logs describe events, metrics aggregate trends and traces connect spans across boundaries.

Monitor latency, traffic, errors and saturation. An SLI is a measured outcome. An SLO sets a target over a window. An error budget bounds tolerated failure. A mean can hide tail latency. Keep high-cardinality identifiers out of metric labels.

## Worked example

Use a scratch Node.js .mjs file. Install any imported third-party package in the exercise project.

```js
const eligible=100000, good=99600, target=.999;
const allowance=Math.round(eligible*(1-target));
console.log(allowance,(eligible-good)/allowance);
```

### Predict, then check

At 99.9% the window permits 100 bad requests. Four hundred bad events consume four times that budget. Define eligibility before calculation and distinguish service errors from expected user rejections.

## Troubleshooting drill

A quick API response can still leave a slow UI. Correlate browser interaction, server spans, connection wait and SQL timing. Check deploy markers, scope and recent changes. Remove sensitive data from telemetry.

## Practical assignment · Production readiness lab

Define a save SLO with a latency threshold. Inject a slow local dependency and identify the slow span. Write an incident timeline, containment decision, verification query and owner for a corrective test.

## Interview rehearsal

**What is your first action during an incident?**

**30 seconds** — Confirm user impact and scope, establish coordination and seek a reversible mitigation. Preserve evidence, verify recovery through user-level signals and follow up with a blameless review.

**Two-minute answer outline** — I define the eligible population and good outcome before calculating an error budget. Four hundred bad saves can be serious even if fast successful reads dominate an overall dashboard.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would start with a user-visible indicator and move from aggregate impact to a representative trace, then to redacted logs. I would verify mitigation against the same indicator and create a regression check after recovery.

**Interviewer follow-up** — Why should tenant IDs generally stay out of metric labels?

## Reading path

- **🔴 Mandatory reading** · [Google SRE monitoring](https://sre.google/sre-book/monitoring-distributed-systems/) · 15 min
  - Focus on golden signals. For interviews, be ready to select incident indicators.

- **🟡 Recommended reading** · [Google SRE service level objectives](https://sre.google/sre-book/service-level-objectives/) · 12 min
  - Focus on indicator selection. For interviews, be ready to define a measurable target.

- **🟢 Advanced and optional reading** · [Traces](https://opentelemetry.io/docs/concepts/signals/traces/) · 20 min
  - Focus on spans and context. For interviews, be ready to correlate requests.

## Quick revision and self-check

> Logs describe events, metrics aggregate trends and traces connect spans across boundaries. Confirm user impact and scope, establish coordination and seek a reversible mitigation. Preserve evidence, verify recovery through user-level signals and follow up with a blameless review.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-03-Lesson-04-Outbox-queues-and-live-updates.md) · [Next Lesson](Phase-03-Lesson-06-Containers-CI-and-safe-rollout.md)
