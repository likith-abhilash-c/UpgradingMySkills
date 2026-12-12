# 11 · Forks upstream and contribution boundaries

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-01-Lesson-01-Issues-Projects-and-acceptance-tests.md) · [Next Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-01-Lesson-03-Review-comments-ownership-and-approvals.md)

**Level 02 · Phase 01 · Planning and review**  
⬜ Not Started · 80 minutes · Intermediate · Interview importance **High**

**Prerequisites** — Complete [10 · Issues Projects and acceptance tests](Phase-01-Lesson-01-Issues-Projects-and-acceptance-tests.md).

## Learning objective

Be ready to answer **Would you give a fork build deployment credentials?** Demonstrate your reasoning in the context of *A support queue with a reviewed priority rule*.

## How it works

A fork has its own repository context and permissions. A clone is a local copy. In a common fork workflow origin is your fork and upstream is the source. These names are conventions. A pull request crosses the boundary without giving the author upstream write access.

```text
upstream/main → local topic → origin/topic → upstream PR
```

## Worked example

```powershell
git remote -v
git remote add upstream https://github.com/OWNER/queue-lab.git
git fetch upstream
git switch -c feature/priority upstream/main
git push -u origin feature/priority
```

### Hands-on assignment

Use a permitted fork or simulate with your own second clone and origin URL as upstream. Work from a clean clone of the contribution repository. Verify push destination with git remote get-url --push origin. Distinguish the simulation from actual fork permissions.

### Troubleshooting

If the branch tracks upstream/main after creation, a plain push may fail or target an unintended repository. Explicitly set the push destination and inspect git branch -vv.

## Interview practice

**30 seconds · Would you give a fork build deployment credentials?**

No. A proposed change can alter build logic. Run untrusted checks with minimal permissions and isolate privileged publication until trusted review and integration.

**Two minutes · You need to update a fork without changing the contributor's feature. How?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Fetch upstream, inspect the default branch divergence and update the fork's default branch by fast-forward when possible. Push that branch explicitly to origin. Integrating into the feature is a separate choice. Check that the feature tip stayed fixed.

</details>

**Five minutes · Design follow-up**

How should an outside contributor propose a change while the support team owns approval and the initiative remains visible to management?

Draw the flow above in the context of *A support queue with a reviewed priority rule*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [About forks](https://docs.github.com/en/pull-requests/get-started/about-forks) · 10 min
  - Focus on Why use a fork and Forks and branches. Use the documented behavior to answer “Would you give a fork build deployment credentials?”
- **🟡 Recommended reading** · [Git - git-remote Documentation](https://git-scm.com/docs/git-remote) · 8 min
  - Focus on DESCRIPTION and EXAMPLES. Identify the assumption in this case that the reference helps test — You need to update a fork without changing the contributor's feature. How?
- **🟢 Advanced and optional reading** · [About remote repositories](https://docs.github.com/en/get-started/git-basics/about-remote-repositories) · 12 min
  - Focus on About remote repositories and Creating remote repositories. Find one limit or prerequisite relevant to Forks upstream and contribution boundaries and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — A proposed change can alter build logic.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-01-Lesson-01-Issues-Projects-and-acceptance-tests.md) · [Next Lesson](../Level-02-Team-Workflows-and-Recovery/Phase-01-Lesson-03-Review-comments-ownership-and-approvals.md)
