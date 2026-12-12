# 10.02 — Enterprise onboarding and customer SSO

**Level 03** · Multi-tenant and microservices security · Week 20–21

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-10-Lesson-01-Tenant-boundaries-and-data-isolation.md) · [Next lesson](IAM-Phase-10-Lesson-03-Gateways-BFFs-and-service-identities.md)

## How it works

A person can be an administrator in one organization and a viewer in another. Store roles on memberships. Bind customer identity providers to verified organization configuration. A matching email domain alone is insufficient proof of membership.

**Flow**

> Customer onboarding → approved federation settings → verified login → organization membership → local role

## Reading

- [OWASP multi-tenant security](https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html)
- [Auth0 Organizations](https://auth0.com/docs/manage-users/organizations)

## Practice

Design Users, Organizations, Memberships and ProviderConnections. Model bring-your-own IdP onboarding, domain verification, invitation acceptance, tenant switching, membership removal and a safe recovery administrator.

## Interview rehearsal

**What changes when the user switches organizations?**

Re-evaluate membership, role, resource scope and cached data for the new organization. Never carry over administrative rights.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
