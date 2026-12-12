# 03.02 — Cookie scope and browser storage

**Level 01** · Sessions and cookies · Week 4–5

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-03-Lesson-01-Sessions-and-the-browser-cookie-jar.md) · [Next lesson](IAM-Phase-03-Lesson-03-CSRF-and-protected-operations.md)

## How it works

Secure limits transmission to secure connections. HttpOnly prevents direct access through browser scripts. SameSite influences cross-site sending. Omitting Domain makes a cookie host-only. Path controls delivery and is not an authorization boundary. Persistent cookies can survive browser restarts. Browser storage accessible to scripts has different exposure.

**Flow**

> Server sets attributes → browser checks destination and context → eligible cookies sent

## Reading

- [OWASP session management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [OWASP CSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)

## Practice

Annotate Set-Cookie: __Host-session=EXAMPLE, using separate attributes Path=/, Secure, HttpOnly and SameSite=Lax. Write the actual header with semicolon separators. Compare session and persistent expiry. Test normal sign-in and an external login redirect locally.

## Interview rehearsal

**Does HttpOnly prevent all misuse by scripts?**

No. It limits direct reading of the cookie. The browser can still send it with requests initiated by page scripts.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
