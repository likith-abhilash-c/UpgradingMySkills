# 10.03 — Gateways, BFFs and service identities

**Level 03** · Multi-tenant and microservices security · Week 20–21

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-10-Lesson-02-Enterprise-onboarding-and-customer-SSO.md) · [Next lesson](IAM-Phase-10-Lesson-04-Project-9-Multi-tenant-SaaS.md)

## How it works

A backend for frontend (BFF) can retain OAuth tokens on the server and use a protected browser session. A gateway handles shared checks. Each service still enforces business permissions. Mutual TLS authenticates both channel peers. Workload credentials identify a service, while delegated tokens can carry user context.

**Flow**

> Browser → BFF → gateway → leave service → scoped downstream payroll API

## Reading

- [RFC 8693 · token exchange](https://www.rfc-editor.org/rfc/rfc8693.html)
- [Microsoft client credentials](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-client-creds-grant-flow)
- [OWASP REST security](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)

## Practice

Draw separate paths for an interactive leave approval and a scheduled report. Label cookies, CSRF checks, audiences, mTLS peers and service identities. Decide where token exchange is necessary.

## Interview rehearsal

**Why keep authorization inside services?**

The service understands the record, ownership and business rules that a gateway may not have.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
