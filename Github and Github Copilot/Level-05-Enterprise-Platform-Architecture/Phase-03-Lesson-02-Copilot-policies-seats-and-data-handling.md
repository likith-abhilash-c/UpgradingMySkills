# 44 · Copilot policies seats and data handling

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-03-Lesson-01-Webhooks-queues-and-idempotency.md) · [Next Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-03-Lesson-03-Audit-metrics-and-rollout-decisions.md)

**Level 05 · Phase 03 · Platform reliability and AI governance**  
⬜ Not Started · 100 minutes · Advanced · Interview importance **High**

**Prerequisites** — Complete [43 · Webhooks queues and idempotency](Phase-03-Lesson-01-Webhooks-queues-and-idempotency.md).

## Learning objective

Be ready to answer **Would you rely on content exclusion for sensitive repositories?** Demonstrate your reasoning in the context of *A platform design for twenty engineering teams*.

## How it works

Seat assignment grants eligibility. Enterprise and organization policy can further restrict models and features. Content exclusion has client and feature limitations. A sound rollout classifies repositories, defines allowed tools and treats access to external services as a separate decision.

```text
identity group → seat → effective policy → supported client → approved context and tools
```

## Worked example

```text
Public demo — approved models, synthetic fixtures, reviewed tools
Internal service — managed client, limited tools, owner approval
Restricted data — no AI processing until explicitly reviewed
```

### Hands-on assignment

Create a pilot for five engineers. Write a policy matrix covering editor, CLI, cloud tasks and external servers. Check official support for exclusions on each surface. Simulate onboarding and removal, then verify what can still run. Record budget owner and offboarding evidence.

### Troubleshooting

When a licensed feature is missing, compare effective policy, account, editor version and model availability. Do not bypass managed restrictions with personal access. Check product terms for retention before sharing proprietary material.

## Interview practice

**30 seconds · Would you rely on content exclusion for sensitive repositories?**

No. Coverage varies. I combine repository permissions, approved environments, data minimization, feature restrictions, user education and periodic validation of effective settings.

**Two minutes · An engineer loses a seat but can still use another AI client. Is offboarding complete?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

A seat controls one product entitlement. Review separate accounts, external model credentials, editor integrations and approved network routes according to policy. Confirm revocation on each relevant surface and avoid assuming that one license governs every tool.

</details>

**Five minutes · Design follow-up**

Plan a limited AI rollout with auditable integrations. Which measures and failure signals would cause you to pause expansion?

Draw the flow above in the context of *A platform design for twenty engineering teams*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Content exclusion for GitHub Copilot](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion) · 10 min
  - Focus on About content exclusion for Copilot. Use the documented behavior to answer “Would you rely on content exclusion for sensitive repositories?”
- **🟡 Recommended reading** · [Managing availability of models in your enterprise](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-availability-of-default-models) · 8 min
  - Focus on Setting a baseline for model access and Configuring models available for Copilot Fusion. Identify the assumption in this case that the reference helps test — An engineer loses a seat but can still use another AI client. Is offboarding complete?
- **🟢 Advanced and optional reading** · [GitHub Copilot seats and billing cycles for organizations and enterprises](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/seats-and-billing-cycles) · 12 min
  - Focus on Available plans and GitHub AI Credits. Find one limit or prerequisite relevant to Copilot policies seats and data handling and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — Coverage varies.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-03-Lesson-01-Webhooks-queues-and-idempotency.md) · [Next Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-03-Lesson-03-Audit-metrics-and-rollout-decisions.md)
