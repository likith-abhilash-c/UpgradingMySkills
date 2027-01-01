[Master index](../00-Start-Here.md)

# Level 05 · Enterprise Architecture and Interviews

Advanced design · 74 hours · 0/8 completed

**Outcome** — Defend a multitenant architecture, demonstrate recovery and present a measured portfolio.

**Prerequisites** — Bring the release drill, a data model and a diagram of the asynchronous workflow.

## Sequence and objectives

### Phase 17 · Enterprise governance

- [ ] ⬜ 33 · [Landing zones and Azure Policy](Phase-17-Lesson-01-Landing-zones-and-Azure-Policy.md) · 5 h
- [ ] ⬜ 34 · [Multitenancy and isolation boundaries](Phase-17-Lesson-02-Multitenancy-and-isolation-boundaries.md) · 5 h

Assign shared platform and workload responsibilities. Identify customer boundaries and explore a tenancy decision in the series.

### Phase 18 · Distributed business workflows

- [ ] ⬜ 35 · [Transactional outbox and replay](Phase-18-Lesson-01-Transactional-outbox-and-replay.md) · 5 h
- [ ] ⬜ 36 · [Saga design and compensation](Phase-18-Lesson-02-Saga-design-and-compensation.md) · 5 h

Locate the commit boundary and explain duplicate publication. Compare centralized coordination with event-driven compensation.

### Phase 19 · Continuity and design review

- [ ] ⬜ 37 · [Recovery targets backups and failover](Phase-19-Lesson-01-Recovery-targets-backups-and-failover.md) · 5 h
- [ ] ⬜ 38 · [Well Architected design review](Phase-19-Lesson-02-Well-Architected-design-review.md) · 5 h

Define recovery thresholds and activation criteria. Expose a tension between cost and reliability.

### Phase 20 · Portfolio and interviews

- [ ] ⬜ 39 · [Project 5 Resilient order platform](Phase-20-Lesson-01-Project-5-Resilient-order-platform.md) · 36 h
- [ ] ⬜ 40 · [System design and mock interviews](Phase-20-Lesson-02-System-design-and-mock-interviews.md) · 8 h

Identify private paths and redundancy in a production web design. Trace ingress, processing and storage in a basic application.

## Practical evidence

- [ ] [Landing zones and Azure Policy](Phase-17-Lesson-01-Landing-zones-and-Azure-Policy.md) — The first can pass RBAC and fail a deny policy.
- [ ] [Multitenancy and isolation boundaries](Phase-17-Lesson-02-Multitenancy-and-isolation-boundaries.md) — A request authorized only for A never returns B data.
- [ ] [Transactional outbox and replay](Phase-18-Lesson-01-Transactional-outbox-and-replay.md) — Before commit neither row survives.
- [ ] [Saga design and compensation](Phase-18-Lesson-02-Saga-design-and-compensation.md) — Confirm unknown status before retrying or compensating.
- [ ] [Recovery targets backups and failover](Phase-19-Lesson-01-Recovery-targets-backups-and-failover.md) — Loss is 20 minutes and elapsed recovery is 65.
- [ ] [Well Architected design review](Phase-19-Lesson-02-Well-Architected-design-review.md) — The simplified product is 99.8001 percent.
- [ ] [Project 5 Resilient order platform](Phase-20-Lesson-01-Project-5-Resilient-order-platform.md) — Pass when repeated submissions return the original order, a changed payload under the same key is rejected, a worker restart produces one visible receipt and a second tenant cannot read it.
- [ ] [System design and mock interviews](Phase-20-Lesson-02-System-design-and-mock-interviews.md) — Expect 180000 orders, about 360 MB raw before indexes and 45000 queued jobs from an empty queue.

## Interview readiness · unassessed

Answer without notes. Score each 0 for missing, 1 for prompted and 2 for independent with evidence. Revisit any zero. Target 7/8.

- [ ] Why might compliance appear delayed? [Review answer](Phase-17-Lesson-01-Landing-zones-and-Azure-Policy.md)
- [ ] How do you preserve per-order ordering? [Review answer](Phase-18-Lesson-01-Transactional-outbox-and-replay.md)
- [ ] What evidence proves a backup is useful? [Review answer](Phase-19-Lesson-01-Recovery-targets-backups-and-failover.md)
- [ ] How would you defend this design in a senior interview? [Review answer](Phase-20-Lesson-01-Project-5-Resilient-order-platform.md)
