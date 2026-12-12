# 10.04 — Project 9 - Multi-tenant SaaS

**Level 03** · Multi-tenant and microservices security · Week 20–21

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-10-Lesson-03-Gateways-BFFs-and-service-identities.md) · [Next lesson](../Level-04-Enterprise-Security-Architecture/IAM-Phase-11-Lesson-01-Directories-hybrid-identity-and-SCIM.md)

## How it works

Enforce tenant context throughout the entire request lifecycle, including delayed work. An export job must retain the correct organization and follow a documented policy for access changes before delivery.

**Flow**

> Tenant session → job creation → isolated queue context → export → authorized download

## Reading

- [OWASP multi-tenant security](https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html)
- [OWASP authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

## Practice

Build a two-organization version of the employee portal. Give one test user different roles in each. Add tenant-scoped queries, cache keys, audit fields and exports. Verify role changes, removal during an export and tenant switching. Deliver an isolation test matrix.

## Interview rehearsal

**Where can isolation fail outside SQL?**

Shared caches, search indexes, object storage, logs and background jobs may omit tenant context even when SQL queries are correct.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
