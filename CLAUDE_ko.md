# CLAUDE.md

> English version: [CLAUDE.md](./CLAUDE.md)

이 파일은 Claude Code (claude.ai/code)가 이 저장소의 코드를 다룰 때 참고하는 가이드입니다.

## 프로젝트 개요

Databricks에서 Asset Bundles (DAB), MLflow, Unity Catalog, Databricks App 대시보드를 사용하는 엔드투엔드 MLOps 예제입니다. California Housing 데이터셋을 대상으로 LightGBM 회귀 모델을 6단계 파이프라인으로 학습하며, champion/challenger 모델 승격 방식을 적용합니다.

## 빌드 & 테스트 명령어

```bash
# 패키지 설치 (개발 모드)
pip install -e ".[dev]"

# 전체 테스트 실행
pytest tests/ -v --tb=short

# 단일 테스트 파일 실행
pytest tests/test_champion.py -v

# 특정 테스트 실행
pytest tests/test_evaluation.py::TestComputeMetrics::test_known_rmse -v

# 프론트엔드 빌드 (bundle deploy 전에 반드시 실행)
cd app/frontend && npm install && npm run build

# DAB 설정 검증
databricks bundle validate -t dev --profile <PROFILE>

# 타겟에 배포 (프론트엔드 빌드가 먼저 완료되어야 함)
databricks bundle deploy -t dev --profile <PROFILE>

# 파이프라인 실행
databricks bundle run -t dev --profile <PROFILE> mlops_e2e_pipeline
```

> **중요**: `databricks bundle deploy` 실행 전에 반드시 프론트엔드를 빌드(`npm run build`)해야 합니다. DAB 배포 시 `app/frontend/dist/`가 워크스페이스에 업로드되며, Databricks App이 이 정적 파일을 서빙합니다. `.databricksignore` 파일이 `app/frontend/dist/`를 배포에 포함시킵니다 (`.gitignore`에서는 버전 관리 대상에서 제외).

## 아키텍처

상세 아키텍처: [ARCHITECTURE_ko.md](./ARCHITECTURE_ko.md)

- **2계층 설계**: `src/` (순수 Python 로직) + `notebooks/` (얇은 래퍼) → 로컬 단위 테스트 가능
- **6단계 파이프라인**: 데이터 준비 → 피처 엔지니어링 → 모델 학습 → 평가 → 등록 → Champion 관리
- **단계 간 통신**: `dbutils.jobs.taskValues.set/get`으로 `best_run_id`, `model_version` 전달
- **DAB 설정**: `databricks.yml` + `resources/*.yml` (타겟: dev/staging/prod)
- **Databricks App**: FastAPI 백엔드 + React 프론트엔드 대시보드
- **테스트**: 로컬 Spark + mock (MLflow, Databricks SDK, dbutils)

## 주요 규칙

- Unity Catalog 3단계 네임스페이스: `{catalog}.{schema}.{table_or_model}`
- 설정 읽기 순서: 위젯 -> 환경 변수 -> 기본값 (참고: `config.py`)
- 노트북 형식: `# Databricks notebook source` 헤더, `# COMMAND ----------` 셀 구분자
- 모든 함수에 타입 힌트 적용

## Skills

- `/deploy` - 프론트엔드 빌드, workspace 업로드, Databricks App 배포 (`mlops-e2e` 프로필 사용). 상세: `.claude/skills/deploy.md`.
