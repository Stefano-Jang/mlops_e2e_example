# 프로젝트 구조

> [English](./project-structure.md)

```
mlops_e2e_example/
├── databricks.yml                    # DAB 루트 설정
├── requirements.txt                  # 파이프라인 Python 의존성
├── setup.py                          # 노트북용 패키지 설치
├── pytest.ini                        # Pytest 설정
│
├── src/                              # Python 패키지 (import 가능 모듈)
│   └── mlops_e2e/
│       ├── __init__.py
│       ├── config.py                 # 카탈로그/스키마/모델명 상수
│       ├── data_prep.py              # 데이터 로딩 & Delta 쓰기 유틸리티
│       ├── feature_eng.py            # 피처 변환 함수
│       ├── training.py               # 모델 학습 & 하이퍼파라미터 튜닝
│       ├── evaluation.py             # 지표 계산 & 비교 로직
│       ├── registration.py           # UC 모델 등록 헬퍼
│       └── champion.py               # Champion/challenger 승격 로직
│
├── notebooks/                        # Databricks 노트북 (파이프라인 단계)
│   ├── 01_data_preparation.py
│   ├── 02_feature_engineering.py
│   ├── 03_model_training.py
│   ├── 04_model_evaluation.py
│   ├── 05_model_registration.py
│   └── 06_champion_management.py
│
├── resources/                        # DAB 리소스 정의 (YAML)
│   ├── pipeline_job.yml              # 6개 태스크 워크플로 잡
│   ├── app.yml                       # Databricks App 정의
│   └── experiment.yml                # MLflow 실험 정의
│
├── app/                              # Databricks App (풀스택 대시보드)
│   ├── app.yaml                      # Databricks App 매니페스트
│   ├── backend/
│   │   ├── main.py                   # FastAPI 애플리케이션
│   │   ├── routes/
│   │   │   ├── pipeline.py           # 파이프라인 상태 엔드포인트
│   │   │   ├── experiments.py        # MLflow 실험/실행 엔드포인트
│   │   │   ├── models.py             # 모델 레지스트리 엔드포인트
│   │   │   └── comparison.py         # Champion vs challenger 엔드포인트
│   │   ├── services/
│   │   │   ├── mlflow_service.py     # MLflow 클라이언트 래퍼
│   │   │   ├── jobs_service.py       # Databricks Jobs API 래퍼
│   │   │   └── catalog_service.py    # Unity Catalog 데이터 접근
│   │   └── requirements.txt          # 백엔드 Python 의존성
│   └── frontend/
│       ├── package.json
│       ├── tsconfig.json
│       ├── vite.config.ts
│       ├── tailwind.config.ts
│       ├── index.html
│       └── src/
│           ├── main.tsx
│           ├── App.tsx
│           ├── api/                   # 자동 생성 타입 API 클라이언트
│           │   └── client.ts
│           ├── components/
│           │   ├── PipelineView.tsx   # 시각적 6단계 파이프라인
│           │   ├── StageCard.tsx      # 클릭 가능 단계 상세 카드
│           │   ├── MetricsPanel.tsx   # 차트와 지표 표시
│           │   ├── ModelComparison.tsx # Champion vs challenger 테이블
│           │   ├── RunHistory.tsx     # 정렬 가능 실험 실행 테이블
│           │   ├── CodeViewer.tsx     # 단계 소스 코드 뷰어
│           │   └── ui/               # 공유 UI 프리미티브 (shadcn 스타일)
│           │       ├── Badge.tsx
│           │       ├── Card.tsx
│           │       ├── Table.tsx
│           │       └── StatusDot.tsx
│           ├── data/
│           │   └── stageCode.ts      # 단계 소스 코드 스니펫
│           ├── hooks/
│           │   └── useApi.ts         # 데이터 페칭 훅 (SWR/React Query)
│           └── lib/
│               └── utils.ts          # 포맷팅 헬퍼
│
└── tests/                            # Pytest 단위 테스트
    ├── conftest.py                   # 공유 픽스처 & 목
    ├── test_data_prep.py
    ├── test_feature_eng.py
    ├── test_training.py
    ├── test_evaluation.py
    ├── test_registration.py
    ├── test_champion.py
    └── test_api.py                   # 백엔드 API 엔드포인트 테스트
```
