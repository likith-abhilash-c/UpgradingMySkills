# 02 · Identity and repository configuration

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-01-Lesson-01-Git-GitHub-and-Copilot.md) · [Next Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-01-Lesson-03-Staging-and-atomic-commits.md)

**Level 01 · Phase 01 · Local snapshots**  
⬜ Not Started · 60 minutes · Beginner · Interview importance **High**

**Prerequisites** — Complete [01 · Git, GitHub and Copilot](Phase-01-Lesson-01-Git-GitHub-and-Copilot.md).

## Learning objective

Be ready to answer **Does changing user.email sign me into GitHub?** Demonstrate your reasoning in the context of *A versioned team handbook*.

## How it works

A commit records author and committer identities. Git resolves configuration across scopes. A local setting typically overrides a global default, so separate work and personal repositories can carry different addresses. Authentication determines access independently.

```text
system defaults → user defaults → repository values → effective identity
```

## Worked example

```powershell
git config --local user.name "Lab Learner"
git config --local user.email "learner@example.invalid"
git config --show-origin --get user.email
```

### Hands-on assignment

Inside handbook set the two local values. Substitute an approved verified email or GitHub no-reply address before publishing for attribution. Compare the effective email with git config --global --get user.email without changing global settings.

### Troubleshooting

A successful push with the wrong avatar usually points to commit metadata. Inspect git log -1 --format=fuller after committing. Correct future configuration before considering edits to shared history.

## Interview practice

**30 seconds · Does changing user.email sign me into GitHub?**

No. It selects metadata for future commits. A credential manager or SSH key handles transport authentication, and repository permissions determine whether the operation is allowed.

**Two minutes · Two clones use the same email but only one can push. Which evidence matters?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Compare the sanitized remote host, protocol and active credential identity. A local email setting can be identical across machines that authenticate as different users. Check repository role and branch policy only after identifying the actual account.

</details>

**Five minutes · Design follow-up**

Plan a workflow for two engineers who lose network access during a support shift. Which changes survive a restart and which survive loss of the laptop?

Draw the flow above in the context of *A versioned team handbook*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Git - git-config Documentation](https://git-scm.com/docs/git-config) · 10 min
  - Focus on DESCRIPTION and OPTIONS. Use the documented behavior to answer “Does changing user.email sign me into GitHub?”
- **🟡 Recommended reading** · [Git - git-init Documentation](https://git-scm.com/docs/git-init) · 8 min
  - Focus on DESCRIPTION and EXAMPLES. Identify the assumption in this case that the reference helps test — Two clones use the same email but only one can push. Which evidence matters?
- **🟢 Advanced and optional reading** · [Git - gitcredentials Documentation](https://git-scm.com/docs/gitcredentials) · 12 min
  - Focus on DESCRIPTION. Find one limit or prerequisite relevant to Identity and repository configuration and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — It selects metadata for future commits.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-01-Lesson-01-Git-GitHub-and-Copilot.md) · [Next Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-01-Lesson-03-Staging-and-atomic-commits.md)
