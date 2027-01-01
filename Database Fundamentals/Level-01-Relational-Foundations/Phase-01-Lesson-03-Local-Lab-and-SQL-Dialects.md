# 01.01.03 · Local Lab and SQL Dialects

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Relational-Foundations/Phase-01-Lesson-02-Clients-Servers-and-Sessions.md) · [Next Lesson](../Level-01-Relational-Foundations/Phase-02-Lesson-01-Rows-Types-and-Precision.md)

**⬜ Not Started** · 1 h · Beginner · Interview priority **Core**

**Prerequisite** — Clients Servers and Sessions  
**Phase** — Databases and tools

## The question to answer

**How do you prove which engine executed a query?**

A dialect is an engine's variation of SQL. Record the server version separately from the client build and the database compatibility settings.

## Learning objectives

- Explain how to verify the target before running SQL.
- Demonstrate the result below and defend your answer to “Does installing SSMS install the engine?”

## How it works

Use a local development instance. In SSMS connect to Database Engine and select a personal practice database. In pgAdmin select a personal database and open Query Tool. If absent, use the installers in the guide and create a disposable database named shop_lab through the database context menu. Reconnect directly to it.

## Guided lab

Only run the block for your engine.

```sql
-- PostgreSQL
SELECT version(), current_database();
-- SQL Server
SELECT @@VERSION, DB_NAME();
```

### Check your prediction

Record the version strings and confirm shop_lab. Execute SELECT 2 + 3 AS total in both. Expect 5.

### Failure modes and trade-offs

GO is understood by tools such as SSMS. Sending it in an application command can produce a syntax error. PostgreSQL connections select a database at connection time.

## Interview practice

### 30 seconds · How do you prove which engine executed a query?

A dialect is an engine's variation of SQL. Record the server version separately from the client build and the database compatibility settings.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Does installing SSMS install the engine?**

The management client connects to an instance. Check for an available engine and valid endpoint separately. A working editor alone proves very little.

### Five minutes · Design review

**Scenario** — Draw the path from an editor to a persisted order and demonstrate two independent connections.

**Sample design answer** — A cashier should submit an order ID, not a row position in an export. I would show both clients reaching one writer, where a uniqueness rule arbitrates competing inserts. After a timeout I would look up that ID before assuming failure.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. GO is understood by tools such as SSMS. |
| 3–4 min | Compare a second approach using what you learned about connection and prompt. |
| 4–5 min | Say how you would separate instance setup from database creation and identify one result that would change your decision. |

## Independent assignment

Write a setup note with one failed connection symptom. Separate an unavailable service from a wrong database selection.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

If a query runs against the wrong database, the server and authentication steps already succeeded. Select the correct database or reconnect. If no session opens, first check the intended endpoint and service availability. Avoid changing table definitions to fix a connection failure.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[Connect and Query SQL Server Using SSMS](https://learn.microsoft.com/en-us/ssms/quickstarts/ssms-connect-query-sql-server) · 8 min

Focus on **connection dialog and query execution**. For interviews, be ready to verify the target before running SQL.

### 🟡 Recommended Reading

[PostgreSQL 19: 1.4. Accessing a Database](https://www.postgresql.org/docs/current/tutorial-accessdb.html) · 12 min

Focus on **connection and prompt**. For interviews, be ready to verify the active database.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 1.3. Creating a Database](https://www.postgresql.org/docs/current/tutorial-createdb.html) · 18 min

Focus on **database names and privileges**. For interviews, be ready to separate instance setup from database creation.

## Revision and progress

**Recall cue** — Does installing SSMS install the engine?  
**Key point** — The management client connects to an instance.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Relational-Foundations/Phase-01-Lesson-02-Clients-Servers-and-Sessions.md) · [Next Lesson](../Level-01-Relational-Foundations/Phase-02-Lesson-01-Rows-Types-and-Precision.md)
