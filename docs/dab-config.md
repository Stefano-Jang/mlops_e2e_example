# DAB Configuration

> [Korean](./dab-config_ko.md)

## `databricks.yml` (root)

```yaml
bundle:
  name: mlops_e2e_example

variables:
  catalog:
    description: Unity Catalog catalog name
    default: main
  schema:
    description: Unity Catalog schema name
    default: mlops_e2e
  model_name:
    description: Registered model name
    default: california_housing_model
  warehouse_id:
    description: SQL warehouse ID for app queries

workspace:
  root_path: /Workspace/Users/${workspace.current_user.userName}/.bundle/${bundle.name}/${bundle.target}

artifacts:
  mlops_e2e_wheel:
    type: whl
    path: .
    build: python setup.py bdist_wheel

include:
  - resources/*.yml

targets:
  dev:
    mode: development
    default: true
    presets:
      name_prefix: "[dev ${workspace.current_user.short_name}] "
    variables:
      catalog: mlops_e2e_demo_sjang_catalog
      schema: mlops_e2e
      warehouse_id: "012f672ac9715a7a"

  staging:
    variables:
      catalog: staging_catalog
      schema: mlops_e2e

  prod:
    mode: production
    variables:
      catalog: prod_catalog
      schema: mlops_e2e
    run_as:
      service_principal_name: mlops-e2e-sp
```

## `resources/pipeline_job.yml`

```yaml
resources:
  jobs:
    mlops_e2e_pipeline:
      name: "[${bundle.target}] MLOps E2E Pipeline"
      schedule:
        quartz_cron_expression: "0 0 8 * * ?"
        timezone_id: America/Los_Angeles
      tasks:
        - task_key: data_preparation
          notebook_task:
            notebook_path: ../notebooks/01_data_preparation.py
            base_parameters:
              catalog: ${var.catalog}
              schema: ${var.schema}
          environment_key: ml_env

        - task_key: feature_engineering
          depends_on:
            - task_key: data_preparation
          notebook_task:
            notebook_path: ../notebooks/02_feature_engineering.py
            base_parameters:
              catalog: ${var.catalog}
              schema: ${var.schema}
          environment_key: ml_env

        - task_key: model_training
          depends_on:
            - task_key: feature_engineering
          notebook_task:
            notebook_path: ../notebooks/03_model_training.py
            base_parameters:
              catalog: ${var.catalog}
              schema: ${var.schema}
          environment_key: ml_env

        - task_key: model_evaluation
          depends_on:
            - task_key: model_training
          notebook_task:
            notebook_path: ../notebooks/04_model_evaluation.py
            base_parameters:
              catalog: ${var.catalog}
              schema: ${var.schema}
          environment_key: ml_env

        - task_key: model_registration
          depends_on:
            - task_key: model_evaluation
          notebook_task:
            notebook_path: ../notebooks/05_model_registration.py
            base_parameters:
              catalog: ${var.catalog}
              schema: ${var.schema}
              model_name: ${var.model_name}
          environment_key: ml_env

        - task_key: champion_management
          depends_on:
            - task_key: model_registration
          notebook_task:
            notebook_path: ../notebooks/06_champion_management.py
            base_parameters:
              catalog: ${var.catalog}
              schema: ${var.schema}
              model_name: ${var.model_name}
          environment_key: ml_env

      environments:
        - environment_key: ml_env
          spec:
            client: "4"
            dependencies:
              - lightgbm>=4.0.0
              - optuna>=3.0.0
              - optuna-integration[mlflow]
              - ../dist/mlops_e2e-0.1.0-py3-none-any.whl
```

## `resources/app.yml`

```yaml
resources:
  apps:
    mlops_e2e_dashboard:
      name: "mlops-e2e-dashboard"
      description: "MLOps E2E Pipeline Dashboard"
      source_code_path: ../app
      resources:
        - name: sql-warehouse
          sql_warehouse:
            id: ${var.warehouse_id}
            permission: CAN_USE
```

## `resources/experiment.yml`

```yaml
resources:
  experiments:
    mlops_e2e_experiment:
      name: /mlops_e2e_california_housing
      permissions:
        - level: CAN_MANAGE
          group_name: users
```
