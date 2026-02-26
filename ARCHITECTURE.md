# MLOps E2E Example — Architecture Document

> 한글 버전: [ARCHITECTURE_ko.md](./ARCHITECTURE_ko.md)

## Overview

This project demonstrates a production-quality, end-to-end MLOps lifecycle on Databricks using **Databricks Asset Bundles (DAB)**, **MLflow**, **Unity Catalog**, and a **Databricks App** dashboard. It trains, evaluates, registers, and promotes a regression model on the California Housing dataset, with a React+FastAPI app providing operational visibility.

---

## Detailed Documentation

| Section | Description |
|---------|-------------|
| [Project Structure](docs/project-structure.md) | Directory tree and file descriptions |
| [Pipeline Stages](docs/pipeline-stages.md) | 6-stage details (I/O, pseudocode, hyperparameters) |
| [Data Flow](docs/data-flow.md) | Data flow diagram |
| [DAB Configuration](docs/dab-config.md) | databricks.yml, resource YAML configs |
| [App Architecture](docs/app-architecture.md) | FastAPI endpoints, React component tree, app.yaml |
| [Testing](docs/testing.md) | Test strategy, mocking, test file listing |

---

## Technology Choices & Rationale

| Technology | Purpose | Rationale |
|------------|---------|-----------|
| **Databricks Asset Bundles** | IaC project structure | Atomic deployment of code + resources, multi-environment support (dev/staging/prod) |
| **Unity Catalog** | Data governance & model registry | 3-level namespace, access control, lineage tracking, model aliases |
| **MLflow** | Experiment tracking & model registry | Native Databricks integration, autologging, artifact storage |
| **LightGBM** | ML algorithm | Fast training, handles tabular data well, lower resources than XGBoost |
| **Optuna** | Hyperparameter tuning | Tree-structured Parzen estimator, pruning support, MLflow integration |
| **Delta Lake** | Data storage | ACID transactions, schema enforcement, time travel |
| **FastAPI** | App backend | Async, auto-generated OpenAPI spec, type-safe with Pydantic |
| **React + Vite + Tailwind** | App frontend | Component-based, fast builds, utility-first styling |
| **pytest** | Testing | Rich fixture system, good mocking support |

---

## Environment Configuration Summary

| Setting | `dev` | `staging` | `prod` |
|---------|-------|-----------|--------|
| Catalog | `mlops_e2e_demo_sjang_catalog` | `staging_catalog` | `prod_catalog` |
| Schema | `mlops_e2e` | `mlops_e2e` | `mlops_e2e` |
| Bundle mode | `development` | — | `production` |
| Run as | Current user | Current user | Service principal |
| Schedule | Manual | Manual | Daily 8 AM PT |

---

## Deployment Commands

```bash
databricks bundle validate -t dev --profile <PROFILE>      # Validate configuration
databricks bundle deploy -t dev --profile <PROFILE>        # Deploy to dev
databricks bundle run -t dev --profile <PROFILE> mlops_e2e_pipeline  # Run pipeline
databricks bundle deploy -t prod --profile <PROFILE>       # Deploy to production
```

---

## Key Design Decisions

1. **California Housing dataset** — Well-known, small enough for single-node training but rich enough for meaningful feature engineering
2. **LightGBM over XGBoost** — Faster training with comparable accuracy on this dataset size
3. **Optuna over Hyperopt** — More modern API, better pruning, cleaner MLflow integration
4. **Separate `src/` package from `notebooks/`** — Enables unit testing without Databricks runtime
5. **Task values for inter-stage communication** — Avoids hardcoded paths
6. **Serverless compute** — Small dataset (~20K rows), no cluster management overhead needed
7. **FastAPI + static React** — Single deployment unit, no separate static hosting needed
