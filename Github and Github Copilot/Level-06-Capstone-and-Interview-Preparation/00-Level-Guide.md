# Level 06 · Capstone and Interview Preparation

[Master index](../00-Start-Here.md) · ⬜ Not Started · Advanced · 33 hours

**Objective** — Deliver a reproducible release evidence service and defend its architecture. Your deliverable is **Release Ledger, a service for tracing tested artifacts**.

**Prerequisites** — Level 5, Python functions, basic SQL and a new disposable repository. Use the Python standard library and synthetic data.

**Progress** — 0/9 lessons · 0/9 assignments · 0/1 project · Interview unassessed · No revision flags

⬜ Not Started · 🟡 In Progress · ✅ Completed · 🔄 Revision Required

## Phase 01 · Design and storage

- [ ] ⬜ [46 · Requirements and architecture decisions](Phase-01-Lesson-01-Requirements-and-architecture-decisions.md)
  - [ ] Lab evidence — Write an architecture decision record comparing a synchronous CI upload with asynchronous App events.
- [ ] ⬜ [47 · Relational schema and invariants](Phase-01-Lesson-02-Relational-schema-and-invariants.md)
  - [ ] Lab evidence — Save as schema.sql.
- [ ] ⬜ [48 · Transactional ingestion and replay](Phase-01-Lesson-03-Transactional-ingestion-and-replay.md)
  - [ ] Lab evidence — Use a fresh idle Python sqlite3 connection with default transaction settings and run schema.sql before calling record.

**Checkpoint** — A concurrent retry receives database locked. Should it create a fresh ID?

## Phase 02 · Verification and delivery

- [ ] ⬜ [49 · Contract tests and performance budgets](Phase-02-Lesson-01-Contract-tests-and-performance-budgets.md)
  - [ ] Lab evidence — Run python -m unittest -v.
- [ ] ⬜ [50 · Pipeline integration and staged deployment](Phase-02-Lesson-02-Pipeline-integration-and-staged-deployment.md)
  - [ ] Lab evidence — Start in a fresh checkout with unused output paths.
- [ ] ⬜ [51 · Failure drills and disaster recovery](Phase-02-Lesson-03-Failure-drills-and-disaster-recovery.md)
  - [ ] Lab evidence — Use the populated lab database and a new destination.

**Checkpoint** — Restoring took eight minutes and lost twelve minutes of data. Which objective failed?

## Phase 03 · Interview and portfolio defense

- [ ] ⬜ [52 · Git debugging interview lab](Phase-03-Lesson-01-Git-debugging-interview-lab.md)
  - [ ] Lab evidence — Use a disposable clone.
- [ ] ⬜ [53 · System design and scale interview](Phase-03-Lesson-02-System-design-and-scale-interview.md)
  - [ ] Lab evidence — Draw a ten-minute design for 500 repositories.
- [ ] ⬜ [54 · Portfolio defense and behavioral interview](Phase-03-Lesson-03-Portfolio-defense-and-behavioral-interview.md)
  - [ ] Lab evidence — Prepare a README with prerequisites, commands, diagram, test report, recovery timing and sanitized screenshots.

**Checkpoint** — An interviewer asks how many production users your lab served. How do you answer?

## Project 06 · Release Ledger, a service for tracing tested artifacts

Allow 15 additional hours. Support must trace a release to its reviewed code without reading source or secrets.

**Deliverables** — Create schema.sql, ledger.py and test_ledger.py in a fresh private repository. Build a local ingestion function, parameterized repository lookup, release archive, staging report, restore log and architecture decision record.

**Acceptance criteria** — Show duplicate and conflicting deliveries, failed-transaction rollback, a measured 1000-row query, artifact mismatch rejection and timed recovery. Defend a production design for 500 repositories.

- [ ] Implementation or explicitly labeled simulation reviewed
- [ ] Acceptance evidence captured, including one failure and recovery
- [ ] Project complete

## Interview readiness

What prevents forged evidence and cross-tenant reads? Separate controls demonstrated locally from the proposed production design.

Score each area from 0 to 2. Zero means unable to explain, one means prompted and two means independent with evidence. Assess mechanism, practical demonstration, troubleshooting and trade-offs. Aim for 7/8 with no zero. Mark 🔄 beside a weak lesson and revisit its worked case.

- [ ] Short explanation and two-minute follow-up delivered without notes
- [ ] Five-minute design defense includes a real limitation
- [ ] Level complete after checking all nine lessons

[Return to roadmap](../00-Start-Here.md)
