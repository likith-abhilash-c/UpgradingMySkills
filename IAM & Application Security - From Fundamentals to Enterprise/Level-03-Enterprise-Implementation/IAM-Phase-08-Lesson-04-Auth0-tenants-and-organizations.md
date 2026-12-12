# 08.04 — Auth0 tenants and organizations

**Level 03** · Enterprise identity providers · Week 15–17

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-08-Lesson-03-Keycloak-realms-and-clients.md) · [Next lesson](IAM-Phase-08-Lesson-05-Project-7-Compare-identity-providers.md)

## How it works

An Auth0 tenant contains applications, APIs and connections. An Organization represents a business customer within a B2B application. Universal Login hosts sign-in. Connections specify identity sources. Actions can extend supported flows. The Management API is an administrative interface.

**Flow**

> Organization selection → enabled connection → Universal Login → app checks organization and permissions

## Reading

- [Auth0 Organizations](https://auth0.com/docs/manage-users/organizations)
- [OWASP multi-tenant security](https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html)

## Practice

Sketch two customer organizations with different enterprise connections. Register a test app and API if available. Separate interactive login from a machine-to-machine integration. Model an action that adds minimal context and document plan-dependent features.

## Interview rehearsal

**Does organization membership automatically authorize payroll access?**

No. Membership establishes context. The API must still verify permissions and the tenant owning the record.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
