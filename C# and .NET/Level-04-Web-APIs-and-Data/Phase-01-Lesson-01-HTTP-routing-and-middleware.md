[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-03-Runtime-and-Concurrency/Phase-04-Lesson-02-Project-3-Bounded-import-worker.md) · [Next Lesson →](../Level-04-Web-APIs-and-Data/Phase-01-Lesson-02-Contracts-validation-and-OpenAPI.md)

# 25 · HTTP routing and middleware

**Level 04 / Phase 01 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Project 3 Bounded import worker |
| Time including practice | 5 hours |
| Difficulty | Intermediate to advanced |
| Interview importance | High |

## Learning objective

**Why can a valid URL still return the wrong response?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

An HTTP request carries a method, target, headers and optional body. Middleware can handle it or invoke the next component. Routing matches endpoint patterns and constraints. Minimal APIs bind route values to handler parameters.

## How it works

Request → outer middleware → route handler → response unwinds through middleware. A terminal component can short-circuit the rest. Response headers must be set before the body starts.


## Prediction and implementation

Use dotnet new web in a fresh directory. Replace Program.cs, run dotnet run and use the listening address printed by the host. Predict the outcome before reading the explanation.

```csharp
var app = WebApplication.CreateBuilder(args).Build();
app.Use(async (ctx,next) => { ctx.Response.Headers["X-Lab"]="yes"; await next(); });
app.MapGet("/orders/{id:int}", (int id) => Results.Ok(new { id }));
app.Run();
```

**Expected behavior** — GET /orders/7 returns 200 with an id of 7. GET /orders/x fails the route constraint and returns 404. Inspect the response header in both cases.

## Production scenario and troubleshooting

A catch-all component can swallow endpoints. Log the selected endpoint and status without logging sensitive bodies. Register exception handling early so it wraps later failures.

## Practical assignment

Add POST on the same path. Verify GET, POST and an unsupported method with curl.exe -i. Remove await next() temporarily and explain the missing body.

## Interview rehearsal and assessment

**Opening question** — Why can a valid URL still return the wrong response?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Does HTTP PUT guarantee only one physical execution?

**Sample answer** — Idempotency concerns the intended effect of repeating the request. Logging can occur on every attempt. A replace operation should converge on the same representation for equivalent requests.

## Reading plan

### 🔴 Mandatory Reading

[ASP.NET Core middleware](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/middleware/?view=aspnetcore-11.0) · 12 min for selected material

Focus on **Create a middleware pipeline with WebApplication**. Use the terminology to answer in an interview — Why can a valid URL still return the wrong response?

### 🟡 Recommended Reading

[Minimal APIs quick reference](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis?view=aspnetcore-11.0) · 10 min for selected material

Focus on **WebApplication**. Connect the reading to this follow-up in an interview — Does HTTP PUT guarantee only one physical execution?

### 🟢 Advanced and Optional Reading

[Routing in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/routing?view=aspnetcore-11.0) · 15 min for selected material

Focus on **Short-circuit middleware after routing**. Use the source to evaluate this design concern in an interview — A catch-all component can swallow endpoints.

## Quick revision

- An HTTP request carries a method, target, headers and optional body.
- GET /orders/7 returns 200 with an id of 7.
- A catch-all component can swallow endpoints.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-03-Runtime-and-Concurrency/Phase-04-Lesson-02-Project-3-Bounded-import-worker.md) · [Next Lesson →](../Level-04-Web-APIs-and-Data/Phase-01-Lesson-02-Contracts-validation-and-OpenAPI.md)
