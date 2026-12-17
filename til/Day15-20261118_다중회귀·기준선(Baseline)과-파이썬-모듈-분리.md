단순회귀를 다중회귀로 확장해 오차를 줄이고, AI 성능을 가늠하는 기준선(Baseline)과 파이썬 모듈 분리 방법을 정리한 기록이다.

---

## 1. 📌 오늘 배운 핵심 3줄 요약

- 힌트를 여러 개 쓰는 **다중회귀**로 오차(MAE·MSE)를 줄이고, `coef_`로 각 힌트의 중요도를 확인한다.
- AI 점수가 쓸모 있는지 판단하려면 **평균만 찍는 기준선**(Baseline)과 예측 오차를 비교해야 한다.
- 자주 쓰는 `import`·변수·함수는 별도 파일(**모듈**)로 분리해 여러 파일에서 `import`해 재사용한다.

---

## 2. 💡 핵심 개념 정리

### Part 1. 단순회귀 vs 다중회귀와 계수(`coef_`)

**단순회귀와 다중회귀**

회귀는 숫자를 예측하는 모델이다. 같은 키(예: 162cm)라도 신발 사이즈가 270인 사람과 250인 사람이 섞여 있으면 힌트 하나(**단순회귀**)만으로는 오차가 커진다. 몸무게처럼 관련된 힌트를 함께 넣는 **다중회귀**로 오차를 줄일 수 있다.

| 구분 | 입력 힌트(`X`) | 코드 예시 | 특징 |
| --- | --- | --- | --- |
| 단순회귀 | 1개 | `데이터[["키"]]` | 구조가 단순하지만 오차가 클 수 있음 |
| 다중회귀 | 2개 이상 | `데이터[["키", "몸무게"]]` | 여러 조건을 반영해 오차를 줄임 |

**`fit()`과 `coef_` (AI가 찾은 규칙)**

`모델.fit(X_train, y_train)`을 실행하면 모델이 데이터를 보고 각 힌트에 곱할 값(**계수**)과 기본값(**절편**)을 찾는다. 학습이 끝난 뒤 `모델.coef_`를 확인하면 어떤 힌트가 결과에 큰 영향을 주는지 알 수 있다.

> `coef_` 값이 0에 가까우면 결과 예측에 거의 도움이 되지 않는 힌트다. 쓸모 있는 힌트만 골라 넣어야 한다.

**특성 공학 (Feature Engineering)**

AI가 규칙을 더 잘 찾도록 입력 힌트(특성)를 가공하는 작업이다. 오늘 수업에서는 앞으로 다룰 세 가지 방향을 짚었다.

1. 힌트끼리 섞기 (새 조합 특성 만들기)
2. 글자를 숫자로 바꾸기
3. 불필요한 특성 빼기

---

### Part 2. 기준선(Baseline)과 오차 비교

**기준선이 필요한 이유**

MAE(평균 절대 오차)나 MSE(평균 제곱 오차) 숫자 하나만 보고서는 모델이 잘 맞히는지 판단하기 어렵다. 아무 규칙도 학습하지 않고 **"무조건 학습 데이터(`y_train`)의 평균값만 찍는" 기준선**을 먼저 만들어 비교한다.

```text
y_train 평균 계산 (예: 6000원)
        │
        ▼
[6000, 6000, 6000, ...]  ← 기준선 예측
        │
        ├── 기준선 MAE  vs  AI 모델 MAE
        └── AI 오차가 더 작아야 쓸모 있음
```

`기준선예측 = [round(평균)] * len(y_test)`처럼 리스트에 길이를 곱해 테스트 정답(`y_test`)과 개수를 맞춘 뒤 `mean_absolute_error`로 기준선 오차를 구한다.

> 기준선은 반드시 테스트 데이터가 아니라 **학습용 정답(`y_train`)의 평균**으로 만든다.

---

### Part 3. 파이썬 경로와 모듈(Module) 분리

**상대 경로의 기준**

파이썬에서 파일 경로를 적을 때 현재 실행 중인 파일이 들어 있는 폴더를 기준으로 찾는다. 실행 파일(`C-featureEn.py`)과 데이터 파일(`편의점.csv`)이 서로 다른 폴더(`Day15` vs `data`)에 있으면 파일명만으로는 열리지 않으므로 전체 경로나 올바른 상대 경로를 적어야 한다.

**모듈이란**

모듈은 파이썬 코드가 들어 있는 파일(`.py`) 하나를 뜻한다. `pandas`나 `streamlit`도 모두 모듈이다. 자주 쓰는 `import`, 변수, 함수를 `도구.py`, `도구2.py`처럼 별도 파일로 모아 두면 다른 파일에서 `import 도구`로 불러와 재사용할 수 있다.

```text
Day15_20261118_v2/
 ├─ 도구.py    (변수, 자주 쓰는 import)
 ├─ 도구2.py   (보여줘 함수)
 └─ main.py    (import 도구, 도구2 실행)
```

| 장점 | 설명 |
| --- | --- |
| 중복 제거 | 파일마다 반복하던 `import`와 함수를 한곳에 모음 |
| 이름 충돌 방지 | `도구.변수3`, `도구2.보여줘()`처럼 모듈명으로 구분 |

---

## 3. ⚠️ 안 될 때 바로 보는 실수 & 함정

### 🟠 실행 중단·동작 무반응

**`KeyError`가 발생하며 열을 못 찾는다** → 여러 열을 선택할 때는 대괄호를 두 겹(`[[...]]`)으로 감싼다. (`데이터["개당가격", "개수"]`처럼 한 겹만 쓰면 튜플 키로 인식해 오류가 난다.)

```python
X = 데이터[["개당가격", "개수", "계산대번호"]]
```

**모듈을 불러왔는데 변수나 함수가 실행되지 않는다** → 앞에 `모듈이름.`을 붙인다. (모듈 안의 이름은 해당 모듈 이름 공간 안에 들어 있다.)

```python
import 도구
import 도구2

print(도구.변수3)
도구2.보여줘()
```

### 🟡 의도와 다른 결과

**`train_test_split`에서 학습 데이터가 20%만 남는다** → 테스트 비율을 주려면 `train_size=0.2`가 아니라 `test_size=0.2`를 쓴다. (`train_size=0.2`는 전체의 20%만 학습에 쓰고 80%를 테스트로 돌린다.)

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=1
)
```

**기준선을 테스트 데이터(`y_test`) 평균으로 만든다** → `y_train.mean()`으로 만든다. (테스트 데이터의 정답 분포를 미리 엿보는 셈이 되기 때문이다.)

---

## 4. 💻 핵심 실습 코드 정리

### 다중회귀와 `coef_` 중요도 확인

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_absolute_error, mean_squared_error

데이터 = pd.read_csv(r"C:\AX_fullstack\src\python\data\신발.csv")

X = 데이터[["키"]]               # 단순회귀: 힌트 1개
X2 = 데이터[["키", "몸무게"]]    # 다중회귀: 힌트 2개
y = 데이터["신발사이즈"]

# 같은 random_state로 단순/다중 회귀를 동일 조건에서 분리
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=1
)
X2_train, X2_test, y_train, y_test = train_test_split(
    X2, y, test_size=0.2, random_state=1
)

모델 = LinearRegression()
모델.fit(X_train, y_train)
예측 = 모델.predict(X_test)

모델2 = LinearRegression()
모델2.fit(X2_train, y_train)
예측2 = 모델2.predict(X2_test)

print("단순회귀MAE", mean_absolute_error(y_test, 예측))
print("다중회귀MAE", mean_absolute_error(y_test, 예측2))
```

```python
# 힌트별 중요도(계수) 확인
데이터 = pd.read_csv(r"C:\AX_fullstack\src\python\data\시험점수.csv")

입력 = ["공부시간", "수면시간", "좋아하는숫자"]
X = 데이터[입력]
y = 데이터["점수"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=1
)
모델 = LinearRegression()
모델.fit(X_train, y_train)

for 힌트, w in zip(입력, 모델.coef_):
    print(힌트, "1 올리면 시험점수는:", round(w, 2), "증가")
```

### 기준선(Baseline) MAE 계산과 Streamlit 차트 시각화

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_absolute_error

데이터 = pd.read_csv(r"C:\AX_fullstack\src\python\data\편의점.csv")
X = 데이터[["개당가격", "개수", "계산대번호"]]
y = 데이터["총금액"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=1
)

모델 = LinearRegression()
모델.fit(X_train, y_train)
예측 = 모델.predict(X_test)

# 학습용 정답의 평균을 y_test 길이만큼 복사해 기준선 생성
평균 = y_train.mean()
기준선예측 = [round(평균)] * len(y_test)

print("[기준선] 평균만 찍기의 평균 오차:", round(mean_absolute_error(y_test, 기준선예측)))
print("[섞기 전] 평균 오차:", round(mean_absolute_error(y_test, 예측)))
```

```python
import streamlit as st

st.title("기준선 = 평균만 찍는다")

정답 = [2000, 4000, 6000, 8000, 10000]
평균 = sum(정답) / len(정답)
기준선 = [평균] * len(정답)  # [6000.0]을 5개로 복사

st.line_chart({
    "정답": 정답,
    "기준선(평균)": 기준선
})
st.write(f"기준선: {평균:,.0f}원")
```

### 모듈 분리 및 불러오기

```python
# 도구.py
import pandas as pd
import streamlit as st

변수1 = 0
변수2 = ""
변수3 = [1, 2, 3]
```

```python
# 도구2.py
import random
import pandas as pd

def 보여줘():
    print("Hello")
```

```python
# main.py
import 도구
import 도구2

print(도구.변수3)     # [1, 2, 3]
print(도구.변수3[1])  # 2
도구2.보여줘()        # Hello
```

---

## 5. 🛠️ 언제 뭘 쓸까 & 한계

- **힌트 하나로 예측 오차가 클 때** → 다중회귀 (`X`에 관련 힌트를 2개 이상 넣되, 상관없는 힌트는 빼야 한다)
- **어떤 힌트가 의미 있는지 확인할 때** → `모델.coef_` (단, 특성마다 숫자 단위가 크게 다르면 계수 크기만으로 단순 비교하기 어렵다)
- **모델 점수가 쓸모 있는지 가늠할 때** → 기준선(평균) MAE와 비교 (기준선보다 오차가 작아지지 않으면 특성 공학이나 모델 점검이 필요하다)
- **여러 파일에서 같은 변수·함수·`import`를 쓸 때** → 별도 모듈(`.py`)로 분리 (파일 경로가 달라지면 import 기준 경로를 맞춰야 한다)

**🔎 스스로 이해 점검하기 (복습 체크 2문항)**

**Q1. `모델.coef_`를 출력했을 때 특정 힌트의 계수가 `0`에 매우 가깝다면 무엇을 의미하는가?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: 그 힌트가 예측 결과에 거의 영향을 주지 않는 불필요한 힌트일 가능성이 높다.
- **해설**: 계수는 해당 힌트가 1 증가할 때 예측값이 얼마나 변하는지를 나타내므로, 0에 가까우면 예측에 기여하지 못한다.

</details>

**Q2. 회귀 모델의 성능을 검증할 때 기준선(Baseline) 평균은 어떤 데이터로 계산해야 하는가?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: 학습용 정답 데이터(`y_train`)의 평균으로 계산한다.
- **해설**: 테스트 데이터(`y_test`)의 정보를 미리 반영하지 않고, 모델이 학습한 범위 안에서의 평균값과 공정하게 비교하기 위해서다.

</details>
