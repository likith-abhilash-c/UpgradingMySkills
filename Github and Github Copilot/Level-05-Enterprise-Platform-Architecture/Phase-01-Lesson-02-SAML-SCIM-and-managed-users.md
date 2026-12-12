# 38 · SAML SCIM and managed users

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-01-Lesson-01-Cloud-Server-and-migration-strategy.md) · [Next Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-01-Lesson-03-Teams-rulesets-and-merge-queues.md)

**Level 05 · Phase 01 · Tenancy and governance**  
⬜ Not Started · 100 minutes · Advanced · Interview importance **Very high**

**Prerequisites** — Complete [37 · Cloud Server and migration strategy](Phase-01-Lesson-01-Cloud-Server-and-migration-strategy.md).

## Learning objective

Be ready to answer **Does removing a directory user erase their work?** Demonstrate your reasoning in the context of *A platform design for twenty engineering teams*.

## How it works

SAML single sign-on conveys authentication assertions. SCIM automates lifecycle operations such as provisioning and deprovisioning. Enterprise Managed Users puts account lifecycle under enterprise identity control with collaboration restrictions. Actual repository access also depends on memberships and roles.

```text
directory → provisioning → managed account and groups → teams → repository access
```

## Worked example

```text
Join — provision developer, map group, verify sandbox read
Move — remove old group, grant new team, verify both changes
Leave — suspend through IdP, verify access removal, transfer ownership
```

### Hands-on assignment

Draw separate sign-in and provisioning paths. Simulate a developer moving from support to billing. Record desired and actual access, sync delay and an escalation owner. Include automation that must continue after departure using an app identity.

### Troubleshooting

Successful SSO with no repository access points to provisioning, team mapping or permissions. Check directory events and group mapping before granting a manual exception. A copied local checkout may persist after deprovisioning.

## Interview practice

**30 seconds · Does removing a directory user erase their work?**

Removing access and deleting historical contributions are different operations. I verify suspension and remaining credentials under the chosen account model, preserve audit history and transfer operational responsibilities.

**Two minutes · A transferred employee retains access through a direct grant. What does that reveal?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Directory group removal handled one path only. Enumerate direct repository access, nested teams, organization defaults and app authorizations. Correct the unwanted grant, recheck effective access and add this case to access reviews.

</details>

**Five minutes · Design follow-up**

Design access for a newly acquired team. Which identities and permissions migrate, which controls are enforced, and how will you validate them?

Draw the flow above in the context of *A platform design for twenty engineering teams*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [About SAML for enterprise IAM](https://docs.github.com/en/enterprise-cloud@latest/admin/managing-iam/understanding-iam-for-enterprises/about-saml-for-enterprise-iam) · 10 min
  - Focus on About SAML SSO for your enterprise and Supported IdPs. Use the documented behavior to answer “Does removing a directory user erase their work?”
- **🟡 Recommended reading** · [Configuring SCIM provisioning for Enterprise Managed Users](https://docs.github.com/en/enterprise-cloud@latest/admin/managing-iam/provisioning-user-accounts-with-scim/configuring-scim-provisioning-for-users) · 8 min
  - Focus on About user lifecycle management with SCIM and Configuring user provisioning for Enterprise Managed Users. Identify the assumption in this case that the reference helps test — A transferred employee retains access through a direct grant. What does that reveal?
- **🟢 Advanced and optional reading** · [Deprovisioning and reinstating users with SCIM](https://docs.github.com/en/enterprise-cloud@latest/admin/managing-iam/provisioning-user-accounts-with-scim/deprovisioning-and-reinstating-users) · 12 min
  - Focus on Types of user deprovisioning and Effects of deprovisioning a user. Find one limit or prerequisite relevant to SAML SCIM and managed users and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — Removing access and deleting historical contributions are different operations.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-01-Lesson-01-Cloud-Server-and-migration-strategy.md) · [Next Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-01-Lesson-03-Teams-rulesets-and-merge-queues.md)
