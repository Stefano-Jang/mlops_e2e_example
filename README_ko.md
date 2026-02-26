# MLOps E2E 예제

> English version: [README.md](./README.md)

Databricks에서 전체 모델 라이프사이클을 시연하는 엔드투엔드 MLOps 파이프라인: 데이터 준비, 피처 엔지니어링, 하이퍼파라미터 튜닝을 통한 모델 학습, 평가, Unity Catalog 등록, champion/challenger 모델 승격.

**Databricks Asset Bundle (DAB)**으로 워크스페이스 간 이식 가능한 배포를 지원하며, 운영 가시성을 위한 **Databricks App** 대시보드를 포함합니다.

## 파이프라인 단계

| 단계 | 설명 | 핵심 기술 |
|-------|-------------|----------------|
| 1. 데이터 준비 | California Housing 데이터셋 로드, Delta 테이블로 저장 | sklearn, Delta Lake |
| 2. 피처 엔지니어링 | 로그 변환, 파생 비율, 스케일링 | PySpark, Delta Lake |
| 3. 모델 학습 | LightGBM + Optuna (50회 시도), MLflow 추적 | LightGBM, Optuna, MLflow |
| 4. 모델 평가 | RMSE, MAE, R2, MAPE 지표 + 아티팩트 플롯 | MLflow, matplotlib |
| 5. 모델 등록 | Unity Catalog에 최적 모델 등록 | MLflow, Unity Catalog |
| 6. Champion 관리 | Challenger vs Champion 비교, 우수 시 승격 | MLflow Model Registry |

## 대시보드 앱

React + TypeScript 프론트엔드와 FastAPI 백엔드로 구성된 **Databricks App**입니다.

### 파이프라인 뷰

6단계 파이프라인을 실시간으로 시각화하며, 상태 추적, 실행 시간, 워크스페이스 노트북 직접 링크를 제공합니다. 각 단계를 클릭하면 소스 코드와 import된 함수를 인라인으로 확인할 수 있습니다.

![파이프라인 뷰](screenshots/dashboard-pipeline-code.png)

### 모델 비교

Champion vs Challenger 지표(RMSE, MAE, R², MAPE, Median AE)를 나란히 비교하며, 델타 지표와 승격 결정 로직을 표시합니다. Unity Catalog 등록 모델로 바로 이동할 수 있습니다.

![모델 비교](screenshots/dashboard-models.png)

### 학습 이력

등록된 모델 버전과 학습 실험 run의 관계를 보여주는 테이블입니다. 각 행에 버전, alias, 학습 일시, 메트릭(RMSE, MAE, R²), 주요 하이퍼파라미터가 표시됩니다. 행을 클릭하면 전체 상세 정보와 아티팩트를 확인할 수 있고, 링크 아이콘으로 MLflow에서 직접 run을 열 수 있습니다.

![학습 이력](screenshots/dashboard-training-history.png)

## 빠른 시작

### 사전 요구사항

- Databricks CLI가 워크스페이스에 설정되어 있어야 함
- Python 3.10+
- Node.js 18+ (프론트엔드용)

### 워크스페이스 로그인

각 사용자는 특정 워크스페이스에 연결되는 **이름이 지정된 프로필**을 생성해야 합니다. 이 프로필 이름은 이후 모든 CLI 명령어에 필요합니다.

```bash
# 1. 대상 워크스페이스에 연결된 프로필 생성
#    브라우저에서 OAuth 로그인이 열리고, 인증 정보가 프로필 이름으로 저장됩니다.
databricks auth login --host https://<workspace-url> --profile <PROFILE>

# 2. 프로필이 올바르게 설정되었는지 확인
databricks auth env --profile <PROFILE>
#   → DATABRICKS_HOST가 해당 워크스페이스 URL을 가리키는지 확인

# 3. 워크스페이스에 접속 가능한지 확인
databricks current-user me --profile <PROFILE>
```

프로필은 `~/.databrickscfg` 파일에 저장됩니다. 직접 확인하거나 편집할 수 있습니다:

```ini
# ~/.databrickscfg
[mlops-e2e]
host  = https://my-workspace.cloud.databricks.com
auth_type = databricks-cli
```

> `<PROFILE>`을 원하는 이름으로 대체하세요 (예: `mlops-e2e`). 여러 워크스페이스를 사용하는 경우 각각 별도의 프로필을 생성하세요. 서비스 프린시펄 또는 토큰 기반 인증은 `databricks configure --help`를 참고하세요.

### 배포

모든 bundle 명령어에 `--profile <PROFILE>`을 지정하여 올바른 워크스페이스를 사용해야 합니다.

```bash
# 번들 검증
databricks bundle validate -t dev --profile <PROFILE>

# 리소스 및 코드 배포
databricks bundle deploy -t dev --profile <PROFILE>

# 파이프라인 실행
databricks bundle run -t dev --profile <PROFILE> mlops_e2e_pipeline
```

### 앱 서비스 프린시펄 권한 설정

Databricks Apps는 자동 생성된 **서비스 프린시펄(SP)**로 실행됩니다. 최초 배포 후, 대시보드가 접근하는 리소스에 대해 이 SP에 권한을 부여해야 합니다. 권한이 없으면 앱에서 빈 데이터가 표시되거나 에러가 발생합니다.

1. **앱 서비스 프린시펄 확인**: 워크스페이스 UI의 앱 상세 페이지에서 확인하거나:
   ```bash
   databricks apps get mlops-e2e-dashboard --profile <PROFILE>
   ```
   `service_principal_name` 항목에 표시됩니다 (예: `app-mlops-e2e-dashboard-...`).

2. **Unity Catalog 권한 부여** (SQL 웨어하우스 또는 노트북에서 실행):
   ```sql
   -- 스키마 레벨 읽기 권한 (모든 테이블 포함)
   GRANT USE CATALOG ON CATALOG <catalog> TO `<service_principal_name>`;
   GRANT USE SCHEMA ON SCHEMA <catalog>.<schema> TO `<service_principal_name>`;
   GRANT SELECT ON SCHEMA <catalog>.<schema> TO `<service_principal_name>`;

   -- 모델 읽기 + 관리 (re-promote / rollback / 삭제용)
   GRANT MANAGE ON FUNCTION <catalog>.<schema>.california_housing_model TO `<service_principal_name>`;
   ```

3. **MLflow Experiment 접근 권한 부여**: Experiment는 배포한 사용자의 디렉토리 아래에 생성됩니다. 워크스페이스 UI 또는 CLI로 CAN_READ를 부여하세요:
   ```bash
   databricks experiments set-permissions <EXPERIMENT_ID> \
     --access-control-list '[{"service_principal_name":"<service_principal_name>","permission_level":"CAN_READ"}]' \
     --profile <PROFILE>
   ```

4. **Model Registry 접근 권한 부여** (re-promote 시 UC 모델 alias 관리용):
   ```sql
   GRANT APPLY TAG ON SCHEMA <catalog>.<schema> TO `<service_principal_name>`;
   ```

| 리소스 | 권한 | 용도 |
|----------|-----------|--------|
| `<catalog>` | `USE CATALOG` | 카탈로그 접근 |
| `<catalog>.<schema>` | `USE SCHEMA`, `SELECT` | 파이프라인 테이블 읽기 (`california_housing_raw`, `california_housing_features`) |
| `<catalog>.<schema>.<model_name>` | `MANAGE` | 모델 버전/alias 읽기·쓰기, promote/delete |
| MLflow Experiment | `CAN_READ` | Experiment run 및 메트릭 읽기 |
| Job (파이프라인) | `CAN_MANAGE_RUN` | 파이프라인 트리거 (`app.yml`에서 이미 설정됨) |
| SQL Warehouse | `CAN_USE` | 쿼리 실행 (`app.yml`에서 이미 설정됨) |

> `<catalog>`, `<schema>`, `<service_principal_name>`을 실제 값으로 대체하세요 (예: `main`, `mlops_e2e`, `app-mlops-e2e-dashboard-1234`).

### 로컬 개발

```bash
# Python 패키지 설치
pip install -e ".[dev]"

# 테스트 실행
pytest tests/ -v

# 프론트엔드 빌드
cd app/frontend && npm install && npm run build
```

### DAB 변수

| 변수 | 기본값 | 설명 |
|----------|---------|-------------|
| `catalog` | `main` | Unity Catalog 카탈로그명 |
| `schema` | `mlops_e2e` | Unity Catalog 스키마명 |
| `model_name` | `california_housing_model` | 등록 모델명 |
| `warehouse_id` | — | 앱용 SQL 웨어하우스 ID |

타겟별 오버라이드는 `databricks.yml`에서 또는 CLI로: `databricks bundle deploy -t dev --profile <PROFILE> --var="catalog=my_catalog"`

## 프로젝트 구조

```
mlops_e2e_example/
├── databricks.yml              # DAB 루트 설정 (타겟, 변수, 아티팩트)
├── src/mlops_e2e/              # Python 패키지 (테스트 가능한 파이프라인 로직)
├── notebooks/                  # Databricks 노트북 (얇은 래퍼)
├── resources/                  # DAB 리소스 정의 (job, app, experiment)
├── app/                        # Databricks App (FastAPI + React)
│   ├── backend/                # FastAPI API + 서비스
│   └── frontend/               # React + TypeScript + Tailwind
└── tests/                      # pytest 단위 테스트 (58개 테스트)
```

## 테스트

모든 파이프라인 로직은 `src/mlops_e2e/`에 순수 Python으로 구현되어, Databricks 없이 로컬 테스트가 가능합니다:

```bash
pytest tests/ -v --tb=short    # 58개 테스트, ~23초
```

테스트는 DataFrame 연산에 실제 로컬 Spark을 사용하고, MLflow/Databricks SDK 호출은 모킹합니다.

## 문제 해결

### MLflow Experiment 이름 충돌

`databricks bundle deploy` 시 experiment 이름이 충돌한다는 에러가 발생하면, 동일한 이름의 MLflow experiment가 워크스페이스에 이미 존재하기 때문입니다.

이 프로젝트는 experiment를 사용자별 디렉토리 아래에 생성(`/Users/{username}/mlops_e2e_california_housing`)하여 이 문제를 방지합니다. `resources/experiment.yml`의 DAB 리소스와 학습 노트북(`notebooks/03_model_training.py`) 모두 현재 사용자 기반으로 경로를 구성하므로, 각 사용자가 자동으로 고유한 experiment를 갖게 됩니다.

이전 배포 등으로 충돌이 계속 발생하면, 기존 experiment를 번들에 bind하세요:

```bash
# 기존 experiment ID 확인
databricks experiments list --profile <PROFILE> | grep mlops_e2e_california_housing

# experiment를 번들 리소스에 bind
databricks bundle deployment bind mlops_e2e_experiment <EXPERIMENT_ID> -t dev --profile <PROFILE>

# 다시 배포
databricks bundle deploy -t dev --profile <PROFILE>
```

### Databricks App 이름 충돌

`databricks bundle deploy` 시 `An app with the same name already exists` 에러가 발생하면, 기존 앱을 번들에 bind하세요:

```bash
# 기존 앱을 번들 리소스에 bind
databricks bundle deployment bind mlops_e2e_dashboard mlops-e2e-dashboard --auto-approve -t dev --profile <PROFILE>

# 다시 배포
databricks bundle deploy -t dev --profile <PROFILE>
```
