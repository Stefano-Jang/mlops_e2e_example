# Troubleshooting

> [Korean](./troubleshooting_ko.md)

## MLflow Experiment name conflict

If `databricks bundle deploy` fails with an experiment name conflict, this is because an MLflow experiment with the same name already exists in the workspace.

This project avoids the issue by namespacing the experiment under each user's directory (`/Users/{username}/mlops_e2e_california_housing`). The DAB resource in `resources/experiment.yml` and the training notebook (`notebooks/03_model_training.py`) both construct the path using the current user, so each user gets their own experiment automatically.

If you still encounter a conflict (e.g., from a previous deployment), bind the existing experiment to the bundle:

```bash
# Find the existing experiment ID
databricks experiments list --profile <PROFILE> | grep mlops_e2e_california_housing

# Bind the experiment to the bundle resource
databricks bundle deployment bind mlops_e2e_experiment <EXPERIMENT_ID> -t dev --profile <PROFILE>

# Deploy again
databricks bundle deploy -t dev --profile <PROFILE>
```

## Databricks App name conflict

If `databricks bundle deploy` fails with `An app with the same name already exists`, bind the existing app to the bundle:

```bash
# Bind the existing app to the bundle resource
databricks bundle deployment bind mlops_e2e_dashboard mlops-e2e-dashboard --auto-approve -t dev --profile <PROFILE>

# Deploy again
databricks bundle deploy -t dev --profile <PROFILE>
```
