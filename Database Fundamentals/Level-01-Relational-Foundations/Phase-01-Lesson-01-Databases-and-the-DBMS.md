# 01.01.01 · Databases and the DBMS

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../00-Start-Here.md) · [Next Lesson](../Level-01-Relational-Foundations/Phase-01-Lesson-02-Clients-Servers-and-Sessions.md)

**🟡 In Progress** · 1 h · Beginner · Interview priority **High**

**Prerequisite** — None. A pen and paper are enough.  
**Phase** — Databases and tools

## The question to answer

**Why does a shop need a database if it already has a spreadsheet?**

A database is an organized collection of data. A database management system (DBMS) is software that stores it, evaluates requests and enforces shared rules. SQL is a language for making those requests.

## Learning objectives

- Explain how to identify the fact represented by a row.
- Demonstrate the result below and defend your answer to “Is a CSV a relational database?”

## How it works

Imagine two cashiers selling the last ticket. Both can read one available seat. A shared engine can apply a conditional change as one operation and report which cashier succeeded. Merely storing a number centrally still allows a badly written application to overwrite it. A relational table describes facts with named columns. One row should have a precise meaning, called its grain.

```mermaid
flowchart LR
A[Cashier A] --> Engine
B[Cashier B] --> Engine
Engine --> Rules --> Storage
```

## Guided lab

### Read your first query

You can trace this one on paper. A **column** names an attribute, a **row** describes one instance, and a **key** distinguishes instances. Read the example from the inside out.

1. `VALUES` creates two temporary rows for this statement.
2. `AS v(order_id,amount)` gives the result a short name and labels each position.
3. `SELECT` chooses the columns to return. It leaves the source unchanged.

| order_id | amount |
|---:|---:|
|101|40|
|102|40|

Both purchases count. The total is 80. Treating equal amounts as duplicate orders would erase a real sale. In contrast, receiving order 101 twice calls for an identity check before counting it again. A database can hold many related tables. A DBMS manages the database, while a client such as SSMS displays results.

Predict the outcome before execution.

```sql
SELECT v.order_id, v.amount
FROM (VALUES (101,40),(102,40)) AS v(order_id,amount);
```

### Check your prediction

Sketch the two rows. The amounts match but the IDs identify different purchases. Remove order_id from the output and predict two identical values.

### Failure modes and trade-offs

A successful SELECT does not imply anything was saved. VALUES supplies data for this statement only. A file can be appropriate for a single immutable export.

## Interview practice

### 30 seconds · Why does a shop need a database if it already has a spreadsheet?

A spreadsheet works well for a small report. When two cashiers can sell the last ticket, I want one system enforcing the same rule on both sales. A DBMS can check and reserve the remaining ticket in a single operation so only one purchase succeeds.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Is a CSV a relational database?**

A CSV can represent one relation. Its syntax supplies no primary key enforcement, concurrent transaction manager or query optimizer. A program reading it can add some of these services.

### Five minutes · Design review

**Scenario** — Draw the path from an editor to a persisted order and demonstrate two independent connections.

**Sample design answer** — A cashier should submit an order ID, not a row position in an export. I would show both clients reaching one writer, where a uniqueness rule arbitrates competing inserts. After a timeout I would look up that ID before assuming failure.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. A successful SELECT does not imply anything was saved. |
| 3–4 min | Compare a second approach using what you learned about client and server processes. |
| 4–5 min | Say how you would choose a constraint for each invariant and identify one result that would change your decision. |

## Independent assignment

Draw a spreadsheet import where the same order occurs twice. Explain which rule would reject the second copy and why amount cannot be its key.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Import (101,40), (102,40), (101,40). Three input records describe two purchases if the third is a replay. Total 80 is correct only after checking identity. If the last amount were 45, flag the conflicting record for review instead of silently choosing one.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 2.2. Concepts](https://www.postgresql.org/docs/current/tutorial-concepts.html) · 8 min

Focus on **tables and rows**. For interviews, be ready to identify the fact represented by a row.

### 🟡 Recommended Reading

[PostgreSQL 19: 1.2. Architectural Fundamentals](https://www.postgresql.org/docs/current/tutorial-arch.html) · 12 min

Focus on **client and server processes**. For interviews, be ready to locate session state.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 5.5. Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) · 18 min

Focus on **check, unique, primary and foreign keys**. For interviews, be ready to choose a constraint for each invariant.

## Revision and progress

**Recall cue** — Is a CSV a relational database?  
**Key point** — A CSV can represent one relation.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../00-Start-Here.md) · [Next Lesson](../Level-01-Relational-Foundations/Phase-01-Lesson-02-Clients-Servers-and-Sessions.md)
