# 11.01 — Directories, hybrid identity and SCIM

**Level 04** · Enterprise IAM and Zero Trust · Week 22–23

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](../Level-03-Enterprise-Implementation/IAM-Phase-10-Lesson-04-Project-9-Multi-tenant-SaaS.md) · [Next lesson](IAM-Phase-11-Lesson-02-IGA-PAM-and-access-certification.md)

## How it works

Active Directory Domain Services is a directory system. LDAP provides directory access. Kerberos uses tickets for authentication. Hybrid identity links on-premises and cloud identities. Synchronization copies selected attributes. SCIM standardizes HTTP operations on users and groups. Just-in-time provisioning creates records at sign-in.

**Flow**

> HR source → directory → provisioning service → downstream accounts → reconciliation

## Reading

- [RFC 7644 · SCIM](https://www.rfc-editor.org/rfc/rfc7644.html)
- [Keycloak administration guide](https://www.keycloak.org/docs/latest/server_admin/)

## Practice

Map create, transfer and termination events to a sample SCIM user and group. Define attribute ownership, a stable correlation key, retries and reconciliation. Compare sign-in-time creation with proactive removal for someone who never signs in again.

## Interview rehearsal

**Why is just-in-time provisioning insufficient for offboarding?**

A departed employee might never sign in again. A lifecycle event or reconciliation process must trigger downstream removal.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
