[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-05-Enterprise-Architecture/Phase-04-Lesson-02-Project-5-Reliable-fulfilment.md) · [Next Lesson →](../Level-06-Delivery-and-Interviews/Phase-01-Lesson-02-Containers-publishing-and-health-probes.md)

# 41 · Configuration and secret handling

**Level 06 / Phase 01 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Project 5 Reliable fulfilment |
| Time including practice | 5 hours |
| Difficulty | Advanced and applied |
| Interview importance | High |

## Learning objective

**Why did a production setting override the local file?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

Configuration providers expose hierarchical keys. In a default web application later providers can override earlier ones. Typed options bind a related group and validation can stop startup when required settings are invalid.

## How it works

Load JSON → apply environment-specific settings → apply environment and command-line overrides → bind options → validate. A double underscore in an environment variable represents a hierarchy separator.


## Prediction and implementation

Use dotnet new web in a fresh directory. Replace Program.cs, run dotnet run and use the listening address printed by the host. Predict the outcome before reading the explanation.

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddOptions<Limits>().BindConfiguration("Import")
    .Validate(x => x.Batch is > 0 and <= 500, "Invalid batch")
    .ValidateOnStart();
var app = builder.Build();
app.MapGet("/", () => "ready");
app.Run();
sealed class Limits { public int Batch { get; set; } = 25; }
```

**Expected behavior** — Default batch size 25 passes. Set $env:Import__Batch='0' before launch and startup fails validation. Remove the test variable afterward with Remove-Item Env:Import__Batch.

## Production scenario and troubleshooting

User Secrets keeps development values outside source control but does not encrypt them. Use a managed secret store and workload identity in production. Rotate a leaked secret immediately and avoid printing the configuration tree.

## Practical assignment

Test missing, zero, 500 and 501. Document precedence without logging secrets. Compare IOptions, per-scope IOptionsSnapshot and change-aware IOptionsMonitor for a long-running worker.

## Interview rehearsal and assessment

**Opening question** — Why did a production setting override the local file?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Should every option reload immediately?

**Sample answer** — A new value can invalidate an in-flight operation. Snapshot values per job when consistency matters and validate replacements before use. Some clients require explicit recreation to adopt rotated settings.

## Reading plan

### 🔴 Mandatory Reading

[Options pattern in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/options) · 12 min for selected material

Focus on **Bind hierarchical configuration**. Use the terminology to answer in an interview — Why did a production setting override the local file?

### 🟡 Recommended Reading

[Safe storage of app secrets in development in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets?view=aspnetcore-11.0) · 10 min for selected material

Focus on **Read the secret via the Configuration API**. Connect the reading to this follow-up in an interview — Should every option reload immediately?

### 🟢 Advanced and Optional Reading

[Worker services in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/workers) · 15 min for selected material

Focus on **The project file**. Use the source to evaluate this design concern in an interview — User Secrets keeps development values outside source control but does not encrypt them.

## Quick revision

- Configuration providers expose hierarchical keys.
- Default batch size 25 passes.
- User Secrets keeps development values outside source control but does not encrypt them.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-05-Enterprise-Architecture/Phase-04-Lesson-02-Project-5-Reliable-fulfilment.md) · [Next Lesson →](../Level-06-Delivery-and-Interviews/Phase-01-Lesson-02-Containers-publishing-and-health-probes.md)
