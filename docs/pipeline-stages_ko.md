# 파이프라인 단계 상세

> [English](./pipeline-stages.md)

## 1단계: 데이터 준비 (`01_data_preparation.py`)

**목적:** 잘 알려진 데이터셋을 로드하여 Unity Catalog의 관리형 Delta 테이블로 저장합니다.

| 항목 | 상세 |
|------|--------|
| **데이터셋** | `sklearn.datasets.fetch_california_housing()` |
| **입력** | 없음 (런타임에 sklearn에서 가져옴) |
| **출력** | Delta 테이블: `{catalog}.{schema}.california_housing_raw` |
| **주요 연산** | Pandas 로드 → Spark DataFrame → 관리형 Delta 테이블로 저장 |
| **멱등성** | `CREATE OR REPLACE TABLE` / overwriteSchema 모드 |

```python
# 의사코드
from sklearn.datasets import fetch_california_housing
import pyspark.sql.functions as F

df = fetch_california_housing(as_frame=True).frame
spark_df = spark.createDataFrame(df)
spark_df.write.mode("overwrite").saveAsTable(f"{catalog}.{schema}.california_housing_raw")
```

## 2단계: 피처 엔지니어링 (`02_feature_engineering.py`)

**목적:** 원시 피처를 학습에 적합한 피처 테이블로 변환합니다.

| 항목 | 상세 |
|------|--------|
| **입력** | Delta 테이블: `{catalog}.{schema}.california_housing_raw` |
| **출력** | Delta 테이블: `{catalog}.{schema}.california_housing_features` |
| **변환** | 비대칭 컬럼 로그 변환 (`Population`, `AveRooms`, `AveBedrms`), 이상치 캡핑, 파생 비율 추가 (`rooms_per_household`, `bedrooms_ratio`, `population_per_household`), 수치형 피처 표준 스케일링 |
| **타겟** | `MedHouseVal` (중위 주택 가격) — 변경 없이 유지 |

피처 테이블은 관리형 Delta 테이블로 저장됩니다. 계보 추적을 위한 메타데이터 컬럼 `_feature_timestamp`가 추가됩니다.

## 3단계: 모델 학습 (`03_model_training.py`)

**목적:** 하이퍼파라미터 튜닝을 통해 회귀 모델을 학습하고, 모든 것을 MLflow에 기록합니다.

| 항목 | 상세 |
|------|--------|
| **입력** | Delta 테이블: `{catalog}.{schema}.california_housing_features` |
| **출력** | 모델, 파라미터, 지표, 아티팩트가 기록된 MLflow 실행들 |
| **알고리즘** | LightGBM Regressor (`lightgbm.LGBMRegressor` 사용) |
| **튜닝** | Optuna 50회 시도, 검증 RMSE 최적화 |
| **추적** | MLflow 자동 로깅 + 명시적 지표 기록 |
| **실험** | `/{workspace_path}/mlops_e2e_california_housing` |

하이퍼파라미터 검색 공간:

| 파라미터 | 범위 | 스케일 |
|-----------|-------|-------|
| `n_estimators` | 100–1000 | int |
| `max_depth` | 3–12 | int |
| `learning_rate` | 0.01–0.3 | log-uniform |
| `num_leaves` | 20–150 | int |
| `subsample` | 0.5–1.0 | uniform |
| `colsample_bytree` | 0.5–1.0 | uniform |
| `reg_alpha` | 1e-8–10.0 | log-uniform |
| `reg_lambda` | 1e-8–10.0 | log-uniform |

각 Optuna 시도는 중첩 MLflow 실행으로 기록됩니다. 최적 시도의 실행 ID는 후속 단계를 위한 태스크 값으로 저장됩니다.

## 4단계: 모델 평가 (`04_model_evaluation.py`)

**목적:** 포괄적인 평가 지표를 계산하고 비교 아티팩트를 생성합니다.

| 항목 | 상세 |
|------|--------|
| **입력** | 최적 실행 ID (태스크 값에서), 피처 테이블의 테스트 분할 |
| **출력** | 최적 실행에 기록된 지표 + 아티팩트 플롯 |
| **지표** | RMSE, MAE, R-squared, MAPE, Median Absolute Error |
| **아티팩트** | 잔차 플롯, 예측-실제 산점도, 피처 중요도 막대 차트, 오차 분포 히스토그램 |

평가 단계는 최적 실행에서 모델을 로드하고, 홀드아웃 테스트셋에 대해 스코어링한 후 다음을 기록합니다:
- 모든 지표: `mlflow.log_metrics()`
- 모든 플롯: `mlflow.log_artifact()` (PNG 파일)
- JSON 요약: `mlflow.log_dict()`

## 5단계: 모델 등록 (`05_model_registration.py`)

**목적:** 최적 모델을 Unity Catalog 모델 레지스트리에 등록합니다.

| 항목 | 상세 |
|------|--------|
| **입력** | 최적 실행 ID (태스크 값에서) |
| **출력** | `{catalog}.{schema}.california_housing_model`의 새 모델 버전 |
| **네임스페이스** | 3단계: `catalog.schema.model_name` |
| **별칭** | 초기 설정: `"Challenger"` |

```python
# 의사코드
import mlflow

model_uri = f"runs:/{best_run_id}/model"
mv = mlflow.register_model(model_uri, f"{catalog}.{schema}.california_housing_model")

client = mlflow.tracking.MlflowClient()
client.set_registered_model_alias(
    name=f"{catalog}.{schema}.california_housing_model",
    alias="Challenger",
    version=mv.version
)
```

## 6단계: Champion 관리 (`06_champion_management.py`)

**목적:** 새로운 Challenger 모델을 현재 Champion과 비교하여 우수한 경우 승격합니다.

| 항목 | 상세 |
|------|--------|
| **입력** | Challenger 버전 (5단계에서), Champion 별칭 조회 |
| **출력** | 등록 모델의 업데이트된 별칭 할당 |
| **비교 지표** | 테스트셋 RMSE (낮을수록 우수) |
| **승격 규칙** | `challenger_rmse < champion_rmse`이면 Challenger가 Champion 대체 |
| **첫 실행** | Champion이 없으면 Challenger가 자동 승격 |

```
로직:
1. 별칭으로 Challenger 모델 로드 → 테스트셋 스코어링 → challenger_rmse 계산
2. 별칭으로 Champion 모델 로드 시도
   - Champion이 없으면 → Challenger를 Champion으로 승격
   - Champion이 있으면 → 동일 테스트셋 스코어링 → champion_rmse 계산
3. challenger_rmse < champion_rmse이면:
     "Champion" 별칭을 Challenger 버전으로 이동
     "Challenger" 별칭 제거
     승격 이벤트 기록
   아니면:
     현재 Champion 유지
     거부 사유 기록
4. 비교 요약을 MLflow 아티팩트로 기록
```
