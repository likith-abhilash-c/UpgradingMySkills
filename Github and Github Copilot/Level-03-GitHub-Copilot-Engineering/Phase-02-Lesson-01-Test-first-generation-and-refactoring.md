# 22 · Test first generation and refactoring

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-01-Lesson-03-Repository-retrieval-and-model-selection.md) · [Next Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-02-Lesson-02-Debugging-with-evidence.md)

**Level 03 · Phase 02 · Implementation and evaluation**  
⬜ Not Started · 80 minutes · Intermediate · Interview importance **Very high**

**Prerequisites** — Complete [21 · Repository retrieval and model selection](Phase-01-Lesson-03-Repository-retrieval-and-model-selection.md).

## Learning objective

Be ready to answer **Does full line coverage prove the boundary is correct?** Demonstrate your reasoning in the context of *A tested service change with an AI review log*.

## How it works

A test oracle specifies the expected result independently of the implementation. Generating both from the same mistaken premise can make a defect look correct. Characterization tests preserve observed behavior, while acceptance tests encode intended behavior. Resolve discrepancies before refactoring.

```text
human contract → failing example → minimal fix → passing suite → refactor
```

### Trace the boundaries

```mermaid
flowchart TD
  N0["human contract"] --> N1
  N1["failing example"] --> N2
  N2["minimal fix"] --> N3
  N3["passing suite"] --> N4
  N4["refactor"]
```

## Worked example

```python
# test_ticket.py
import unittest
from ticket import priority

class PriorityTests(unittest.TestCase):
    def test_boundary(self):
        for age, want in [(59,"normal"),(60,"urgent"),(61,"urgent")]:
            with self.subTest(age=age):
                self.assertEqual(priority(age), want)

    def test_negative(self):
        with self.assertRaises(ValueError):
            priority(-1)
```

### Hands-on assignment

Run python -m unittest -v from the project root. Deliberately use > in the lab and verify the age 60 case fails. Ask Copilot for the smallest production edit without changing tests. Restore >= and run again. Extract a named threshold while preserving results. Before running, replace the unfinished ticket.py stub with the working priority function from Level 2.

### Troubleshooting

A green run showing zero tests proves nothing. Check file naming, method prefixes and working directory. Confirm the intentional mutation causes failure before trusting the suite.

## Interview practice

**30 seconds · Does full line coverage prove the boundary is correct?**

No. Both > and >= can execute the same lines. An input equal to the threshold and an independent expected value distinguish their behavior.

**Two minutes · A refactor changes negative ages to zero and all tests pass. What is missing?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

The suite likely lacks the rejection case or tests an unused function. Verify test discovery and import path. Add an exception assertion to the public entry point, reproduce the failure on the changed version and restore the agreed behavior.

</details>

**Five minutes · Design follow-up**

The team proposes accepting generated changes whenever tests pass. Design a review process that detects a shared misunderstanding of the contract.

Draw the flow above in the context of *A tested service change with an AI review log*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [Prompt engineering for GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-engineering) · 10 min
  - Focus on Start general, then get specific and Give examples. Use the documented behavior to answer “Does full line coverage prove the boundary is correct?”
- **🟡 Recommended reading** · [Application card: GitHub Copilot inline suggestions](https://docs.github.com/en/copilot/responsible-use/inline-suggestions) · 8 min
  - Focus on 1. Overview and 2. Key terms. Identify the assumption in this case that the reference helps test — A refactor changes negative ages to zero and all tests pass. What is missing?
- **🟢 Advanced and optional reading** · [Application card: GitHub Copilot Chat](https://docs.github.com/en/copilot/responsible-use/chat) · 12 min
  - Focus on 1. Overview and 2. Key terms. Find one limit or prerequisite relevant to Test first generation and refactoring and explain how it changes the lab.
- **🟢 Advanced and optional reading** · [unittest — Unit testing framework — Python 3.15.3 documentation](https://docs.python.org/3/library/unittest.html) · 12 min
  - Focus on Basic example and Command-Line Interface. Find one limit or prerequisite relevant to Test first generation and refactoring and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — Both > and >= can execute the same lines.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-01-Lesson-03-Repository-retrieval-and-model-selection.md) · [Next Lesson](../Level-03-GitHub-Copilot-Engineering/Phase-02-Lesson-02-Debugging-with-evidence.md)
