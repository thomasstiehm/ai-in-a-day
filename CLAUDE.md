# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

This is the **Azure "AI in a Day" workshop** repository (Solliance). It is not a software application — it is a set of six self-contained, instructor-led labs that teach Azure AI/ML services using a shared COVID-19 dataset scenario (case surveillance data + CORD-19 research papers). There is no application to build, lint, or test; the "product" is the Markdown lab guides, the Jupyter/Databricks notebooks used during the labs, and the supporting config artifacts (ARM templates, Cognitive Search index/schema JSON, Bot Framework Composer project) referenced by those guides.

Because of this, most changes are **documentation fixes** to lab instructions (correcting steps, screenshots, naming, or notebook cells that no longer match the Azure portal UI) rather than feature code changes.

## Repository structure

```
README.md                  Top-level overview, background story, and links to all 6 labs
data-overview.md            Explains the Power BI dashboard (Microsoft-AI-in-a-Day-Data-Overview.pbix) used at the start of every lab
setup/                       Environment/workspace setup guides, one per lab (00 = generic, 01-06 = per-lab), plus files/ (ARM templates, Cognitive Search index JSON, sample data zips) and media/ (setup screenshots)
01-aml-model-training/       Lab 1: Azure ML clustering, AutoML, model explainability (notebooks/*.ipynb)
02-aml-mlops/                Lab 2: MLOps via Azure DevOps + GitHub Actions, CI/CD to a real-time scoring endpoint (docs only; pipeline code lives in the learner's own DevOps/GitHub project, not here)
03-knowledge-mining/         Lab 3: Azure Cognitive Search + Form Recognizer (schemas/ has index/datasource/indexer schema JSON, pdf/ has a sample document)
04-conversational-ai/        Lab 4: Azure Bot Service + Bot Framework Composer + LUIS (AI-in-a-Day-Bot/ is the actual Composer project: .dialog, .lu, .lg, .qna files, plus scripts/DeploymentTemplates/*.json ARM templates)
05-metrics-advisor/          Lab 5: Cognitive Services Metrics Advisor for anomaly detection (notebooks/preparemetricsfeeddata.ipynb)
06-ml-in-databricks/         Lab 6: Data engineering + SparkML + fairness assessment on Azure Databricks (notebooks/AI-in-a-Day-Lab-6.dbc — a packaged Databricks notebook archive, not plain text)
resources/                   Overall architecture slide deck (pptx)
media/                       Top-level README images
```

Every lab folder follows the same convention: a `README.md` with numbered `## Task N - <title>` sections (learners follow these top to bottom), plus a `media/` subfolder of numbered screenshots referenced inline via `![...](./media/...)`.

## Working in this repo

- **Lab READMEs are the primary content.** When editing a lab's `README.md`, preserve the `## Task N - <title>` heading structure and the surrounding narrative style (second person, step-by-step, screenshots after the step they illustrate).
- **Screenshots live in each lab's `media/` folder** and are referenced by relative path. If a step changes, check whether the referenced screenshot is now stale — screenshots are not auto-verified.
- **Setup guides (`setup/0N-setup-workspace.md`) are separate from lab guides** (`0N-*/README.md`). Setup covers provisioning Azure resources before the lab starts; the lab README covers the actual exercise. Don't merge these.
- **Notebooks are graded/binary-sensitive artifacts:**
  - `01-aml-model-training/notebooks/*.ipynb` and `05-metrics-advisor/notebooks/*.ipynb` are plain-text Jupyter notebooks — diff and edit them like normal JSON/text.
  - `06-ml-in-databricks/notebooks/AI-in-a-Day-Lab-6.dbc` is a Databricks-exported binary archive — it cannot be edited as text; changes require re-exporting from Databricks (this is why past fixes to it show as pure binary diffs in git history).
- **Lab 2 (MLOps) and Lab 4 (Conversational AI) reference external, learner-provisioned resources** (the learner's own Azure DevOps org/GitHub repo, or Azure Bot resources) — the pipeline YAML and bot deployment don't live in this repo except for the Composer project under `04-conversational-ai/AI-in-a-Day-Bot/` and its ARM templates in `scripts/DeploymentTemplates/`.
- **No package manifest, build step, CI, or test suite exists in this repo.** Do not add build/lint/test tooling unless explicitly asked — there's nothing here for it to run against.
- Commit messages in this repo's history are short, imperative, and scoped to a single lab or file (e.g. "Fix naming in lab 02 task 5", "Clarify steps to follow in task 5"). Match that style.
