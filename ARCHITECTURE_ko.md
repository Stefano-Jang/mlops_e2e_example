# MLOps E2E 예제 — 아키텍처 문서

> English version: [ARCHITECTURE.md](./ARCHITECTURE.md)

## 개요

이 프로젝트는 **Databricks Asset Bundles (DAB)**, **MLflow**, **Unity Catalog**, 그리고 **Databricks App** 대시보드를 사용하여 Databricks 위에서 프로덕션 수준의 엔드투엔드 MLOps 라이프사이클을 시연합니다. California Housing 데이터셋에 대한 회귀 모델을 학습, 평가, 등록, 승격하며, React+FastAPI 앱이 운영 가시성을 제공합니다.

---

## 상세 문서

| 섹션 | 설명 |
|------|------|
| [프로젝트 구조](docs/project-structure_ko.md) | 디렉토리 트리 및 파일 설명 |
| [파이프라인 단계](docs/pipeline-stages_ko.md) | 6개 단계 상세 (입출력, 의사코드, 하이퍼파라미터) |
| [데이터 흐름](docs/data-flow_ko.md) | 데이터 흐름 다이어그램 |
| [DAB 설정](docs/dab-config_ko.md) | databricks.yml, 리소스 YAML 설정 |
| [앱 아키텍처](docs/app-architecture_ko.md) | FastAPI 엔드포인트, React 컴포넌트 트리, app.yaml |
| [테스트](docs/testing_ko.md) | 테스트 전략, 모킹, 테스트 파일 목록 |

---

## 기술 선택 & 근거

| 기술 | 용도 | 근거 |
|------------|---------|-----------|
| **Databricks Asset Bundles** | IaC 프로젝트 구조 | 코드 + 리소스 원자적 배포, 다중 환경 지원 (dev/staging/prod) |
| **Unity Catalog** | 데이터 거버넌스 & 모델 레지스트리 | 3단계 네임스페이스, 접근 제어, 계보 추적, 모델 별칭 |
| **MLflow** | 실험 추적 & 모델 레지스트리 | 네이티브 Databricks 통합, 자동 로깅, 아티팩트 저장 |
| **LightGBM** | ML 알고리즘 | 빠른 학습, 테이블 데이터에 적합, XGBoost보다 적은 리소스 |
| **Optuna** | 하이퍼파라미터 튜닝 | Tree-structured Parzen estimator, 프루닝 지원, MLflow 통합 |
| **Delta Lake** | 데이터 저장 | ACID 트랜잭션, 스키마 강제, 시간 여행 |
| **FastAPI** | 앱 백엔드 | 비동기, OpenAPI 자동 생성, Pydantic 타입 안전 |
| **React + Vite + Tailwind** | 앱 프론트엔드 | 컴포넌트 기반, 빠른 빌드, 유틸리티 우선 스타일링 |
| **pytest** | 테스트 | 풍부한 픽스처 시스템, 우수한 모킹 지원 |

---

## 환경 설정 요약

| 설정 | `dev` | `staging` | `prod` |
|---------|-------|-----------|--------|
| 카탈로그 | `mlops_e2e_demo_sjang_catalog` | `staging_catalog` | `prod_catalog` |
| 스키마 | `mlops_e2e` | `mlops_e2e` | `mlops_e2e` |
| 번들 모드 | `development` | — | `production` |
| 실행 주체 | 현재 사용자 | 현재 사용자 | 서비스 프린시펄 |
| 스케줄 | 수동 | 수동 | 매일 오전 8시 PT |

---

## 배포 명령어

```bash
databricks bundle validate -t dev --profile <PROFILE>      # 설정 검증
databricks bundle deploy -t dev --profile <PROFILE>        # dev에 배포
databricks bundle run -t dev --profile <PROFILE> mlops_e2e_pipeline  # 파이프라인 실행
databricks bundle deploy -t prod --profile <PROFILE>       # 프로덕션 배포
```

---

## 주요 설계 결정

1. **California Housing 데이터셋** — 잘 알려져 있고, 단일 노드 학습에 적합하면서 의미 있는 피처 엔지니어링 가능
2. **XGBoost 대신 LightGBM** — 이 데이터 규모에서 비슷한 정확도로 더 빠른 학습
3. **Hyperopt 대신 Optuna** — 더 현대적인 API, 더 나은 프루닝, 깔끔한 MLflow 통합
4. **`src/` 패키지와 `notebooks/` 분리** — Databricks 런타임 없이 단위 테스트 가능
5. **태스크 값으로 단계 간 통신** — 하드코딩된 경로 회피
6. **Serverless 컴퓨팅** — 작은 데이터셋(~20K 행)에 클러스터 관리 오버헤드 불필요
7. **FastAPI + 정적 React** — 단일 배포 단위, 별도 정적 호스팅 불필요
