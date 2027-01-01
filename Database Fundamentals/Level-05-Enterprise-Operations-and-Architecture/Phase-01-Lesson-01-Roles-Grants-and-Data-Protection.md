# 05.01.01 · Roles Grants and Data Protection

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Performance-and-Application-Engineering/Phase-03-Lesson-03-Project-04-Performance-Investigation.md) · [Next Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-01-Lesson-02-Multi-Tenancy-and-Row-Security.md)

**⬜ Not Started** · 2.5 h · Advanced · Interview priority **High**

**Prerequisite** — Project 04 Performance Investigation  
**Phase** — Access control and releases

## The question to answer

**How should support staff inspect orders without changing them?**

Authentication establishes identity. Authorization controls allowed operations. Group privileges in roles. Keep object ownership separate from runtime accounts and expose narrow projections.

## Learning objectives

- Explain how to trace effective rights.
- Demonstrate the result below and defend your answer to “Is masking equivalent to restricting access?”

## How it works

In SQL Server a server login can map to a database user. PostgreSQL roles can own objects, inherit grants or log in. Access depends on membership, schema access and object permissions. Use encrypted transport with server identity verification, protected backups and managed secrets.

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
-- PostgreSQL, table owner in a private lab
REVOKE ALL ON orders_lab FROM PUBLIC;
SELECT has_table_privilege(current_user,'orders_lab','SELECT');
```

### Check your prediction

The owner normally retains SELECT. With an authorized lab administrator create a NOLOGIN reader role, grant schema USAGE and SELECT on a reporting view only, then test through a separate restricted identity.

### Failure modes and trade-offs

REVOKE on one path cannot cancel another inherited grant. Encryption at rest cannot prevent an authorized query from reading plaintext.

## Interview practice

### 30 seconds · How should support staff inspect orders without changing them?

Authentication establishes identity. Authorization controls allowed operations.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Is masking equivalent to restricting access?**

Masking changes presentation. Underlying permissions and alternate queries still matter. Restrict the accessible columns and audit sensitive reads.

### Five minutes · Design review

**Scenario** — Define a permission matrix and rehearse a compatible deployment.

**Sample design answer** — I would test the release using an ordinary service identity. A passing owner test can conceal a missing policy. Before rollout I would alternate tenants on one reused connection and verify both read and write isolation.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. REVOKE on one path cannot cancel another inherited grant. |
| 3–4 min | Compare a second approach using what you learned about object rights and role grants. |
| 4–5 min | Say how you would separate login from permissions and identify one result that would change your decision. |

## Independent assignment

Build a matrix for reader, writer, migration owner and backup operator. Include denied updates, grant review, key recovery and redacted audit evidence.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

A reader can select a safe view. A writer may execute a payment operation. A deployer applies migrations. A recovery operator can restore protected backups to approved targets. Verify denials using each actual role, since inherited privileges can exceed the intended matrix.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 5.9. Privileges](https://www.postgresql.org/docs/current/ddl-priv.html) · 8 min

Focus on **ownership and privilege types**. For interviews, be ready to trace effective rights.

### 🟡 Recommended Reading

[PostgreSQL 19: GRANT](https://www.postgresql.org/docs/current/sql-grant.html) · 12 min

Focus on **object rights and role grants**. For interviews, be ready to construct a minimal permission set.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: Chapter 21. Database Roles](https://www.postgresql.org/docs/current/user-manag.html) · 18 min

Focus on **role membership**. For interviews, be ready to separate login from permissions.

## Revision and progress

**Recall cue** — Is masking equivalent to restricting access?  
**Key point** — Masking changes presentation.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Performance-and-Application-Engineering/Phase-03-Lesson-03-Project-04-Performance-Investigation.md) · [Next Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-01-Lesson-02-Multi-Tenancy-and-Row-Security.md)
