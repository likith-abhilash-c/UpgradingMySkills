[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-08-Lesson-01-Virtual-machines-and-managed-hosting.md) · [Next lesson →](../Level-03-Application-Development/Phase-09-Lesson-01-Blob-Storage-and-object-lifecycles.md)

# 16 · Project 2 Deploy a health API

Level 02 · Phase 08 · Compute and first deployment  
⬜ Not started · 7 hours including practice · Foundational to intermediate · Interview priority **High**

**Before starting** — [Virtual machines and managed hosting](Phase-08-Lesson-01-Virtual-machines-and-managed-hosting.md)

## Engineering problem

A support team needs an HTTPS endpoint that reports whether the order API process can respond.

**Learning objective** — Explain when managed HTTP hosting fits. Demonstrate your answer with the exercise below.

## How it works

App Service separates the app configuration from the plan supplying compute. Multiple apps on a plan can compete for resources. The platform routes requests to workers. Your process must start correctly and respond on the expected interface and port.

```mermaid
flowchart TD
    0["HTTPS client"]
    0 --> 1["App Service frontend"]
    1 --> 2["worker process"]
    2 --> 3["health response"]
```

**Trace in words** — HTTPS client → App Service frontend → worker process → health response

## Decision and trade-offs

Liveness reports process health. Readiness indicates ability to serve traffic. An endpoint returning 200 without checking storage proves only the first. Keep detailed diagnostics behind authorization.

Create a dedicated folder containing app.py and requirements.txt. Put Flask and gunicorn on separate lines in requirements.txt. Gunicorn runs on the Linux host. Use the Flask development server only on loopback for the local lab.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install Flask
.\.venv\Scripts\python.exe -m flask --app app run
# From a second terminal
curl.exe -i http://127.0.0.1:5000/health
curl.exe -i http://127.0.0.1:5000/missing
```

Exclude .venv and local settings from deployment. Resolve and lock tested dependency versions for reproducible releases. For a Linux startup override use `gunicorn --bind 0.0.0.0:8000 app:app` with the port expected by your host.

## Practical assignment

Create the files below. Run locally, request /health and /missing, then stop the process. For a hosted run create a Linux Python web app on a supported runtime in an isolated plan, deploy the folder with the VS Code App Service extension and inspect startup logs. Enforce HTTPS. Save a redacted response and cost estimate.

```python
# app.py
from flask import Flask
app = Flask(__name__)

@app.get("/health")
def health():
    return {"status": "ok"}, 200
```

<details>
<summary>Check your result and explain any difference</summary>

Accept a 200 JSON response on /health and 404 on /missing. Verify a restart restores service without local state. Record local and hosted results separately. Remove only dedicated lab resources after reviewing dependencies and confirm plan charges cease.

</details>

## Interview practice

### 30 seconds · What does a successful health endpoint prove?

It proves that the tested path responded at that instant. My simple endpoint shows liveness. I need separate readiness and synthetic order checks to claim checkout works.

### Two minutes · Local works but hosted requests fail. Where do you start?

Inspect deployment logs for dependency installation, then runtime logs for module name and binding errors. Verify the configured startup command loads app:app. Compare cold and warm response times before adding capacity.

**Expand the answer.** Liveness reports process health. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — It proves that the tested path responded at that instant.
- **Minutes 2–3** — Walk from **HTTPS client** to **health response**. Pause at **worker process** and describe the effect of its failure or omission.
- **Minute 4** — Accept a 200 JSON response on /health and 404 on /missing.
- **Minute 5** — Compare cold and warm response times before adding capacity. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[App Service overview](https://learn.microsoft.com/en-us/azure/app-service/overview) · 15 min for selected material

Focus on **Why Use Azure App Service?**. Interview goal — Explain when managed HTTP hosting fits.

### 🟡 Recommended reading

[Basic web application](https://learn.microsoft.com/en-us/azure/architecture/web-apps/app-service/architectures/basic-web-app) · 12 min for selected material

Focus on **Architecture**. Interview goal — Trace ingress, processing and storage in a basic application.

### 🟢 Advanced and optional reading

[Set up staging environments in Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots) · 20 min for selected material

Focus on **Understand what happens during a swap**. Interview goal — Identify settings that move in a swap and plan rollback.

## Revision and evidence

**Recall without notes** — What does a successful health endpoint prove? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-08-Lesson-01-Virtual-machines-and-managed-hosting.md) · [Next lesson →](../Level-03-Application-Development/Phase-09-Lesson-01-Blob-Storage-and-object-lifecycles.md)
