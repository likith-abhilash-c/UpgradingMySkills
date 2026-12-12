# 10.01 — Tenant boundaries and data isolation

**Level 03** · Multi-tenant and microservices security · Week 20–21

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-09-Lesson-04-Project-8-Secure-REST-API.md) · [Next lesson](IAM-Phase-10-Lesson-02-Enterprise-onboarding-and-customer-SSO.md)

## How it works

A single-tenant deployment serves one customer per isolated environment. A shared deployment needs tenant-aware checks across storage, caches and jobs. Resolve tenant context from trusted membership and verify the requested tenant. Row-level security can provide an additional database boundary.

**Flow**

> Verified identity → membership check → tenant context → scoped query and cache key

## Reading

- [OWASP multi-tenant security](https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html)

## Practice

Compare a shared schema with tenant IDs, separate schemas and separate databases. Seed two test organizations with the same local record number. Check list, detail, export, cache and background processing isolation.

## Interview rehearsal

**Why is a tenant value in a request insufficient?**

It expresses the desired context. The server must establish that the caller belongs to it and can act there.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
