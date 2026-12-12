# 01.02 — HTTP, HTTPS and trust boundaries

**Level 01** · IAM fundamentals · Week 1

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-01-Lesson-01-Introduction-to-Identity-and-Access-Management.md) · [Next lesson](IAM-Phase-01-Lesson-03-Principals-and-resource-decisions.md)

## How it works

A browser sends a method, path, headers and sometimes a body. A server replies with a status, headers and optional content. HTTP requests are independent. HTTPS adds TLS to protect data in transit and normally authenticate the server. If a proxy terminates TLS, the next connection needs its own protection.

**Flow**

> Browser → HTTPS → reverse proxy → API → employee store

## Reading

- [MDN overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)
- [OWASP TLS](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)

## Practice

Sketch GET /me. Mark who can read each hop, where the server certificate is checked and where the API obtains the employee ID. Compare an anonymous request with an authenticated one.

## Interview rehearsal

**Does HTTPS prove the caller is an employee?**

No. A protected channel can carry an anonymous request. The application still needs identity evidence and an access decision.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
