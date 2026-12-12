# 12.01 — Capstone design and decisions

**Level 04** · Capstone and interview preparation · Week 24–26

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-11-Lesson-05-Architecture-review-for-100-applications.md) · [Next lesson](IAM-Phase-12-Lesson-02-Capstone-implementation-and-verification.md)

## How it works

Build an employee SaaS portal with two organizations. Start with a few business invariants. Every payslip belongs to one organization and employee. A manager cannot approve their own leave. Offboarding must remove effective access within a defined objective.

**Flow**

> Web client → BFF → employee and tenant APIs → policy checks → PostgreSQL and Redis → audit

## Reading

- [OWASP multi-tenant security](https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html)
- [OWASP threat modeling](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html)
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)

## Practice

Deliver a context diagram, sign-in sequence, schema, authorization matrix and threat model. Choose Keycloak or Entra ID and explain the decision. Document local or federated registration, MFA, passkeys, organization SSO, SCIM and machine access. Mark optional features explicitly.

## Interview rehearsal

**What is the most important design invariant?**

Choose one measurable rule, such as no cross-tenant data release. Explain where it is enforced and how you will verify it.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
