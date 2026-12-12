# 08 · Push fetch pull and clone

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-03-Lesson-01-Accounts-authentication-and-remotes.md) · [Next Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-03-Lesson-03-First-pull-request-and-README.md)

**Level 01 · Phase 03 · Remote collaboration**  
⬜ Not Started · 60 minutes · Beginner · Interview importance **Very high**

**Prerequisites** — Complete [07 · Accounts authentication and remotes](Phase-03-Lesson-01-Accounts-authentication-and-remotes.md).

## Learning objective

Be ready to answer **Why does status say up to date when a colleague pushed?** Demonstrate your reasoning in the context of *A versioned team handbook*.

## How it works

Push asks a remote to update refs. Fetch downloads objects and updates remote-tracking refs under configured mappings. Pull fetches then integrates according to options. The tracking name origin/main is a local observation that ages between fetches.

```text
remote main → fetch → origin/main → integration → local main
```

## Worked example

```powershell
git push -u origin main
git clone https://github.com/OWNER/handbook.git ../peer
git fetch origin
git branch -vv
git log --oneline HEAD..origin/main
```

### Hands-on assignment

Replace OWNER. In peer change and commit a handbook line and push. Back in handbook record HEAD before and after fetch. Verify only origin/main advanced. Run git pull --ff-only and compare IDs again.

### Troubleshooting

A non-fast-forward rejection protects changes on the remote. Fetch, inspect git log --graph --oneline --all and reconcile the histories. Communicate before rewriting any published branch.

## Interview practice

**30 seconds · Why does status say up to date when a colleague pushed?**

Status compares local refs. Until I fetch, my remote-tracking ref can still represent yesterday's state. I check the upstream mapping and fetch time before trusting that comparison.

**Two minutes · Local main has one private commit and origin/main has two new ones. Predict the pull.**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Assuming both sides forked from the same base, git pull --ff-only fetches and then refuses to move the divergent branch. The three commits remain available. Merge or rebase the private work as agreed, then test and push normally.

</details>

**Five minutes · Design follow-up**

Design the path from a local edit to a teammate’s verified copy. Where can the wrong account, branch or revision enter the process?

Draw the flow above in the context of *A versioned team handbook*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Git - git-fetch Documentation](https://git-scm.com/docs/git-fetch) · 10 min
  - Focus on DESCRIPTION and OPTIONS. Use the documented behavior to answer “Why does status say up to date when a colleague pushed?”
- **🟡 Recommended reading** · [Git - git-push Documentation](https://git-scm.com/docs/git-push) · 8 min
  - Focus on DESCRIPTION and OPTIONS. Identify the assumption in this case that the reference helps test — Local main has one private commit and origin/main has two new ones. Predict the pull.
- **🟢 Advanced and optional reading** · [Git - git-pull Documentation](https://git-scm.com/docs/git-pull) · 12 min
  - Focus on DESCRIPTION and EXAMPLES. Find one limit or prerequisite relevant to Push fetch pull and clone and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — Status compares local refs.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-03-Lesson-01-Accounts-authentication-and-remotes.md) · [Next Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-03-Lesson-03-First-pull-request-and-README.md)
