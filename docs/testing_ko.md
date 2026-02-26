# 테스트 접근 방식

> [English](./testing.md)

## 전략

모든 파이프라인 로직은 `src/mlops_e2e/` 패키지에 순수 Python 함수로 존재합니다. 노트북은 이 함수들을 호출하는 얇은 래퍼입니다. 이를 통해 Spark/Databricks 런타임 없이 단위 테스트가 가능합니다.

## 모킹 전략

| 의존성 | 모킹 접근 |
|------------|---------------|
| SparkSession | 픽스처에서 `pyspark.sql.SparkSession.builder.master("local").getOrCreate()` (실제 로컬 Spark) |
| Delta 테이블 | 로컬 임시 경로에 쓰기; `spark.read.format("delta")` 사용 |
| MLflow Client | `unittest.mock.patch("mlflow.tracking.MlflowClient")` |
| MLflow 로깅 | `unittest.mock.patch("mlflow.log_metric")` 등 |
| `dbutils` | 미리 설정된 태스크 값을 반환하는 커스텀 모킹 픽스처 |
| Databricks SDK | `unittest.mock.patch("databricks.sdk.WorkspaceClient")` |

## 테스트 파일

| 테스트 파일 | 대상 | 주요 검증 |
|-----------|--------|----------------|
| `test_data_prep.py` | `data_prep.py` | DataFrame에 예상 컬럼 존재, 행 수 > 0, 타겟에 null 없음 |
| `test_feature_eng.py` | `feature_eng.py` | 파생 컬럼 존재, 로그 변환 값 정확, 변환 후 NaN 없음 |
| `test_training.py` | `training.py` | 올바른 n_trials로 Optuna study 생성, MLflow 실행 기록, 모델 아티팩트 존재 |
| `test_evaluation.py` | `evaluation.py` | 5개 지표 모두 계산되고 유효 범위 내, 플롯 파일 생성 |
| `test_registration.py` | `registration.py` | 올바른 UC 경로로 `register_model` 호출, 별칭 "Challenger" 설정 |
| `test_champion.py` | `champion.py` | 승격 로직: challenger RMSE < champion RMSE일 때 승격, 아닌 경우 champion 유지, 첫 실행 처리 |
| `test_api.py` | 백엔드 API | FastAPI TestClient 엔드포인트 테스트, 응답 검증 |

## 테스트 실행

```bash
# 프로젝트 루트에서
pip install -e ".[dev]"
pytest tests/ -v --tb=short
```

## CI 통합

CI/CD 통합은 계획 중이나 아직 구현되지 않았습니다. 설정 시 매 push/PR마다 `pytest`와 `databricks bundle validate`를 실행할 예정입니다.
