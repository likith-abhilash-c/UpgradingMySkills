# 02.02 — Password hashing and credential storage

**Level 01** · User management and credentials · Week 2–3

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-02-Lesson-01-Registration-and-verification.md) · [Next lesson](IAM-Phase-02-Lesson-03-Login-policies-and-account-status.md)

## How it works

Encoding changes representation. Encryption is reversible with the appropriate key. Password hashing uses a deliberately expensive one-way function. A unique salt prevents equal passwords from routinely producing equal stored values. An optional pepper is a separate secret. Use a maintained password library and retain its algorithm and cost metadata.

**Flow**

> Password → library with fresh salt → encoded verifier → credential store

## Reading

- [OWASP password storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [NIST authentication and authenticator management](https://pages.nist.gov/800-63-4/sp800-63b.html)

## Practice

In a local test, use a library to hash the same dummy password twice. Verify both values with its verify method. Compare Argon2id, legacy bcrypt and PBKDF2 for environments with specific compliance requirements. Record how to upgrade a verifier after successful login.

## Interview rehearsal

**Why not encrypt passwords for later comparison?**

The application needs to verify a guess, not recover the original. A reversible store creates a decryption key that could expose all passwords.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
