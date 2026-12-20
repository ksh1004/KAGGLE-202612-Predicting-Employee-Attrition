# Kaggle Playground Series S6E12 — Predicting Employee Attrition 분석

> **참가 전 조사 문서입니다.** 날짜와 환경은 작성일 기준이며, 일부 내용은 이후 실험에서 다르게 나왔습니다. 예를 들어 7장에서 효과가 있다고 소개한 `burnout_score - engagement_score`와 `burnout_score * overtime_hours_per_week`는 우리 설정에서 효과가 확인되지 않았습니다. 최신 결과는 [개발 기록](DEV_LOG.md)을 보세요.
>
> 작성일: 2026-12-17
> 대회 페이지: https://www.kaggle.com/competitions/playground-series-s6e12
>
> **자료 출처 주의**: 대회 페이지는 JavaScript로 렌더링되어 자동으로 읽을 수 없었습니다. 그래서 이 문서는 공개 GitHub 솔루션 README 6개와 검색 결과를 바탕으로 정리했습니다.
> ⚠️ 표시는 한 곳에서만 확인된 정보입니다.
> **2026-12-18 갱신**: 2장 일정과 3장 규칙은 대회의 Overview·Rules·Leaderboard 페이지 본문을 직접 읽고 고쳤습니다. 팀 병합 마감일은 처음에 12월 24일로 잘못 적었습니다.

---

## 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 대회명 | Predicting Employee Attrition (Playground Series Season 6, Episode 12) |
| 과제 | 이진 분류: 직원 퇴사(attrition) **확률** 예측 |
| 타깃 | `attrition` (train에서는 `Yes`/`No` 문자열, 양성 클래스 = `Yes`) |
| 평가 지표 | **ROC-AUC** |
| 데이터 | 합성(synthetic) 표 데이터. train 약 70만 행, test 약 30만 행, 피처 27개 |
| 제출 형식 | `id,attrition` (attrition = 퇴사 확률, 0~1) |
| 기간 | 2026-12-01 ~ 2026-12-31 (오늘 기준 **D-14**) |
| 난이도 | 입문~중급. 상위권 점수 차이가 0.00x 수준이라 미세한 개선이 순위를 가름 |

---

## 2. 일정

| 날짜 | 이벤트 |
|---|---|
| 2026-12-01 | 대회 시작 |
| 2026-12-31 23:59 UTC | 참가 등록, 팀 병합, 최종 제출 마감이 모두 같음 = **한국시간 2027-01-01 08:59** |

---

## 3. 규칙 (2026-12-18 Rules 페이지에서 확인)

- 하루 제출 횟수: 5회
- 팀 인원: 최대 3명. 병합하려면 합친 팀의 누적 제출 횟수가 허용치(하루 5회 × 진행 일수) 이하여야 함
- 최종 평가용 제출: 2개 선택 (선택하지 않으면 Kaggle이 자동 선택함)
- 상금: 금전 상금 없음. 상위 입상자에게 Kaggle 굿즈
- 외부 데이터와 모델: 누구나 무료로 쓸 수 있는 공개 자료면 허용됨
- **코드 공유: 팀 밖의 사람에게 비공개로 공유하면 안 됨.** 포럼에서 모든 참가자에게 공개하는 것은 허용됨
- test 데이터를 사람이 직접 라벨링하거나 예측한 정보는 쓸 수 없음
- 대회 데이터: CC BY 4.0이지만, 참가하지 않은 사람에게 재배포하지 않아야 함
- Public / Private 리더보드: test의 약 20%로 Public 점수를 산정하고, 나머지 80%로 최종 순위를 정함 → **Public 점수보다 CV를 믿을 것**

---

## 4. 데이터

### 4.1 파일

| 파일 | 행 수 | 열 수 | 비고 |
|---|---:|---:|---|
| `train.csv` | 699,689 | 29 | `id` + 피처 27개 + `attrition`, 결측치 없음, id 0 ~ 699,688 |
| `test.csv` | 299,867 | 28 | id 699,689 ~ 999,555 |
| `sample_submission.csv` | 299,867 | 2 | 기본값 0.177918 (= train 양성 비율) |

### 4.2 타깃 분포

| attrition | 개수 | 비율 |
|---|---:|---:|
| No | 575,202 | 82.21% |
| Yes | 124,487 | 17.79% |

→ 불균형이 약간 있지만 AUC는 순위 기반 지표라 리샘플링이나 가중치 조정은 보통 필요 없습니다.

### 4.3 공개 솔루션에서 확인된 피처 (27개 중 일부)

| 피처 | 타입 | 고유값 수 |
|---|---|---:|
| `engagement_score` | float | 91 |
| `burnout_score` | float | 91 |
| `manager_support_score` | float | 91 |
| `work_life_balance_score` | float | 90 |
| `overtime_hours_per_week` | float | 320 |
| `performance_rating` | int | 4 |
| `salary_hike_pct` | float | 218 |
| `years_since_promotion` | float | 112 |
| `work_mode` | 범주형 | 3 |
| `perceived_ai_job_risk` | float | 91 |

이 밖에 언급된 컬럼은 `monthly_income`, `years_at_company`, `commute_minutes`, `job_role`, `department`, `job_level`, `uses_ai_tools_at_work`, 결혼 여부, 학력 등입니다. 전체 목록은 데이터를 내려받은 뒤 `df.dtypes`로 확인하세요.

**특징**: 점수형 피처 대부분이 소수점 1자리이고 고유값이 약 90개로 이산적입니다. 그래서 **값별 target encoding**이 유효하다는 보고가 있습니다.

### 4.4 원본 데이터셋 ⚠️

- 원본은 **"Employee Attrition & HR Analytics 2026"** (공개 데이터셋, 5,000행)으로 알려져 있습니다. 대회 토론의 여러 참가자가 이 데이터를 원본으로 다루지만, 공식 페이지에는 언급이 없습니다.
- 다른 솔루션은 원본과 train/test를 구분하는 adversarial AUC가 0.779라고 보고했습니다. 즉 분포 차이가 큽니다. 원본의 라벨 비율을 피처로 써 봤지만 효과가 없었다고 합니다.

---

## 5. 평가 지표: ROC-AUC

- 예측값의 **순위만** 평가합니다. 확률 보정(calibration)은 점수에 영향이 없습니다.
- 그래서 앙상블에서 **rank average**(순위 평균)를 쓰는 것이 자연스럽습니다.
- 제출값은 `Yes`일 확률(또는 단조 점수)이어야 합니다. 0/1 라벨로 제출하면 점수가 크게 떨어집니다.
- 무작위 예측은 0.5, 상수 예측도 0.5입니다.

---

## 6. 리더보드 현황 (2026-12-06 기준, 공개 README 인용)

| 구분 | Public LB |
|---|---:|
| 1위 | 0.83945 |
| 중앙값 | 0.83759 |
| 참가 팀 수 | 약 782팀 |

| 공개 솔루션 | CV AUC | Public LB |
|---|---:|---:|
| Logistic Regression (전체 컬럼) | 0.8310 | 0.83267 |
| LightGBM + 상호작용 피처 | 0.8358 | 0.83718 |
| LGB + XGB + CatBoost rank average | 0.8360 | 0.83736 |
| XGB 95% + LGB 5% rank blend | (holdout) 0.8362 | 0.8373 |
| 얕은 트리 5종 Nelder-Mead blend + 58개 피처 | OOF 0.8359 | – |

**해석**: 로지스틱 회귀도 0.831이 나옵니다. 신호의 대부분이 **가산적(additive)**이고, 0.836에서 0.839로 가는 구간에서 순위가 갈립니다. CV가 LB보다 약간 낮게 나오지만 둘의 추세는 잘 맞습니다.

---

## 7. 공개 솔루션에서 얻은 핵심 인사이트

**효과 있었던 것**
1. **얕은 트리**: `num_leaves` 3~4 또는 depth 2~4가 깊은 트리보다 낫습니다. 두 솔루션에서 독립적으로 확인되었습니다.
2. **상호작용 피처**: `burnout_score - engagement_score`, `burnout_score * overtime_hours_per_week`, `income / 근속연수`. 합쳐서 CV +0.0005.
3. **Peer-group 잔차**: (`job_role`, `job_level`), (`department`, `work_mode`) 그룹 평균 대비 개인 값의 차이.
4. **OOF target encoding** (smoothing 20~25, fold 내부에서 계산하여 누수 방지).
5. **GLM-start boosting**: 정규화 선형모델을 먼저 적합한 뒤, 그 잔차에 얕은 LightGBM을 학습합니다.
6. **앙상블**: rank average 또는 OOF 기반 Nelder-Mead 가중치 탐색. 단일 모델 대비 +0.0002~0.0003.

**효과 없었던 것**
- 깊은 트리
- LightGBM에 로지스틱 회귀 블렌딩
- 원본 데이터셋의 라벨 비율 피처
- 값별 target encoding을 이미 쓴 상태에서 정수부/소수부 토큰을 트리에 추가 (중복)

**EDA에서 언급된 패턴**: `burnout_score` 하나만으로 AUC 0.778. 급여 수준보다 **인상률**이 중요하고, 원격근무자의 퇴사율이 가장 낮습니다.

---

## 8. 진행 과정 (Workflow)

### Step 0. 준비
1. Kaggle 대회 페이지에서 **Join Competition → 규칙 동의** (하지 않으면 데이터 다운로드가 거부됨)
2. Kaggle CLI 설치 및 인증 (현재 PC에는 미설치 상태)
   ```powershell
   pip install kaggle lightgbm xgboost catboost scikit-learn pandas
   # kaggle.com → Settings → API → Create New Token
   # 내려받은 kaggle.json을 %USERPROFILE%\.kaggle\kaggle.json 에 저장
   kaggle competitions download -c playground-series-s6e12 -p data
   Expand-Archive data\playground-series-s6e12.zip -DestinationPath data
   ```

### Step 1. EDA
- 피처 27개의 타입, 고유값 수, train/test 분포 비교 (adversarial validation)
- 피처별 단일 AUC 확인 (`burnout_score` 0.778이 기준점)
- 범주형 피처별 퇴사율 확인

### Step 2. 검증 체계 고정
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`로 고정하고 **모든 실험에 같은 fold**를 사용
- 모델마다 OOF 예측과 test 예측을 파일로 저장 → 나중에 앙상블 재료로 씀

### Step 3. 베이스라인 (목표: CV 0.835 이상)
```python
import numpy as np, pandas as pd, lightgbm as lgb
from sklearn.model_selection import StratifiedKFold
from sklearn.metrics import roc_auc_score

train, test = pd.read_csv("data/train.csv"), pd.read_csv("data/test.csv")
y = (train.pop("attrition") == "Yes").astype(int)
assert y.nunique() == 2, "타깃이 Yes/No가 아니면 매핑을 수정할 것"
X, Xt = train.drop(columns="id"), test.drop(columns="id")
for c in X.select_dtypes("object").columns:
    X[c] = X[c].astype("category")
    Xt[c] = pd.Categorical(Xt[c], categories=X[c].cat.categories)

oof, pred = np.zeros(len(X)), np.zeros(len(Xt))
for tr, va in StratifiedKFold(5, shuffle=True, random_state=42).split(X, y):
    m = lgb.LGBMClassifier(n_estimators=10000, learning_rate=0.03, num_leaves=4, verbose=-1)
    m.fit(X.iloc[tr], y.iloc[tr], eval_set=[(X.iloc[va], y.iloc[va])], eval_metric="auc",
          callbacks=[lgb.early_stopping(200, verbose=False)])
    oof[va] = m.predict_proba(X.iloc[va])[:, 1]
    pred += m.predict_proba(Xt)[:, 1] / 5

print("CV AUC:", roc_auc_score(y, oof))
pd.DataFrame({"id": test["id"], "attrition": pred}).to_csv("submission.csv", index=False)
```

### Step 4. 피처 엔지니어링 (목표: CV +0.0005)
- 7장의 상호작용 피처와 peer-group 잔차
- fold 내부 OOF target encoding
- 피처 하나를 추가할 때마다 CV 변화를 기록 (실험 로그 표)

### Step 5. 모델 다양화
- 얕은 LightGBM / XGBoost / CatBoost (depth 2~4)
- 로지스틱 회귀 / GLM-start boosting / 간단한 NN (앙상블 다양성 확보용)

### Step 6. 앙상블 (목표: CV 0.836 이상)
- OOF 예측으로 rank average → Nelder-Mead 가중치 탐색
- **가중치는 OOF로만 결정**하고, Public LB에 맞추지 않기

### Step 7. 제출 및 최종 선택
- 하루 5회 제한 → CV가 확실히 오른 경우에만 제출
- 최종 2개 선택: ① **CV 최고** 앙상블 ② 성격이 다른 안정적인 앙상블 (Public에 과적합되지 않은 것)

---

## 9. 남은 14일 일정 제안

| 기간 | 할 일 |
|---|---|
| 12/17 ~ 12/18 | 준비, EDA, CV 고정, 베이스라인 제출 |
| 12/19 ~ 12/22 | 피처 엔지니어링, target encoding |
| 12/23 ~ 12/24 | 모델 다양화. 팀 병합은 12/31까지 가능 |
| 12/25 ~ 12/29 | 모델 추가, seed averaging, 앙상블 최적화 |
| 12/30 ~ 12/31 | 최종 2개 선택 (**한국시간 1/1 08:59 마감**) |

---

## 10. 주의할 점

- [ ] 대회 참가(규칙 동의)를 완료했는지
- [ ] 타깃 인코딩(`Yes`/`No` vs `0`/`1`)과 제출 형식이 `sample_submission.csv`와 일치하는지
- [ ] 제출 파일의 행 수가 299,867이고 id가 누락·중복 없이 모두 있는지
- [ ] target encoding을 fold 밖에서 계산해 **누수**가 생기지 않았는지
- [ ] train과 test의 범주 값 집합이 같은지 (test에만 있는 값 처리)
- [ ] Public LB를 쫓아가며 과적합하지 않았는지 → CV 기준으로 판단
- [ ] 최종 제출 2개를 직접 선택했는지

---

## 출처

- 대회 페이지: https://www.kaggle.com/competitions/playground-series-s6e12 (처음에는 본문을 읽지 못했고, 12-18에 Overview·Rules·Leaderboard를 확인)
- https://github.com/rizkyfd2/kaggle-employee-attrition — CV/LB 점수, 상호작용 피처, LB 현황
- https://github.com/hacenegh/Predicting-Employee-Attrition — 데이터 크기, 타깃 분포, 피처 타입, 얕은 트리 앙상블
- https://github.com/masahiro053/Predicting-Employee-Attrition — 대회 기간, 값별 TE, GLM-start boosting, 원본 데이터 분석
- https://github.com/DivyanshDeore/Employee-Attrition-Prediction-Machine-Learning — 제출 형식
- https://github.com/Savvelius/Kaggle_S6_E12 — XGB/LGB rank blend
- https://github.com/ishanshaibya/predicting-employee-attrition — 로지스틱 회귀 베이스라인, 원본 데이터셋 이름, EDA
