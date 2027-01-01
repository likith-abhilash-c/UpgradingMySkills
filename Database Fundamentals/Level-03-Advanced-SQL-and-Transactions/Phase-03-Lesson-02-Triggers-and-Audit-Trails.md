# 03.03.02 · Triggers and Audit Trails

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-03-Lesson-01-Functions-Procedures-and-Error-Handling.md) · [Next Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-03-Lesson-03-Project-03-Idempotent-Checkout.md)

**⬜ Not Started** · 2 h · Intermediate to advanced · Interview priority **Core**

**Prerequisite** — Functions Procedures and Error Handling  
**Phase** — Database programming

## The question to answer

**What happens when a single statement edits many rows?**

A trigger invokes database logic on a defined event. PostgreSQL can fire per row or statement. SQL Server DML triggers receive sets through inserted and deleted.

## Learning objectives

- Explain how to predict row-trigger effects.
- Demonstrate the result below and defend your answer to “Would the trigger log failed changes?”

## How it works

An AFTER trigger can write an audit row inside the same transaction. A failed transaction then loses both the change and its audit row. External security audit requirements may need a separate protected logging mechanism.

## Guided lab

### Starting data

Use a fresh, private practice database for this exercise. Run this once if the tables are absent. For repeat practice use a fresh copy. Shared-session experiments need both connections pointing to the **same committed tables**. One row represents one order in a single currency.

```sql
CREATE TABLE customers_lab(id int PRIMARY KEY);
CREATE TABLE orders_lab(
 id int PRIMARY KEY,
 customer_id int NOT NULL REFERENCES customers_lab(id),
 amount decimal(12,2) NOT NULL CHECK(amount>=0),
 state varchar(12) NOT NULL,
 placed date NOT NULL
);
INSERT INTO customers_lab(id) VALUES (1),(2),(3);
INSERT INTO orders_lab(id,customer_id,amount,state,placed) VALUES
 (1,1,40,'paid','20260101'),
 (2,1,40,'pending','20260102'),
 (3,2,80,'paid','20260103'),
 (4,2,20,'cancelled','20260104');
```

Predict the outcome before execution.

```sql
-- PostgreSQL
CREATE TABLE audit_lab(id int, before_state text, after_state text);
CREATE FUNCTION log_lab() RETURNS trigger LANGUAGE plpgsql AS $$ BEGIN INSERT INTO audit_lab VALUES(OLD.id,OLD.state,NEW.state); RETURN NEW; END; $$;
CREATE TRIGGER track_lab AFTER UPDATE OF state ON orders_lab FOR EACH ROW WHEN (OLD.state IS DISTINCT FROM NEW.state) EXECUTE FUNCTION log_lab();
UPDATE orders_lab SET state='paid' WHERE id IN (1,2);
```

### Check your prediction

Only ID 2 changed state. SELECT * FROM audit_lab should show (2,pending,paid). Repeat the update and verify no additional audit row.

### Failure modes and trade-offs

A trigger extends write latency and can recurse through related tables. Avoid recording unnecessary personal fields. Test bulk updates.

## Interview practice

### 30 seconds · What happens when a single statement edits many rows?

A trigger invokes database logic on a defined event. PostgreSQL can fire per row or statement.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Would the trigger log failed changes?**

The audit insert participates in the same transaction. Rollback removes it. Failed access attempts need a separately governed audit channel.

### Five minutes · Design review

**Scenario** — Package a validated state transition and demonstrate duplicate protection.

**Sample design answer** — I would expose one controlled transition to paid, reject unexpected prior state and save the request outcome. If an audit insert fails I need an explicit decision on whether payment state may commit. I would test that decision with an induced failure.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. A trigger extends write latency and can recurse through related tables. |
| 3–4 min | Compare a second approach using what you learned about arguments and execution privileges. |
| 4–5 min | Say how you would scope procedural variables and identify one result that would change your decision. |

## Independent assignment

Add event time and database principal. Explain why a pooled service login may fail to identify the end user.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Add `recorded_at timestamptz DEFAULT clock_timestamp()` and `actor name DEFAULT current_user` in PostgreSQL. Change the audit INSERT to name its three original columns explicitly. For end-user attribution include a trusted request identifier linked to a protected application audit log.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 41.10. Trigger Functions](https://www.postgresql.org/docs/current/plpgsql-trigger.html) · 8 min

Focus on **NEW, OLD and return rules**. For interviews, be ready to predict row-trigger effects.

### 🟡 Recommended Reading

[PostgreSQL 19: CREATE FUNCTION](https://www.postgresql.org/docs/current/sql-createfunction.html) · 12 min

Focus on **arguments and execution privileges**. For interviews, be ready to choose a safe function interface.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 41.2. Structure of PL/pgSQL](https://www.postgresql.org/docs/current/plpgsql-structure.html) · 18 min

Focus on **blocks and declarations**. For interviews, be ready to scope procedural variables.

## Revision and progress

**Recall cue** — Would the trigger log failed changes?  
**Key point** — The audit insert participates in the same transaction.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-03-Lesson-01-Functions-Procedures-and-Error-Handling.md) · [Next Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-03-Lesson-03-Project-03-Idempotent-Checkout.md)
