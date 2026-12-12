# 32 · Tokens secrets and trust boundaries

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Actions-and-Software-Delivery/Phase-02-Lesson-01-Reusable-workflows-and-composite-actions.md) · [Next Lesson](../Level-04-Actions-and-Software-Delivery/Phase-02-Lesson-03-OIDC-environments-and-release-approval.md)

**Level 04 · Phase 02 · Reusable and secure automation**  
⬜ Not Started · 100 minutes · Advanced · Interview importance **Very high**

**Prerequisites** — Complete [31 · Reusable workflows and composite actions](Phase-02-Lesson-01-Reusable-workflows-and-composite-actions.md).

## Learning objective

Be ready to answer **Why isolate build from publication?** Demonstrate your reasoning in the context of *A gated Python release pipeline*.

## How it works

GITHUB_TOKEN is a job-scoped installation token with effective permissions constrained by policy and workflow settings. Setting explicit permissions reduces unnecessary access. Secrets are injected only where needed. Untrusted code can read values available to its process.

```text
untrusted PR → read-only test job ‖ reviewed branch → gated publish job
```

## Worked example

```yaml
# Workflow default
permissions:
  contents: read
# Grant packages: write only inside the trusted publishing job.
```

### Hands-on assignment

Draw an access table for fork PR, internal PR and approved release. Identify which job needs checkout, package publication or deployment. Run a read-only sandbox test without secrets. Review all third-party actions and pin trusted full commit IDs before privileged use.

### Troubleshooting

A 403 can indicate missing token permission, resource policy or fork restrictions. Check the run's effective permissions. Never run untrusted head code in a privileged pull_request_target context. Redaction cannot guarantee every transformed value stays private.

## Interview practice

**30 seconds · Why isolate build from publication?**

A build runs repository-controlled scripts. Separating identities limits what those scripts can change. The publisher must still validate provenance and expected source before accepting output.

**Two minutes · Build jobs ask for write access to update a PR comment. Is that necessary?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Keep test execution read-only. A narrowly scoped reporting job can post a validated summary if the event and policy allow it. Avoid executing any content supplied by the build in that job. A normal check summary may already meet the need.

</details>

**Five minutes · Design follow-up**

Draw the credential path for promotion from an untrusted change to an approved staging job. Where is each permission granted?

Draw the flow above in the context of *A gated Python release pipeline*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [GITHUB_TOKEN](https://docs.github.com/en/actions/concepts/security/github_token) · 10 min
  - Focus on About the GITHUB_TOKEN and When GITHUB_TOKEN triggers workflow runs. Use the documented behavior to answer “Why isolate build from publication?”
- **🟡 Recommended reading** · [Secrets](https://docs.github.com/en/actions/concepts/security/secrets) · 8 min
  - Focus on About secrets and How secrets work. Identify the assumption in this case that the reference helps test — Build jobs ask for write access to update a PR comment. Is that necessary?
- **🟢 Advanced and optional reading** · [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use) · 12 min
  - Focus on Writing workflows and Mitigating the risks of untrusted code checkout. Find one limit or prerequisite relevant to Tokens secrets and trust boundaries and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — A build runs repository-controlled scripts.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Actions-and-Software-Delivery/Phase-02-Lesson-01-Reusable-workflows-and-composite-actions.md) · [Next Lesson](../Level-04-Actions-and-Software-Delivery/Phase-02-Lesson-03-OIDC-environments-and-release-approval.md)
