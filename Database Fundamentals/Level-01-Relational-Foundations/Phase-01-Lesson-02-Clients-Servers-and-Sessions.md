# 01.01.02 · Clients Servers and Sessions

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Relational-Foundations/Phase-01-Lesson-01-Databases-and-the-DBMS.md) · [Next Lesson](../Level-01-Relational-Foundations/Phase-01-Lesson-03-Local-Lab-and-SQL-Dialects.md)

**⬜ Not Started** · 1 h · Beginner · Interview priority **Core**

**Prerequisite** — Databases and the DBMS  
**Phase** — Databases and tools

## The question to answer

**Does closing SSMS shut down SQL Server?**

SSMS and pgAdmin are clients. SQL Server and PostgreSQL are engines. A session holds connection state while a database holds durable objects.

## Learning objectives

- Explain how to locate session state.
- Demonstrate the result below and defend your answer to “Can two users read different values from the same database?”

## How it works

The client locates an instance, negotiates a connection and authenticates. The engine checks access in a database and resolves names within schemas. A query window can reconnect, changing its session. Think of separate calls to the same service desk.

```mermaid
flowchart LR
SSMS --> SQLServer
pgAdmin --> PostgreSQL
psql --> PostgreSQL
```

## Guided lab

Only run the block for your engine.

```sql
-- PostgreSQL
SELECT current_database(), current_user, pg_backend_pid();
-- SQL Server
SELECT DB_NAME(), CURRENT_USER, @@SPID;
```

### Check your prediction

Run the matching line in two independent connections. Expect different active session IDs even if database and principal match.

### Failure modes and trade-offs

Two tabs may point at different servers. Check endpoint, database and principal before investigating missing objects. Session IDs can be reused.

## Interview practice

### 30 seconds · Does closing SSMS shut down SQL Server?

SSMS and pgAdmin are clients. SQL Server and PostgreSQL are engines.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Can two users read different values from the same database?**

Yes. They may query different schemas, use different predicates or hold different transaction snapshots. First verify the object and connection before suspecting corruption.

### Five minutes · Design review

**Scenario** — Draw the path from an editor to a persisted order and demonstrate two independent connections.

**Sample design answer** — A cashier should submit an order ID, not a row position in an export. I would show both clients reaching one writer, where a uniqueness rule arbitrates competing inserts. After a timeout I would look up that ID before assuming failure.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. Two tabs may point at different servers. |
| 3–4 min | Compare a second approach using what you learned about connection dialog and query execution. |
| 4–5 min | Say how you would separate client output from stored state and identify one result that would change your decision. |

## Independent assignment

Make a connection card for each engine with endpoint, database, client and version. Exclude passwords.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

A minimal card reads “local development instance / shop_lab / SSMS / server version from @@VERSION”. Open a second query connection. If the database differs, object names can resolve differently even when the login is identical.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 1.2. Architectural Fundamentals](https://www.postgresql.org/docs/current/tutorial-arch.html) · 8 min

Focus on **client and server processes**. For interviews, be ready to locate session state.

### 🟡 Recommended Reading

[Connect and Query SQL Server Using SSMS](https://learn.microsoft.com/en-us/ssms/quickstarts/ssms-connect-query-sql-server) · 12 min

Focus on **connection dialog and query execution**. For interviews, be ready to verify the target before running SQL.

### 🟢 Advanced and Optional Reading

[Query Tool — pgAdmin 4 9.20 documentation](https://www.pgadmin.org/docs/pgadmin4/latest/query_tool.html) · 18 min

Focus on **editor and result grid**. For interviews, be ready to separate client output from stored state.

## Revision and progress

**Recall cue** — Can two users read different values from the same database?  
**Key point** — Yes.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Relational-Foundations/Phase-01-Lesson-01-Databases-and-the-DBMS.md) · [Next Lesson](../Level-01-Relational-Foundations/Phase-01-Lesson-03-Local-Lab-and-SQL-Dialects.md)
