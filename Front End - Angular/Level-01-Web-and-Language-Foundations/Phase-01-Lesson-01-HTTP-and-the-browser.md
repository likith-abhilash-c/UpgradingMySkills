# 01.01.01 · HTTP and the browser

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson · start](../00-Start-Here.md) · [Next Lesson](Phase-01-Lesson-02-Semantic-HTML-and-accessible-forms.md)

**🟡 In Progress** · Beginner · 3 h including practice · High interview priority

**Prerequisite** — A browser with developer tools. No programming experience required.

## The problem

A ticket page opens but the list is blank. Which request actually failed?

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Ticket inbox**.

## How it works

A URL identifies a resource.

In https://desk.example/tickets?open=1 the scheme selects HTTPS, the host names the server and the path and query describe the target. A fragment stays in the browser. On a cold network visit DNS supplies an address, a connection is secured, then HTTP carries a method, target, headers and sometimes a body. Caches can skip network work. HTML describes a document. Parsing it may trigger separate CSS and script requests. JavaScript can later request JSON data. Each exchange has its own status and timing.

## Worked example

Read this as a wire-format illustration. Blank lines separate sections or exchanges.

```http
GET /api/tickets?open=1 HTTP/1.1
Host: desk.example
Accept: application/json

HTTP/1.1 200 OK
Content-Type: application/json

[]
```

### Predict, then check

The illustrative request and response describe success with an empty array. Accept states a preference. Content-Type describes what arrived. A missing route might return 404 and an unexpected server fault might return 500.

## Troubleshooting drill

A 200 response containing the application HTML can break JSON parsing. Inspect Network → Fetch/XHR → Response and compare its first characters with the expected array. Check the API path before changing the component.

## Practical assignment · Ticket inbox

Open DevTools before reloading a public page. Compare Document and one script or data request. Record method, path, status, type and timing without copying credentials. Draw the two exchanges and explain which could fail independently.

## Interview rehearsal

**Does a visible page prove the API works?**

**30 seconds** — The document can load from cache while a data request fails. I identify the exact failing URL, examine its status and body, then reproduce that exchange separately.

**Two-minute answer outline** — I would draw two arrows from the browser, one for the document and one for the data. A 200 on the first says nothing about the second. A 200 on both still leaves a contract question. An empty array, HTML and malformed JSON can all travel with the same status.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would trace navigation, script startup, the API exchange and rendering separately. If no API request appears I would inspect startup errors. If it arrived I would compare the body and the UI state. I would test an empty list, a denied request and HTML returned by mistake, then verify the UI distinguishes each case.

**Interviewer follow-up** — What does a 304 mean when no response body appears?

## Reading path

- **🔴 Mandatory reading** · [Overview of HTTP - HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview) · 15 min
  - Focus on messages and clients. For interviews, be ready to trace a complete exchange.

- **🟡 Recommended reading** · [HTTP response status codes - HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status) · 12 min
  - Focus on status families. For interviews, be ready to classify failures.

- **🟢 Advanced and optional reading** · [Using the Fetch API - Web APIs](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) · 20 min
  - Focus on response handling. For interviews, be ready to separate HTTP errors from network rejection.

## Quick revision and self-check

> A URL identifies a resource. The document can load from cache while a data request fails. I identify the exact failing URL, examine its status and body, then reproduce that exchange separately.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson · start](../00-Start-Here.md) · [Next Lesson](Phase-01-Lesson-02-Semantic-HTML-and-accessible-forms.md)
