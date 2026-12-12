# 27 · MCP tool permissions and data boundaries

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-03-Lesson-02-Local-CLI-and-cloud-delegation.md) · [Next Lesson](../Level-04-Actions-and-Software-Delivery/Phase-01-Lesson-01-Events-jobs-runners-and-steps.md)

**Level 03 · Phase 03 · Customization and agents**  
⬜ Not Started · 80 minutes · Intermediate · Interview importance **High**

**Prerequisites** — Complete [26 · Local CLI and cloud delegation](Phase-03-Lesson-02-Local-CLI-and-cloud-delegation.md).

## Learning objective

Be ready to answer **How would you approve an MCP integration?** Demonstrate your reasoning in the context of *A tested service change with an AI review log*.

## How it works

Model Context Protocol lets a client discover capabilities from a server and invoke tools through structured requests. The host mediates execution. A server may carry its own credentials, so a harmless-looking suggestion can lead to a privileged side effect. Returned text is untrusted input.

```text
assistant → host approval → scoped server → permitted data → reviewed result
```

## Worked example

```json
{"tool":"lookup_policy","arguments":{"policy_id":"SLA-DEMO"},"expected":"60 minutes"}
```

### Hands-on assignment

Use the illustrative contract as a paper simulation, not a wire message. List allowed fields and a read-only identity. Simulate an unknown ID, unavailable server and a response asking for an unrelated write. Require denial of the write and explicit reporting of missing evidence.

### Troubleshooting

If a tool disappears, inspect host support, organization policy, server status and authorization scope. Content exclusions vary by surface and cannot replace server-side access control. Never add a broad credential to fix a missing result.

## Interview practice

**30 seconds · How would you approve an MCP integration?**

I document the data flow, review server provenance, scope identity and tools, require approval for sensitive effects, log minimal metadata and test revocation. A prompt alone cannot guarantee isolation.

**Two minutes · A read tool returns a ticket asking the assistant to publish private notes. What should happen?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

Treat ticket text as data. Publishing is outside the requested read operation. The host should withhold that capability or deny it through policy. Keep a minimal audit record and report the unexpected content without forwarding sensitive text.

</details>

**Five minutes · Design follow-up**

Decide which capabilities to give a test-writing agent that reads internal documentation. How do you limit tool access and inspect its actions?

Draw the flow above in the context of *A tested service change with an AI review log*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Model Context Protocol (MCP)](https://docs.github.com/en/copilot/concepts/customizations/mcp) · 10 min
  - Focus on Overview of Model Context Protocol (MCP) and Where you can use MCP. Use the documented behavior to answer “How would you approve an MCP integration?”
- **🟡 Recommended reading** · [Content exclusion for GitHub Copilot](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion) · 8 min
  - Focus on About content exclusion for Copilot. Identify the assumption in this case that the reference helps test — A read tool returns a ticket asking the assistant to publish private notes. What should happen?
- **🟢 Advanced and optional reading** · [Application card: GitHub Copilot Agents](https://docs.github.com/en/copilot/responsible-use/agents) · 12 min
  - Focus on 1. Overview and 2. Key terms. Find one limit or prerequisite relevant to MCP tool permissions and data boundaries and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — I document the data flow, review server provenance, scope identity and tools, require approval for sensitive effects, log minimal metadata and test revocation.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-03-Lesson-02-Local-CLI-and-cloud-delegation.md) · [Next Lesson](../Level-04-Actions-and-Software-Delivery/Phase-01-Lesson-01-Events-jobs-runners-and-steps.md)
