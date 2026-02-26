# 문제 해결

> [English](./troubleshooting.md)

## MLflow Experiment 이름 충돌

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

## Databricks App 이름 충돌

`databricks bundle deploy` 시 `An app with the same name already exists` 에러가 발생하면, 기존 앱을 번들에 bind하세요:

```bash
# 기존 앱을 번들 리소스에 bind
databricks bundle deployment bind mlops_e2e_dashboard mlops-e2e-dashboard --auto-approve -t dev --profile <PROFILE>

# 다시 배포
databricks bundle deploy -t dev --profile <PROFILE>
```
