# 08.03 — Keycloak realms and clients

**Level 03** · Enterprise identity providers · Week 15–17

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-08-Lesson-02-Entra-permissions-consent-and-governance.md) · [Next lesson](IAM-Phase-08-Lesson-04-Auth0-tenants-and-organizations.md)

## How it works

A realm groups users, clients and configuration. Realm roles span the realm. Client roles belong to one client. Client scopes and protocol mappers influence issued claims. Brokering delegates sign-in to another IdP. User federation connects an external store such as LDAP.

**Flow**

> Test realm → client and role mapping → authentication flow → application claims

## Reading

- [Keycloak administration guide](https://www.keycloak.org/docs/latest/server_admin/)

## Practice

Start a disposable local Keycloak container using the official guide. Create a realm, web client, test group and two users. Map a client role and inspect only dummy claims. Locate authentication flows, login themes and Admin REST API responsibilities. Keep administrative access separate.

## Interview rehearsal

**Why is a role missing from a token?**

Check effective assignments, the intended client, role scope and protocol mapper configuration before changing the application.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
