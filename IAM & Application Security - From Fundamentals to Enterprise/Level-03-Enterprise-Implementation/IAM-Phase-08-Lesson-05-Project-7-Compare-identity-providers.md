# 08.05 — Project 7 - Compare identity providers

**Level 03** · Enterprise identity providers · Week 15–17

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-08-Lesson-04-Auth0-tenants-and-organizations.md) · [Next lesson](IAM-Phase-09-Lesson-01-OWASP-and-application-security-requirements.md)

## How it works

Keep application policy stable while changing provider configuration. Normalize validated identities into an internal user ID and memberships. Keep issuer-specific claim mapping at the integration boundary.

**Flow**

> Provider adapter → validated external identity → internal ID → common policy

## Reading

- [Keycloak administration guide](https://www.keycloak.org/docs/latest/server_admin/)
- [Microsoft Entra application objects and service principals](https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals)
- [Auth0 Organizations](https://auth0.com/docs/manage-users/organizations)

## Practice

Use the same employee portal with Keycloak, Entra ID and Auth0 configurations. Compare issuer, discovery, callback registration, scopes, role mapping, logout, audit events and recovery. Record which rows were tested and which are design-only. Never commit client secrets.

## Interview rehearsal

**What should remain unchanged when switching providers?**

Business authorization and ownership rules. Provider metadata, claim mappings and lifecycle integrations need explicit review.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
