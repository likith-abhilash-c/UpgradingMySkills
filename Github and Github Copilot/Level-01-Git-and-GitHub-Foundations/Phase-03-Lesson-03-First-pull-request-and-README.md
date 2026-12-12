# 09 · First pull request and README

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-03-Lesson-02-Push-fetch-pull-and-clone.md) · [Next Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-01-Lesson-01-Issues-Projects-and-acceptance-tests.md)

**Level 01 · Phase 03 · Remote collaboration**  
⬜ Not Started · 60 minutes · Beginner · Interview importance **Very high**

**Prerequisites** — Complete [08 · Push fetch pull and clone](Phase-03-Lesson-02-Push-fetch-pull-and-clone.md).

## Learning objective

Be ready to answer **Is a pull request a Git object?** Demonstrate your reasoning in the context of *A versioned team handbook*.

## How it works

A pull request proposes integrating a head branch into a base. GitHub presents commits, a comparison and a conversation. The base determines the destination. A README supplies entry instructions and a reproducible check for someone seeing the project for the first time.

```text
topic commit → push → draft PR → review → merge → fresh clone
```

## Worked example

```powershell
git switch -c docs/onboarding
Add-Content README.md 'Check the schedule in hours.md'
git add README.md
git commit -m "Link onboarding to the schedule"
git push -u origin docs/onboarding
```

### Hands-on assignment

Open a PR into main. State the problem, change and verification steps. Inspect Files changed. Ask a collaborator for feedback if available or label your own review as a simulation. Merge if allowed, switch to main and pull --ff-only. Validate the instructions in peer.

### Troubleshooting

Unexpected files often mean a wrong base or a branch cut from another feature. Fetch and inspect git diff origin/main...HEAD before changing the PR.

## Interview practice

**30 seconds · Is a pull request a Git object?**

No. Git stores commits and refs. GitHub adds discussion, approvals and checks around a proposed integration. A clone alone cannot reproduce the full review record.

**Two minutes · The PR shows ten commits but you wrote one. How do you verify the cause?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Compare the selected base with the intended target and inspect the merge base with git merge-base HEAD origin/main. If the branch was cut from another topic, create a clean branch from the target and transfer just the independent change, preserving the original for comparison.

</details>

**Five minutes · Design follow-up**

Design the path from a local edit to a teammate’s verified copy. Where can the wrong account, branch or revision enter the process?

Draw the flow above in the context of *A versioned team handbook*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Hello World](https://docs.github.com/en/get-started/using-github/hello-world) · 10 min
  - Focus on Introduction and Step 1: Create a repository. Use the documented behavior to answer “Is a pull request a Git object?”
- **🟡 Recommended reading** · [About pull requests](https://docs.github.com/en/pull-requests/get-started/about-pull-requests) · 8 min
  - Focus on Why use pull requests and What you can do with pull requests. Identify the assumption in this case that the reference helps test — The PR shows ten commits but you wrote one. How do you verify the cause?
- **🟢 Advanced and optional reading** · [About the repository README file](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) · 12 min
  - Focus on About READMEs and Auto-generated table of contents for markdown files. Find one limit or prerequisite relevant to First pull request and README and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — Git stores commits and refs.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-03-Lesson-02-Push-fetch-pull-and-clone.md) · [Next Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-01-Lesson-01-Issues-Projects-and-acceptance-tests.md)
