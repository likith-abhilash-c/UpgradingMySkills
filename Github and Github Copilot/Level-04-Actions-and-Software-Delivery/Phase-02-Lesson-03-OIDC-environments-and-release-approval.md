# 33 · OIDC environments and release approval

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Actions-and-Software-Delivery/Phase-02-Lesson-02-Tokens-secrets-and-trust-boundaries.md) · [Next Lesson](../Level-04-Actions-and-Software-Delivery/Phase-03-Lesson-01-Dependency-review-and-Dependabot.md)

**Level 04 · Phase 02 · Reusable and secure automation**  
⬜ Not Started · 100 minutes · Advanced · Interview importance **Very high**

**Prerequisites** — Complete [32 · Tokens secrets and trust boundaries](Phase-02-Lesson-02-Tokens-secrets-and-trust-boundaries.md).

## Learning objective

Be ready to answer **Why check deployment branches when trusting an environment subject?** Demonstrate your reasoning in the context of *A gated Python release pipeline*.

## How it works

OpenID Connect lets a workflow request a signed identity token. A cloud provider validates claims against a configured trust policy and can issue temporary credentials. GitHub environment protection can delay a deployment job. Cloud authorization separately limits permitted operations.

```text
approved job → OIDC identity token → cloud trust check → short-lived role → staging
```

### Trace the boundaries

```mermaid
flowchart TD
  N0["approved job"] --> N1
  N1["OIDC identity token"] --> N2
  N2["cloud trust check"] --> N3
  N3["short-lived role"] --> N4
  N4["staging"]
```

## Worked example

```yaml
# Deployment job fragment
environment: staging
permissions:
  contents: read
  id-token: write
```

### Hands-on assignment

Model an approved staging job in OWNER/queue-lab. Define expected audience for your chosen provider and the default environment subject repo:OWNER/queue-lab:environment:staging. Require deployment branch restrictions in GitHub. Evaluate a wrong repository, wrong audience and wrong environment on paper. Expect all denied.

### Troubleshooting

id-token: write permits requesting a token. It grants no cloud resource permission itself. Check issuer, subject format, audience, environment rules and role permissions in sequence. Never log raw tokens.

## Interview practice

**30 seconds · Why check deployment branches when trusting an environment subject?**

An environment-based subject can identify the environment without encoding the branch. I constrain which refs can deploy there and apply provider-side conditions supported by the platform.

**Two minutes · The identity token is accepted but uploading an artifact fails. Which layer remains?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Verify the role actually assumed and whether its policy permits the exact resource operation. Check destination policy and environment mapping. A successful identity exchange proves authentication to that role, while resource authorization remains separate.

</details>

**Five minutes · Design follow-up**

Draw the credential path for promotion from an untrusted change to an approved staging job. Where is each permission granted?

Draw the flow above in the context of *A gated Python release pipeline*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [OpenID Connect](https://docs.github.com/en/actions/concepts/security/openid-connect) · 10 min
  - Focus on Overview of OpenID Connect (OIDC) and Benefits of using OIDC. Use the documented behavior to answer “Why check deployment branches when trusting an environment subject?”
- **🟡 Recommended reading** · [Deployment environments](https://docs.github.com/en/actions/concepts/workflows-and-actions/deployment-environments) · 8 min
  - Focus on deployment protection rules and access to environment secrets. Identify the assumption in this case that the reference helps test — The identity token is accepted but uploading an artifact fails. Which layer remains?
- **🟢 Advanced and optional reading** · [Continuous deployment](https://docs.github.com/en/actions/get-started/continuous-deployment) · 12 min
  - Focus on About continuous deployment and About continuous deployment using GitHub Actions. Find one limit or prerequisite relevant to OIDC environments and release approval and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — An environment-based subject can identify the environment without encoding the branch.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Actions-and-Software-Delivery/Phase-02-Lesson-02-Tokens-secrets-and-trust-boundaries.md) · [Next Lesson](../Level-04-Actions-and-Software-Delivery/Phase-03-Lesson-01-Dependency-review-and-Dependabot.md)
