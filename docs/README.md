# Documentation Index

Welcome to the **uds-summarizer** documentation. The guides are numbered in the order they are taught and meant to be read — start at `01` and proceed step by step.

### Which Guide Should You Read?

```mermaid
flowchart TD
    Q{"What do you want to do?"} --> A["Understand the project<br/>& architecture"] --> P["01-PROJECT.md"]
    Q --> B["Run everything locally<br/>(uv + Streamlit + Docker)"] --> L["02-LOCAL_SETUP.md"]
    Q --> D["Train in Colab or test<br/>via the Colab MCP server"] --> G["03-GOOGLE_COLAB.md"]
    Q --> C["Deploy GPU training<br/>on AWS SageMaker"] --> W["04-AWS.md"]
    Q --> E["Fix an error or<br/>unexpected behavior"] --> T["08-TROUBLESHOOTING.md"]
```

## Recommended Reading Order

| Step | Guide | Who it's for | What it covers |
|---|---|---|---|
| 01 | **[01-PROJECT.md](01-PROJECT.md)** | Everyone / reviewers | Project goals, end-to-end architecture, source map, key design decisions, verified results, and limitations. |
| 02 | **[02-LOCAL_SETUP.md](02-LOCAL_SETUP.md)** | Local developers & students | Step-by-step `uv` setup, data ingestion, fine-tuning, evaluation, FastAPI, Streamlit UI, pytest, and Docker. |
| 03 | **[03-GOOGLE_COLAB.md](03-GOOGLE_COLAB.md)** | Colab users & agent testers | Running the 24-cell Colab notebook on T4/L4/A100, HF Hub publishing, and setting up the hosted Colab MCP server. |
| 04 | **[04-AWS.md](04-AWS.md)** | Cloud / MLOps engineers & students | Student edition: from-scratch AWS setup (IAM user, CLI, OIDC subject discovery, CloudFormation, Secrets Manager, GitHub Actions) with a verification step after every command, plus costs and cleanup. |
| 05 | **[05-evaluation.md](05-evaluation.md)** | Everyone measuring quality | Held-out ROUGE evaluation, quality heuristics, NLI factuality scoring, and the curated 4-case review suite. |
| 06 | **[06-experiments.md](06-experiments.md)** | Anyone rerunning experiments | Reproducibility, Weights & Biases tracking, and DVC pipeline usage. |
| 07 | **[07-observability.md](07-observability.md)** | Operators / reviewers | Optional Logfire tracing, metrics, and telemetry privacy boundaries. |
| 08 | **[08-TROUBLESHOOTING.md](08-TROUBLESHOOTING.md)** | Anyone hitting an error | Fixes for FP16 NaN loss, CUDA OOM, `.env` loading, SageMaker region/ARN issues, and Colab MCP scope/stream quirks. |
| 09 | **[09-usecase.md](09-usecase.md)** | Students & stakeholders asking "who pays for this?" | Real business use cases (media monitoring, news aggregation, financial intelligence, editorial assistance, LLM cost compression), business models, and honest production limitations. |

## Quick Commands

```sh
# Local setup & test
uv sync --locked --extra dev --extra ui
uv run --locked --extra dev --extra ui pytest -q

# Full local pipeline
uv run --locked summarizer-ingest
uv run --locked summarizer-prepare
uv run --locked summarizer-train
uv run --locked summarizer-evaluate --model artifacts/models/latest --output artifacts/evaluations/finetuned.json
uv run --locked summarizer-quality
uv run --locked summarizer-serve
```
