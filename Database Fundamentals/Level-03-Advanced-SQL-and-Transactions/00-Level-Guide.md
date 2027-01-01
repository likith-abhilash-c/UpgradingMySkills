# Level 03 · Advanced SQL and Transactions

[Master Index](../00-Start-Here.md) · [First lesson](Phase-01-Lesson-01-Ranking-and-Top-N-per-Group.md) · [Last lesson](Phase-03-Lesson-03-Project-03-Idempotent-Checkout.md)

Make checkout correct under concurrency and retries. **Intermediate to advanced** · 23 h including labs · ⬜ Not Started

**Entry requirement** — Project 02 Customer Statement

**Progress** — 0/9 lessons · 0/9 assignments · Interview readiness unassessed

## Phase objectives and assignments

### Phase 01 · Analytical SQL · 6 h

Produce ranked order histories and prove the behavior of ties.

- [ ] ⬜ 03.01.01 · [Ranking and Top N per Group](Phase-01-Lesson-01-Ranking-and-Top-N-per-Group.md) · 2 h
- [ ] ⬜ 03.01.02 · [Window Frames and LAG](Phase-01-Lesson-02-Window-Frames-and-LAG.md) · 2 h
- [ ] ⬜ 03.01.03 · [Recursive Queries and Hierarchies](Phase-01-Lesson-03-Recursive-Queries-and-Hierarchies.md) · 2 h

**Practical review** — Design a visited-path check and distinguish counting paths from counting unique descendants.

### Phase 02 · Correctness under concurrency · 6 h

Construct a two-session timeline and recover from one rejected operation.

- [ ] ⬜ 03.02.01 · [ACID Transactions and Savepoints](Phase-02-Lesson-01-ACID-Transactions-and-Savepoints.md) · 2 h
- [ ] ⬜ 03.02.02 · [Isolation MVCC and Anomalies](Phase-02-Lesson-02-Isolation-MVCC-and-Anomalies.md) · 2 h
- [ ] ⬜ 03.02.03 · [Locks Blocking and Deadlocks](Phase-02-Lesson-03-Locks-Blocking-and-Deadlocks.md) · 2 h

**Practical review** — Draw a wait graph, label the victim from observed output and explain why victim choice cannot be assumed.

### Phase 03 · Database programming · 11 h

Package a validated state transition and demonstrate duplicate protection.

- [ ] ⬜ 03.03.01 · [Functions Procedures and Error Handling](Phase-03-Lesson-01-Functions-Procedures-and-Error-Handling.md) · 2 h
- [ ] ⬜ 03.03.02 · [Triggers and Audit Trails](Phase-03-Lesson-02-Triggers-and-Audit-Trails.md) · 2 h
- [ ] ⬜ 03.03.03 · [Project 03 Idempotent Checkout](Phase-03-Lesson-03-Project-03-Idempotent-Checkout.md) · 7 h

**Practical review** — Deliver the corrected transaction, receipt lookup and two-client test. Require one success for the last unit, identical replay, conflict on changed SKU and no orphan claims.

## Exit assessment

Demonstrate all three phase outcomes with original examples. Give yourself one point per answer that includes a correct explanation, a counterexample and a verifiable test. Revisit any missed phase before calling yourself interview-ready.

- [ ] How do you traverse a category tree of unknown depth? Review [Recursive Queries and Hierarchies](Phase-01-Lesson-03-Recursive-Queries-and-Hierarchies.md).
- [ ] What distinguishes a slow lock wait from a deadlock? Review [Locks Blocking and Deadlocks](Phase-02-Lesson-03-Locks-Blocking-and-Deadlocks.md).
- [ ] How do you prevent double reservation after a lost response? Review [Project 03 Idempotent Checkout](Phase-03-Lesson-03-Project-03-Idempotent-Checkout.md).

**Expected result** — Make checkout correct under concurrency and retries. Keep a reproducible example and explain one limit without prompting.

[Next level](../Level-04-Performance-and-Application-Engineering/00-Level-Guide.md)
