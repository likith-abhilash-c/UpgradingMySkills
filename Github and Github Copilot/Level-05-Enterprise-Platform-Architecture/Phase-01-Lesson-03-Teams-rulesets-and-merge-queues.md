# 39 · Teams rulesets and merge queues

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-01-Lesson-02-SAML-SCIM-and-managed-users.md) · [Next Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-02-Lesson-01-Large-repositories-and-recovery.md)

**Level 05 · Phase 01 · Tenancy and governance**  
⬜ Not Started · 100 minutes · Advanced · Interview importance **High**

**Prerequisites** — Complete [38 · SAML SCIM and managed users](Phase-01-Lesson-02-SAML-SCIM-and-managed-users.md).

## Learning objective

Be ready to answer **Why use a queue instead of requiring every author to update repeatedly?** Demonstrate your reasoning in the context of *A platform design for twenty engineering teams*.

## How it works

Organization roles, repository grants and team memberships determine capabilities. Rulesets layer constraints on targeted refs. A merge queue checks proposed combinations against an evolving base. This catches changes that pass separately and fail when combined.

```text
PR approvals → required checks → merge group with current base → final checks → main
```

## Worked example

```yaml
# Trigger CI for both PR and merge group
on:
  pull_request:
  merge_group:
    types: [checks_requested]
```

### Hands-on assignment

Design read, write and admin access for developers, maintainers and platform owners. Apply a sandbox ruleset if available or model required checks, ownership, bypass expiry and audit review. Simulate two PRs that independently rename a field and add a consumer. Test the combined state.

### Troubleshooting

A queue waiting indefinitely can mean required CI only listens to pull_request. Inspect check names, merge_group events and filters. Keep a tightly controlled incident procedure with recorded approvals.

## Interview practice

**30 seconds · Why use a queue instead of requiring every author to update repeatedly?**

It orchestrates integration against the latest base and earlier queued changes. That reduces manual churn on busy branches, at the cost of extra compute, queue latency and operational complexity.

**Two minutes · Two required jobs share a display name. Why is this operationally risky?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

The required check can be ambiguous when multiple workflows report the same name. Give gate jobs stable unique names, inspect the source of the result on the intended SHA and test the queue path before enforcing a renamed requirement.

</details>

**Five minutes · Design follow-up**

Design access for a newly acquired team. Which identities and permissions migrate, which controls are enforced, and how will you validate them?

Draw the flow above in the context of *A platform design for twenty engineering teams*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) · 10 min
  - Focus on About rulesets and About rulesets and protected branches. Use the documented behavior to answer “Why use a queue instead of requiring every author to update repeatedly?”
- **🟡 Recommended reading** · [Managing a merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue) · 8 min
  - Focus on About merge queues and Configuring continuous integration (CI) workflows for merge queues. Identify the assumption in this case that the reference helps test — Two required jobs share a display name. Why is this operationally risky?
- **🟢 Advanced and optional reading** · [Roles in an organization](https://docs.github.com/en/organizations/managing-peoples-access-to-your-organization-with-roles/roles-in-an-organization) · 12 min
  - Focus on About roles and About predefined organization roles. Find one limit or prerequisite relevant to Teams rulesets and merge queues and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — It orchestrates integration against the latest base and earlier queued changes.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-01-Lesson-02-SAML-SCIM-and-managed-users.md) · [Next Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-02-Lesson-01-Large-repositories-and-recovery.md)
