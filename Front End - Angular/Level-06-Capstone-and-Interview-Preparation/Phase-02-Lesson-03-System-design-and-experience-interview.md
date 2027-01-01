# 06.02.03 · System design and experience interview

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-02-Angular-and-Node-debugging-interview.md) · [Next Lesson · finish](../00-Start-Here.md)

**⬜ Not Started** · Advanced synthesis · 4 h including practice · High interview priority

**Prerequisite** — [Angular and Node debugging interview](Phase-02-Lesson-02-Angular-and-Node-debugging-interview.md)

## The problem

An interviewer asks for a multi-tenant support platform and your personal impact on a comparable project.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **DeskOps capstone**.

## How it works

Use a 45-minute structure.

Spend five minutes clarifying actors, invariants and scope, five sizing load, ten on contracts and storage, ten on boundaries, ten tracing failures and five summarizing trade-offs. In an experience round distinguish team context from your own decisions. Situation, task, action and result organize a story. Evidence can be qualitative when measurements were never collected.

## Worked example

Read this diagram or trace from left to right.

```text
Agent → Angular → API → scoped transaction → ticket + history + outbox
                                     ↓ after commit
                                relay → consumer → live refresh
Failure drill: lost response → same key → recover original outcome
```

### Predict, then check

Trace the ordinary write first. Change one assumption at a time. A tenfold read increase suggests measuring plans and caching. A requirement for regional failover instead changes recovery, consistency and data residency decisions.

## Troubleshooting drill

Listing technologies without connecting them to requirements invites weak follow-ups. Avoid invented ownership and percentages. If you observed a migration, explain what you saw, your actual contribution and what you would test yourself.

## Practical assignment · DeskOps capstone

Record a mock round. Prepare three truthful stories about a defect, a design disagreement and an improvement. Label each fact as owned, collaborated, observed or portfolio. Score correctness, clarity, trade-offs, evidence and follow-ups from 0–2 each. Rework any zero and repeat until at least 8/10 twice.

## Interview rehearsal

**What if you have never operated a queue at work?**

**30 seconds** — I would say so directly. I can explain the failure modes I studied, demonstrate my portfolio relay if I built it and describe the monitoring and operational questions I would raise before using it in production.

**Two-minute answer outline** — I would first ask which workflow cannot lose data. For this exercise it is the close and its audit. I would explain the consistency boundary before discussing how to scale notifications.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would distinguish my own evidence from design proposals. I would walk through one decision, an alternative I rejected, a failure I reproduced and evidence of recovery. For an unfamiliar production scale I would state what I still need to measure.

**Interviewer follow-up** — Which part could you defend with a test or artifact today?

## Reading path

- **🔴 Mandatory reading** · [Monolith First](https://martinfowler.com/bliki/MonolithFirst.html) · 15 min
  - Focus on service boundaries. For interviews, be ready to defend deployment choices.

- **🟡 Recommended reading** · [Google SRE service level objectives](https://sre.google/sre-book/service-level-objectives/) · 12 min
  - Focus on indicator selection. For interviews, be ready to define a measurable target.

- **🟢 Advanced and optional reading** · [Google SRE - Blameless Postmortem for System Resilience](https://sre.google/sre-book/postmortem-culture/) · 20 min
  - Focus on incident review. For interviews, be ready to derive corrective actions.

## Quick revision and self-check

> Use a 45-minute structure. I would say so directly. I can explain the failure modes I studied, demonstrate my portfolio relay if I built it and describe the monitoring and operational questions I would raise before using it in production.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-02-Angular-and-Node-debugging-interview.md) · [Next Lesson · finish](../00-Start-Here.md)
