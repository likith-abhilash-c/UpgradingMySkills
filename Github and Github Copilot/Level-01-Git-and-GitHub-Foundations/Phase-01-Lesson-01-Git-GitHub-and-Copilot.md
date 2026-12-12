# 01 · Git, GitHub and Copilot

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson · start boundary](../00-Start-Here.md) · [Next Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-01-Lesson-02-Identity-and-repository-configuration.md)

**Level 01 · Phase 01 · Local snapshots**  
🟡 In Progress · 60 minutes · Beginner · Interview importance **Very high**

**Prerequisites** — No Git experience required. Use Windows PowerShell, a writable practice directory and installed Git. A GitHub account is needed for the remote phase.

## Learning objective

Be ready to answer **Can I work during a GitHub outage?** Demonstrate your reasoning in the context of *A versioned team handbook*.

## How it works

A shared file named final-v3 tells you little about who changed a rule or why. Git records named points in a project's history. GitHub hosts repositories and adds coordination. Copilot proposes work using available context. Each has a distinct responsibility.

```text
folder → working copy → staging area → local commit → optional remote
```

### A first mental model

Imagine a support handbook shared by two engineers. A changed line in your editor is just a file edit. Saving writes it to disk. Staging selects content for the next checkpoint. Committing records that checkpoint in your local repository. Pushing asks a remote repository to accept your history. A teammate can then fetch it. Copilot can suggest a clearer sentence at the editing stage, but accepting that sentence does not itself publish the handbook.

| Action | Where to check | What it proves |
|---|---|---|
| Save | Reopen the file | The bytes reached your disk |
| Stage | git diff --cached | The proposed snapshot includes this change |
| Commit | git log -1 | A local checkpoint exists |
| Push | Compare the remote ref with your local commit | The remote branch contains the intended revision if the IDs match |

A repository is the history and associated Git data. A working tree is the checked-out set of files. A remote is a configured destination or source. A repository can have zero, one or several remotes.

**First exercise setup** — Open PowerShell in a new empty practice directory outside this knowledge base. If handbook already exists choose a fresh name. The command below creates an empty repository. It creates no GitHub account, remote or commit.

### Trace the boundaries

```mermaid
flowchart TD
  N0["folder"] --> N1
  N1["working copy"] --> N2
  N2["staging area"] --> N3
  N3["local commit"] --> N4
  N4["optional remote"]
```

## Worked example

```powershell
git --version
git init -b main handbook
cd handbook
git status
```

### Hands-on assignment

Draw your laptop and a GitHub repository as separate boxes. Run the example in a fresh parent folder, then locate the hidden .git directory with Get-ChildItem -Force. Expect main with no commits. Explain which operations needed a network. Leave the repository in place for the identity lesson. Explain the difference between saving a file, committing it and sharing it.

### Troubleshooting

An empty GitHub dashboard after init is expected. Check git remote -v. No rows means there is no configured destination.

## Interview practice

**30 seconds · Can I work during a GitHub outage?**

Yes. In a normal full clone I can inspect downloaded history, branch and commit locally. New remote changes and hosted reviews must wait. A local commit alone gives teammates no access.

**Two minutes · The laptop fails after three local commits and before the first push. What can GitHub recover?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Nothing from those commits unless another copy reached it. Separate the checkpoint you create from the copies you keep. Like a camera roll and a shared album, saving locally and sharing are two distinct actions. Push reviewed work to an approved remote and maintain backups for other important data.

</details>

**Five minutes · Design follow-up**

Plan a workflow for two engineers who lose network access during a support shift. Which changes survive a restart and which survive loss of the laptop?

Draw the flow above in the context of *A versioned team handbook*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Git - gittutorial Documentation](https://git-scm.com/docs/gittutorial) · 10 min
  - Focus on DESCRIPTION. Use the documented behavior to answer “Can I work during a GitHub outage?”
- **🟡 Recommended reading** · [Hello World](https://docs.github.com/en/get-started/using-github/hello-world) · 8 min
  - Focus on Introduction and Step 1: Create a repository. Identify the assumption in this case that the reference helps test — The laptop fails after three local commits and before the first push. What can GitHub recover?
- **🟢 Advanced and optional reading** · [Git - gitglossary Documentation](https://git-scm.com/docs/gitglossary) · 12 min
  - Focus on DESCRIPTION. Find one limit or prerequisite relevant to Git, GitHub and Copilot and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — In a normal full clone I can inspect downloaded history, branch and commit locally.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson · start boundary](../00-Start-Here.md) · [Next Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-01-Lesson-02-Identity-and-repository-configuration.md)
