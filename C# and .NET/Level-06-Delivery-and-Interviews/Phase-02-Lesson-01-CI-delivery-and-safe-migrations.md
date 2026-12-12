[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-06-Delivery-and-Interviews/Phase-01-Lesson-02-Containers-publishing-and-health-probes.md) · [Next Lesson →](../Level-06-Delivery-and-Interviews/Phase-02-Lesson-02-Capacity-planning-and-reliability-objectives.md)

# 43 · CI delivery and safe migrations

**Level 06 / Phase 02 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Containers publishing and health probes |
| Time including practice | 5 hours |
| Difficulty | Advanced and applied |
| Interview importance | High |

## Learning objective

**How can a deployment break the previous version?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

Continuous integration builds and tests changes in a clean environment. Delivery promotes an immutable artifact. During a rolling release two versions can serve traffic concurrently. Expand and contract changes maintain compatibility across that window.

## How it works

Add compatible schema → deploy code supporting both formats → backfill in small batches → verify → switch reads → remove obsolete schema in a later release. Roll back application traffic before destructive contraction.


## Prediction and implementation

Use PowerShell in a practice directory. Predict the outcome before reading the explanation.

```powershell
dotnet restore
dotnet build -c Release --no-restore
dotnet test -c Release --no-build
dotnet publish ./Dispatch/Dispatch.csproj -c Release --no-build -o ./publish
```

**Expected behavior** — Run from a solution containing Dispatch and its tests. Verify the test count and stop on any failed command. Publish should reuse the release build. Record the commit and artifact hash.

## Production scenario and troubleshooting

A green pipeline may have discovered zero tests. Check results explicitly. Restrict deployment identities and never make production credentials available to untrusted pull requests. Back up and rehearse data recovery separately.

## Practical assignment

Create a CI workflow that rejects a broken test. Model a column rename across two releases, demonstrate old and new readers on the expanded schema and define a rollback threshold for a canary.

## Interview rehearsal and assessment

**Opening question** — How can a deployment break the previous version?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — When is rollback unsafe?

**Sample answer** — Once the new release writes values the old reader cannot interpret, restoring an earlier binary can corrupt behavior. Pause writes if necessary and choose a compatible forward fix or rehearsed recovery.

## Reading plan

### 🔴 Mandatory Reading

[Quickstart: Create a test validation GitHub workflow](https://learn.microsoft.com/en-us/dotnet/devops/dotnet-test-github-action) · 12 min for selected material

Focus on **Create a workflow file**. Use the terminology to answer in an interview — How can a deployment break the previous version?

### 🟡 Recommended Reading

[Architecture strategies for safe deployment practices](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/safe-deployments) · 10 min for selected material

Focus on **Establish deployment safety guardrails**. Connect the reading to this follow-up in an interview — When is rollback unsafe?

### 🟢 Advanced and Optional Reading

[Migrations Overview](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/) · 15 min for selected material

Focus on **Create your database and schema**. Use the source to evaluate this design concern in an interview — A green pipeline may have discovered zero tests.

## Quick revision

- Continuous integration builds and tests changes in a clean environment.
- Run from a solution containing Dispatch and its tests.
- A green pipeline may have discovered zero tests.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-06-Delivery-and-Interviews/Phase-01-Lesson-02-Containers-publishing-and-health-probes.md) · [Next Lesson →](../Level-06-Delivery-and-Interviews/Phase-02-Lesson-02-Capacity-planning-and-reliability-objectives.md)
