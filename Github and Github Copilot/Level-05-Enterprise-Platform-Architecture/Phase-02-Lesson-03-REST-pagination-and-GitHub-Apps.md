# 42 · REST pagination and GitHub Apps

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-02-Lesson-02-Runner-isolation-and-capacity.md) · [Next Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-03-Lesson-01-Webhooks-queues-and-idempotency.md)

**Level 05 · Phase 02 · Scale and integration**  
⬜ Not Started · 100 minutes · Advanced · Interview importance **Very high**

**Prerequisites** — Complete [41 · Runner isolation and capacity](Phase-02-Lesson-02-Runner-isolation-and-capacity.md).

## Learning objective

Be ready to answer **Would you use a personal token for a shared service?** Demonstrate your reasoning in the context of *A platform design for twenty engineering teams*.

## How it works

A GitHub App installation grants selected resources and permissions. Installation tokens allow automation to act independently of a human account. REST list endpoints paginate. Following server links avoids accidentally treating a first page as a full inventory. GraphQL can select related fields but adds query cost and cursor handling.

```text
installation scope → authenticated request → pages → normalized inventory → reconciliation
```

## Worked example

```powershell
gh auth status
gh api --paginate 'repos/OWNER/REPO/issues?state=all&per_page=2' --jq '.[] | [.number,.title] | @tsv'
```

### Hands-on assignment

Use GitHub CLI authenticated to your sandbox and substitute names. Create at least three issues. Compare one page with all pages. Exclude entries carrying pull_request when counting only issues. Map this manual identity to a proposed read-only App installation. Store IDs rather than mutable titles.

### Troubleshooting

A partial inventory can come from missing installation access or omitted pagination. Inspect response status and rate-limit headers. Honor Retry-After and avoid unbounded parallel retries. Never put a token in a script.

## Interview practice

**30 seconds · Would you use a personal token for a shared service?**

I prefer a narrowly scoped GitHub App with an explicit installation owner and renewable short-lived tokens. Personal credentials couple uptime and auditability to a person's access lifecycle.

**Two minutes · Your nightly inventory lists fewer repositories immediately after an installation change. Is deletion safe?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

First reconcile installation permissions, pagination, request failures and renames by stable ID. A missing item is ambiguous. Mark it unknown until an authoritative check confirms deletion and the retention policy allows cleanup.

</details>

**Five minutes · Design follow-up**

Size the platform for larger repositories and peak build demand. Which bottleneck would you measure first and why?

Draw the flow above in the context of *A platform design for twenty engineering teams*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [About creating GitHub Apps](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/about-creating-github-apps) · 10 min
  - Focus on About GitHub Apps and Building a GitHub App. Use the documented behavior to answer “Would you use a personal token for a shared service?”
- **🟡 Recommended reading** · [Using pagination in the REST API](https://docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api) · 8 min
  - Focus on About pagination and Using link headers. Identify the assumption in this case that the reference helps test — Your nightly inventory lists fewer repositories immediately after an installation change. Is deletion safe?
- **🟢 Advanced and optional reading** · [Rate limits for the REST API](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api) · 12 min
  - Focus on About primary rate limits and About secondary rate limits. Find one limit or prerequisite relevant to REST pagination and GitHub Apps and explain how it changes the lab.
- **🟢 Advanced and optional reading** · [GitHub CLI — gh api](https://cli.github.com/manual/gh_api) · 12 min
  - Focus on --paginate and --jq. Find one limit or prerequisite relevant to REST pagination and GitHub Apps and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — I prefer a narrowly scoped GitHub App with an explicit installation owner and renewable short-lived tokens.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-02-Lesson-02-Runner-isolation-and-capacity.md) · [Next Lesson](../Level-05-Enterprise-Platform-Architecture/Phase-03-Lesson-01-Webhooks-queues-and-idempotency.md)
