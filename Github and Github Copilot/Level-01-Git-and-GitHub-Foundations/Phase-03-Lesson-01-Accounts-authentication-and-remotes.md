# 07 · Accounts authentication and remotes

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-02-Lesson-03-Branches-and-three-way-merges.md) · [Next Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-03-Lesson-02-Push-fetch-pull-and-clone.md)

**Level 01 · Phase 03 · Remote collaboration**  
⬜ Not Started · 60 minutes · Beginner · Interview importance **High**

**Prerequisites** — Complete [06 · Branches and three way merges](Phase-02-Lesson-03-Branches-and-three-way-merges.md).

## Learning objective

Be ready to answer **Does read access guarantee push access?** Demonstrate your reasoning in the context of *A versioned team handbook*.

## How it works

GitHub account recovery, Git transport and repository authorization answer different questions. Two-factor authentication protects sign-in. SSH proves possession of a private key. HTTPS typically uses a credential helper. A remote is a local nickname for a URL.

```text
client → authenticated identity → organization policy → repository permission
```

## Worked example

```powershell
git remote -v
git remote add origin https://github.com/OWNER/handbook.git
git remote get-url origin
```

### Hands-on assignment

Enable account recovery options and store codes privately. Create an empty private sandbox repository without an initial README. Replace OWNER with your account. Add the remote once and use git ls-remote origin to test read access. An empty repository can return no refs.

### Troubleshooting

For repository not found, verify the URL and signed-in account, membership and any required SSO authorization. If origin already exists inspect it before changing anything. Never paste credentials into a URL.

## Interview practice

**30 seconds · Does read access guarantee push access?**

No. A user can clone a repository yet lack write permission or face branch rules. Check the identity used by the Git client separately from the browser session.

**Two minutes · The browser shows your repository but HTTPS clone fails. What changes first?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Check the exact owner and host, then which account the credential manager selected. Browser cookies do not automatically authenticate Git. Use the supported sign-in flow for the correct host and avoid publishing diagnostic output containing credentials.

</details>

**Five minutes · Design follow-up**

Design the path from a local edit to a teammate’s verified copy. Where can the wrong account, branch or revision enter the process?

Draw the flow above in the context of *A versioned team handbook*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [About SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/about-ssh) · 10 min
  - Focus on Up next. Use the documented behavior to answer “Does read access guarantee push access?”
- **🟡 Recommended reading** · [About two-factor authentication](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/about-two-factor-authentication) · 8 min
  - Focus on Two-factor authentication recovery codes and Requiring two-factor authentication in your organization. Identify the assumption in this case that the reference helps test — The browser shows your repository but HTTPS clone fails. What changes first?
- **🟢 Advanced and optional reading** · [Configuring two-factor authentication recovery methods](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication-recovery-methods) · 12 min
  - Focus on About the recovery codes file and SSH keys. Find one limit or prerequisite relevant to Accounts authentication and remotes and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — A user can clone a repository yet lack write permission or face branch rules.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-02-Lesson-03-Branches-and-three-way-merges.md) · [Next Lesson](../Level-01-Git-and-GitHub-Foundations/Phase-03-Lesson-02-Push-fetch-pull-and-clone.md)
