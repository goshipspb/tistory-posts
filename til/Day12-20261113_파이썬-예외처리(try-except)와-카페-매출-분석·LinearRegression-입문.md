파이썬 `try/except` 예외처리로 프로그램 중단을 막는 법을 익히고, 카페 매출 CSV를 매출·반품으로 분리해 집계한 뒤 `LinearRegression`으로 첫 예측 모델을 만든 기록이다.

---

## 1. 📌 오늘 배운 핵심 3줄 요약

- `try / except / else`를 쓰면 숫자 변환 실패, 0 나누기, 인덱스 초과 같은 오류에도 프로그램이 멈추지 않고 안내 문구를 띄울 수 있다.
- 카페 데이터 분석에서는 행 수(`len`), 판매 수량(`sum`), 영수증 수(`nunique`)가 다르고, 반품·중복·0원 행도 내용을 열어 본 뒤 삭제 여부를 결정한다.
- `LinearRegression`은 입력 `X`를 2차원 표(`df[["열"]]`)로, 정답 `y`를 1차원(`df["열"]`)으로 받아 `fit()`으로 학습하고 `predict()`로 예측한다.

---

## 2. 💡 핵심 개념 정리

### Part 1. 파이썬 예외처리 (`try / except / else`)

**예외처리가 필요한 이유**

에어백이나 멀티탭 차단기처럼, 예기치 못한 입력이나 파일 오류가 나더라도 프로그램 전체가 비정상 종료되지 않게 막고 원인을 파악하기 위해 사용한다.

```text
[try] 문제 가능 코드 실행
  ├─ 오류 -> [except] 기록 + 안내
  └─ 정상 -> [else]   결과 처리
```

**자주 만나는 3가지 예외**

| 예외 이름 | 언제 발생하나 | 예시 상황 |
| --- | --- | --- |
| `ValueError` | 값의 형식이 잘못됐을 때 | 빈 문자열 `""`이나 글자를 `int()`로 변환 |
| `ZeroDivisionError` | 0으로 나누려 할 때 | 주문 건수가 `0`일 때 `총매출 / 주문건수` 계산 |
| `IndexError` | 리스트 길이를 넘는 번호 조회 | 3명 리스트에서 `3`번 인덱스 접근 |

**개발자 로그와 사용자 안내 분리**

`except ValueError as e:`처럼 예외 객체를 `e`로 받으면, `print(e)`나 `type(e).__name__`으로 개발자 터미널에는 정확한 원인을 남기고, 사용자 화면(`st.error()`)에는 이해하기 쉬운 안내 문구만 보여줄 수 있다.

> 음수 인덱스(`-1`)는 파이썬에서 에러가 아니라 리스트 뒤쪽 요소를 꺼내므로, 목록 조회에서는 `if 번호 <= -1:`로 먼저 막아두어야 한다.

### Part 2. 카페 매출 데이터 점검과 순매출 집계 (`CAFE_DATA.csv`)

**행 수 · 판매 수량 · 영수증 수 구분**

| 확인 메서드 | 의미 | 왜 구분해야 하나 |
| --- | --- | --- |
| `len(df)` | 전체 행 개수 | 한 영수증에 메뉴가 여러 줄이면 주문 건수보다 많음 |
| `df["SLE_CO"].sum()` | 총 판매 수량 | 한 행에서 같은 메뉴를 여러 개 산 경우 반영 |
| `df["RCIPT_NO"].nunique()` | 고유 영수증 개수 | 중복 제거된 실제 결제 건수 확인 (`.unique()`는 목록 출력) |

**눈으로 보고 남길지 지울지 판단하기**

`df[df.duplicated(keep=False)]`로 첫 번째 행까지 모두 펼쳐 확인한 결과, 카페 데이터에서 중복처럼 보인 행은 같은 영수증에서 같은 상품을 여러 번 찍은 정상 기록이었다. 함부로 지우면 매출이 깎이므로 삭제하지 않고 유지했다. 0원 행 역시 수량 보존을 위해 남겼고, `SALES_CD`의 `"매출"`과 `"반품"`만 따로 분리해 `순매출 = 총매출 - 반품액`을 구했다.

### Part 3. 머신러닝 선형 회귀 입문 (`LinearRegression`)

**규칙 작성에서 데이터 학습으로**

과거에는 사람이 직접 계산 규칙을 적었지만, 데이터가 많아지면 컴퓨터가 과거의 문제(입력)와 정답(출력)을 보고 규칙을 찾게 한다. `scikit-learn`(`pip install scikit-learn`)의 `LinearRegression`은 가장 기본적인 수치 예측 모델이다.

```text
X (수량, 2차원 표) ─┐
                   ├─> fit -> predict
y (금액, 1차원 열) ─┘
```

- **입력 `X`**: `커피[["SLE_CO"]]`처럼 대괄호 두 개로 2차원 `DataFrame` 모양을 맞춘다.
- **정답 `y`**: `커피["PAYMENT_PRICE"]`처럼 1차원 `Series`로 넘긴다.
- **예측 입력**: `새문제 = pd.DataFrame({"SLE_CO": [3]})`처럼 학습 때와 같은 열 이름을 가진 표 형태로 넣어 `predict()`를 호출한다.

---

## 3. ⚠️ 안 될 때 바로 보는 실수 & 함정

### 🟠 실행 중단·동작 무반응

**Streamlit 앱을 켜자마자 `ValueError: invalid literal for int() with base 10: ''`가 난다** → `try / except`로 감싸거나 빈 문자열을 먼저 걸러낸다. (Streamlit은 처음 열리자마자 빈 `text_input` 값 `""`을 `int()`에 바로 넘겨 오류가 난다.)

```python
try:
    나이 = int(st.text_input("나이 입력:"))
    st.write("내년엔", 나이 + 1, "살")
except ValueError as e:
    print("개발자 확인용:", e)
    st.write("문자가 아니라 숫자를 입력해주세요!")
```

**`fit()`에 `커피["SLE_CO"]`를 넣었더니 2차원 배열이 아니라는 에러가 난다** → 대괄호를 두 번 써서 `커피[["SLE_CO"]]` 표 형태로 넘긴다. (특성 `X`는 여러 열이 들어갈 수 있어 2차원 구조를 요구한다.)

```python
판매수량 = 커피[["SLE_CO"]]
결제금액 = 커피["PAYMENT_PRICE"]
학생.fit(판매수량, 결제금액)
```

### 🟡 의도와 다른 결과·배치 어긋남

**친구 번호에 `-1`을 넣었는데 에러 대신 마지막 친구가 나온다** → `try`에 들어가기 전에 `if 번호 <= -1:`로 음수를 먼저 차단한다. (파이썬 리스트에서 음수 인덱스는 뒤에서부터 세는 정상 문법이다.)

```python
if 번호 <= -1:
    st.warning("그 친구 번호는 없어요!")
else:
    try:
        친구 = 친구목록[번호]
    except IndexError:
        st.warning("그 친구 번호는 없어요!")
    else:
        st.write("선택한 친구:", 친구)
```

**중복 행이 있다고 바로 `drop_duplicates()`를 했더니 매출 합계가 줄었다** → `df[df.duplicated(keep=False)]`로 실제 행을 확인한 뒤 업무 성격에 따라 삭제 여부를 정한다.

**`groupby` 결과를 `print()` 할 때 타입 때문에 보기 깨지거나 오류가 난다** → `.to_string()`을 붙여 문자열로 안전하게 출력한다.

```python
print(상품군.to_string())
```

---

## 4. 💻 핵심 실습 코드 정리

### 예외 종류별 처리와 `try / except / else` (`1. exceptEx.py`)

```python
import streamlit as st

# 1. 0으로 나누기 방어
st.subheader("주문 평균 금액")
총합 = st.number_input("총 매출:", value=1000000)
주문건수 = st.number_input("주문 건수:", value=10)

try:
    st.write("평균:", 총합 / 주문건수, "원")
except ZeroDivisionError as e:
    print(f"개발자 확인용: {type(e).__name__} 발생")
    st.error("오류가 발생했습니다. 주문 건수를 확인해주세요.")

# 2. 리스트 인덱스 범위 + 음수 방어
친구목록 = ["민수", "지영", "철수"]
st.write(친구목록)
번호 = st.number_input("몇 번째 친구인가요?", value=0)

if 번호 <= -1:
    st.warning("그 친구 번호는 없어요!")
else:
    try:
        친구 = 친구목록[번호]
    except IndexError:
        st.warning("그 친구 번호는 없어요!")
    else:
        st.write("선택한 친구:", 친구)  # 예외가 없을 때만 실행
```

### 카페 매출·반품 분리 집계와 `LinearRegression` 예측 (`2. cafeData.py`, `99.prac.py`)

```python
import pandas as pd
from sklearn.linear_model import LinearRegression

try:
    원본데이터 = pd.read_csv(r"C:\AX_fullstack\src\python\data\CAFE_DATA.csv")
except FileNotFoundError:
    print("파일을 읽을 수 없습니다.")
else:
    # 1. 중복 행 전체 펼쳐 확인 (삭제 전 반드시 내용 점검)
    중복행 = 원본데이터[원본데이터.duplicated(keep=False)]
    print(중복행[["RCIPT_NO", "SCLAS_CD", "SLE_CO", "PAYMENT_PRICE"]])

    # 2. 매출과 반품 분리해 순매출 계산
    매출 = 원본데이터[원본데이터["SALES_CD"] == "매출"].copy()
    반품 = 원본데이터[원본데이터["SALES_CD"] == "반품"].copy()

    총매출 = 매출["PAYMENT_PRICE"].sum()
    반품액 = 반품["PAYMENT_PRICE"].sum()
    print(f"총매출: {총매출:,.0f} / 반품액: {반품액:,.0f} / 순매출: {(총매출 - 반품액):,.0f}원")

    # 3. 상품군별 매출 내림차순 정렬
    상품군 = 매출.groupby("MLSFC_CD")["PAYMENT_PRICE"].sum().sort_values(ascending=False)
    print(상품군.to_string())

    # 4. 커피 판매수량으로 결제금액 예측 (선형 회귀)
    커피 = 매출[매출["MLSFC_CD"] == "커피"].copy()
    판매수량 = 커피[["SLE_CO"]]           # 2차원 표 형태
    결제금액 = 커피["PAYMENT_PRICE"]      # 1차원 정답 열

    학생 = LinearRegression()
    학생.fit(판매수량, 결제금액)          # 학습

    새문제 = pd.DataFrame({"SLE_CO": [3]})
    예측결과 = 학생.predict(새문제)       # 3잔 가격 예측
    print("커피 3잔 예측 금액:", 예측결과)
```

---

## 5. 🛠️ 언제 뭘 쓸까 & 한계

- **오류 발생 조건을 미리 간단히 검사할 수 있을 때** → `if` 조건문 (음수 인덱스처럼 에러 없이 잘못 동작하는 경우는 `try`로 잡히지 않는다)
- **타입 변환·나눗셈·외부 파일 읽기처럼 런타임 실패를 막아야 할 때** → `try / except` (구체적인 예외명을 적어야 다른 버그까지 덮어버리지 않는다)
- **중복 행이 발견됐을 때** → `duplicated(keep=False)`로 먼저 열어보기 (동일 영수증·복수 주문처럼 의미 있는 중복을 지우면 합계가 틀어진다)
- **수량과 금액처럼 비례 관계가 있는 숫자를 예측할 때** → `LinearRegression` (이번 실습은 학습과 예측이 같은 데이터 기반이라 일반화 성능 검증이 추가로 필요하다)

**🔎 스스로 이해 점검하기 (복습 체크 2문항)**

**Q1. `LinearRegression`의 `fit(X, y)`에서 입력 `X`를 `커피["SLE_CO"]` 대신 `커피[["SLE_CO"]]`로 써야 하는 이유는?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: 입력 `X`는 2차원 표(`DataFrame`) 형태여야 하기 때문이다.
- **해설**: 대괄호 하나는 1차원 `Series`를, 대괄호 두 개는 열이 1개 이상인 2차원 `DataFrame`을 반환한다.

</details>

**Q2. 카페 매출 데이터에서 `len(원본데이터)`와 `원본데이터["RCIPT_NO"].nunique()`가 서로 다른 이유는?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: `len()`은 상품별 줄(행) 수이고, `nunique()`는 고유한 영수증 장수이기 때문이다.
- **해설**: 한 영수증에 여러 메뉴가 기록되면 행 수는 영수증 수보다 많아진다.

</details>
