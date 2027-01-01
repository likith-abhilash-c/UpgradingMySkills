# 05.02.03 · Tenant isolation and policy tests

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-02-XSS-CSRF-and-CORS.md) · [Next Lesson](Phase-03-Lesson-01-Feature-boundaries-and-modular-monoliths.md)

**⬜ Not Started** · Advanced · 6 h including practice · High interview priority

**Prerequisite** — [XSS CSRF and CORS](Phase-02-Lesson-02-XSS-CSRF-and-CORS.md)

## The problem

A valid agent requests a ticket belonging to another organization.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Production readiness lab**.

## How it works

Multi-tenancy shares infrastructure while preserving data boundaries.

Derive the active tenant from verified membership. Scope reads, updates, background jobs and cache keys. Composite keys can prevent cross-tenant foreign references. PostgreSQL row security adds a policy layer but table owners and privileged roles can bypass it. Test with the actual application role.

## Worked example

Use a disposable PostgreSQL database. Run dependent examples after the schema lesson.

```sql
CREATE TABLE scoped_ticket(tenant_id bigint, id bigint, title text NOT NULL,
 PRIMARY KEY(tenant_id,id));
ALTER TABLE scoped_ticket ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_scope ON scoped_ticket
 USING (tenant_id = current_setting('app.tenant',true)::bigint)
 WITH CHECK (tenant_id = current_setting('app.tenant',true)::bigint);
```

### Predict, then check

In a disposable database set a validated tenant via transaction-local set_config on the same pooled connection. USING filters existing rows and WITH CHECK limits proposed rows. Missing scope should deny access or fail closed. The service must control the setting.

## Troubleshooting drill

Session-scoped settings can leak across pooled requests. Use transaction-local scope, rollback failures and release clients. Test ordinary roles without ownership or BYPASSRLS. Do not rely on client-provided tenant IDs.

## Practical assignment · Production readiness lab

Seed two tenants with the same local ticket ID. Alternate reads through a one-connection pool. Verify foreign data never appears and cross-tenant inserts fail. Repeat for export and cached results.

## Interview rehearsal

**Where else can tenant information leak?**

**30 seconds** — Search indexes, analytics exports, logs, shared HTML, notification topics and backups need the same isolation assumptions as the transactional database.

**Two-minute answer outline** — I would use two tenants with identical local IDs as a regression fixture. That exposes a missing tenant predicate more reliably than a dataset with globally unique IDs.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would carry verified scope through service, query, cache and asynchronous event. I would exercise pooled connections under the ordinary application role and verify both read and write isolation, including failure paths.

**Interviewer follow-up** — What protection is lost when tests run as the table owner?

## Reading path

- **🔴 Mandatory reading** · [OWASP Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · 15 min
  - Focus on deny by default. For interviews, be ready to enforce per-resource permissions.

- **🟡 Recommended reading** · [Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) · 12 min
  - Focus on policies and roles. For interviews, be ready to test isolation.

- **🟢 Advanced and optional reading** · [Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) · 20 min
  - Focus on foreign keys and checks. For interviews, be ready to preserve invariants.

## Quick revision and self-check

> Multi-tenancy shares infrastructure while preserving data boundaries. Search indexes, analytics exports, logs, shared HTML, notification topics and backups need the same isolation assumptions as the transactional database.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-02-XSS-CSRF-and-CORS.md) · [Next Lesson](Phase-03-Lesson-01-Feature-boundaries-and-modular-monoliths.md)
