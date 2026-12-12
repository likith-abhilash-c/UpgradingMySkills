[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-06-Delivery-and-Interviews/Phase-01-Lesson-01-Configuration-and-secret-handling.md) · [Next Lesson →](../Level-06-Delivery-and-Interviews/Phase-02-Lesson-01-CI-delivery-and-safe-migrations.md)

# 42 · Containers publishing and health probes

**Level 06 / Phase 01 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Configuration and secret handling |
| Time including practice | 5 hours |
| Difficulty | Advanced and applied |
| Interview importance | High |

## Learning objective

**Why can a running container receive no traffic?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

Publishing produces deployable files. A container image combines them with an execution environment. A framework-dependent application relies on a compatible runtime image. Readiness indicates traffic eligibility and liveness indicates whether restarting could help.

## How it works

Build in SDK stage → publish release output → copy into runtime stage → start process → probe readiness → route traffic. A multi-stage build keeps SDK tools outside the final image.


## Prediction and implementation

Save as Dockerfile beside the web project. Use a Linux container engine. Predict the outcome before reading the explanation.

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:11.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish Dispatch.csproj -c Release -o /app
FROM mcr.microsoft.com/dotnet/aspnet:11.0
WORKDIR /app
COPY --from=build /app .
USER $APP_UID
ENTRYPOINT ["dotnet","Dispatch.dll"]
```

**Expected behavior** — For a web project named Dispatch with Linux images, the final stage launches Dispatch.dll. Match the exposed host mapping to the application listening port. Exclude secrets, bin and obj from the build context.

## Production scenario and troubleshooting

If liveness probes fail whenever SQL is down, orchestrators may restart every healthy process during a database outage. Keep liveness shallow. Gate readiness on the dependencies needed to serve traffic.

## Practical assignment

Build a Linux image from the project directory. Add /live and /ready. Simulate an unavailable required store and demonstrate live 200, ready 503, then recovery without a restart. Record the image digest.

## Interview rehearsal and assessment

**Opening question** — Why can a running container receive no traffic?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — What changes for a self-contained deployment?

**Sample answer** — The runtime travels with the artifact. Rebuild and redeploy to apply runtime security updates. Verify OS and architecture compatibility and compare image size with framework-dependent publishing.

## Reading plan

### 🔴 Mandatory Reading

[Tutorial: Containerize a .NET app](https://learn.microsoft.com/en-us/dotnet/core/docker/build-container) · 12 min for selected material

Focus on **Create a container**. Use the terminology to answer in an interview — Why can a running container receive no traffic?

### 🟡 Recommended Reading

[dotnet publish](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-publish) · 10 min for selected material

Focus on **Examples**. Connect the reading to this follow-up in an interview — What changes for a self-contained deployment?

### 🟢 Advanced and Optional Reading

[Health checks in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/health-checks?view=aspnetcore-11.0) · 15 min for selected material

Focus on **Separate readiness and liveness probes**. Use the source to evaluate this design concern in an interview — If liveness probes fail whenever SQL is down, orchestrators may restart every healthy process during a database outage.

## Quick revision

- Publishing produces deployable files.
- For a web project named Dispatch with Linux images, the final stage launches Dispatch.dll.
- If liveness probes fail whenever SQL is down, orchestrators may restart every healthy process during a database outage.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-06-Delivery-and-Interviews/Phase-01-Lesson-01-Configuration-and-secret-handling.md) · [Next Lesson →](../Level-06-Delivery-and-Interviews/Phase-02-Lesson-01-CI-delivery-and-safe-migrations.md)
