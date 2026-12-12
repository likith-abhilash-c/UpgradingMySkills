# 50 · Pipeline integration and staged deployment

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-02-Lesson-01-Contract-tests-and-performance-budgets.md) · [Next Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-02-Lesson-03-Failure-drills-and-disaster-recovery.md)

**Level 06 · Phase 02 · Verification and delivery**  
⬜ Not Started · 120 minutes · Advanced · Interview importance **Very high**

**Prerequisites** — Complete [49 · Contract tests and performance budgets](Phase-02-Lesson-01-Contract-tests-and-performance-budgets.md).

## Learning objective

Be ready to answer **Is storing a checksum beside an archive enough?** Demonstrate your reasoning in the context of *Release Ledger, a service for tracing tested artifacts*.

## How it works

Build once and promote a verified artifact. A release decision must bind an approved source and digest to a specific target. A local staging folder models promotion without cloud access. It does not provide the enforcement of an independently administered environment.

```text
reviewed commit → CI tests → packaged code → hash check → staging test → approval
```

## Worked example

```powershell
python -m unittest -v
if ($LASTEXITCODE -ne 0) { throw 'Test failure' }
Compress-Archive -Path ledger.py,schema.sql,test_ledger.py -DestinationPath ledger-v1.zip
$expected = (Get-FileHash ledger-v1.zip).Hash
if ((Get-FileHash ledger-v1.zip).Hash -ne $expected) { throw 'Digest mismatch' }
Expand-Archive ledger-v1.zip -DestinationPath stage-v1
Push-Location stage-v1
try { python -m unittest -v; if ($LASTEXITCODE -ne 0) { throw 'Smoke failed' } } finally { Pop-Location }
```

### Hands-on assignment

Start in a fresh checkout with unused output paths. Carry the archive and independently retained expected digest to a clean staging directory. Compare the received hash before expansion. Add a CI job using the Level 4 workflow and publish only after tests. Keep database files outside the archive. Record a separate human approval decision. The same-directory comparison in the example demonstrates syntax only. Repeat against a separately received copy after transferring the expected value through a trusted channel.

### Troubleshooting

A missing schema in the archive can pass source-tree tests yet fail in staging. Inspect the archive inventory and remove accidental imports from the original checkout. Stop promotion on any mismatch.

## Interview practice

**30 seconds · Is storing a checksum beside an archive enough?**

It detects some accidental corruption. An actor able to replace both could defeat that check. Verify an independently trusted expected digest or signed attestation tied to the approved workflow.

**Two minutes · A build passes on main but the staging hash differs by one character. Can you waive it?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Stop promotion. Recompute the digest using the same algorithm and exact archive bytes, compare the approved source record and check for repackaging. Resolve the discrepancy before proceeding. A passing build cannot authenticate different bytes.

</details>

**Five minutes · Design follow-up**

Demonstrate a recovery rehearsal in which the latest build is unusable. Distinguish the code rollback from data recovery and verification.

Draw the flow above in the context of *Release Ledger, a service for tracing tested artifacts*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [unittest — Unit testing framework — Python 3.15.3 documentation](https://docs.python.org/3/library/unittest.html) · 10 min
  - Focus on Basic example and Command-Line Interface. Use the documented behavior to answer “Is storing a checksum beside an archive enough?”
- **🟡 Recommended reading** · [Deployment environments](https://docs.github.com/en/actions/concepts/workflows-and-actions/deployment-environments) · 8 min
  - Focus on deployment protection rules and access to environment secrets. Identify the assumption in this case that the reference helps test — A build passes on main but the staging hash differs by one character. Can you waive it?
- **🟢 Advanced and optional reading** · [OpenID Connect](https://docs.github.com/en/actions/concepts/security/openid-connect) · 12 min
  - Focus on Overview of OpenID Connect (OIDC) and Benefits of using OIDC. Find one limit or prerequisite relevant to Pipeline integration and staged deployment and explain how it changes the lab.
- **🟢 Advanced and optional reading** · [Artifact attestations](https://docs.github.com/en/actions/concepts/security/artifact-attestations) · 12 min
  - Focus on Overview and SLSA levels for artifact attestations. Find one limit or prerequisite relevant to Pipeline integration and staged deployment and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — It detects some accidental corruption.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-02-Lesson-01-Contract-tests-and-performance-budgets.md) · [Next Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-02-Lesson-03-Failure-drills-and-disaster-recovery.md)
