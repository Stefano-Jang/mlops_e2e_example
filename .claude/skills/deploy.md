# Skill: deploy

Deploy the MLOps E2E Dashboard app to Databricks FEVM workspace.

## Steps

Run the following bash commands sequentially. Use `DATABRICKS_CONFIG_PROFILE=mlops-e2e` for all databricks CLI commands.

### 1. Build frontend

```bash
cd /Users/stefano.jang/workspace/mlops_e2e_example/app/frontend && npm run build
```

### 2. Upload backend to workspace

```bash
DATABRICKS_CONFIG_PROFILE=mlops-e2e databricks workspace import-dir /Users/stefano.jang/workspace/mlops_e2e_example/app/backend /Workspace/Users/stefano.jang@databricks.com/apps/mlops-e2e-dashboard/backend --overwrite
```

### 3. Upload frontend dist to workspace

```bash
DATABRICKS_CONFIG_PROFILE=mlops-e2e databricks workspace import-dir /Users/stefano.jang/workspace/mlops_e2e_example/app/frontend/dist /Workspace/Users/stefano.jang@databricks.com/apps/mlops-e2e-dashboard/frontend/dist --overwrite
```

### 4. Upload app.yaml to workspace

```bash
DATABRICKS_CONFIG_PROFILE=mlops-e2e databricks workspace import /Workspace/Users/stefano.jang@databricks.com/apps/mlops-e2e-dashboard/app.yaml --file /Users/stefano.jang/workspace/mlops_e2e_example/app/app.yaml --format AUTO --overwrite
```

### 5. Deploy the app

```bash
DATABRICKS_CONFIG_PROFILE=mlops-e2e databricks apps deploy mlops-e2e-dashboard --no-wait
```

The deploy command returns a JSON with `deployment_id`. Save it for monitoring.

### 6. Monitor deployment status

Poll until `state` is `SUCCEEDED` or `FAILED`. Wait 60 seconds between polls.

```bash
DATABRICKS_CONFIG_PROFILE=mlops-e2e databricks apps get-deployment mlops-e2e-dashboard <deployment_id>
```

### Important notes

- **NEVER upload `node_modules`** - only upload `backend/`, `frontend/dist/`, and `app.yaml`
- Workspace profile: `mlops-e2e` (host: `fe-sandbox-mlops-e2e-demo-sjang.cloud.databricks.com`)
- App name: `mlops-e2e-dashboard`
- App URL: `https://mlops-e2e-dashboard-7474646084324606.aws.databricksapps.com`
- If deployment gets stuck on "Preparing source code", check if `node_modules` was accidentally uploaded and delete it: `DATABRICKS_CONFIG_PROFILE=mlops-e2e databricks workspace delete /Workspace/Users/stefano.jang@databricks.com/apps/mlops-e2e-dashboard/frontend/node_modules --recursive`
