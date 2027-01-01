# 05.01.02 · Multi Tenancy and Row Security

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-01-Lesson-01-Roles-Grants-and-Data-Protection.md) · [Next Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-01-Lesson-03-Online-Changes-and-Release-Safety.md)

**⬜ Not Started** · 2.5 h · Advanced · Interview priority **High**

**Prerequisite** — Roles Grants and Data Protection  
**Phase** — Access control and releases

## The question to answer

**How can one missed WHERE clause expose another tenant's orders?**

Shared-table tenancy stores a tenant discriminator with every protected fact. Row policies enforce visibility and write checks in the database. Separate databases give stronger operational separation at higher management cost.

## Learning objectives

- Explain how to test isolation as an ordinary user.
- Demonstrate the result below and defend your answer to “What if two tenants choose order 10?”

## How it works

Derive tenant identity from trusted authentication. Put tenant_id in relevant unique and foreign keys. PostgreSQL USING limits existing rows and WITH CHECK limits new values. With row security enabled and no applicable policy, ordinary access defaults to denial.

## Guided lab

Predict the outcome before execution.

```sql
-- PostgreSQL, policy definition
CREATE TABLE tenant_lab(tenant_name name, id int, PRIMARY KEY(tenant_name,id));
ALTER TABLE tenant_lab ENABLE ROW LEVEL SECURITY;
CREATE POLICY own_lab ON tenant_lab USING(tenant_name=current_user) WITH CHECK(tenant_name=current_user);
```

### Check your prediction

Use two ordinary roles with schema usage and table read/write grants. Each inserts its own ID 1. Each sees one row and a cross-role insert fails. Run only where lab role administration is permitted.

### Failure modes and trade-offs

Owners usually bypass PostgreSQL row policies, as do superusers and BYPASSRLS roles. A shared pool login identifies the service. A caller-controlled tenant setting is unsafe as proof of identity.

## Interview practice

### 30 seconds · How can one missed WHERE clause expose another tenant's orders?

Shared-table tenancy stores a tenant discriminator with every protected fact. Row policies enforce visibility and write checks in the database.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**What if two tenants choose order 10?**

Use (tenant_id,order_id) as a unique target and carry both fields into child references. An order_id-only join could otherwise combine distinct tenants.

### Five minutes · Design review

**Scenario** — Define a permission matrix and rehearse a compatible deployment.

**Sample design answer** — I would test the release using an ordinary service identity. A passing owner test can conceal a missing policy. Before rollout I would alternate tenants on one reused connection and verify both read and write isolation.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. Owners usually bypass PostgreSQL row policies, as do superusers and BYPASSRLS roles. |
| 3–4 min | Compare a second approach using what you learned about filter and block predicates. |
| 4–5 min | Say how you would choose a constraint for each invariant and identify one result that would change your decision. |

## Independent assignment

Design tests for reused connections, background exports and composite references. Compare per-tenant database restore with shared-table recovery.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

After tenant A finishes, reuse a physical connection for tenant B. Query without an application tenant filter and verify only B rows. Attempt a B child referencing an A-only parent and require rejection. Test a privileged export job independently from pooled traffic.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 5.10. Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) · 8 min

Focus on **policy examples and bypass behavior**. For interviews, be ready to test isolation as an ordinary user.

### 🟡 Recommended Reading

[Row-Level Security - SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/security/row-level-security) · 12 min

Focus on **filter and block predicates**. For interviews, be ready to distinguish read filtering from write enforcement.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 5.5. Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) · 18 min

Focus on **check, unique, primary and foreign keys**. For interviews, be ready to choose a constraint for each invariant.

## Revision and progress

**Recall cue** — What if two tenants choose order 10?  
**Key point** — Use (tenant_id,order_id) as a unique target and carry both fields into child references.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-01-Lesson-01-Roles-Grants-and-Data-Protection.md) · [Next Lesson](../Level-05-Enterprise-Operations-and-Architecture/Phase-01-Lesson-03-Online-Changes-and-Release-Safety.md)
