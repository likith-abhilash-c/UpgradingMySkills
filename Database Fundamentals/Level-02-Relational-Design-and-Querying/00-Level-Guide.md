# Level 02 · Relational Design and Querying

[Master Index](../00-Start-Here.md) · [First lesson](Phase-01-Lesson-01-ER-Models-and-Cardinality.md) · [Last lesson](Phase-03-Lesson-03-Project-02-Customer-Statement.md)

Design a normalized checkout and reconcile customer totals. **Intermediate** · 17 h including labs · ⬜ Not Started

**Entry requirement** — Project 01 Sales Register

**Progress** — 0/9 lessons · 0/9 assignments · Interview readiness unassessed

## Phase objectives and assignments

### Phase 01 · Modeling and schema evolution · 4.5 h

Draw a conceptual model, annotate optionality and migrate one attribute safely.

- [ ] ⬜ 02.01.01 · [ER Models and Cardinality](Phase-01-Lesson-01-ER-Models-and-Cardinality.md) · 1.5 h
- [ ] ⬜ 02.01.02 · [Functional Dependencies and Normalization](Phase-01-Lesson-02-Functional-Dependencies-and-Normalization.md) · 1.5 h
- [ ] ⬜ 02.01.03 · [Schema Migrations and Defaults](Phase-01-Lesson-03-Schema-Migrations-and-Defaults.md) · 1.5 h

**Practical review** — Plan a pause after the first two IDs. Resume and document how to roll application code back without losing new values.

### Phase 02 · Combining and reducing rows · 4.5 h

Reconcile totals before and after joins and account for customers with no activity.

- [ ] ⬜ 02.02.01 · [Inner Outer and Cross Joins](Phase-02-Lesson-01-Inner-Outer-and-Cross-Joins.md) · 1.5 h
- [ ] ⬜ 02.02.02 · [Grouping Aggregates and HAVING](Phase-02-Lesson-02-Grouping-Aggregates-and-HAVING.md) · 1.5 h
- [ ] ⬜ 02.02.03 · [Subqueries EXISTS and Set Operations](Phase-02-Lesson-03-Subqueries-EXISTS-and-Set-Operations.md) · 1.5 h

**Practical review** — Use UNION ALL to append two copies of the order IDs and predict eight rows. Replace it with UNION and explain four.

### Phase 03 · Reporting features · 8 h

Build a reusable reporting interface with clear date and grain contracts.

- [ ] ⬜ 02.03.01 · [Expressions Strings and Dates](Phase-03-Lesson-01-Expressions-Strings-and-Dates.md) · 1.5 h
- [ ] ⬜ 02.03.02 · [Views and Common Table Expressions](Phase-03-Lesson-02-Views-and-Common-Table-Expressions.md) · 1.5 h
- [ ] ⬜ 02.03.03 · [Project 02 Customer Statement](Phase-03-Lesson-03-Project-02-Customer-Statement.md) · 5 h

**Practical review** — Deliver an ER diagram, reporting view, reconciliation query and regression fixture with a repeated payment attempt. Restrict the view to required columns.

## Exit assessment

Demonstrate all three phase outcomes with original examples. Give yourself one point per answer that includes a correct explanation, a counterexample and a verifiable test. Revisit any missed phase before calling yourself interview-ready.

- [ ] How can old and new application versions share a schema during release? Review [Schema Migrations and Defaults](Phase-01-Lesson-03-Schema-Migrations-and-Defaults.md).
- [ ] How do you find a customer without orders when an import may contain NULL? Review [Subqueries EXISTS and Set Operations](Phase-02-Lesson-03-Subqueries-EXISTS-and-Set-Operations.md).
- [ ] How do you prove a customer statement is complete? Review [Project 02 Customer Statement](Phase-03-Lesson-03-Project-02-Customer-Statement.md).

**Expected result** — Design a normalized checkout and reconcile customer totals. Keep a reproducible example and explain one limit without prompting.

[Next level](../Level-03-Advanced-SQL-and-Transactions/00-Level-Guide.md)
