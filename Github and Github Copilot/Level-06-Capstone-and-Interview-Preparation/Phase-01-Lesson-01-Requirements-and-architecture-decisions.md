# 46 · Requirements and architecture decisions

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-03-Lesson-03-Audit-metrics-and-rollout-decisions.md) · [Next Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-01-Lesson-02-Relational-schema-and-invariants.md)

**Level 06 · Phase 01 · Design and storage**  
⬜ Not Started · 120 minutes · Advanced · Interview importance **Very high**

**Prerequisites** — Level 5, Python functions, basic SQL and a new disposable repository. Use the Python standard library and synthetic data.

## Learning objective

Be ready to answer **Why not store only a link to the run?** Demonstrate your reasoning in the context of *Release Ledger, a service for tracing tested artifacts*.

## How it works

Support needs to answer which tested bytes were approved for a repository and why. A release ledger joins repository ID, commit, artifact digest and decision evidence. A branch name is mutable. A digest identifies bytes but needs a trusted association to source and review.

```text
approved workflow → evidence producer → ledger API → storage → read-only support view
```

### Trace the boundaries

```mermaid
flowchart TD
  N0["approved workflow"] --> N1
  N1["evidence producer"] --> N2
  N2["ledger API"] --> N3
  N3["storage"] --> N4
  N4["read-only support view"]
```

## Worked example

```text
Input — repo_id, commit_sha, digest, check_result, delivery_id
Output — recorded, duplicate, conflict or invalid
Read — list evidence for one authorized repository and commit
```

### Hands-on assignment

Write an architecture decision record comparing a synchronous CI upload with asynchronous App events. Select Python and SQLite for a single-machine demonstration. Target 1000 records, zero duplicate rows on replay and local p95 lookup under 100 ms. Declare measurement hardware and exclusions. Define production authentication separately.

### Troubleshooting

If two repositories share a commit, a lookup by commit alone can cross tenant boundaries. Authorize the repository before querying. Keep source contents and raw credentials out of the ledger.

## Interview practice

**30 seconds · Why not store only a link to the run?**

A link helps investigation but may expire or be inaccessible. I retain a small immutable evidence record with source identity, digest, result and provenance pointer, governed by retention policy.

**Two minutes · A PR was approved, then the source branch moved. Which state do you record?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Tie evidence to the exact reviewed and tested revision. Compare the merged source and artifact provenance before promotion. A later branch tip cannot retroactively inherit approval from an unrelated earlier build.

</details>

**Five minutes · Design follow-up**

Prove that two repositories sharing a source hash cannot accidentally inherit each other’s evidence. Trace keys, authorization and replay.

Draw the flow above in the context of *Release Ledger, a service for tracing tested artifacts*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Artifact attestations](https://docs.github.com/en/actions/concepts/security/artifact-attestations) · 10 min
  - Focus on Overview and SLSA levels for artifact attestations. Use the documented behavior to answer “Why not store only a link to the run?”
- **🟡 Recommended reading** · [About releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases) · 8 min
  - Focus on About releases and Storage and bandwidth quotas. Identify the assumption in this case that the reference helps test — A PR was approved, then the source branch moved. Which state do you record?
- **🟢 Advanced and optional reading** · [Deciding when to build a GitHub App](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/deciding-when-to-build-a-github-app) · 12 min
  - Focus on Using a GitHub App instead of an OAuth app and Choosing between a GitHub App or a personal access token. Find one limit or prerequisite relevant to Requirements and architecture decisions and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — A link helps investigation but may expire or be inaccessible.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-03-Lesson-03-Audit-metrics-and-rollout-decisions.md) · [Next Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-01-Lesson-02-Relational-schema-and-invariants.md)
