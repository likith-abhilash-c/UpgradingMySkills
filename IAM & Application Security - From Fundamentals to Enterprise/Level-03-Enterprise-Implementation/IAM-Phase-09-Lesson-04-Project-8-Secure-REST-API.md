# 09.04 — Project 8 - Secure REST API

**Level 03** · API and application security · Week 18–19

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-09-Lesson-03-API-credentials-monitoring-and-operations.md) · [Next lesson](IAM-Phase-10-Lesson-01-Tenant-boundaries-and-data-isolation.md)

## How it works

Use an explicit contract for each endpoint. Specify its caller, fields, resource boundary, errors and logging. Keep the OpenAPI description and runtime enforcement aligned through tests.

**Flow**

> OpenAPI operation → middleware → business authorization → repository → audit

## Reading

- [OWASP REST security](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)

## Practice

Harden the local leave API. Add validation, rate limits, safe errors, security headers and dependency checks. Deliver tests for anonymous access, wrong permission, other employee data, invalid input and successful approval. Verify denied writes leave the database unchanged.

## Interview rehearsal

**What evidence would you show in an interview?**

A redacted policy matrix, one allowed test, one denied test and a trace showing where the decision was enforced.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
