# 앱 아키텍처

> [English](./app-architecture.md)

## 백엔드 (FastAPI)

백엔드는 Databricks SDK 위의 얇은 API 계층으로 동작합니다. Python용 Databricks SDK (워크스페이스 클라이언트가 `DATABRICKS_HOST` / OAuth를 통해 자동 설정)와 실험 및 모델 쿼리를 위한 MLflow Client를 사용합니다.

### 엔드포인트

| 메서드 | 경로 | 설명 |
|--------|------|-------------|
| `GET` | `/api/pipeline/status` | 현재 파이프라인 잡 실행 상태 (태스크별) |
| `GET` | `/api/pipeline/history` | 최근 N개 파이프라인 실행과 소요 시간 |
| `GET` | `/api/experiments/runs` | 실험의 실행 목록 (정렬 가능) |
| `GET` | `/api/experiments/runs/{run_id}` | 단일 실행 상세 (파라미터, 지표, 아티팩트) |
| `GET` | `/api/experiments/runs/{run_id}/artifacts/{path}` | 아티팩트 파일 제공 (플롯) |
| `GET` | `/api/models/versions` | 별칭 포함 전체 모델 버전 목록 |
| `GET` | `/api/models/champion` | 현재 champion 버전 상세 + 지표 |
| `GET` | `/api/models/comparison` | Champion vs 최신 challenger 지표 나란히 비교 |
| `GET` | `/health` | 헬스 체크 |

### 인증

앱은 Databricks OAuth (서비스 프린시펄 또는 사용자 범위)를 사용하며, Databricks Apps 런타임이 환경 변수를 통해 자동으로 제공합니다. 별도의 시크릿 관리가 필요 없습니다.

## 프론트엔드 (React + TypeScript)

Vite로 빌드되고 Tailwind CSS로 스타일링됩니다. 프론트엔드는 정적 파일로 번들되어 프로덕션에서 FastAPI가 서빙합니다.

### 컴포넌트 트리

```
App
├── Header (프로젝트명, 최종 실행 시각, 새로고침 버튼)
├── PipelineView
│   ├── StageCard (x6) — 클릭 가능, 상태 배지 표시
│   │   ├── StatusDot (success/running/failed/pending)
│   │   ├── 단계명 + 소요 시간
│   │   └── 확장 → MetricsPanel
│   ├── CodeViewer — 단계 소스 코드 표시
│   └── 단계 연결 화살표 (SVG)
├── ModelComparison
│   ├── Champion 카드 (버전, 별칭 배지, 주요 지표)
│   ├── Challenger 카드 (버전, 별칭 배지, 주요 지표)
│   ├── 델타 표시기 (개선 화살표)
│   └── 승격 상태 배너
└── RunHistory
    ├── 정렬 가능 테이블 (run_id, start_time, rmse, mae, r2, status)
    ├── 컬럼 정렬 토글
    ├── 행 클릭 → 실행 상세 모달
    └── 페이지네이션
```

### 주요 UI 상세

- **PipelineView:** 연결된 6개 카드의 가로 흐름. 각 카드는 단계명, 상태 (색상 코딩 점), 소요 시간을 표시합니다. 카드 클릭 시 확장되어 지표, 파라미터, 아티팩트 썸네일을 보여줍니다.
- **ModelComparison:** Champion과 Challenger를 나란히 보여주는 2열 레이아웃. 지표 (RMSE, MAE, R-squared)와 델타 화살표 표시. 행별 우수 지표에 녹색 하이라이트. 상단에 승격 상태 배너.
- **RunHistory:** 모든 실험 실행의 정렬 가능 데이터 테이블. 컬럼: Run ID (축약), 시작 시각, RMSE, MAE, R-squared, 소요 시간, 상태. 행 클릭 시 전체 파라미터, 지표, 아티팩트 이미지가 포함된 모달 열림.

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
