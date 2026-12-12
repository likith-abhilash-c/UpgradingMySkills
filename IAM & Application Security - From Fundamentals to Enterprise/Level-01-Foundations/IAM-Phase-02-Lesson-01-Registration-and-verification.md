# 02.01 — Registration and verification

**Level 01** · User management and credentials · Week 2–3

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-01-Lesson-04-Stateful-and-stateless-applications.md) · [Next lesson](IAM-Phase-02-Lesson-02-Password-hashing-and-credential-storage.md)

## How it works

Model account status explicitly. A pending account has limited access until it proves control of a contact channel. Email or mobile verification confirms control of that channel at that time. It does not establish legal identity. Keep profile fields separate from credentials and server-managed privileges.

**Flow**

> Register → pending → verify contact → active

## Reading

- [OWASP authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [NIST authentication and authenticator management](https://pages.nist.gov/800-63-4/sp800-63b.html)

## Practice

Draw Users, Profiles and Verification records with primary keys, purpose, expiry and consumption time. Model concurrent registration with a uniqueness constraint. Show that expired verification leaves the account pending.

## Interview rehearsal

**Why verify an address before trusting it for recovery?**

An unverified address could be wrong or belong to someone else. Recovery must rely on a previously established channel.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
