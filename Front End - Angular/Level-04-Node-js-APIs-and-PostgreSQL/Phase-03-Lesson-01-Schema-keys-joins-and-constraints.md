# 04.03.01 · Schema keys joins and constraints

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-02-Node-tests-and-API-contracts.md) · [Next Lesson](Phase-03-Lesson-02-Parameterized-queries-and-pagination.md)

**⬜ Not Started** · Intermediate to advanced · 5 h including practice · High interview priority

**Prerequisite** — [Node tests and API contracts](Phase-02-Lesson-02-Node-tests-and-API-contracts.md)

## The problem

Owners change names and tickets must keep their relationships.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Ticket service**.

## How it works

A primary key uniquely identifies a row.

A foreign key enforces a relationship. NOT NULL requires a value and CHECK limits accepted values. Normalization stores an owner once, avoiding conflicting copies. INNER JOIN requires a match. LEFT JOIN retains unassigned tickets with null owner columns. A WHERE predicate on the right table can remove those rows.

## Worked example

Use a disposable PostgreSQL database. Run dependent examples after the schema lesson.

```sql
CREATE TABLE agent(id integer PRIMARY KEY, name text NOT NULL);
CREATE TABLE ticket(id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
 title text NOT NULL CHECK(length(trim(title)) BETWEEN 1 AND 120),
 owner integer REFERENCES agent(id), version integer NOT NULL DEFAULT 0,
 status text NOT NULL DEFAULT 'open' CHECK(status IN ('open','closed')));
INSERT INTO ticket(title) VALUES ('Printer');
SELECT t.id,t.title,a.name FROM ticket t LEFT JOIN agent a ON a.id=t.owner;
```

### Predict, then check

In an empty disposable PostgreSQL database the query returns Printer with a null name. A nonexistent non-null owner violates the foreign key. Keep schema changes in ordered migrations.

## Troubleshooting drill

COUNT(*) after a left join counts the preserved row. COUNT(a.id) counts matched agents. Inspect the joined rows before grouping when totals disagree.

## Practical assignment · Ticket service

Insert two agents and three tickets including one unassigned. Count open tickets per agent including zero with a left join and a status condition in ON. Verify invalid status fails.

## Interview rehearsal

**Why enforce rules twice?**

**30 seconds** — Application checks give usable errors. Constraints preserve invariants across concurrent clients, scripts and future services.

**Two-minute answer outline** — I draw the relationship from optional owner to agent. An outer join preserves an unassigned ticket. A filter on the right side in WHERE can then remove precisely those rows.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would enforce keys and valid states in migrations and compare aggregate results against a tiny dataset containing zero matches. I would define deletion behavior before allowing agents to be removed.

**Interviewer follow-up** — Why does COUNT(*) sometimes return one for an unmatched parent?

## Reading path

- **🔴 Mandatory reading** · [Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) · 15 min
  - Focus on foreign keys and checks. For interviews, be ready to preserve invariants.

- **🟡 Recommended reading** · [Joins Between Tables](https://www.postgresql.org/docs/current/tutorial-join.html) · 12 min
  - Focus on outer joins. For interviews, be ready to preserve missing matches.

- **🟢 Advanced and optional reading** · [Querying a Table](https://www.postgresql.org/docs/current/tutorial-select.html) · 20 min
  - Focus on selection and ordering. For interviews, be ready to return stable rows.

## Quick revision and self-check

> A primary key uniquely identifies a row. Application checks give usable errors. Constraints preserve invariants across concurrent clients, scripts and future services.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-02-Node-tests-and-API-contracts.md) · [Next Lesson](Phase-03-Lesson-02-Parameterized-queries-and-pagination.md)
