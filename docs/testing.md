# Testing Approach

> [Korean](./testing_ko.md)

## Strategy

All pipeline logic lives in the `src/mlops_e2e/` package as pure Python functions. Notebooks are thin wrappers that call these functions. This enables unit testing without a Spark/Databricks runtime.

## Mocking Strategy

| Dependency | Mock Approach |
|------------|---------------|
| SparkSession | `pyspark.sql.SparkSession.builder.master("local").getOrCreate()` in fixtures (real local Spark) |
| Delta tables | Write to local temp paths; use `spark.read.format("delta")` |
| MLflow Client | `unittest.mock.patch("mlflow.tracking.MlflowClient")` |
| MLflow logging | `unittest.mock.patch("mlflow.log_metric")`, etc. |
| `dbutils` | Custom mock fixture returning canned task values |
| Databricks SDK | `unittest.mock.patch("databricks.sdk.WorkspaceClient")` |

## Test Files

| Test File | Covers | Key Assertions |
|-----------|--------|----------------|
| `test_data_prep.py` | `data_prep.py` | DataFrame has expected columns, row count > 0, no nulls in target |
| `test_feature_eng.py` | `feature_eng.py` | Derived columns present, log-transformed values correct, no NaN after transforms |
| `test_training.py` | `training.py` | Optuna study created with correct n_trials, MLflow run logged, model artifact exists |
| `test_evaluation.py` | `evaluation.py` | All 5 metrics computed and in valid ranges, plot files generated |
| `test_registration.py` | `registration.py` | `register_model` called with correct UC path, alias set to "Challenger" |
| `test_champion.py` | `champion.py` | Promotion logic: promotes when challenger RMSE < champion RMSE, keeps champion otherwise, handles first-run (no existing champion) |
| `test_api.py` | Backend API | FastAPI TestClient endpoint tests, response validation |

## Running Tests

```bash
# From project root
pip install -e ".[dev]"
pytest tests/ -v --tb=short
```

## CI Integration

CI/CD integration is planned but not yet implemented. When set up, it will run `pytest` and `databricks bundle validate` on every push/PR.
