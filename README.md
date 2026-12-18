# Predicting Employee Attrition

Kaggle [Playground Series S6E12](https://www.kaggle.com/competitions/playground-series-s6e12) 참가 기록입니다. 직원 정보 27개로 퇴사 확률을 예측하며, 평가 지표는 ROC-AUC입니다.

점수뿐 아니라 **왜 그런 판단을 했는지**를 함께 남기는 것을 목표로 했습니다. 판단 과정과 시행착오는 [개발 기록과 회고](docs/DEV_LOG.md)에 있습니다.

## 현재 결과

| 모델 | OOF AUC |
|---|---:|
| 로지스틱 회귀 | 0.83106 |
| LightGBM (잎 4개) | 0.83576 |
| + 로지스틱 회귀 예측에서 출발 | 0.83592 |
| + 월급 값별 타깃 인코딩 | 0.83626 |
| **+ 평활 강도 조정, 시드 3개 평균** | **0.83651** |

첫 제출 파일까지 만들었고, 리더보드에는 아직 제출하지 않았습니다(2026-12-18 기준). 위의 네 모델은 분할 시드 42, 마지막 모델은 시드 1·2·3으로 계산했습니다.

## 주요 발견

### 1. 특정 월급 값에 신호가 있다

월급이 정확히 6368인 575명의 실제 퇴사율은 35.3%인데, 월급 값별 신호를 반영하지 않은 모델은 24.1%로 예측했습니다. 이런 금액이 우연으로 기대되는 것보다 훨씬 많았습니다. 합성 데이터를 만들 때 남은 흔적으로 추정합니다.

![표본 수에 따른 월급 값별 예측 오차](docs/images/income_by_sample_size.png)

월급 값을 퇴사율로 바꾸는 타깃 인코딩은 새 분할 시드 3개 × 5겹에서 15번 모두 점수를 올렸습니다. 월급을 무작위로 섞은 대조 실험에서는 효과가 없었습니다.

![새 시드 3개에서 확인한 효과](docs/images/seed_check.png)

### 2. 점수형 피처의 퇴사율은 정수 경계에서 계단처럼 바뀐다

번아웃 점수가 4.9에서 5.0으로 넘어갈 때 퇴사율이 9.6%p 오릅니다. 0.1점 변화의 중앙값은 0.74%p입니다.

![점수 값별 퇴사율](docs/images/score_curves.png)

### 3. 상호작용보다 변수별 곡선이 중요하다

변수별 곡선을 반영하면 AUC가 0.0046 오르지만, 변수 간 상호작용을 더하면 0.00014만 오릅니다. 그래서 얕은 트리를 썼습니다.

## 검증 방법

- **분할 고정**: 같은 5겹 분할에서 fold끼리 짝지어 비교합니다.
- **누수 방지**: 타깃 인코딩은 학습 fold 안에서 다시 5겹으로 나눠, 학습 행이 자기 라벨을 보지 않게 합니다.
- **대조 실험**: 값을 무작위로 섞은 같은 피처보다 확실히 나을 때만 채택합니다.
- **새 시드로 재확인**: 통과 기준을 먼저 적고, 피처를 고를 때 쓰지 않은 시드로 확인합니다.

## 폴더 구조

```text
├── notebooks/
│   ├── 01_competition_eda.ipynb    EDA와 피처 실험
│   └── 02_baseline_model.ipynb     시드 재확인, 첫 제출 파일 생성
├── docs/
│   ├── COMPETITION_ANALYSIS.md     대회 개요와 공개 솔루션 조사
│   ├── EDA_PLAN.md                 EDA 계획과 검토 결과
│   ├── DEV_LOG.md                  개발 기록과 회고
│   └── images/
├── requirements.txt
│
│   아래 폴더는 저장소에 없으며, 직접 받거나 실행하면 생깁니다.
├── data/                           대회 데이터
├── oof/                            모델별 예측값 (약 310MB)
└── submissions/                    제출 파일
```

## 실행 방법

Python 3.11이 필요합니다. 그래프의 한글은 Windows의 맑은 고딕을 사용하므로, 다른 운영체제에서는 노트북 첫 코드 셀의 `font.family`를 바꿔야 합니다.

```powershell
py -3.11 -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

1. [대회 데이터 페이지](https://www.kaggle.com/competitions/playground-series-s6e12/data)에서 규칙에 동의한 뒤 `train.csv`, `test.csv`, `sample_submission.csv`를 받아 `data/`에 넣습니다.
2. `01_competition_eda.ipynb`를 실행합니다(약 10분).
3. `02_baseline_model.ipynb`를 실행합니다(약 20분). 01의 예측값과 비교하는 단계가 있으므로 **01을 먼저** 실행해야 합니다.

## 다음 단계

- 첫 제출 후 OOF 점수와 Public 점수 비교
- CatBoost와 XGBoost를 추가해 앙상블

## 참고

- 대회 데이터는 재배포하지 않습니다. 합성 데이터이므로 이 결과를 실제 퇴사 원인으로 해석하면 안 됩니다.
- 계획 검토, 실험 코드 작성과 디버깅, 문서 작성에 Claude Code를 활용했습니다. 자세한 분담은 [개발 기록](docs/DEV_LOG.md)에 있습니다.
