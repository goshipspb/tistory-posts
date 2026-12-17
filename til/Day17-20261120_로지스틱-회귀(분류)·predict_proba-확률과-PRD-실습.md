숫자가 아닌 종류(문자)를 예측하는 분류 문제에서 `LogisticRegression`의 `predict`, `predict_proba`, `classes_`를 익히고, PRD 설계부터 Streamlit 미니 앱까지 구현한 기록이다.

---

## 1. 📌 오늘 배운 핵심 3줄 요약

- 정답이 숫자가 아니라 종류(정상/스팸, 유지/해지 등)일 때는 `LinearRegression` 대신 분류 모델 `LogisticRegression`을 쓴다.
- `predict()`는 가장 확률이 높은 글자(기준 50%)를 반환하고, `predict_proba()`는 각 종류의 확률(0-1)을 돌려준다.
- `predict_proba()` 결과에서 원하는 항목의 확률을 꺼내려면 `list(모델.classes_).index("항목명")`으로 칸 번호를 찾아야 한다.

---

## 2. 💡 핵심 개념 정리

### Part 1. 회귀 vs 분류와 로지스틱 회귀

**선형회귀와 로지스틱 회귀의 차이**

"택시를 탈까?", "스팸 메일일까?"처럼 정답이 범주(종류)인 문제는 분류다. 선형회귀로 0과 1을 억지로 학습시키면 직선 위에서 계산하므로 0 아래나 1을 넘는 값이 나올 수 있지만, 로지스틱 회귀는 과거 기록을 보고 0%~100% 사이 확률 규칙을 찾는다.

| 구분 | 선형회귀 (`LinearRegression`) | 로지스틱 회귀 (`LogisticRegression`) |
| --- | --- | --- |
| 정답 형태 | 연속된 숫자 (판매량, 점수) | 종류·글자 (`"정상"`, `"스팸"`) |
| 예측 방식 | 직선 위의 숫자 계산 | 종류별 확률(0-1) 계산 |
| 대표 활용 | 가격·수량·대기시간 예측 | 스팸 판별, 해지 여부, 행동 예측 |

**분류 모델 실행 순서 6단계**

```text
1. 과거 기록 준비 (힌트 X, 글자 정답 y)
        │
        ▼
2. 모델 생성: LogisticRegression()
        │
        ▼
3. 학습: 모델.fit(X, y)
        │
        ▼
4. 결과 예측: 모델.predict(새값)
5. 확률 확인: 모델.predict_proba(새값)
        │
        ▼
6. Streamlit 화면에 확률·구간별 안내 출력
```

---

### Part 2. `predict_proba`와 `classes_`로 확률 꺼내기

**`predict()` vs `predict_proba()`**

`predict([[값]])`은 확률이 더 높은 쪽(기본 기준 50%)의 정답 문자열을 `["스팸"]` 같은 리스트로 돌려준다. 반면 `predict_proba([[값]])`은 모든 정답 후보에 대한 확률을 `[[0.12, 0.88]]`처럼 2차원 배열로 반환한다.

**`모델.classes_`로 칸 번호 찾기**

`predict_proba()`가 돌려준 숫자만 봐서는 앞 칸이 `"정상"`인지 `"스팸"`인지 알 수 없다. `모델.classes_`에는 분류 값들의 순서가 저장되어 있으므로, `index()`로 원하는 글자의 위치(칸 번호)를 찾는다.

```text
모델.classes_  ──▶  ['스팸', '정상']   (알파벳/가나다순 정렬)
                         0      1
                         │
list(모델.classes_).index("스팸")  ──▶  0번 칸
확률[0][0]                          ──▶  스팸 확률 (0-1)
```

> `확률[0][칸번호]` 값은 `0`부터 `1` 사이의 실수다. 화면에 `%`로 보여줄 때는 `100`을 곱하고, 조건문에서는 `>= 0.7`, `>= 0.3`처럼 비교한다.

---

### Part 3. PRD 작성과 Pandas 속성 확인

**미니 프로젝트 PRD 4문항**

코드를 짜기 전 PRD(Product Requirements Document)로 만들 대상과 흐름을 4줄로 먼저 못 박고 시작했다.

| 항목 | 좀비 게임 예제 정의 |
| --- | --- |
| 1. 어떤 서비스인가요? (MVP) | 내 체력(HP)을 입력하면 싸울지/도망갈지를 글자와 확률로 안내 |
| 2. 누가 사용하나요? | 좀비 게임에서 캐릭터 행동을 예측해 보고 싶은 사람 |
| 3. 어떻게 사용하나요? | 체력(0-100) 입력 → 버튼 클릭 → 확률·예상 행동 확인 |
| 4. 어떤 데이터로 학습하나요? | 과거 플레이어의 체력과 실제 선택 기록 |

**Pandas 속성: `df.columns`와 `df.shape`**

`DataFrame`에서 열 이름 목록(`df.columns`)과 행·열 크기(`df.shape`)는 함수(메서드)가 아니라 값 자체를 들고 있는 속성이므로 끝에 괄호 `()`를 붙이지 않는다.

---

## 3. ⚠️ 안 될 때 바로 보는 실수 & 함정

### 🟠 실행 중단·동작 무반응

**`df.columns()`나 `df.shape()`처럼 괄호를 붙여 `TypeError`가 난다** → 괄호 없이 `df.columns`, `df.shape`로 쓴다. (`Index`/`tuple` 객체는 호출할 수 있는 함수가 아니다.)

### 🟡 의도와 다른 결과

**`predict_proba`의 `0`번 칸을 무조건 원하는 정답 확률로 쓴다** → `list(모델.classes_).index("원하는값")`으로 인덱스를 구한다. (`classes_`는 데이터 등장 순서가 아니라 정렬된 순서로 저장된다.)

```python
추가칸 = list(모델.classes_).index("추가")
추가확률 = float(확률[0][추가칸])
```

**모델 예측 확률 대신 입력값(`입력할인율`)으로 3단계 안내를 분기한다** → `predict_proba()`로 얻은 `추가확률`을 기준으로 분기한다. (할인율을 직접 `if`로 나누면 학습된 모델의 예측 확률을 화면에 반영하지 못한다.)

```python
# 학습 때 DataFrame 열 이름을 썼다면 예측 입력도 같은 열 이름으로 맞춘다
입력 = pd.DataFrame({"discount_rate": [입력할인율]})
확률 = 모델.predict_proba(입력)
추가칸 = list(모델.classes_).index("추가")
추가확률 = float(확률[0][추가칸])

if 추가확률 >= 0.7:
    st.success("이 가격이면 다들 바로 담았어요! 😎")
elif 추가확률 >= 0.3:
    st.warning("고민되는 가격이에요. 판매자한테 네고 한번 해볼까요? 🤔")
else:
    st.error("다른 이용자들은 다른 상품을 더 찾아봤어요 🏃")
```

**`DataFrame`으로 학습한 모델에 2차원 리스트(`[[값]]`)를 넣어 열 이름 경고가 뜬다** → `pd.DataFrame({"열이름": [값]})`처럼 학습 때와 동일한 열 이름 구조로 전달한다.

---

## 4. 💻 핵심 실습 코드 정리

### 스팸 메일·구독 해지 여부 분류 (`LogisticRegressionEx.py`)

```python
import streamlit as st
from sklearn.linear_model import LogisticRegression

# 1) 스팸 메일 판별: 링크 개수 -> 정상 / 스팸
링크 = [[0], [1], [2], [6], [7], [8]]
스팸 = ["정상", "정상", "정상", "스팸", "스팸", "스팸"]

모델 = LogisticRegression()
모델.fit(링크, 스팸)

st.title("스팸일까요?(로지스틱)")
입력링크 = st.number_input("링크 개수: ", value=0, min_value=0)

if st.button("스팸일까?"):
    결과 = 모델.predict([[입력링크]])
    확률 = 모델.predict_proba([[입력링크]])
    스팸칸 = list(모델.classes_).index("스팸")  # "스팸" 확률이 들어있는 칸 번호

    st.write("확률입니다.", 확률)
    st.write("스팸칸은 이것입니다.", 스팸칸)
    st.write(list(모델.classes_))

    if 결과[0] == "스팸":
        st.write("스팸 메일 갔어요!")
    else:
        st.write("정상 메일 갔어요!")

# 2) 구독 해지 예측: 미접속 일수 -> 유지 / 해지
안한날 = [[1], [2], [3], [8], [9], [10]]
해지 = ["유지", "유지", "유지", "해지", "해지", "해지"]

model = LogisticRegression()
model.fit(안한날, 해지)

st.title("사용자 구독해지 여부 예측(로지스틱)")
미접속횟수 = st.number_input("사용자가 접속 하지 않은 일수:", value=0, min_value=0)

if st.button("해지할까?"):
    결과 = model.predict([[미접속횟수]])
    확률 = model.predict_proba([[미접속횟수]])
    해지인덱스 = list(model.classes_).index("해지")

    st.write("해지 여부", 결과)
    st.write("해지할 확률", 확률)
    st.write("해지인덱스는 ?", 해지인덱스)

    if 결과[0] == "유지":
        st.info("서비스를 유지할것으로 예측됩니다.")
    else:
        st.error("서비스를 해지할것으로 예측됩니다.")
```

### 좀비 게임: 확률 3단계 분기 (`zombie_game.py`)

```python
import streamlit as st
from sklearn.linear_model import LogisticRegression

체력 = [[10], [20], [30], [70], [80], [90]]
행동 = ["도망", "도망", "도망", "싸운다", "싸운다", "싸운다"]

st.title("🧟 좀비 게임, 싸울까 도망갈까?")
입력체력 = st.number_input("내 체력(HP)", min_value=0, max_value=100, value=50)

모델 = LogisticRegression()
모델.fit(체력, 행동)

if st.button("예측하기"):
    결과 = 모델.predict([[입력체력]])
    확률 = 모델.predict_proba([[입력체력]])
    싸움칸 = list(모델.classes_).index("싸운다")
    싸움확률 = float(확률[0][싸움칸])  # 0~1 사이 값

    if 결과[0] == "싸운다":
        st.write("⚔️ 좀비와 싸울 것 같아요!")
    else:
        st.write("🏃 도망갈 것 같아요!")

    st.write("싸울 확률:", round(싸움확률 * 100), "%")

    # 30% 미만 / 30% 이상 / 70% 이상 3단계 안내
    if 싸움확률 >= 0.7:
        st.success("⚔️⚔️⚔️돌격!! 싸우자!!⚔️⚔️⚔️")
    elif 싸움확률 >= 0.3:
        st.warning("포션을 먹을까?🍷🍷🍷")
    else:
        st.error("🏃🏃🏃튀어엇!!🏃🏃🏃")
```

### CSV 기반 당근마켓 관심상품 추가 예측 (`당근마켓관심상품추가여부(클로드추가).py`)

```python
import pandas as pd
import streamlit as st
from sklearn.linear_model import LogisticRegression

df = pd.read_csv("daangn_wishlist.csv", encoding="utf-8-sig")
할인율 = df[["discount_rate"]]  # 2차원 표 모양
관심상품여부 = df["wishlist"]    # 1차원 정답

모델 = LogisticRegression()
모델.fit(할인율, 관심상품여부)

st.title("🥕관심상품에 추가할까 말까🥕")
st.space("small")

상품정가 = st.number_input("상품 정가를 입력하세요.", value=5000, min_value=1000, step=500)
당근가격 = st.number_input("현재 가격을 입력하세요.", value=1000, min_value=1000, step=500)
입력할인율 = (상품정가 - 당근가격) / 상품정가 * 100
st.write(f"할인율은 {입력할인율:.0f}%입니다.")

if st.button("🥕클릭🥕"):
    입력 = pd.DataFrame({"discount_rate": [입력할인율]})  # 학습 때와 동일한 DataFrame 형태
    확률 = 모델.predict_proba(입력)
    추가칸 = list(모델.classes_).index("추가")
    추가확률 = float(확률[0][추가칸])

    st.write(f"관심상품 추가 확률: {추가확률 * 100:.0f}%")

    if 추가확률 >= 0.7:
        st.success("이 가격이면 다들 바로 담았어요! 😎")
    elif 추가확률 >= 0.3:
        st.warning("고민되는 가격이에요. 판매자한테 네고 한번 해볼까요? 🤔")
    else:
        st.error("다른 이용자들은 다른 상품을 더 찾아봤어요 🏃")
```

---

## 5. 🛠️ 언제 뭘 쓸까 & 한계

- **정답이 가격·점수 같은 숫자일 때** → `LinearRegression` (직선 예측이라 0-1 범위를 벗어날 수 있어 분류에는 부적합하다)
- **정답이 종류(이진·다중 범주)일 때** → `LogisticRegression` (결과를 글자 또는 확률로 받을 수 있다)
- **단순 합격/불합격 판정만 필요할 때** → `predict()` (50% 기준 한쪽만 알려주므로 애매한 경계 구간을 세분화할 수 없다)
- **신뢰도에 따라 UI 안내를 다르게 줄 때** → `predict_proba()` + `classes_` (30%, 70% 같은 임계값으로 3단계 피드백을 줄 수 있다)

**🔎 스스로 이해 점검하기 (복습 체크 2문항)**

**Q1. `predict_proba()` 결과에서 `"추가"` 클래스의 확률을 꺼낼 때 `확률[0][1]` 대신 `list(모델.classes_).index("추가")`를 쓰는 이유는?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: `모델.classes_`의 정렬 순서에 따라 `"추가"`와 `"추가안함"`의 인덱스 위치가 바뀔 수 있기 때문이다.
- **해설**: `classes_`에서 직접 위치를 조회해야 항상 정확한 클래스의 확률을 꺼낼 수 있다.

</details>

**Q2. `df.columns`와 `df.shape` 뒤에 `()`를 붙이지 않는 이유는 무엇인가?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: 함수(메서드)가 아니라 DataFrame의 열 이름과 크기 정보를 담고 있는 속성이기 때문이다.
- **해설**: 속성에 괄호를 붙이면 호출할 수 없는 객체를 함수처럼 호출해 `TypeError`가 난다.

</details>
