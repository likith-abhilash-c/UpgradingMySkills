[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-04-Web-APIs-and-Data/Phase-01-Lesson-01-HTTP-routing-and-middleware.md) · [Next Lesson →](../Level-04-Web-APIs-and-Data/Phase-02-Lesson-01-Identity-policies-and-resource-access.md)

# 26 · Contracts validation and OpenAPI

**Level 04 / Phase 01 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | HTTP routing and middleware |
| Time including practice | 5 hours |
| Difficulty | Intermediate to advanced |
| Interview importance | High |

## Learning objective

**How should a client distinguish invalid input from a missing order?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

A DTO is the public data contract. Binding converts request data into that shape. Validation checks business constraints. Problem Details represents errors consistently. OpenAPI describes operations and shapes for consumers.

## How it works

Read JSON → bind allowed fields → validate quantity → compute result or return structured errors. Controllers with ApiController can handle invalid model state automatically. Explicit guards make this minimal endpoint’s behavior visible.


## Prediction and implementation

Use dotnet new web in a fresh directory. Replace Program.cs, run dotnet run and use the listening address printed by the host. Predict the outcome before reading the explanation.

```csharp
var app = WebApplication.CreateBuilder(args).Build();
app.MapPost("/quotes", IResult (Quote q) =>
    q.Units <= 0 ? Results.ValidationProblem(new Dictionary<string,string[]>
    { ["units"] = ["Must be positive"] }) : Results.Ok(new { total = q.Units * 12m }));
app.Run();
record Quote(int Units);
```

**Expected behavior** — POST application/json with {"units":2} gives total 24. Zero produces a 400 validation response with an errors entry. Malformed JSON can fail before the handler runs.

## Production scenario and troubleshooting

Binding persistence entities can expose unintended fields. Allowlist client inputs, keep internal stack traces private and document each possible result. Returning IResult may require explicit Produces metadata for generated schemas.

## Practical assignment

Add an upper bound, a typed response record and OpenAPI response metadata. Test malformed JSON separately from zero units. Compare the equivalent controller action using ActionResult<T>.

## Interview rehearsal and assessment

**Opening question** — How should a client distinguish invalid input from a missing order?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Would you return 400 or 409?

**Sample answer** — An impossible quantity violates the request contract. A valid transition blocked by the current resource state can justify conflict. Preserve stable machine-readable error codes for clients.

## Reading plan

### 🔴 Mandatory Reading

[Handle errors in ASP.NET Core APIs](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/error-handling-api?view=aspnetcore-11.0) · 12 min for selected material

Focus on **Validation failure error response**. Use the terminology to answer in an interview — How should a client distinguish invalid input from a missing order?

### 🟡 Recommended Reading

[Controller action return types in ASP.NET Core web API](https://learn.microsoft.com/en-us/aspnet/core/web-api/action-return-types?view=aspnetcore-11.0) · 10 min for selected material

Focus on **ActionResult&lt;T&gt; type**. Connect the reading to this follow-up in an interview — Would you return 400 or 409?

### 🟢 Advanced and Optional Reading

[OpenAPI support in ASP.NET Core API apps](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/openapi/overview?view=aspnetcore-11.0) · 15 min for selected material

Focus on **Microsoft.AspNetCore.OpenApi NuGet package**. Use the source to evaluate this design concern in an interview — Binding persistence entities can expose unintended fields.

## Quick revision

- A DTO is the public data contract.
- POST application/json with {"units":2} gives total 24.
- Binding persistence entities can expose unintended fields.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-04-Web-APIs-and-Data/Phase-01-Lesson-01-HTTP-routing-and-middleware.md) · [Next Lesson →](../Level-04-Web-APIs-and-Data/Phase-02-Lesson-01-Identity-policies-and-resource-access.md)
