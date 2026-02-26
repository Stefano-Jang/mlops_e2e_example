# Data Flow Diagram

> [Korean](./data-flow_ko.md)

```
┌─────────────────┐
│  sklearn         │
│  California      │
│  Housing         │
└───────┬─────────┘
        │ fetch_california_housing()
        ▼
┌─────────────────────────────────────────────────┐
│  Stage 1: Data Preparation                       │
│  ──────────────────────────────────────────────  │
│  Load → Spark DataFrame → Delta Table            │
│  Output: {catalog}.{schema}.california_housing_raw│
└───────┬─────────────────────────────────────────┘
        │ read Delta
        ▼
┌─────────────────────────────────────────────────┐
│  Stage 2: Feature Engineering                    │
│  ──────────────────────────────────────────────  │
│  Log-transforms, derived ratios, scaling         │
│  Output: {catalog}.{schema}.california_housing_features
└───────┬─────────────────────────────────────────┘
        │ read Delta (train/test split)
        ▼
┌─────────────────────────────────────────────────┐
│  Stage 3: Model Training                         │
│  ──────────────────────────────────────────────  │
│  LightGBM + Optuna (50 trials)                   │
│  MLflow autolog → nested runs                    │
│  Output: best_run_id (task value)                │
└───────┬─────────────────────────────────────────┘
        │ best_run_id
        ▼
┌─────────────────────────────────────────────────┐
│  Stage 4: Model Evaluation                       │
│  ──────────────────────────────────────────────  │
│  RMSE, MAE, R², MAPE on test set                 │
│  Artifacts: residual plot, feature importance     │
│  Output: metrics + plots logged to best run      │
└───────┬─────────────────────────────────────────┘
        │ best_run_id
        ▼
┌─────────────────────────────────────────────────┐
│  Stage 5: Model Registration                     │
│  ──────────────────────────────────────────────  │
│  Register to Unity Catalog (3-level namespace)   │
│  Assign alias: "Challenger"                      │
│  Output: model version in UC registry            │
└───────┬─────────────────────────────────────────┘
        │ challenger version
        ▼
┌─────────────────────────────────────────────────┐
│  Stage 6: Champion Management                    │
│  ──────────────────────────────────────────────  │
│  Load Champion (if exists) & Challenger           │
│  Compare RMSE on test set                        │
│  Promote if Challenger wins                      │
│  Output: updated Champion alias                  │
└─────────────────────────────────────────────────┘
        │
        ▼
  ┌──────────────┐       ┌──────────────────────┐
  │  Databricks   │──────▶│  Databricks App      │
  │  Jobs API     │       │  (FastAPI + React)    │
  │  MLflow API   │       │  Dashboard UI         │
  └──────────────┘       └──────────────────────┘
```
