# 07.01 — SSO, federation and logout

**Level 02** · SSO, MFA and passwordless login · Week 13–14

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-06-Lesson-06-Project-5-Federated-login.md) · [Next lesson](IAM-Phase-07-Lesson-02-MFA-step-up-and-recovery.md)

## How it works

SSO is the experience of entering several applications after one sign-in. Federation is a trust arrangement between identity systems. Each app can create its own session while the IdP maintains another. Single Logout requires supported coordination across participants.

**Flow**

> App A → IdP sign-in → session A · App B → existing IdP session → session B

## Reading

- [Keycloak administration guide](https://www.keycloak.org/docs/latest/server_admin/)
- [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)

## Practice

Create a three-row table for app A, app B and IdP sessions. Predict what remains after local logout, provider logout and coordinated logout. Verify each prediction with test accounts.

## Interview rehearsal

**Why does a user sign back in without entering a password?**

The provider may still have a valid session and issue a fresh authentication result for the application.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
