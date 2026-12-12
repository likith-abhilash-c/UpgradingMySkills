[Master Index](../00-Start-Here.md) · [First lesson](Phase-01-Lesson-01-Configuration-and-secret-handling.md) · [Project](Phase-04-Lesson-02-Project-6-Dispatch-capstone.md)

# Level 06 · Delivery and Interviews

Deliver a measurable system, rehearse failure and communicate coding, operations and design decisions under interview conditions.

**Prerequisite** — [Project 5 Reliable fulfilment](../Level-05-Enterprise-Architecture/Phase-04-Lesson-02-Project-5-Reliable-fulfilment.md)

**Plan** — Advanced and applied · 75 hours including 40 project hours · 0/8 lessons · 0/8 assignments · 0/1 projects

### Phase 01 · Configuration and hosting

- [ ] ⬜ Not Started [41 · Configuration and secret handling](Phase-01-Lesson-01-Configuration-and-secret-handling.md) · 5 h
- [ ] ⬜ Not Started [42 · Containers publishing and health probes](Phase-01-Lesson-02-Containers-publishing-and-health-probes.md) · 5 h

**Practice checkpoint** — Build a Linux image from the project directory. Add /live and /ready. Simulate an unavailable required store and demonstrate live 200, ready 503, then recovery without a restart. Record the image digest.

### Phase 02 · Delivery and capacity

- [ ] ⬜ Not Started [43 · CI delivery and safe migrations](Phase-02-Lesson-01-CI-delivery-and-safe-migrations.md) · 5 h
- [ ] ⬜ Not Started [44 · Capacity planning and reliability objectives](Phase-02-Lesson-02-Capacity-planning-and-reliability-objectives.md) · 5 h

**Practice checkpoint** — Design a ramp test from 50 to 300 requests per second using synthetic input. Define stop conditions for queue age and errors. Compute drain time for 6000 items at a net drain of 40 per second and verify 150 seconds.

### Phase 03 · Coding and incident rounds

- [ ] ⬜ Not Started [45 · Coding round algorithms and tradeoffs](Phase-03-Lesson-01-Coding-round-algorithms-and-tradeoffs.md) · 5 h
- [ ] ⬜ Not Started [46 · Production incident interview](Phase-03-Lesson-02-Production-incident-interview.md) · 5 h

**Practice checkpoint** — Give a 60-second stakeholder update with impact, mitigation, uncertainty and next update time. Write a blameless timeline and a test limiting SQL commands per checkout. Name evidence that would disprove N+1.

### Phase 04 · System design and capstone

- [ ] ⬜ Not Started [47 · System design and experience interview](Phase-04-Lesson-01-System-design-and-experience-interview.md) · 5 h
- [ ] ⬜ Not Started [48 · Project 6 Dispatch capstone](Phase-04-Lesson-02-Project-6-Dispatch-capstone.md) · 40 h

**Practice checkpoint** — Submit the repository, reproducible setup, architecture decisions, API contract, migrations, tests, traces, runbook and a five-minute demo. Demonstrate duplicate requests, worker termination, replay and a backward-compatible release. Report measured results and unmet targets honestly.

## Interview readiness assessment

Complete a timed coding problem, lead an incident review and defend a deployment rollback with evidence from the capstone.

- [ ] Explain the decision in 30 seconds using your own words.
- [ ] Trace the mechanism in two minutes and predict a changed input.
- [ ] Defend a trade-off for five minutes using test evidence.
- [ ] Demonstrate the project and reproduce one failure safely.

Score one point per demonstrated skill. At 0–1 revisit the examples, at 2–3 repeat the missing drills, at 4 schedule a delayed mock. Unassessed until attempted.
