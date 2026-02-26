# 설정 & 배포

> [English](./setup.md)

## 사전 요구사항

- Databricks CLI가 워크스페이스에 설정되어 있어야 함
- Python 3.10+
- Node.js 18+ (프론트엔드용)

## 워크스페이스 로그인

각 사용자는 특정 워크스페이스에 연결되는 **이름이 지정된 프로필**을 생성해야 합니다. 이 프로필 이름은 이후 모든 CLI 명령어에 필요합니다.

```bash
# 1. 대상 워크스페이스에 연결된 프로필 생성
#    브라우저에서 OAuth 로그인이 열리고, 인증 정보가 프로필 이름으로 저장됩니다.
databricks auth login --host https://<workspace-url> --profile <PROFILE>

# 2. 프로필이 올바르게 설정되었는지 확인
databricks auth env --profile <PROFILE>
#   -> DATABRICKS_HOST가 해당 워크스페이스 URL을 가리키는지 확인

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

## 배포

모든 bundle 명령어에 `--profile <PROFILE>`을 지정하여 올바른 워크스페이스를 사용해야 합니다.

```bash
# 번들 검증
databricks bundle validate -t dev --profile <PROFILE>

# 리소스 및 코드 배포
databricks bundle deploy -t dev --profile <PROFILE>

# 파이프라인 실행
databricks bundle run -t dev --profile <PROFILE> mlops_e2e_pipeline
```

## 로컬 개발

```bash
# Python 패키지 설치
pip install -e ".[dev]"

# 테스트 실행
pytest tests/ -v

# 프론트엔드 빌드
cd app/frontend && npm install && npm run build
```

## DAB 변수

| 변수 | 기본값 | 설명 |
|----------|---------|-------------|
| `catalog` | `main` | Unity Catalog 카탈로그명 |
| `schema` | `mlops_e2e` | Unity Catalog 스키마명 |
| `model_name` | `california_housing_model` | 등록 모델명 |
| `warehouse_id` | --- | 앱용 SQL 웨어하우스 ID |

타겟별 오버라이드는 `databricks.yml`에서 또는 CLI로: `databricks bundle deploy -t dev --profile <PROFILE> --var="catalog=my_catalog"`
