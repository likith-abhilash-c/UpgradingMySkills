# 08.01 — Entra tenants and application identities

**Level 03** · Enterprise identity providers · Week 15–17

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](../Level-02-Modern-Authentication-and-Authorization/IAM-Phase-07-Lesson-04-Project-6-Two-applications-and-MFA.md) · [Next lesson](IAM-Phase-08-Lesson-02-Entra-permissions-consent-and-governance.md)

## How it works

A tenant is a directory boundary. An app registration defines an application object in its home tenant. A service principal represents the application locally in a tenant. Enterprise applications expose these local instances. A managed identity is a special service principal with credentials managed by Azure.

**Flow**

> Home application object → service principal in tenant A and tenant B → local assignments

## Reading

- [Microsoft Entra application objects and service principals](https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals)

## Practice

In a sandbox, compare App registrations and Enterprise applications. Record the purpose of tenant ID, application client ID and each object ID using aliases. Map users, groups and app roles. Sketch a managed identity separately.

## Interview rehearsal

**Why can one application have several service principals?**

Different tenants need local representations with their own grants and assignments.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
