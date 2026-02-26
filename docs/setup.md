# Setup & Deployment

> [Korean](./setup_ko.md)

## Prerequisites

- Databricks CLI configured with a workspace
- Python 3.10+
- Node.js 18+ (for frontend)

## Workspace Login

Each user must create a **named profile** linked to a specific workspace. This profile name is required for all subsequent CLI commands.

```bash
# 1. Create a profile linked to your target workspace
#    This opens a browser for OAuth login and saves credentials under the profile name.
databricks auth login --host https://<workspace-url> --profile <PROFILE>

# 2. Verify the profile is configured correctly
databricks auth env --profile <PROFILE>
#   -> Should show DATABRICKS_HOST pointing to your workspace URL

# 3. Verify you can connect to the workspace
databricks current-user me --profile <PROFILE>
```

The profile is stored in `~/.databrickscfg`. You can inspect or edit it directly:

```ini
# ~/.databrickscfg
[mlops-e2e]
host  = https://my-workspace.cloud.databricks.com
auth_type = databricks-cli
```

> Replace `<PROFILE>` with a name of your choice (e.g., `mlops-e2e`). If you work with multiple workspaces, create a separate profile for each one. For service principal or token-based auth, see `databricks configure --help`.

## Deploy

All bundle commands require `--profile <PROFILE>` to target the correct workspace.

```bash
# Validate bundle
databricks bundle validate -t dev --profile <PROFILE>

# Deploy resources and code
databricks bundle deploy -t dev --profile <PROFILE>

# Run the pipeline
databricks bundle run -t dev --profile <PROFILE> mlops_e2e_pipeline
```

## Local Development

```bash
# Install Python package
pip install -e ".[dev]"

# Run tests
pytest tests/ -v

# Build frontend
cd app/frontend && npm install && npm run build
```

## DAB Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `catalog` | `main` | Unity Catalog catalog name |
| `schema` | `mlops_e2e` | Unity Catalog schema name |
| `model_name` | `california_housing_model` | Registered model name |
| `warehouse_id` | --- | SQL warehouse ID for app |

Override per target in `databricks.yml` or via CLI: `databricks bundle deploy -t dev --profile <PROFILE> --var="catalog=my_catalog"`
