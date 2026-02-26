# CLAUDE.md

> 한글 버전: [CLAUDE_ko.md](./CLAUDE_ko.md)

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

End-to-end MLOps example on Databricks using Asset Bundles (DAB), MLflow, Unity Catalog, and a Databricks App dashboard. Trains a LightGBM regression model on the California Housing dataset through a 6-stage pipeline with champion/challenger model promotion.

## Build & Test Commands

```bash
# Install package (dev mode)
pip install -e ".[dev]"

# Run all tests
pytest tests/ -v --tb=short

# Run a single test file
pytest tests/test_champion.py -v

# Run a specific test
pytest tests/test_evaluation.py::TestComputeMetrics::test_known_rmse -v

# Frontend build (MUST run before bundle deploy)
cd app/frontend && npm install && npm run build

# Validate DAB configuration
databricks bundle validate -t dev --profile <PROFILE>

# Deploy to target (frontend build must be done first)
databricks bundle deploy -t dev --profile <PROFILE>

# Run the pipeline
databricks bundle run -t dev --profile <PROFILE> mlops_e2e_pipeline
```

> **Important**: You must build the frontend (`npm run build`) before running `databricks bundle deploy`. The DAB deployment uploads `app/frontend/dist/` to the workspace, and the Databricks App serves these static files. The `.databricksignore` file ensures `app/frontend/dist/` is included in the deployment (unlike `.gitignore` which excludes it from version control).

## Architecture

Detailed architecture: [ARCHITECTURE.md](./ARCHITECTURE.md)

- **Two-layer design**: `src/` (pure Python logic) + `notebooks/` (thin wrappers) → enables local unit testing
- **6-stage pipeline**: Data Prep → Feature Eng → Training → Evaluation → Registration → Champion Management
- **Inter-stage communication**: `dbutils.jobs.taskValues.set/get` passes `best_run_id`, `model_version`
- **DAB configuration**: `databricks.yml` + `resources/*.yml` (targets: dev/staging/prod)
- **Databricks App**: FastAPI backend + React frontend dashboard
- **Testing**: Local Spark + mocks (MLflow, Databricks SDK, dbutils)

## Key conventions

- Unity Catalog 3-level namespace: `{catalog}.{schema}.{table_or_model}`
- Config reads from widgets -> env vars -> defaults (see `config.py`)
- Notebook format: `# Databricks notebook source` header, `# COMMAND ----------` cell separators
- All functions have type hints

## Skills

- `/deploy` - Build frontend, upload to workspace, and deploy Databricks App (uses `mlops-e2e` profile). See `.claude/skills/deploy.md`.
