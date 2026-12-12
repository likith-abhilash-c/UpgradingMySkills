# 08.02 — Entra permissions, consent and governance

**Level 03** · Enterprise identity providers · Week 15–17

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-08-Lesson-01-Entra-tenants-and-application-identities.md) · [Next lesson](IAM-Phase-08-Lesson-03-Keycloak-realms-and-clients.md)

## How it works

Delegated access involves a signed-in user. Application permissions support app-only access and generally require administrator consent. MSAL handles token acquisition for Microsoft identity scenarios. Microsoft Graph is a resource API. Conditional Access evaluates access conditions, Identity Protection supplies risk signals and PIM manages privileged activation.

**Flow**

> Client using MSAL → Entra token for Graph → Graph permission check → permitted data

## Reading

- [Microsoft Entra application objects and service principals](https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals)
- [Microsoft client credentials](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-client-creds-grant-flow)

## Practice

Compare reading your own profile with an unattended directory report. Identify scopes, app roles and consent owner. Design guest collaboration through B2B and contrast it with a customer-facing External ID scenario. Keep this a design exercise if licensed features are unavailable.

## Interview rehearsal

**Does administrator consent make every user an administrator?**

No. Consent grants specified access to an application. User privileges and resource authorization still matter.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
