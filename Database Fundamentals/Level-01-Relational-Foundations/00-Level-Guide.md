# Level 01 · Relational Foundations

[Master Index](../00-Start-Here.md) · [First lesson](Phase-01-Lesson-01-Databases-and-the-DBMS.md) · [Last lesson](Phase-03-Lesson-03-Project-01-Sales-Register.md)

Build a trustworthy order register. **Beginner** · 11 h including labs · 🟡 In Progress

**Entry requirement** — No previous SQL experience required.

**Progress** — 0/9 lessons · 0/9 assignments · Interview readiness unassessed

## Phase objectives and assignments

### Phase 01 · Databases and tools · 3 h

Draw the path from an editor to a persisted order and demonstrate two independent connections.

- [ ] 🟡 01.01.01 · [Databases and the DBMS](Phase-01-Lesson-01-Databases-and-the-DBMS.md) · 1 h
- [ ] ⬜ 01.01.02 · [Clients Servers and Sessions](Phase-01-Lesson-02-Clients-Servers-and-Sessions.md) · 1 h
- [ ] ⬜ 01.01.03 · [Local Lab and SQL Dialects](Phase-01-Lesson-03-Local-Lab-and-SQL-Dialects.md) · 1 h

**Practical review** — Write a setup note with one failed connection symptom. Separate an unavailable service from a wrong database selection.

### Phase 02 · Tables and integrity · 3 h

Model customers and orders including a rejected orphan and a missing value.

- [ ] ⬜ 01.02.01 · [Rows Types and Precision](Phase-02-Lesson-01-Rows-Types-and-Precision.md) · 1 h
- [ ] ⬜ 01.02.02 · [Keys Constraints and Relationships](Phase-02-Lesson-02-Keys-Constraints-and-Relationships.md) · 1 h
- [ ] ⬜ 01.02.03 · [NULL and Three Valued Logic](Phase-02-Lesson-03-NULL-and-Three-Valued-Logic.md) · 1 h

**Practical review** — Write a CASE expression that labels missing, zero and positive values distinctly. Check one row per label.

### Phase 03 · Writing and reading SQL · 5 h

Produce a reproducible sales register with safe edits and deterministic output.

- [ ] ⬜ 01.03.01 · [CRUD and Safe Changes](Phase-03-Lesson-01-CRUD-and-Safe-Changes.md) · 1 h
- [ ] ⬜ 01.03.02 · [Filtering Sorting and Paging](Phase-03-Lesson-02-Filtering-Sorting-and-Paging.md) · 1 h
- [ ] ⬜ 01.03.03 · [Project 01 Sales Register](Phase-03-Lesson-03-Project-01-Sales-Register.md) · 3 h

**Practical review** — Deliver schema, seed, report and three boundary tests. Require unique IDs, no personal fields and the same output on both engines.

## Exit assessment

Demonstrate all three phase outcomes with original examples. Give yourself one point per answer that includes a correct explanation, a counterexample and a verifiable test. Revisit any missed phase before calling yourself interview-ready.

- [ ] How do you prove which engine executed a query? Review [Local Lab and SQL Dialects](Phase-01-Lesson-03-Local-Lab-and-SQL-Dialects.md).
- [ ] Why does a filter lose rows with missing amounts? Review [NULL and Three Valued Logic](Phase-02-Lesson-03-NULL-and-Three-Valued-Logic.md).
- [ ] What makes a daily sales figure auditable? Review [Project 01 Sales Register](Phase-03-Lesson-03-Project-01-Sales-Register.md).

**Expected result** — Build a trustworthy order register. Keep a reproducible example and explain one limit without prompting.

[Next level](../Level-02-Relational-Design-and-Querying/00-Level-Guide.md)
