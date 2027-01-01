[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-10-Lesson-02-Cache-aside-and-invalidation.md) · [Next lesson →](Phase-11-Lesson-02-Service-Bus-delivery-and-dead-letters.md)

# 21 · Functions triggers and bindings

Level 03 · Phase 11 · Events and background work  
⬜ Not started · 4 hours including practice · Intermediate · Interview priority **High**

**Before starting** — [Cache aside and invalidation](Phase-10-Lesson-02-Cache-aside-and-invalidation.md)

## Engineering problem

A receipt should be generated after checkout without keeping the shopper waiting. What starts the code?

**Learning objective** — Identify the invocation source and separate binding responsibilities. Demonstrate your answer with the exercise below.

## How it works

A Functions host discovers trigger metadata and listens for work. One trigger starts an invocation. Optional input and output bindings connect other resources. A hosting plan affects startup, scaling and networking. Delivery and retry semantics depend on the trigger and extension.

```mermaid
flowchart TD
    0["Queue message"]
    0 --> 1["trigger listener"]
    1 --> 2["invocation"]
    2 --> 3["output operation"]
    3 --> 4["settlement"]
```

**Trace in words** — Queue message → trigger listener → invocation → output operation → settlement

## Decision and trade-offs

An HTTP trigger handles a request. A queue trigger decouples arrival from processing and can redeliver. A binding reduces integration code. An SDK gives explicit control over conditional writes and error handling.

Create a local Python v2 project with `func init receipt-lab --worker-runtime python --model V2`. In that folder install requirements in a virtual environment, replace function_app.py, start Azurite when local settings use development storage, then run `func start`. Compare /api/receipt with /api/receipt?id=42 on the displayed local address. The HTTP example validates input only. Local execution normally skips function-key enforcement.

## Practical assignment

Run the HTTP example with Functions Core Tools and a local storage emulator if required. Pass a missing and valid order ID. Sketch a queue-trigger version and crash it conceptually after writing the receipt but before settlement. Specify its durable deduplication key.

```python
# function_app.py in a Python v2 Functions project
import azure.functions as func
app = func.FunctionApp()
@app.route(route="receipt", auth_level=func.AuthLevel.FUNCTION)
def receipt(req: func.HttpRequest) -> func.HttpResponse:
    if not req.params.get("id"):
        return func.HttpResponse("Missing id", status_code=400)
    return func.HttpResponse("Input accepted")
```

<details>
<summary>Check your result and explain any difference</summary>

Missing input returns 400 and valid input returns 200. A queue replay must find the same receipt by tenant and order ID. Measure time from enqueue to completion including startup. Use managed identity for supported cloud connections.

</details>

## Interview practice

### 30 seconds · What is the difference between a trigger and a binding?

A trigger starts an invocation. Bindings can supply inputs or collect outputs. I use the SDK directly when I need precise control of conditional writes or recovery.

### Two minutes · Does a successful invocation guarantee exactly one receipt?

An effect can commit before acknowledgement fails. Protect the effect independently. Check trigger configuration, host storage access and listener errors when messages accumulate without invocations.

**Expand the answer.** An HTTP trigger handles a request. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — A trigger starts an invocation.
- **Minutes 2–3** — Walk from **Queue message** to **settlement**. Pause at **invocation** and describe the effect of its failure or omission.
- **Minute 4** — Missing input returns 400 and valid input returns 200.
- **Minute 5** — Check trigger configuration, host storage access and listener errors when messages accumulate without invocations. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Azure Functions triggers and bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings) · 15 min for selected material

Focus on **Trigger and binding definitions**. Interview goal — Identify the invocation source and separate binding responsibilities.

### 🟡 Recommended reading

[What is Azure Functions?](https://learn.microsoft.com/en-us/azure/azure-functions/functions-overview) · 12 min for selected material

Focus on **Scenarios**. Interview goal — Relate execution patterns to hosting choices.

### 🟢 Advanced and optional reading

[Queue-Based Load Leveling pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling) · 20 min for selected material

Focus on **Context and problem**. Interview goal — Explain how backlog absorbs a bounded traffic spike.

## Revision and evidence

**Recall without notes** — What is the difference between a trigger and a binding? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-10-Lesson-02-Cache-aside-and-invalidation.md) · [Next lesson →](Phase-11-Lesson-02-Service-Bus-delivery-and-dead-letters.md)
