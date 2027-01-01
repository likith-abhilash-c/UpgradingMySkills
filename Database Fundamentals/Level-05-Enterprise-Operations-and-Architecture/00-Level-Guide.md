# Level 05 · Enterprise Operations and Architecture

[Master Index](../00-Start-Here.md) · [First lesson](Phase-01-Lesson-01-Roles-Grants-and-Data-Protection.md) · [Last lesson](Phase-03-Lesson-03-Outbox-CDC-and-Sagas.md)

Design a recoverable service with explicit security and consistency boundaries. **Advanced** · 26 h including labs · ⬜ Not Started

**Entry requirement** — Project 04 Performance Investigation

**Progress** — 0/9 lessons · 0/9 assignments · Interview readiness unassessed

## Phase objectives and assignments

### Phase 01 · Access control and releases · 7.5 h

Define a permission matrix and rehearse a compatible deployment.

- [ ] ⬜ 05.01.01 · [Roles Grants and Data Protection](Phase-01-Lesson-01-Roles-Grants-and-Data-Protection.md) · 2.5 h
- [ ] ⬜ 05.01.02 · [Multi Tenancy and Row Security](Phase-01-Lesson-02-Multi-Tenancy-and-Row-Security.md) · 2.5 h
- [ ] ⬜ 05.01.03 · [Online Changes and Release Safety](Phase-01-Lesson-03-Online-Changes-and-Release-Safety.md) · 2.5 h

**Practical review** — Write a release checklist including lock budget, cancellation threshold, compatibility test and rollback. Test on a fresh copy.

### Phase 02 · Reliability and recovery · 11 h

Demonstrate a restore and quantify the difference between recovery and availability.

- [ ] ⬜ 05.02.01 · [Backups Restore and Point in Time Recovery](Phase-02-Lesson-01-Backups-Restore-and-Point-in-Time-Recovery.md) · 2.5 h
- [ ] ⬜ 05.02.02 · [Replication Failover and Read Consistency](Phase-02-Lesson-02-Replication-Failover-and-Read-Consistency.md) · 2.5 h
- [ ] ⬜ 05.02.03 · [Project 05 Recovery Game Day](Phase-02-Lesson-03-Project-05-Recovery-Game-Day.md) · 6 h

**Practical review** — Deliver a dated runbook, protected archive inventory, measured RTO, missing IDs and corrective action. Fail the drill if validation or access tests fail.

### Phase 03 · Scale and distributed workflows · 7.5 h

Trace one order across partitions, replicas, cache and asynchronous consumers.

- [ ] ⬜ 05.03.01 · [Partitioning Sharding and Consistency](Phase-03-Lesson-01-Partitioning-Sharding-and-Consistency.md) · 2.5 h
- [ ] ⬜ 05.03.02 · [Caching CQRS and Read Models](Phase-03-Lesson-02-Caching-CQRS-and-Read-Models.md) · 2.5 h
- [ ] ⬜ 05.03.03 · [Outbox CDC and Sagas](Phase-03-Lesson-03-Outbox-CDC-and-Sagas.md) · 2.5 h

**Practical review** — Draw order, inventory and billing steps. Specify compensation for reservation success followed by payment rejection and a manual path when compensation fails.

## Exit assessment

Demonstrate all three phase outcomes with original examples. Give yourself one point per answer that includes a correct explanation, a counterexample and a verifiable test. Revisit any missed phase before calling yourself interview-ready.

- [ ] Can an index be built while traffic continues? Review [Online Changes and Release Safety](Phase-01-Lesson-03-Online-Changes-and-Release-Safety.md).
- [ ] What evidence would convince you a recovery plan works? Review [Project 05 Recovery Game Day](Phase-02-Lesson-03-Project-05-Recovery-Game-Day.md).
- [ ] How do you commit an order and reliably notify shipping? Review [Outbox CDC and Sagas](Phase-03-Lesson-03-Outbox-CDC-and-Sagas.md).

**Expected result** — Design a recoverable service with explicit security and consistency boundaries. Keep a reproducible example and explain one limit without prompting.

[Next level](../Level-06-Data-Systems-Capstone-and-Interviews/00-Level-Guide.md)
