[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-04-Web-APIs-and-Data/Phase-04-Lesson-02-Project-4-Tenant-order-API.md) · [Next Lesson →](../Level-05-Enterprise-Architecture/Phase-01-Lesson-02-Domain-models-aggregates-and-CQRS.md)

# 33 · SOLID and modular boundaries

**Level 05 / Phase 01 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Project 4 Tenant order API |
| Time including practice | 5 hours |
| Difficulty | Advanced |
| Interview importance | High |

## Learning objective

**When should you split a service?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

A module owns a business capability and exposes a narrow contract. Single responsibility groups changes driven by one reason. Open/closed design allows selected variation through extension. Substitution preserves behavior, interface segregation limits dependencies and dependency inversion points infrastructure toward domain contracts.

## How it works

HTTP adapter → application use case → domain rule → outbound port implemented by infrastructure. Runtime calls can go outward while compile-time dependencies point inward. A modular monolith ships these boundaries together.


## Prediction and implementation

Integration fragment. Supply the surrounding application services, model and imports described here. Predict the outcome before reading the explanation.

```csharp
public interface IStock
{
    Task<bool> ReserveAsync(int sku, int units, CancellationToken ct);
}
public sealed class Checkout(IStock stock)
{
    public Task<bool> Place(int sku, int units, CancellationToken ct) =>
        units > 0 ? stock.ReserveAsync(sku, units, ct) : Task.FromResult(false);
}
```

**Expected behavior** — Invalid quantities make zero calls into stock. A fake can capture valid calls without a database. The port still needs an explicit contract for retries and conflicts.

## Production scenario and troubleshooting

Creating one interface per class hides intent. Introduce a boundary for meaningful variation or isolation. Extract a network service only when independent scaling, ownership or release cadence offsets distributed failures.

## Practical assignment

Sketch modules for Orders, Stock and Billing. Move a SQL dependency out of the use case. Add a test forbidding Domain from referencing infrastructure and record the cost of a separate deployment.

## Interview rehearsal and assessment

**Opening question** — When should you split a service?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — When is a repository useful over DbContext?

**Sample answer** — A domain-oriented operation can hide aggregate retrieval and persistence decisions. A generic CRUD wrapper exposing every EF detail adds little isolation. Test the actual mapping against the provider.

## Reading plan

### 🔴 Mandatory Reading

[Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles) · 12 min for selected material

Focus on **Dependency inversion**. Use the terminology to answer in an interview — When should you split a service?

### 🟡 Recommended Reading

[Common web application architectures](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures) · 10 min for selected material

Focus on **What is a monolithic application?**. Connect the reading to this follow-up in an interview — When is a repository useful over DbContext?

### 🟢 Advanced and Optional Reading

[Strangler Fig pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/strangler-fig) · 15 min for selected material

Focus on **Workload design**. Use the source to evaluate this design concern in an interview — Creating one interface per class hides intent.

## Quick revision

- A module owns a business capability and exposes a narrow contract.
- Invalid quantities make zero calls into stock.
- Creating one interface per class hides intent.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-04-Web-APIs-and-Data/Phase-04-Lesson-02-Project-4-Tenant-order-API.md) · [Next Lesson →](../Level-05-Enterprise-Architecture/Phase-01-Lesson-02-Domain-models-aggregates-and-CQRS.md)
