# 37 · Cloud Server and migration strategy

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Actions-and-Software-Delivery/Phase-03-Lesson-03-Packages-provenance-and-rollback.md) · [Next Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-01-Lesson-02-SAML-SCIM-and-managed-users.md)

**Level 05 · Phase 01 · Tenancy and governance**  
⬜ Not Started · 100 minutes · Advanced · Interview importance **Very high**

**Prerequisites** — Level 4, HTTP request basics and familiarity with service identities. Enterprise changes are design exercises unless you have an authorized test tenant.

## Learning objective

Be ready to answer **Why can a mirror clone be insufficient?** Demonstrate your reasoning in the context of *A platform design for twenty engineering teams*.

## How it works

Enterprise Cloud delegates platform operations to GitHub. Enterprise Server places more responsibility for infrastructure, upgrades, capacity and recovery on the operator. Residency requirements must specify data categories and allowed processing. Regional hosting alone cannot answer every compliance question.

```text
inventory → placement decision → migration pilot → freeze and reconcile → cutover
```

## Worked example

```text
Inventory row — repository, size, visibility, LFS, integrations, owner
Control row — region, backup owner, restore objective, audit retention
Cutover row — old URL, new URL, last write, validation result
```

### Hands-on assignment

Compare a managed tenant and self-hosted deployment for twenty teams with a regional source requirement and two operators. Score maintenance, identity, integration reachability and recovery. Pilot a disposable repository and compare refs using git ls-remote. Verify issues, releases, rules and secrets separately.

### Troubleshooting

Matching commit counts can hide missing tags or external data. Map unsupported objects before cutover. Retain a read-only source and define how to reconcile new writes if the migration is reversed.

## Interview practice

**30 seconds · Why can a mirror clone be insufficient?**

Git transfer preserves selected Git objects and refs. It does not transport the entire collaboration platform. I inventory review data, permissions, LFS objects, packages, webhooks and automation settings and test migration support per item.

**Two minutes · A pilot transferred Git history but missed issue attachments. Can the team cut over?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Compare the missing class with documented acceptance criteria and retention obligations. Pause if critical, define a supported transfer or archived access route, retest representative links and obtain owner signoff. Keep a single authoritative write location during recovery.

</details>

**Five minutes · Design follow-up**

Design access for a newly acquired team. Which identities and permissions migrate, which controls are enforced, and how will you validate them?

Draw the flow above in the context of *A platform design for twenty engineering teams*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [About GitHub Enterprise Cloud](https://docs.github.com/en/enterprise-cloud@latest/admin/overview/about-github-enterprise-cloud) · 10 min
  - Focus on What are the differences between GitHub Enterprise Cloud and other plans? and About enterprise types. Use the documented behavior to answer “Why can a mirror clone be insufficient?”
- **🟡 Recommended reading** · [About GitHub Enterprise Cloud with data residency](https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/about-github-enterprise-cloud-with-data-residency) · 8 min
  - Focus on What is GitHub Enterprise Cloud? and Why move data to the cloud?. Identify the assumption in this case that the reference helps test — A pilot transferred Git history but missed issue attachments. Can the team cut over?
- **🟢 Advanced and optional reading** · [Migration paths to GitHub](https://docs.github.com/en/migrations/overview/migration-paths-to-github) · 12 min
  - Focus on About migration paths to GitHub and Migrations to GitHub.com. Find one limit or prerequisite relevant to Cloud Server and migration strategy and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — Git transfer preserves selected Git objects and refs.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Actions-and-Software-Delivery/Phase-03-Lesson-03-Packages-provenance-and-rollback.md) · [Next Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-01-Lesson-02-SAML-SCIM-and-managed-users.md)
