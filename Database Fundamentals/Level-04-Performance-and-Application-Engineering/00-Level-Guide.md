# Level 04 · Performance and Application Engineering

[Master Index](../00-Start-Here.md) · [First lesson](Phase-01-Lesson-01-Pages-WAL-and-Vacuum.md) · [Last lesson](Phase-03-Lesson-03-Project-04-Performance-Investigation.md)

Diagnose a slow endpoint and design a safe data access layer. **Advanced** · 24 h including labs · ⬜ Not Started

**Entry requirement** — Project 03 Idempotent Checkout

**Progress** — 0/9 lessons · 0/9 assignments · Interview readiness unassessed

## Phase objectives and assignments

### Phase 01 · Storage and access paths · 6 h

Compare pages read, index size and write overhead on a scaled fixture.

- [ ] ⬜ 04.01.01 · [Pages WAL and Vacuum](Phase-01-Lesson-01-Pages-WAL-and-Vacuum.md) · 2 h
- [ ] ⬜ 04.01.02 · [B Trees Heaps and Clustering](Phase-01-Lesson-02-B-Trees-Heaps-and-Clustering.md) · 2 h
- [ ] ⬜ 04.01.03 · [Composite Covering and Partial Indexes](Phase-01-Lesson-03-Composite-Covering-and-Partial-Indexes.md) · 2 h

**Practical review** — Measure load time and index size before and after adding the index. Explain whether rare reads justify the write cost.

### Phase 02 · Execution plans and diagnostics · 6 h

Write an incident report with a baseline, competing hypotheses and measured results.

- [ ] ⬜ 04.02.01 · [Execution Plans and Join Algorithms](Phase-02-Lesson-01-Execution-Plans-and-Join-Algorithms.md) · 2 h
- [ ] ⬜ 04.02.02 · [Statistics Skew and Plan Reuse](Phase-02-Lesson-02-Statistics-Skew-and-Plan-Reuse.md) · 2 h
- [ ] ⬜ 04.02.03 · [Monitoring Waits and Regression Triage](Phase-02-Lesson-03-Monitoring-Waits-and-Regression-Triage.md) · 2 h

**Practical review** — Write a timeline for a plan regression versus a lock queue. Give a reversible mitigation and a signal proving recovery.

### Phase 03 · Application integration · 12 h

Review a data access change for input handling, connection lifetime and latency.

- [ ] ⬜ 04.03.01 · [Parameters Permissions and Injection Prevention](Phase-03-Lesson-01-Parameters-Permissions-and-Injection-Prevention.md) · 2 h
- [ ] ⬜ 04.03.02 · [Connection Pools ORM and N Plus One](Phase-03-Lesson-02-Connection-Pools-ORM-and-N-Plus-One.md) · 2 h
- [ ] ⬜ 04.03.03 · [Project 04 Performance Investigation](Phase-03-Lesson-03-Project-04-Performance-Investigation.md) · 8 h

**Practical review** — Submit plans, timing data, index bytes, write comparison and rollback SQL. Choose a latency target before testing. Reject a change that breaks result equivalence.

## Exit assessment

Demonstrate all three phase outcomes with original examples. Give yourself one point per answer that includes a correct explanation, a counterexample and a verifiable test. Revisit any missed phase before calling yourself interview-ready.

- [ ] How do you support recent paid orders for one customer? Review [Composite Covering and Partial Indexes](Phase-01-Lesson-03-Composite-Covering-and-Partial-Indexes.md).
- [ ] What do you check first when checkout latency triples? Review [Monitoring Waits and Regression Triage](Phase-02-Lesson-03-Monitoring-Waits-and-Regression-Triage.md).
- [ ] How do you demonstrate that an optimization is worth deploying? Review [Project 04 Performance Investigation](Phase-03-Lesson-03-Project-04-Performance-Investigation.md).

**Expected result** — Diagnose a slow endpoint and design a safe data access layer. Keep a reproducible example and explain one limit without prompting.

[Next level](../Level-05-Enterprise-Operations-and-Architecture/00-Level-Guide.md)
