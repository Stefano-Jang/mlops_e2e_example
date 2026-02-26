# App Architecture

> [Korean](./app-architecture_ko.md)

## Backend (FastAPI)

The backend serves as a thin API layer over Databricks SDKs. It uses the Databricks SDK for Python (workspace client auto-configured via `DATABRICKS_HOST` / OAuth) and the MLflow Client for experiment and model queries.

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/pipeline/status` | Current pipeline job run status (per task) |
| `GET` | `/api/pipeline/history` | Last N pipeline runs with durations |
| `GET` | `/api/experiments/runs` | List runs for the experiment (sortable) |
| `GET` | `/api/experiments/runs/{run_id}` | Single run detail (params, metrics, artifacts) |
| `GET` | `/api/experiments/runs/{run_id}/artifacts/{path}` | Serve artifact file (plots) |
| `GET` | `/api/models/versions` | List all model versions with aliases |
| `GET` | `/api/models/champion` | Current champion version details + metrics |
| `GET` | `/api/models/comparison` | Side-by-side champion vs latest challenger metrics |
| `GET` | `/health` | Health check |

### Authentication

The app uses Databricks OAuth (service principal or user-scoped), automatically provided by the Databricks Apps runtime via environment variables. No secrets management needed.

## Frontend (React + TypeScript)

Built with Vite, styled with Tailwind CSS. The frontend is bundled into static files and served by FastAPI in production.

### Component Tree

```
App
├── Header (project name, last-run timestamp, refresh button)
├── PipelineView
│   ├── StageCard (x6) — clickable, shows status badge
│   │   ├── StatusDot (success/running/failed/pending)
│   │   ├── Stage name + duration
│   │   └── Expand → MetricsPanel
│   ├── CodeViewer — stage source code display
│   └── Stage connection arrows (SVG)
├── ModelComparison
│   ├── Champion card (version, alias badge, key metrics)
│   ├── Challenger card (version, alias badge, key metrics)
│   ├── Delta indicators (improvement arrows)
│   └── Promotion status banner
└── RunHistory
    ├── Sortable table (run_id, start_time, rmse, mae, r2, status)
    ├── Column sort toggles
    ├── Row click → run detail modal
    └── Pagination
```

### Key UI Details

- **PipelineView:** Horizontal flow of 6 connected cards. Each card shows stage name, status (color-coded dot), and duration. Clicking a card expands it to reveal metrics, parameters, and artifact thumbnails.
- **ModelComparison:** Two-column layout showing Champion and Challenger side by side. Metrics (RMSE, MAE, R-squared) with delta arrows. Green highlight on the winning metric per row. Promotion status banner at top.
- **RunHistory:** Sortable data table of all experiment runs. Columns: Run ID (truncated), Start Time, RMSE, MAE, R-squared, Duration, Status. Click a row to open a modal with full parameters, metrics, and artifact images.

### `app/app.yaml`

```yaml
command:
  - uvicorn
  - backend.main:app
  - --host
  - 0.0.0.0
  - --port
  - 8000
env:
  - name: DATABRICKS_WAREHOUSE_ID
    valueFrom: DATABRICKS_WAREHOUSE_ID
  - name: PIPELINE_JOB_NAME
    value: "[dev stefano_jang] [dev] MLOps E2E Pipeline"
  - name: MLFLOW_EXPERIMENT_NAME
    value: /mlops_e2e_california_housing
  - name: UC_MODEL_NAME
    value: mlops_e2e_demo_sjang_catalog.mlops_e2e.california_housing_model
  - name: UC_CATALOG
    value: mlops_e2e_demo_sjang_catalog
  - name: UC_SCHEMA
    value: mlops_e2e
  - name: MLFLOW_REGISTRY_URI
    value: databricks-uc
  - name: MLFLOW_TRACKING_URI
    value: databricks
resources:
  - name: sql-warehouse
    sql_warehouse:
      id: 012f672ac9715a7a
      permission: CAN_USE
```
