# 04.03.01 · Parameters Permissions and Injection Prevention

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Performance-and-Application-Engineering/Phase-02-Lesson-03-Monitoring-Waits-and-Regression-Triage.md) · [Next Lesson](../Level-04-Performance-and-Application-Engineering/Phase-03-Lesson-02-Connection-Pools-ORM-and-N-Plus-One.md)

**⬜ Not Started** · 2 h · Advanced · Interview priority **High**

**Prerequisite** — Monitoring Waits and Regression Triage  
**Phase** — Application integration

## The question to answer

**How should a search API handle values and dynamic sort options?**

Bind user values as data through a driver. Select identifier fragments such as sort columns from a fixed application mapping. Grant the service only operations it requires.

## Learning objectives

- Explain how to explain the boundary between data and SQL syntax.
- Demonstrate the result below and defend your answer to “Is a prepared statement an authorization check?”

## How it works

The application supplies SQL structure and values separately. The driver manages type encoding. The engine evaluates the value in a parameter position. A procedure can still be unsafe if it concatenates input into executable text.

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
-- PostgreSQL demonstration of parameter positions
PREPARE search_lab(varchar) AS SELECT id FROM orders_lab WHERE state=$1 ORDER BY id;
EXECUTE search_lab('paid');
```

### Check your prediction

Expect 1 and 3. In a driver use its own placeholder syntax and pass an argument collection. Verify an apostrophe in a value is handled as ordinary data.

### Failure modes and trade-offs

Escaping by hand is fragile. Parameters cannot substitute an arbitrary table name. Avoid logging connection strings or raw customer searches.

## Interview practice

### 30 seconds · How should a search API handle values and dynamic sort options?

Bind user values as data through a driver. Select identifier fragments such as sort columns from a fixed application mapping.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Is a prepared statement an authorization check?**

No. The caller may still request another tenant's valid ID. Enforce identity and scope separately and test a valid but forbidden value.

### Five minutes · Design review

**Scenario** — Review a data access change for input handling, connection lifetime and latency.

**Sample design answer** — I would trace a complete page load, counting queries and time waiting for a connection. If one query per child dominates, I would batch the keys, preserve authorization filters and compare both response bytes and tail latency.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. Escaping by hand is fragile. |
| 3–4 min | Compare a second approach using what you learned about PQexecParams. |
| 4–5 min | Say how you would review stored code for unsafe input handling and identify one result that would change your decision. |

## Independent assignment

Design a filter contract with two permitted sorts. Reject unknown sort names, cap page size and test a read-only role.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Map newest to placed DESC,id DESC and largest to amount DESC,id ASC. Accept only these map keys. Bind the status and validate a page size from 1 to 100. Deny a write in a dedicated reader-role test and verify no data changed.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[SQL Injection Prevention - OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) · 8 min

Focus on **prepared statements and allow-list validation**. For interviews, be ready to explain the boundary between data and SQL syntax.

### 🟡 Recommended Reading

[PostgreSQL 19: 32.3. Command Execution Functions](https://www.postgresql.org/docs/current/libpq-exec.html) · 12 min

Focus on **PQexecParams**. For interviews, be ready to identify the value binding boundary.

### 🟢 Advanced and Optional Reading

[SQL Injection - SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/security/sql-injection) · 18 min

Focus on **typed parameters and dynamic SQL**. For interviews, be ready to review stored code for unsafe input handling.

## Revision and progress

**Recall cue** — Is a prepared statement an authorization check?  
**Key point** — No.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Performance-and-Application-Engineering/Phase-02-Lesson-03-Monitoring-Waits-and-Regression-Triage.md) · [Next Lesson](../Level-04-Performance-and-Application-Engineering/Phase-03-Lesson-02-Connection-Pools-ORM-and-N-Plus-One.md)
