AI의 핵심 개념(규칙 기반·머신러닝·딥러닝·생성형 AI·LLM)과 프롬프트 원리를 익히고, Streamlit으로 퀴즈와 규칙 기반 챗봇 웹 앱을 만든 기록이다.

---

## 1. 📌 오늘 배운 핵심 3줄 요약

- AI는 규칙 기반에서 시작해 데이터로 패턴을 찾는 머신러닝·딥러닝, 새로운 결과를 만드는 생성형 AI와 LLM으로 이어진다.
- LLM은 다음 토큰을 확률로 고르므로 같은 질문에도 답이 달라질 수 있고, 컨텍스트 윈도우가 차면 오래된 지시부터 밀려난다.
- Streamlit은 파이썬 코드만으로 웹 화면을 만들며, 재실행돼도 값을 유지하려면 `st.session_state`에 저장해야 한다.

---

## 2. 💡 핵심 개념 정리

### Part 1. AI 계층과 핵심 개념

**AI 기술의 포함 관계**

인공지능(AI)은 사람의 판단·인식·생성 같은 일을 컴퓨터가 하도록 만드는 기술 전체다. 그 안에 데이터로 학습하는 머신러닝, 여러 층의 인공신경망을 쓰는 딥러닝, 새로운 결과물을 만드는 생성형 AI와 글을 다루는 LLM이 단계적으로 포함된다.

```text
+-----------------------------------+
| AI (인공지능 기술 전체)           |
|  +-----------------------------+  |
|  | 머신러닝 (데이터 패턴 학습) |  |
|  |  +-----------------------+  |  |
|  |  | 딥러닝 (다층 신경망)  |  |  |
|  |  |  +-----------------+  |  |  |
|  |  |  | 생성형 AI / LLM |  |  |  |
|  |  |  +-----------------+  |  |  |
|  |  +-----------------------+  |  |
|  +-----------------------------+  |
+-----------------------------------+
```

**AI 패러다임 비교**

| 구분 | 동작 방식 | 특징과 한계 | 대표 예시 |
| --- | --- | --- | --- |
| **규칙 기반 AI** | 사람이 정한 조건 그대로 분기 | 정확하고 예측 가능하지만 규칙 밖 표현은 못 알아들음 | ARS 전화, 키워드 자동응답 |
| **머신러닝** | 예시 데이터에서 패턴을 스스로 학습 | 사람이 모든 규칙을 짤 필요 없음 | 스팸 메일 필터, 유튜브 추천 |
| **딥러닝** | 여러 겹의 숨은 층으로 특징 추출 | 사진·소리·글 등 복잡한 데이터 처리 | 얼굴 인식 잠금, 음성 받아쓰기 |
| **생성형 AI** | 프롬프트를 받아 새 결과물 생성 | 분류를 넘어 글·그림·소리·코드 제작 | ChatGPT, Claude, Gemini |

**LLM (대형언어모델)**

생성형 AI 중에서 글을 다루는 핵심 두뇌다. 방대한 텍스트를 학습한 뒤 문맥을 보고 다음에 올 가장 자연스러운 단어 단위(토큰)를 확률로 예측해 문장을 이어 붙인다. 쉽게 말해 아주 큰 자동완성에 가깝다.

> LLM은 정답을 꺼내는 검색기가 아니라 확률로 다음 토큰을 고르기 때문에, 같은 질문을 해도 답변이 매번 조금씩 달라질 수 있다.

**프롬프트(Prompt)와 5가지 구성 요소**

프롬프트는 AI에게 입력하는 질문·지시·자료 전체, 즉 AI에게 주는 업무 지시서다. 막연하게 한 줄로 묻는 것보다 아래 요소를 구체적으로 줄수록 답변 품질이 올라간다.

| 요소 | 작성 예시 |
| --- | --- |
| **역할** | 너는 반찬가게 마케터야 |
| **상황** | 손님은 30-40대 맞벌이 부부 |
| **지시** | 인스타 홍보 문구를 써 줘 |
| **조건** | 3줄 이내, 이모지 2개 |
| **형식** | 표로 정리해 줘 |

**컨텍스트 윈도우(Context Window)**

AI가 한 번에 기억하고 참고할 수 있는 토큰의 최대 범위다. 지금 대화 내용, 첨부한 파일, AI의 답변이 모두 여기에 들어가며 작업 책상의 크기에 비유할 수 있다.

```text
[밀림] <-- [토큰 책상] <-- [새 입력]
(초기)     |조건|질문1|    (새 질문)
```

> 책상이 가득 차면 오래된 지시부터 밀려나 잊어버리므로, 긴 대화에서는 중요한 조건을 다시 알려줘야 한다.

**3사 LLM 모델 비교**

| 모델 | 강점 | 아쉬운 점 |
| --- | --- | --- |
| **GPT** | 기능이 다양하고 사용자·자료가 많음 | 모델 종류가 자주 바뀌어 헷갈림 |
| **Claude** | 긴 문서 정리, 자연스러운 글, 코드 작업 | 무료 사용량이 적은 편 |
| **Gemini** | 구글 서비스 연동, 사진·영상·음성 멀티모달 | 구글 서비스를 안 쓰면 장점이 줄어듦 |

### Part 2. Streamlit 기본 출력과 레이아웃

**Streamlit 실행**

파이썬 코드만으로 웹 애플리케이션을 쉽게 만드는 도구다. 터미널에서 `python -m streamlit run 파일명.py` 명령으로 내 컴퓨터에서 볼 수 있는 로컬 웹 서버를 띄운다.

**기본 출력과 미디어**

| 함수 | 역할 |
| --- | --- |
| `st.title()` / `st.header()` / `st.subheader()` | 대·중·소 제목 출력 |
| `st.write()` | 글자, 숫자, 표 등 만능 출력 |
| `st.markdown()` / `st.caption()` | 마크다운 서식 / 작은 설명 글씨 |
| `st.code()` / `st.divider()` | 코드 블록 / 가로 구분선 |
| `st.image()` | 이미지 파일 화면에 표시 |
| `st.success()` / `st.error()` / `st.info()` / `st.warning()` | 상태별 색상 알림 박스 |

**레이아웃과 데이터 표시**

`st.columns(3)`으로 화면을 여러 칸으로 나누어 `with 칸1:` 형태로 내용을 배치한다. 이외에 왼쪽 메뉴 영역인 `st.sidebar`, 탭 전환용 `st.tabs()`, 접고 펼치는 `st.expander()`가 있다. 표와 그래프는 스크롤 가능한 `st.dataframe()`, 고정 표 `st.table()`, 지표 카드 `st.metric()`, `st.line_chart()`, `st.bar_chart()`로 출력한다.

### Part 3. 사용자 입력과 상태 유지 (`st.session_state`)

**입력 위젯과 재실행 흐름**

`st.text_input()`(문자), `st.number_input()`(숫자), `st.slider()`(범위), `st.selectbox()`(드롭다운), `st.checkbox()`, `st.radio()`, `st.button()`으로 사용자 입력을 받는다. Streamlit은 위젯에 입력이 들어올 때마다 파이썬 스크립트를 위에서부터 다시 실행한다.

**`st.session_state`와 `@st.cache_data`**

스크립트가 다시 실행되면 일반 변수는 초기화된다. 버튼 클릭 횟수나 챗봇 대화 내역처럼 유지해야 할 값은 `st.session_state` 딕셔너리에 저장한다. 반대로 데이터를 불러오는 것처럼 시간이 오래 걸리는 함수는 `@st.cache_data` 데코레이터를 붙여 결과를 캐싱해 둔다.

**규칙 기반 챗봇 흐름**

`st.chat_input()`으로 채팅 입력창을 만들고, 입력이 들어오면 `st.session_state.messages`에 사용자 메시지와 답변을 순서대로 추가한다. 답변 함수는 입력 문자열의 공백을 없애고 소문자로 통일(`replace(" ", "").lower()`)한 뒤 `if / elif` 키워드 조건으로 분기한다.

---

## 3. ⚠️ 안 될 때 바로 보는 실수 & 함정

### 🟠 실행 중단·동작 무반응

**입력창을 여러 개 넣었더니 중복 에러가 난다** → 질문마다 `st.text_input` 안내 문구를 다르게 주거나 `key`를 구분한다. (Streamlit은 라벨과 키가 같은 위젯을 구분하지 못한다.)

```python
정답1 = st.text_input("1번 정답 입력")
정답2 = st.text_input("2번 정답 입력")
```

**`streamlit run` 명령이 실행되지 않는다** → 앞에 `python -m`을 붙여 실행한다. (가상환경이나 경로 설정에 따라 `streamlit` 명령어가 직접 등록되지 않았을 수 있다.)

```bash
python -m streamlit run app.py
```

### 🟡 의도와 다른 결과·배치 어긋남

**아무것도 안 쳤는데 시작하자마자 "다시 도전하세요!"가 뜬다** → 빈 문자열 여부를 먼저 확인한다. (초기 상태의 `text_input` 값은 `""`이므로 바로 `else` 분기로 넘어간다.)

```python
if 정답 != "":
    if 정답 == "딥러닝":
        st.success("정답입니다!")
    else:
        st.error("다시 도전하세요!")
```

**버튼을 누르거나 채팅을 치면 이전 기록이 사라진다** → 일반 변수 대신 `st.session_state`에 초기화 후 저장한다. (입력 이벤트마다 스크립트 전체가 재실행된다.)

```python
if "count" not in st.session_state:
    st.session_state.count = 0
if st.button("+1"):
    st.session_state.count += 1
```

**챗봇에 띄어쓰기나 대문자를 섞어 치면 못 알아듣는다** → 비교 전에 공백 제거와 소문자 변환을 적용한다. (규칙 기반 매칭은 글자가 완전히 포함돼야 동작한다.)

```python
text = text.replace(" ", "").lower()
```

### ⚪ 작업 습관·환경

**코드를 수정했는데 브라우저 화면이 그대로다** → 에디터에서 저장(`Ctrl + S`)한 뒤 브라우저를 새로고침(`F5`)한다.

---

## 4. 💻 핵심 실습 코드 정리

### AI 개념 정리 페이지 (`app.py`)

```python
import streamlit as st

st.title("AI 리터러시 수업!")
st.header("AI란?")
st.write("컴퓨터가 사람의 지능적인 작업을 수행하도록 만드는 기술!")
st.image("1_ai.png")  # 같은 폴더의 이미지 표시

st.header("컨텍스트 윈도우(Context Window)")
st.write("AI가 **한 번에 기억하고 볼 수 있는 최대 토큰 범위**이다.")
st.image("8_context.png")
```

### 빈 입력을 걸러내는 단어 퀴즈 (`app2.py`, `prac3.py`)

```python
import streamlit as st

st.title("단어 퀴즈")
st.subheader("일본의 수도는?")
답변1 = st.text_input("정답을 입력하세요")

# 빈 값일 때는 정답/오답 메시지를 띄우지 않음
if 답변1 != "":
    if 답변1 == "도쿄" or 답변1 == "동경":
        st.success("정답입니다!")
    else:
        st.error("오답입니다!")
```

### 3단 컬럼 비교 화면 (`app3.py`, `prac4.py`)

```python
import streamlit as st

st.title("LLM들은 확률로 고른다")
칸1, 칸2, 칸3 = st.columns(3)  # 화면을 3등분

with 칸1:
    st.subheader("GPT")
    st.write("장점: 기능이 다양하고 자료가 많다")
    st.write("단점: 모델 종류가 자주 바뀐다")

with 칸2:
    st.subheader("Claude")
    st.write("장점: 긴 문서 정리와 코드 작업")
    st.write("단점: 무료 사용량이 적은 편")

with 칸3:
    st.subheader("Gemini")
    st.write("장점: 구글 서비스 연동, 멀티모달")
    st.write("단점: 구글 생태계 밖에서는 장점이 줄어듦")
```

### 세션 상태를 유지하는 규칙 기반 챗봇 (`chatbot.py`)

```python
import streamlit as st

st.set_page_config(page_title="나의 첫 챗봇", page_icon="🤖")
st.title("🤖 나의 첫 챗봇")

# 대화 기록 저장소 초기화 (최초 1회만 생성)
if "messages" not in st.session_state:
    st.session_state.messages = [
        {"role": "assistant", "content": "안녕하세요! 무엇이든 물어보세요. (예: 안녕, 이름, LLM, 토큰)"}
    ]

def make_answer(text):
    text = text.replace(" ", "").lower()  # 띄어쓰기·대소문자 차이 흡수
    if "안녕" in text:
        return "안녕하세요! 반가워요 😊"
    elif "이름" in text:
        return "저는 직접 만든 첫 챗봇이에요!"
    elif "llm" in text:
        return "LLM은 글을 다루는 AI의 핵심 두뇌예요."
    elif "토큰" in text:
        return "토큰은 AI가 글을 읽는 최소 단위예요."
    else:
        return "아직 배우는 중이라 잘 모르겠어요 ㅠ"

# 기존 대화 목록 화면에 그리기
for msg in st.session_state.messages:
    with st.chat_message(msg["role"]):
        st.write(msg["content"])

# 채팅 입력이 있을 때만 실행
if prompt := st.chat_input("메시지를 입력하세요"):
    st.session_state.messages.append({"role": "user", "content": prompt})
    with st.chat_message("user"):
        st.write(prompt)

    answer = make_answer(prompt)
    st.session_state.messages.append({"role": "assistant", "content": answer})
    with st.chat_message("assistant"):
        st.write(answer)
```

---

## 5. 🛠️ 언제 뭘 쓸까 & 한계

- **정해진 키워드·절차에 정확히 답해야 할 때** → 규칙 기반 AI (예측 가능하지만 규칙 밖 표현은 처리 못 한다)
- **글·코드·이미지 등 새 결과물을 만들 때** → 생성형 AI / LLM (확률 예측이라 사실 검증이 필요하다)
- **AI에게 복잡한 업무를 맡길 때** → 역할·상황·지시·조건·형식을 채운 프롬프트 (대화가 길어지면 처음 조건이 컨텍스트 윈도우에서 밀려난다)
- **버튼·채팅처럼 재실행 간 값을 유지할 때** → `st.session_state` (브라우저 새로고침 시 세션이 초기화된다)
- **CSV 읽기 등 느린 작업을 반복하지 않으려 할 때** → `@st.cache_data` (원본 파일이 바뀌어도 캐시가 갱신되기 전엔 이전 값을 쓴다)

**🔎 스스로 이해 점검하기 (복습 체크 2문항)**

**Q1. 긴 대화 중에 AI가 맨 처음 알려준 조건을 자꾸 까먹는 이유는 무엇인가?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: 컨텍스트 윈도우가 가득 차서 오래된 입력부터 밀려났기 때문이다.
- **해설**: AI가 한 번에 참고할 수 있는 최대 토큰 범위가 제한되어 있어 중요한 조건은 다시 알려줘야 한다.

</details>

**Q2. Streamlit 챗봇에서 대화 목록을 일반 리스트가 아니라 `st.session_state`에 담는 이유는?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: 입력할 때마다 스크립트가 처음부터 다시 실행되기 때문이다.
- **해설**: 일반 변수는 재실행 시 초기화되지만 `st.session_state`는 세션 동안 값을 유지한다.

</details>
