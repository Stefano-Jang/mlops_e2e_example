# Project Structure

> [Korean](./project-structure_ko.md)

```
mlops_e2e_example/
├── databricks.yml                    # DAB root configuration
├── requirements.txt                  # Python dependencies for pipeline
├── setup.py                          # Package installation for notebooks
├── pytest.ini                        # Pytest configuration
│
├── src/                              # Python package (importable modules)
│   └── mlops_e2e/
│       ├── __init__.py
│       ├── config.py                 # Catalog/schema/model name constants
│       ├── data_prep.py              # Data loading & Delta write utilities
│       ├── feature_eng.py            # Feature transformation functions
│       ├── training.py               # Model training & hyperparameter tuning
│       ├── evaluation.py             # Metric computation & comparison logic
│       ├── registration.py           # UC model registration helpers
│       └── champion.py               # Champion/challenger promotion logic
│
├── notebooks/                        # Databricks notebooks (pipeline stages)
│   ├── 01_data_preparation.py
│   ├── 02_feature_engineering.py
│   ├── 03_model_training.py
│   ├── 04_model_evaluation.py
│   ├── 05_model_registration.py
│   └── 06_champion_management.py
│
├── resources/                        # DAB resource definitions (YAML)
│   ├── pipeline_job.yml              # Workflow job with 6 tasks
│   ├── app.yml                       # Databricks App definition
│   └── experiment.yml                # MLflow experiment definition
│
├── app/                              # Databricks App (full-stack dashboard)
│   ├── app.yaml                      # Databricks App manifest
│   ├── backend/
│   │   ├── main.py                   # FastAPI application
│   │   ├── routes/
│   │   │   ├── pipeline.py           # Pipeline status endpoints
│   │   │   ├── experiments.py        # MLflow experiment/run endpoints
│   │   │   ├── models.py             # Model registry endpoints
│   │   │   └── comparison.py         # Champion vs challenger endpoints
│   │   ├── services/
│   │   │   ├── mlflow_service.py     # MLflow client wrapper
│   │   │   ├── jobs_service.py       # Databricks Jobs API wrapper
│   │   │   └── catalog_service.py    # Unity Catalog data access
│   │   └── requirements.txt          # Backend Python dependencies
│   └── frontend/
│       ├── package.json
│       ├── tsconfig.json
│       ├── vite.config.ts
│       ├── tailwind.config.ts
│       ├── index.html
│       └── src/
│           ├── main.tsx
│           ├── App.tsx
│           ├── api/                   # Auto-generated typed API client
│           │   └── client.ts
│           ├── components/
│           │   ├── PipelineView.tsx   # Visual 6-stage pipeline
│           │   ├── StageCard.tsx      # Clickable stage detail card
│           │   ├── MetricsPanel.tsx   # Metrics display with charts
│           │   ├── ModelComparison.tsx # Champion vs challenger table
│           │   ├── RunHistory.tsx     # Sortable experiment runs table
│           │   ├── CodeViewer.tsx     # Stage source code viewer
│           │   └── ui/               # Shared UI primitives (shadcn-style)
│           │       ├── Badge.tsx
│           │       ├── Card.tsx
│           │       ├── Table.tsx
│           │       └── StatusDot.tsx
│           ├── data/
│           │   └── stageCode.ts      # Stage source code snippets
│           ├── hooks/
│           │   └── useApi.ts         # Data-fetching hook (SWR/React Query)
│           └── lib/
│               └── utils.ts          # Formatting helpers
│
├── tests/                            # Pytest unit tests
│   ├── conftest.py                   # Shared fixtures & mocks
│   ├── test_data_prep.py
│   ├── test_feature_eng.py
│   ├── test_training.py
│   ├── test_evaluation.py
│   ├── test_registration.py
│   ├── test_champion.py
│   └── test_api.py                   # Backend API endpoint tests
│
└── docs/                             # Documentation
    ├── architecture.md               # Architecture summary
    ├── setup.md                      # Setup guide
    └── troubleshooting.md            # Troubleshooting guide
```
