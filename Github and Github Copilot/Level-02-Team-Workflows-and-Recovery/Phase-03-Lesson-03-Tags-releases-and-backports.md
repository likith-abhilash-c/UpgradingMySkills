# 18 · Tags releases and backports

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-03-Lesson-02-Bisect-blame-and-regression-isolation.md) · [Next Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-01-Lesson-01-Copilot-setup-and-inline-suggestions.md)

**Level 02 · Phase 03 · Incident drills**  
⬜ Not Started · 80 minutes · Intermediate · Interview importance **High**

**Prerequisites** — Complete [17 · Bisect blame and regression isolation](Phase-03-Lesson-02-Bisect-blame-and-regression-isolation.md).

## Learning objective

Be ready to answer **Can two artifacts built from the same tag differ?** Demonstrate your reasoning in the context of *A support queue with a reviewed priority rule*.

## How it works

An annotated tag carries metadata and targets an object. A GitHub release attaches notes and assets to a tag. A tag name alone can be moved unless protected. A release procedure should bind version, commit and exact artifact so operators can identify deployed bytes.

```text
reviewed fix → annotated tag → release notes and artifact → deployment record
```

## Worked example

```powershell
git tag -a v0.1.0 -m "Inclusive support threshold"
git show v0.1.0
git rev-parse 'v0.1.0^{commit}'
git push origin refs/tags/v0.1.0
```

### Hands-on assignment

Tag only a reviewed sandbox commit. Draft release notes with fixed boundary, test evidence and rollback target. Compare the tag object with the peeled commit. Plan v0.1.1 for a correction and record which release lines require the patch.

### Troubleshooting

A branch push need not publish a tag. Check git ls-remote --tags origin. If the release points to the wrong code, stop promotion and issue a corrected version under the release policy.

## Interview practice

**30 seconds · Can two artifacts built from the same tag differ?**

Yes. Toolchain, timestamps and dependencies may vary. Record the digest of the built artifact, retain it and promote that same artifact where possible.

**Two minutes · A security fix is needed on two supported releases. How do you avoid accidental feature rollout?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Identify the smallest reviewed fix and dependencies. Backport via separate branches and PRs against each maintained line. Reproduce the issue on both versions, run compatibility tests and publish separate patch releases linked to the original change.

</details>

**Five minutes · Design follow-up**

A release changed SLA behavior. Identify a safe recovery path, how to isolate the regression and what evidence to publish with the correction.

Draw the flow above in the context of *A support queue with a reviewed priority rule*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Git - git-tag Documentation](https://git-scm.com/docs/git-tag) · 10 min
  - Focus on DESCRIPTION and OPTIONS. Use the documented behavior to answer “Can two artifacts built from the same tag differ?”
- **🟡 Recommended reading** · [About releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases) · 8 min
  - Focus on About releases and Storage and bandwidth quotas. Identify the assumption in this case that the reference helps test — A security fix is needed on two supported releases. How do you avoid accidental feature rollout?
- **🟢 Advanced and optional reading** · [Immutable releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases) · 12 min
  - Focus on What immutable releases protect and Best practices for publishing immutable releases. Find one limit or prerequisite relevant to Tags releases and backports and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — Toolchain, timestamps and dependencies may vary.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-03-Lesson-02-Bisect-blame-and-regression-isolation.md) · [Next Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-01-Lesson-01-Copilot-setup-and-inline-suggestions.md)
