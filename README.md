# Construction AI Toolkit

**AI-enabled construction project risk forecasting and regulatory knowledge retrieval**

A product prototype for construction project managers who need to see schedule slippage, identify its drivers, and assess risks before making planning decisions. The web dashboard (Site Control) combines project visibility, deterministic risk rules, probabilistic forecasting, and a regulation retrieval service. Slack and MCP integrations are included in the codebase.

> Portfolio prototype, not a live client deployment. The screenshots use the bundled demonstration dataset dated **30 September 2024**. Project names, client fields, budgets and defects are illustrative sample records and do not represent verified client engagements or real incidents.

[Product overview](#product-overview) · [Live local validation](#local-validation) · [Evaluation evidence](#evaluation-evidence) · [Quick start](#quick-start) · [Technical reference](TECHNICAL_REFERENCE.md)

![Site Control portfolio dashboard with demo project progress and risk KPIs](assets/screenshots/portfolio.webp)

## Product overview

| User problem | Product capability |
| --- | --- |
| Project managers have to reconcile progress information across tasks and projects. | A portfolio dashboard shows planned vs. actual progress, overdue critical-path tasks, defects and compliance status for 10 demo projects. |
| A late activity can affect downstream work, but the final delay is uncertain. | Gantt and dependency views, deterministic risk findings, and a 2,000-run Monte Carlo finish-date forecast expose the schedule drivers and P50/P80/P90 estimates. |
| Site staff need to find relevant regulations without guessing or accepting irrelevant results. | A searchable WHS corpus of 558 regulations split into 634 text chunks, with BGE-M3 embeddings, exact clause matching and similarity-based abstention. |
| Different roles need different access and accountability. | Configurable role-based permissions with project/crew scope and an audit log; the same policy layer is designed to serve the web, Slack and MCP interfaces. |

### Product and AI design decisions

- **Separate the decision from the explanation.** Rules determine alert severity; a bounded LLM workflow is available for root-cause investigation and grounded explanations. This reduces reliance on an unconstrained model for alert decisions.
- **Show uncertainty rather than a single deadline.** Monte Carlo simulations use task dependencies and historical actual/planned duration ratios; forecasts also account for seasonal rainfall. P50/P80/P90 are modelled percentiles, not guarantees.
- **Prefer relevance over forced answers.** The retrieval pipeline checks a similarity threshold and can return no matching clauses. Optional LLM query rewriting is evaluated separately.
- **Make changes traceable.** Use project/crew-scoped permissions and record relevant operations in the audit log.

### Project workflows

| Schedule timeline | Defects and compliance |
| --- | --- |
| ![Gantt chart](assets/screenshots/timeline.webp) | ![Defect and compliance records](assets/screenshots/defects-compliance.webp) |

![Task dependency graph with critical path and progress](assets/screenshots/workflow.webp)

## Local validation

The project was built and run locally on an Intel Mac using Colima and Docker Compose on **19 December 2026**. The captures below are from that running instance, not UI mockups.

### Scenario: update task progress and recalculate risk

In demo project PRJ-001, the completion value of Concrete Piling (T003) was changed from 72% to 90%. The forecast was re-run, then the original input was restored and the original forecast returned.

| Metric | Baseline | Updated scenario |
| --- | ---: | ---: |
| T003 completion | 72% | 90% |
| Overall project completion (displayed) | 23% | 26% |
| Modelled probability of finishing >58 days after task plan | 65% | 49% |
| Rule-based critical-path slip estimate | 103 days | 61 days |
| P50 finish date | 26 Oct 2025 | 9 Oct 2025 |
| T003 schedule risk | HIGH | MEDIUM |
| Overall assessed risk | HIGH | HIGH |

**Interpretation:** the 16-percentage-point decrease is a simulated change in estimated probability, not a realised reduction in real construction delays. The remaining high-severity demo defect explains why overall risk did not fall with the schedule risk.

<details open>
<summary>Baseline forecast (72% task completion)</summary>

![Baseline forecast, 65 percent probability of exceeding 58 days late](assets/screenshots/forecast-baseline.webp)

</details>
<details>
<summary>Updated forecast (90% task completion)</summary>

![Updated forecast, 49 percent probability of exceeding 58 days late](assets/screenshots/forecast-updated.webp)

</details>

### Regulation retrieval smoke tests

All 634 chunks were loaded and embedded locally with BGE-M3; the PostgreSQL HNSW vector index was created. Query rewriting was disabled for these two tests to isolate vector retrieval.

| Test | Observed result |
| --- | --- |
| In-corpus asbestos notification question (from the repository evaluation set) | Expected R466-P1 ranked first, cosine similarity **0.751**. |
| Out-of-corpus tower-crane income-tax question (from the evaluation set) | No clauses returned; best similarity **0.49**, below the configured threshold **0.517** (shown rounded to 0.52). |

These two checks validate basic retrieval and abstention in the local deployment. They do not establish generalisation to unseen queries or correctness of LLM-generated legal advice.

### Permissions and audit

The admin permission matrix loaded, and the audit log recorded task progress changes and forecast requests. Role-by-role access enforcement, Slack, MCP client integration, automatic scheduled alerts and LLM-generated explanations were not individually exercised in this local smoke test.

| Configurable permissions | Operation audit log |
| --- | --- |
| ![Role permission matrix](assets/screenshots/permissions.webp) | ![Actual task update and forecast audit records](assets/screenshots/audit-log.webp) |

## Evaluation evidence

The repository includes previously recorded offline experiments. The numbers below describe those experiments, **not** results re-run during the December local smoke test, production accuracy, or commercial outcomes.

| Experiment | Baseline → selected configuration | Scope |
| --- | --- | --- |
| Regulation retrieval Hit@5 | 49% → 94% | Keyword vs. BGE-M3 + Qwen2.5 7B query rewriting; 51 in-corpus test questions, refusal disabled for ranking. With refusal enabled, end-to-end Hit@5 was 92%. |
| Regulation retrieval abstention | 10/10 out-of-corpus test questions refused | BGE-M3 + rewrite, threshold tuned on development split; 2% of in-corpus test questions wrongly refused. |
| Alert decision agreement | 17% → 80% | Autonomous vs. rule-led Qwen2.5 7B, on 20 AI-labelled demo scenarios; not ground-truth prediction accuracy. |
| Judged explanation actionability | 72% → 100% | Same 7B comparison, AI judge. |
| Historical schedule backtest | Recall 15% → 52%; precision 55% → 67%; F1 0.23 → 0.59 | Schedule rules vs. rules plus probabilistic forecast; 189 snapshots from 64 historical DSLIB projects, held-out project evaluation. |

Evidence: [retrieval comparison](evals/RAG_COMPARISON.md), [retrieval failure analysis](evals/rag/FAILURES.md), [agent comparison](evals/COMPARISON.md), [schedule backtest](evals/rule_backtest.json).

Limitations: the retrieval benchmark includes generated questions and AI-labelled scenarios, with five gold-label additions during post-run adjudication. Four alert scenario labels were revised after the rules changed; the judge was also an AI. The historical data is a relatively small, Belgian construction benchmark and lacks defect/compliance records; transfer to Australian projects has not been established.

## Architecture

```mermaid
flowchart LR
    Web["React / Vite web"]
    Slack["Slack bot (optional)"]
    MCP["MCP clients"]
    API["NestJS API: access + audit"]
    APP[("PostgreSQL: app data")]
    AI["FastAPI: risk + forecast + retrieval"]
    REF[("PostgreSQL / pgvector: reference data")]
    Ollama["Ollama / BGE-M3"]
    Web --> API
    Slack --> API
    MCP --> API
    API --> APP
    API --> AI
    AI -->|"authorised project data"| API
    AI --> REF
    AI --> Ollama
```

**Stack:** Python, TypeScript, React, NestJS, FastAPI, Prisma, PostgreSQL/pgvector, Docker Compose, MCP, BGE-M3, optional Claude/Qwen.

See the [technical reference](TECHNICAL_REFERENCE.md) for the agent architecture, tooling, data assumptions, evaluation methodology and integration setup.

## Quick start

Requirements: a working Docker engine with Compose and Buildx. Colima was used for the local Intel Mac run; Docker Desktop is another option on supported systems.

```bash
git clone https://github.com/noturloey/construction-ai-toolkit.git
cd construction-ai-toolkit
test -f .env || cp .env.example .env
docker compose config --quiet
docker compose up -d --build
docker compose ps
```

Open **http://localhost:8080** and choose the local demo admin account. No paid API is needed for the project dashboard and rule-based/Monte Carlo forecast.

**Local demo only:** keep the stack on a trusted development machine/network. The provided Compose file uses development credentials, enables passwordless demo sign-in and publishes ports. Do not expose it to the internet. A production setup requires disabling demo login, rotating secrets, securing authentication and network access, and reviewing the security model.

### Optional: local vector retrieval

On a fresh database only, load the bundled corpus (reloading replaces the document and its existing vectors):

```bash
docker compose exec ai-service uv run --no-sync import-regulations load
docker run -d --name construction-ollama \
  --network construction-ai-toolkit_default \
  -e OLLAMA_NO_CLOUD=1 \
  -v construction-ollama-models:/root/.ollama ollama/ollama
docker exec construction-ollama ollama pull bge-m3
docker compose exec -e OLLAMA_BASE_URL=http://construction-ollama:11434 \
  ai-service uv run --no-sync import-regulations embed --model bge-m3 --batch 4
docker compose exec ai-service uv run --no-sync import-regulations stats
docker compose exec -e OLLAMA_BASE_URL=http://construction-ollama:11434 \
  -e REGULATION_REWRITE_MODEL= ai-service uv run --no-sync \
  import-regulations search "Asbestos turned up unexpectedly in the slab. How much notice must the removalist give the regulator before starting?" --mode vector
```

Use the actual Compose network name if your project directory or Compose project name differs. Model download and CPU indexing can take time. The CLI environment override above enables the smoke test without changing the services. For persistent service-side retrieval, set `OLLAMA_BASE_URL=http://construction-ollama:11434` and leave `REGULATION_REWRITE_MODEL=` blank in the ignored local `.env` file, then recreate the AI service with `docker compose up -d --no-deps ai-service`. Optional query rewriting, LLM explanations, Slack, and MCP clients require their separate model/client setup documented in the technical reference.

To stop the local stack, stop Ollama if running (`docker stop construction-ollama`), then run `docker compose stop`. Database data and models remain in their respective volumes.

## Data and use limitations

- Regulation source: *Work Health and Safety Regulations 2011*, compilation No. 29 (F2026C01261), downloaded 14 December 2026 from the [Federal Register of Legislation](https://www.legislation.gov.au/), CC BY 4.0; text has been split into clauses. See the [technical reference](TECHNICAL_REFERENCE.md) for details and the NCC redistribution boundary. This is a historical corpus and a retrieval prototype, not authoritative legal or engineering advice.
- Conventional project, task, defect and compliance records in the dashboard are demonstration data. Historical schedule benchmarks come from DSLIB; see the technical reference for provenance and modelling assumptions.
- Forecasts and risk scores support investigation rather than replace professional judgement. Do not interpret P80/P90 as guaranteed completion dates.
