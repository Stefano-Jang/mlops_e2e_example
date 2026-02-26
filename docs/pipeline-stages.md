# Pipeline Stages

> [Korean](./pipeline-stages_ko.md)

## Stage 1: Data Preparation (`01_data_preparation.py`)

**Purpose:** Load a well-known dataset and persist it as a governed Delta table in Unity Catalog.

| Item | Detail |
|------|--------|
| **Dataset** | `sklearn.datasets.fetch_california_housing()` |
| **Input** | None (fetched from sklearn at runtime) |
| **Output** | Delta table: `{catalog}.{schema}.california_housing_raw` |
| **Key Operations** | Load to Pandas → Spark DataFrame → write as managed Delta table |
| **Idempotency** | `CREATE OR REPLACE TABLE` / overwriteSchema mode |

```python
# Pseudocode
from sklearn.datasets import fetch_california_housing
import pyspark.sql.functions as F

df = fetch_california_housing(as_frame=True).frame
spark_df = spark.createDataFrame(df)
spark_df.write.mode("overwrite").saveAsTable(f"{catalog}.{schema}.california_housing_raw")
```

## Stage 2: Feature Engineering (`02_feature_engineering.py`)

**Purpose:** Transform raw features into a training-ready feature table.

| Item | Detail |
|------|--------|
| **Input** | Delta table: `{catalog}.{schema}.california_housing_raw` |
| **Output** | Delta table: `{catalog}.{schema}.california_housing_features` |
| **Transformations** | Log-transform skewed columns (`Population`, `AveRooms`, `AveBedrms`), cap outliers, add derived ratios (`rooms_per_household`, `bedrooms_ratio`, `population_per_household`), standard-scale numeric features |
| **Target** | `MedHouseVal` (median house value) — preserved unchanged |

The feature table is written as a managed Delta table. A metadata column `_feature_timestamp` is added for lineage tracking.

## Stage 3: Model Training (`03_model_training.py`)

**Purpose:** Train a regression model with hyperparameter tuning, logging everything to MLflow.

| Item | Detail |
|------|--------|
| **Input** | Delta table: `{catalog}.{schema}.california_housing_features` |
| **Output** | MLflow runs with logged models, params, metrics, and artifacts |
| **Algorithm** | LightGBM Regressor (via `lightgbm.LGBMRegressor`) |
| **Tuning** | Optuna with 50 trials, optimizing validation RMSE |
| **Tracking** | MLflow autologging + explicit metric logging |
| **Experiment** | `/{workspace_path}/mlops_e2e_california_housing` |

Hyperparameter search space:

| Parameter | Range | Scale |
|-----------|-------|-------|
| `n_estimators` | 100–1000 | int |
| `max_depth` | 3–12 | int |
| `learning_rate` | 0.01–0.3 | log-uniform |
| `num_leaves` | 20–150 | int |
| `subsample` | 0.5–1.0 | uniform |
| `colsample_bytree` | 0.5–1.0 | uniform |
| `reg_alpha` | 1e-8–10.0 | log-uniform |
| `reg_lambda` | 1e-8–10.0 | log-uniform |

Each Optuna trial is logged as a nested MLflow run. The best trial's run ID is written to a task value for downstream stages.

## Stage 4: Model Evaluation (`04_model_evaluation.py`)

**Purpose:** Compute comprehensive evaluation metrics and generate comparison artifacts.

| Item | Detail |
|------|--------|
| **Input** | Best run ID (from task value), test split from feature table |
| **Output** | Logged metrics + artifact plots on the best run |
| **Metrics** | RMSE, MAE, R-squared, MAPE, Median Absolute Error |
| **Artifacts** | Residual plot, predicted-vs-actual scatter, feature importance bar chart, error distribution histogram |

The evaluation stage loads the model from the best run, scores the held-out test set, and logs:
- All metrics via `mlflow.log_metrics()`
- All plots via `mlflow.log_artifact()` as PNG files
- A JSON summary via `mlflow.log_dict()`

## Stage 5: Model Registration (`05_model_registration.py`)

**Purpose:** Register the best model to Unity Catalog's model registry.

| Item | Detail |
|------|--------|
| **Input** | Best run ID (from task value) |
| **Output** | New model version in `{catalog}.{schema}.california_housing_model` |
| **Namespace** | 3-level: `catalog.schema.model_name` |
| **Alias** | Initially set to `"Challenger"` |

```python
# Pseudocode
import mlflow

model_uri = f"runs:/{best_run_id}/model"
mv = mlflow.register_model(model_uri, f"{catalog}.{schema}.california_housing_model")

client = mlflow.tracking.MlflowClient()
client.set_registered_model_alias(
    name=f"{catalog}.{schema}.california_housing_model",
    alias="Challenger",
    version=mv.version
)
```

## Stage 6: Champion Management (`06_champion_management.py`)

**Purpose:** Compare the new Challenger model against the current Champion and promote if better.

| Item | Detail |
|------|--------|
| **Input** | Challenger version (from Stage 5), Champion alias lookup |
| **Output** | Updated alias assignment on the registered model |
| **Comparison Metric** | RMSE on the test set (lower is better) |
| **Promotion Rule** | Challenger replaces Champion if `challenger_rmse < champion_rmse` |
| **First Run** | If no Champion exists, Challenger is auto-promoted |

```
Logic:
1. Load Challenger model via alias → score test set → get challenger_rmse
2. Try loading Champion model via alias
   - If no Champion exists → promote Challenger to Champion
   - If Champion exists → score same test set → get champion_rmse
3. If challenger_rmse < champion_rmse:
     Move "Champion" alias to Challenger version
     Remove "Challenger" alias
     Log promotion event
   Else:
     Keep current Champion
     Log rejection reason
4. Log comparison summary as MLflow artifact
```
