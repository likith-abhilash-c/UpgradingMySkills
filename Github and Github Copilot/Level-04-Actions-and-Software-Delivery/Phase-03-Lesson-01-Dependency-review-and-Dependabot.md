# 34 · Dependency review and Dependabot

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Actions-and-Software-Delivery/Phase-02-Lesson-03-OIDC-environments-and-release-approval.md) · [Next Lesson](../Level-04-Actions-and-Software-Delivery/Phase-03-Lesson-02-Code-scanning-and-secret-response.md)

**Level 04 · Phase 03 · Supply chain and operations**  
⬜ Not Started · 100 minutes · Advanced · Interview importance **High**

**Prerequisites** — Complete [33 · OIDC environments and release approval](Phase-02-Lesson-03-OIDC-environments-and-release-approval.md).

## Learning objective

Be ready to answer **Can a clean dependency review certify the entire repository?** Demonstrate your reasoning in the context of *A gated Python release pipeline*.

## How it works

A dependency graph describes detected components. Review examines changes introduced by a PR. Alerts concern known vulnerable versions. Security updates aim to remediate affected dependencies while scheduled version updates manage routine drift. Each update still needs compatibility checks.

```text
manifest change → dependency comparison → update PR → tests and review
```

## Worked example

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: "/"
    schedule:
      interval: weekly
```

### Hands-on assignment

In the sandbox inspect workflow action versions and add the example to the default branch through review. Predict which dependencies it covers. Compare a direct action bump with a transitive Python dependency. Define an owner, test suite and expiry for a deferred update.

### Troubleshooting

No PR may mean no newer eligible version, disabled settings or configuration errors. Inspect update logs before widening scope. Scheduled Actions updates will not maintain a pip requirements file without its own entry.

## Interview practice

**30 seconds · Can a clean dependency review certify the entire repository?**

No. It evaluates available information about changes. Existing risks, incomplete manifests and newly disclosed issues require ongoing monitoring and accountable remediation.

**Two minutes · A dependency update fixes an alert and breaks a client. How do you prioritize?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Assess exposure, affected deployment paths and the compatibility failure. Test an alternative patched line or a bounded adaptation. Record an accountable time-limited mitigation when immediate rollout is unsafe. Keep regression evidence with the decision.

</details>

**Five minutes · Design follow-up**

An urgent package correction is required. Trace the dependency, reviewed fix, build identity and deployment rollback decision.

Draw the flow above in the context of *A gated Python release pipeline*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Dependency review](https://docs.github.com/en/code-security/concepts/supply-chain-security/dependency-review) · 10 min
  - Focus on About dependency review and Enabling dependency review. Use the documented behavior to answer “Can a clean dependency review certify the entire repository?”
- **🟡 Recommended reading** · [Dependabot security updates](https://docs.github.com/en/code-security/concepts/supply-chain-security/dependabot-security-updates) · 8 min
  - Focus on About Dependabot security updates and About grouped security updates. Identify the assumption in this case that the reference helps test — A dependency update fixes an alert and breaks a client. How do you prioritize?
- **🟢 Advanced and optional reading** · [About the dependabot.yml file](https://docs.github.com/en/code-security/concepts/supply-chain-security/about-the-dependabot-yml-file) · 12 min
  - Focus on What the dependabot.yml file does and Where to store the dependabot.yml file. Find one limit or prerequisite relevant to Dependency review and Dependabot and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — It evaluates available information about changes.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-04-Actions-and-Software-Delivery/Phase-02-Lesson-03-OIDC-environments-and-release-approval.md) · [Next Lesson](../Level-04-Actions-and-Software-Delivery/Phase-03-Lesson-02-Code-scanning-and-secret-response.md)
