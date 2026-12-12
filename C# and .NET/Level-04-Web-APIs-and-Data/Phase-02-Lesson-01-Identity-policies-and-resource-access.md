[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-04-Web-APIs-and-Data/Phase-01-Lesson-02-Contracts-validation-and-OpenAPI.md) · [Next Lesson →](../Level-04-Web-APIs-and-Data/Phase-02-Lesson-02-Relational-modelling-and-joins.md)

# 27 · Identity policies and resource access

**Level 04 / Phase 02 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Contracts validation and OpenAPI |
| Time including practice | 5 hours |
| Difficulty | Intermediate to advanced |
| Interview importance | High |

## Learning objective

**Why is a valid token insufficient to read an order?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

Authentication establishes a principal through a configured scheme. Authorization evaluates requirements for that principal and resource. A bearer token must be validated by a trusted handler for signature, issuer, audience and lifetime. A decoded payload alone proves nothing.

## How it works

Authenticate → require a suitable policy → derive tenant from trusted identity → retrieve within tenant scope → evaluate ownership or delegated access → return a minimal DTO. Missing credentials usually trigger a challenge, while insufficient permission triggers forbid.


## Prediction and implementation

Integration fragment. Supply the surrounding application services, model and imports described here. Predict the outcome before reading the explanation.

```csharp
builder.Services.AddAuthorization(options =>
    options.AddPolicy("ReadOrders", p => p.RequireAuthenticatedUser()
        .RequireClaim("permission", "orders.read")));
// After building app and configuring the authentication scheme
app.UseAuthentication();
app.UseAuthorization();
app.MapGet("/orders", ListMyOrders).RequireAuthorization("ReadOrders");
```

**Expected behavior** — The policy checks permission only. ListMyOrders must still filter by trusted tenant and subject. The fragment requires a real authentication registration and handler implementation.

## Production scenario and troubleshooting

An authenticated customer changing a route ID must never see another tenant’s order. Use consistent disclosure rules for inaccessible records. Avoid storing bearer tokens in logs. Browser cookie flows also need CSRF protection.

## Practical assignment

Build integration cases for anonymous, missing permission, correct owner and another tenant. Expect 401, 403, 200 and a documented denial such as 404 for a tenant-filtered lookup. Prove the denied body has no order fields.

## Interview rehearsal and assessment

**Opening question** — Why is a valid token insufficient to read an order?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Where do OAuth and OpenID Connect fit?

**Sample answer** — OAuth concerns delegated authorization. OpenID Connect supplies an identity layer. APIs validate access tokens intended for their audience. An ID token for the client is unsuitable as an API credential.

## Reading plan

### 🔴 Mandatory Reading

[Overview of ASP.NET Core authentication](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/?view=aspnetcore-11.0) · 12 min for selected material

Focus on **Authentication scheme**. Use the terminology to answer in an interview — Why is a valid token insufficient to read an order?

### 🟡 Recommended Reading

[Resource-based authorization in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/security/authorization/resource-based?view=aspnetcore-11.0) · 10 min for selected material

Focus on **Create a resource-based handler**. Connect the reading to this follow-up in an interview — Where do OAuth and OpenID Connect fit?

### 🟢 Advanced and Optional Reading

[Configure JWT bearer authentication in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/configure-jwt-bearer-authentication?view=aspnetcore-11.0) · 15 min for selected material

Focus on **JWT bearer token basic validation**. Use the source to evaluate this design concern in an interview — An authenticated customer changing a route ID must never see another tenant’s order.

## Quick revision

- Authentication establishes a principal through a configured scheme.
- The policy checks permission only.
- An authenticated customer changing a route ID must never see another tenant’s order.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-04-Web-APIs-and-Data/Phase-01-Lesson-02-Contracts-validation-and-OpenAPI.md) · [Next Lesson →](../Level-04-Web-APIs-and-Data/Phase-02-Lesson-02-Relational-modelling-and-joins.md)
