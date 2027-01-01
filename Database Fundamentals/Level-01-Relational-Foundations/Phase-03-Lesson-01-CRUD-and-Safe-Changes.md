# 01.03.01 · CRUD and Safe Changes

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Relational-Foundations/Phase-02-Lesson-03-NULL-and-Three-Valued-Logic.md) · [Next Lesson](../Level-01-Relational-Foundations/Phase-03-Lesson-02-Filtering-Sorting-and-Paging.md)

**⬜ Not Started** · 1 h · Beginner · Interview priority **Core**

**Prerequisite** — NULL and Three Valued Logic  
**Phase** — Writing and reading SQL

## The question to answer

**How would you change exactly one order?**

CRUD covers create, read, update and delete. DDL defines objects and DML changes their rows. A predicate selects the set affected by a change.

## Learning objectives

- Explain how to predict which rows change.
- Demonstrate the result below and defend your answer to “How would you detect a concurrent edit?”

## How it works

Use explicit column lists, preview the target by key, include expected old state in the update and inspect the affected count. A preview cannot reserve a row. Another session might change it before the update.

## Guided lab

Predict the outcome before execution.

```sql
CREATE TABLE ticket(id int PRIMARY KEY, state varchar(12));
INSERT INTO ticket(id,state) VALUES(1,'new'),(2,'new');
UPDATE ticket SET state='paid' WHERE id=1 AND state='new';
SELECT * FROM ticket ORDER BY id;
```

### Check your prediction

Expect paid then new. Repeat just UPDATE. Zero matches now indicate the precondition no longer holds.

### Failure modes and trade-offs

An omitted WHERE can touch the entire table. DELETE removes matching rows. DROP removes the object. Use a disposable database for destructive experiments.

## Interview practice

### 30 seconds · How would you change exactly one order?

CRUD covers create, read, update and delete. DDL defines objects and DML changes their rows.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**How would you detect a concurrent edit?**

Carry a version number from the read and match it in the UPDATE. Increment it atomically. Zero rows signals missing or stale state and should trigger a fresh decision.

### Five minutes · Design review

**Scenario** — Produce a reproducible sales register with safe edits and deterministic output.

**Sample design answer** — My report contracts specify order date, inclusive start, exclusive end and currency. To investigate a mismatch I would first compare included IDs, then amounts. A second report based on settlement date could disagree legitimately.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. An omitted WHERE can touch the entire table. |
| 3–4 min | Compare a second approach using what you learned about explicit column lists. |
| 4–5 min | Say how you would bound the effect of removal and identify one result that would change your decision. |

## Independent assignment

Delete only the unpaid test row by ID and state. Verify one remaining row. Explain a zero-row result.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Use `DELETE FROM ticket WHERE id=2 AND state='new';` followed by `SELECT COUNT(*) FROM ticket;`. The first run leaves one row. On retry zero affected rows may mean the row is gone or its state changed. Query by ID to distinguish the two.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 2.8. Updates](https://www.postgresql.org/docs/current/tutorial-update.html) · 8 min

Focus on **conditional updates**. For interviews, be ready to predict which rows change.

### 🟡 Recommended Reading

[PostgreSQL 19: 2.4. Populating a Table With Rows](https://www.postgresql.org/docs/current/tutorial-populate.html) · 12 min

Focus on **explicit column lists**. For interviews, be ready to keep inserts robust to schema evolution.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 2.9. Deletions](https://www.postgresql.org/docs/current/tutorial-delete.html) · 18 min

Focus on **predicate scope**. For interviews, be ready to bound the effect of removal.

## Revision and progress

**Recall cue** — How would you detect a concurrent edit?  
**Key point** — Carry a version number from the read and match it in the UPDATE.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Relational-Foundations/Phase-02-Lesson-03-NULL-and-Three-Valued-Logic.md) · [Next Lesson](../Level-01-Relational-Foundations/Phase-03-Lesson-02-Filtering-Sorting-and-Paging.md)
