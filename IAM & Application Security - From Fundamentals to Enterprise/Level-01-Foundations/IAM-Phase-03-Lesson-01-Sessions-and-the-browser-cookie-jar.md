# 03.01 — Sessions and the browser cookie jar

**Level 01** · Sessions and cookies · Week 4–5

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-02-Lesson-05-Project-1-User-lifecycle-service.md) · [Next lesson](IAM-Phase-03-Lesson-02-Cookie-scope-and-browser-storage.md)

## How it works

A session associates later requests with an authenticated user. The server creates a new unpredictable ID after login and returns it with Set-Cookie. The browser attaches eligible cookies to later requests. Treat the ID as sensitive because possession may be sufficient to use the session.

**Flow**

> Login → create session → Set-Cookie → Cookie on next request → lookup

## Reading

- [OWASP session management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

## Practice

Use a local framework login and inspect cookie attributes in the browser. Sketch what stays on the server. Check that the session ID changes after sign-in or privilege elevation. Do not record real values.

## Interview rehearsal

**Why rotate the ID on login?**

It separates the anonymous session from the authenticated one so a pre-login identifier cannot keep authenticated authority.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
