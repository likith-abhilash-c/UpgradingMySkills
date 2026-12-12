# 30 · Artifacts caches and reproducibility

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Actions-and-Software-Delivery/Phase-01-Lesson-02-Matrices-expressions-and-dependencies.md) · [Next Lesson](../Level-04-Actions-and-Software-Delivery/Phase-02-Lesson-01-Reusable-workflows-and-composite-actions.md)

**Level 04 · Phase 01 · Continuous integration**  
⬜ Not Started · 100 minutes · Advanced · Interview importance **High**

**Prerequisites** — Complete [29 · Matrices expressions and dependencies](Phase-01-Lesson-02-Matrices-expressions-and-dependencies.md).

## Learning objective

Be ready to answer **What should happen on a cache miss?** Demonstrate your reasoning in the context of *A gated Python release pipeline*.

## How it works

An artifact preserves selected output from a run. A dependency cache accelerates repeat work and can miss or restore a fallback. Neither a cache hit nor a filename proves the integrity of a deployment. Compute a digest over the final bytes and retain the build identity.

```text
source and locked inputs → build → digest and artifact → independent verification
```

## Worked example

```powershell
python -m unittest -v
Compress-Archive -Path ticket.py -DestinationPath queue-v1.zip
Get-FileHash queue-v1.zip -Algorithm SHA256
```

### Hands-on assignment

Use a fresh output name. In CI upload a test report or archive via actions/upload-artifact@v7 and download in another job via actions/download-artifact@v8 using supported versions. Compare file hashes after download. Design a dependency cache key using OS, interpreter and lockfile hash. Skip caching for this standard-library project.

### Troubleshooting

A rerun can produce a different archive because timestamps changed. Compare the downloaded original, not a rebuild. Never include credentials in caches. Measure restore time against a cold install before adding complexity.

## Interview practice

**30 seconds · What should happen on a cache miss?**

Install from declared locked inputs and continue. If a miss breaks correctness the cache has become an undeclared dependency. A missing required release artifact instead stops promotion.

**Two minutes · A dependency cache saves 15 seconds of installation and takes 25 seconds to restore. Keep it?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

On those measurements a hit adds ten seconds before upload or maintenance overhead. Benchmark cold and warm behavior across realistic jobs. Remove it unless another objective, such as reducing pressure on a limited registry, justifies that cost.

</details>

**Five minutes · Design follow-up**

Build a CI feedback loop for contributors on multiple operating systems. Which results block merge, and which work can be reused?

Draw the flow above in the context of *A gated Python release pipeline*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Workflow artifacts](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts) · 10 min
  - Focus on About workflow artifacts and Artifacts versus dependency caching. Use the documented behavior to answer “What should happen on a cache miss?”
- **🟡 Recommended reading** · [Dependency caching](https://docs.github.com/en/actions/concepts/workflows-and-actions/dependency-caching) · 8 min
  - Focus on About workflow dependency caching and Artifacts versus dependency caching. Identify the assumption in this case that the reference helps test — A dependency cache saves 15 seconds of installation and takes 25 seconds to restore. Keep it?
- **🟢 Advanced and optional reading** · [Artifact attestations](https://docs.github.com/en/actions/concepts/security/artifact-attestations) · 12 min
  - Focus on Overview and SLSA levels for artifact attestations. Find one limit or prerequisite relevant to Artifacts caches and reproducibility and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — Install from declared locked inputs and continue.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Actions-and-Software-Delivery/Phase-01-Lesson-02-Matrices-expressions-and-dependencies.md) · [Next Lesson](../Level-04-Actions-and-Software-Delivery/Phase-02-Lesson-01-Reusable-workflows-and-composite-actions.md)
