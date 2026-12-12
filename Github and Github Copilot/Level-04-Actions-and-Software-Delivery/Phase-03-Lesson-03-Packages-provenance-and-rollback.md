# 36 · Packages provenance and rollback

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Actions-and-Software-Delivery/Phase-03-Lesson-02-Code-scanning-and-secret-response.md) · [Next Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-01-Lesson-01-Cloud-Server-and-migration-strategy.md)

**Level 04 · Phase 03 · Supply chain and operations**  
⬜ Not Started · 100 minutes · Advanced · Interview importance **Very high**

**Prerequisites** — Complete [35 · Code scanning and secret response](Phase-03-Lesson-02-Code-scanning-and-secret-response.md).

## Learning objective

Be ready to answer **What does provenance fail to prove?** Demonstrate your reasoning in the context of *A gated Python release pipeline*.

## How it works

A registry stores versioned packages or images. A digest identifies exact content. An attestation binds a subject digest to a statement about its origin. Verification must compare both the bytes and expected builder identity. A valid build can still contain a functional defect.

```text
trusted build → digest and attestation → registry → verify → stage → promote or revert
```

## Worked example

```text
release=v0.2.0
source=<reviewed commit>
artifact=queue-v1.zip
sha256=<actual file hash>
previous=<last tested digest>
smoke=priority(60) returns urgent
```

### Hands-on assignment

Fill the record from your artifact lab. For a container variant map a release tag to ghcr.io/OWNER/queue@sha256:DIGEST. Simulate a mismatch and block promotion. Restore the previously retained file into a clean folder and run the same smoke cases. Measure time to recovery.

### Troubleshooting

A tag can reference different bytes later. Compare digests and expected source identity. For rollback check schema compatibility, configuration and queued work before restoring an older executable.

## Interview practice

**30 seconds · What does provenance fail to prove?**

It can support a claim about how a particular artifact was produced. It cannot prove business correctness, absence of defects or compatibility with current data. Those require independent checks.

**Two minutes · The old image is healthy but the latest database migration removed a column. Roll back?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Check whether the old binary queries that column. A rollback can fail even with verified bytes. Use a compatible forward fix or a tested data recovery plan. Plan future changes as expand, migrate and contract steps with a compatibility window.

</details>

**Five minutes · Design follow-up**

An urgent package correction is required. Trace the dependency, reviewed fix, build identity and deployment rollback decision.

Draw the flow above in the context of *A gated Python release pipeline*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Working with the Container registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry) · 10 min
  - Focus on About the Container registry and About Container registry support. Use the documented behavior to answer “What does provenance fail to prove?”
- **🟡 Recommended reading** · [Artifact attestations](https://docs.github.com/en/actions/concepts/security/artifact-attestations) · 8 min
  - Focus on Overview and SLSA levels for artifact attestations. Identify the assumption in this case that the reference helps test — The old image is healthy but the latest database migration removed a column. Roll back?
- **🟢 Advanced and optional reading** · [Immutable releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases) · 12 min
  - Focus on What immutable releases protect and Best practices for publishing immutable releases. Find one limit or prerequisite relevant to Packages provenance and rollback and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — It can support a claim about how a particular artifact was produced.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Actions-and-Software-Delivery/Phase-03-Lesson-02-Code-scanning-and-secret-response.md) · [Next Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-01-Lesson-01-Cloud-Server-and-migration-strategy.md)
