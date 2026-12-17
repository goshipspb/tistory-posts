SQLite 테이블 설계 3대 질문으로 `msg`·`members`·`coupons` 제약조건을 세우고, `my.py` 모듈화와 로그인(`fetchone`)·세션·멀티페이지 이동까지 구현한 기록이다.

---

## 1. 📌 오늘 배운 핵심 3줄 요약

- 컬럼을 설계할 때는 **"한 행을 가리키나(`PK`) / 비면 안 되나(`NOT NULL`) / 겹치면 안 되나(`UNIQUE`)"** 세 가지 질문으로 제약조건을 정한다.
- 조회가 여러 줄이면 `fetchall()`, 로그인처럼 단건 조회면 `fetchone()`을 쓰고, DB는 **`FROM → WHERE → SELECT`** 순서로 실행된다.
- 공통 `import`는 `my.py` 모듈로 분리하고, 로그인 결과는 `st.session_state`에 담아 `st.page_link()`로 다른 페이지와 공유한다.

---

## 2. 💡 핵심 개념 정리

### Part 1. 컬럼 설계 3대 질문과 제약조건

테이블을 만들 때는 먼저 **"한 줄(Row)이 무엇 1건인지"**(예: 메시지 1건, 회원 1명, 선물 1건) 정한 뒤 각 컬럼에 세 질문을 던진다.

| 질문 | 제약조건 | 적용 기준과 이유 |
| --- | --- | --- |
| 한 행을 정확히 가리키나? | `INTEGER PRIMARY KEY AUTOINCREMENT` | 전화번호·아이디는 바뀔 수 있으므로 불변 숫자로 고유 번호 부여 |
| 값이 비어 있으면 안 되나? | `NOT NULL` | 필수 입력 항목 지정 (단, 중복 입력 자체는 막지 않음) |
| 다른 행과 겹치면 안 되나? | `UNIQUE` | 중복 데이터·계정 도용 및 학습 데이터 쏠림 방지 |

**비즈니스 규칙에 따른 `UNIQUE` 구분 (`members` vs `coupons`)**

- **`members` 테이블**: `이름`은 동명이인이 있으므로 `NOT NULL`만 걸고, `아이디`와 `전화번호`에는 `NOT NULL UNIQUE`를 건다.
- **`coupons` 테이블**: `보내는아이디`나 `받는아이디`에 `UNIQUE`를 걸면 평생 한 번만 선물할 수 있게 된다. 유일해야 하는 `쿠폰번호`에만 `NOT NULL UNIQUE`를 걸고, 선택 사항인 `카드메세지`는 제약을 빼서 빈 값(`NULL`)을 허용한다.

**`TEXT` vs `VARCHAR(글자수)`**

`TEXT`는 채팅 내용이나 게시글처럼 길이를 예측할 수 없는 긴 글에 쓰고, `VARCHAR(글자수)`는 아이디·비밀번호·이메일처럼 최대 길이를 제한해야 하는 문자열에 쓴다. 글자 수 제한 여부와 필수 여부(`NOT NULL`)는 별개다.

---

### Part 2. SQL 실행 순서와 `fetchone()` vs `fetchall()`

**SQL 조회 실행 순서**

코드에는 `SELECT → FROM → WHERE` 순서로 적지만, DB 엔진은 테이블을 먼저 고른 뒤 조건으로 거르고 마지막에 필요한 컬럼을 꺼낸다.

```text
1. FROM msg          (테이블 선택)
       │
       ▼
2. WHERE 채팅방 = ?  (조건 필터링)
       │
       ▼
3. SELECT 보낸사람, 내용, 보낸시간
```

**`fetchone()`과 `fetchall()`, 그리고 튜플(Tuple)**

| 메서드 | 반환 결과 | 주 용도 |
| --- | --- | --- |
| `fetchall()` | 조건에 맞는 모든 행의 리스트 `[(...), (...)]` | 채팅방 대화 내역 순회 출력 |
| `fetchone()` | 첫 번째 행 튜플 `(...)` 또는 `None` | 로그인 조회, 아이디 중복 확인 |

`fetchone()`이 돌려주는 한 행은 소괄호로 묶인 **튜플** `(1, 'qwer', '1234', '이름', '010-...')`이다. 리스트처럼 인덱스로 값을 꺼낼 수 있지만 한 번 만들어진 튜플 요소는 수정·삭제할 수 없다.

---

### Part 3. Streamlit 전처리·모듈화(`my.py`)·페이지 연결

**초기 실행 `NoneType`과 공백 방어**

Streamlit은 위에서 아래로 코드를 반복 실행하므로, 처음 화면이 열릴 때 `st.chat_input()`은 문자열이 아니라 `None`을 반환한다. 바로 `.strip()`을 호출하면 에러가 나므로 `if 메시지 and 메시지.strip():`처럼 값이 있는지 먼저 확인해야 한다.

**`my.py` 모듈화와 탭(`st.tabs`)**

파일이 늘어날수록 반복되는 `import streamlit as st`, `import sqlite3 as db`를 `my.py`에 모아 두고 `import my`로 불러와 `my.st`, `my.db`처럼 쓴다. 화면을 탭으로 나눌 때는 `로그인탭, 가입탭 = st.tabs(['로그인', '회원가입'])`과 `with` 블록을 쓰며, 아직 비워 둘 탭은 `pass`로 문법을 유지한다.

**`st.session_state`와 `st.page_link()`**

Streamlit은 버튼 클릭이나 입력마다 코드가 새로 실행되므로, 로그인한 회원 정보를 유지하려면 `st.session_state["로그인한유저"] = 회원`처럼 세션 상태에 담아 두어야 한다. 이후 `st.page_link("pages/A-database.py", label="채팅방 이동")`으로 `pages` 폴더 안의 채팅 페이지로 이동한다.

> 데이터 무결성을 DB 제약조건으로 막더라도, 사용자 화면에는 DB 에러 대신 `st.warning`이나 안내 문구로 친절하게 알려 주어야 한다.

---

## 3. ⚠️ 안 될 때 바로 보는 실수 & 함정

### 🟠 실행 중단·동작 무반응

**`INTEGER AUTOINCREMENT PRIMARY KEY` 순서로 써서 문법 에러가 난다** → `INTEGER PRIMARY KEY AUTOINCREMENT` 순서로 쓴다. (SQLite3는 `PRIMARY KEY`가 먼저 와야 한다.)

**`st.chat_input().strip()`을 바로 호출해 `AttributeError`가 난다** → `if 메시지 and 메시지.strip():`으로 `None` 여부를 먼저 검사한다.

**`st.page_link("pages/A-database.py")`에서 `StreamlitPageNotFoundError`가 난다** → 파일 경로 오타와 실행 위치를 확인한 뒤 실행 중인 Streamlit 터미널을 모두 끄고 다시 실행한다.

### 🟡 의도와 다른 결과

**SQL 조건절에 `WHERE 채팅방 == '우리반'`처럼 `==`를 쓴다** → SQL에서는 등호 하나(`=`)를 쓴다. (`==`는 파이썬 비교 연산자다.)

**`insert`와 `commit()` 없이 저장했다고 생각한다** → 쓰기 작업 뒤에는 반드시 `db저장소.commit()`을 호출한다.

**SQL 문자열에 f-string(`'{아이디}'`)으로 입력값을 바로 넣는다** → `?` 플레이스홀더 바인딩을 사용한다. (입력값에 따옴표가 들어가면 문법 오류나 SQL 인젝션 위험이 생긴다.)

```python
마우스.execute(
    "select * from members where 아이디 = ? and 비밀번호 = ?",
    (아이디, 비밀번호)
)
```

---

## 4. 💻 핵심 실습 코드 정리

### 공통 모듈 (`my.py`)

```python
import streamlit as st
import sqlite3 as db
```

### 회원가입 테이블 및 입력 처리 (`B-kakaojoin.py`)

```python
import sqlite3 as db
import streamlit as st

db저장소 = db.connect("kakao.db")
마우스 = db저장소.cursor()

# members 테이블: 아이디와 전화번호만 NOT NULL + UNIQUE
마우스.execute("""
    create table if not exists members (
        회원번호 integer primary key autoincrement,
        아이디 text not null unique,
        비밀번호 text not null,
        이름 text not null,
        전화번호 text not null unique
    )
""")

st.title("카카오 회원가입")
아이디 = st.text_input("아이디").strip()
비밀번호 = st.text_input("비밀번호", type="password").strip()
이름 = st.text_input("이름").strip()
전화번호 = st.text_input("전화번호 (예: 010-1234-5678)").strip()

if st.button("가입하기"):
    if 아이디 and 비밀번호 and 이름 and 전화번호:
        마우스.execute(
            "insert into members (아이디, 비밀번호, 이름, 전화번호) values (?, ?, ?, ?)",
            (아이디, 비밀번호, 이름, 전화번호)
        )
        db저장소.commit()
        st.success("가입 완료!")
    else:
        st.warning("모든 항목을 입력하세요.")
```

### 로그인 탭, 세션 저장 및 페이지 이동 (`C-kakaocoupon.py`)

```python
import my

db저장소 = my.db.connect("kakao.db")
마우스 = db저장소.cursor()

my.st.subheader("로그인 실습")
로그인탭, 가입탭 = my.st.tabs(["로그인", "회원가입"])

with 로그인탭:
    아이디 = my.st.text_input("아이디", key="로그인_아이디").strip()
    비밀번호 = my.st.text_input("비밀번호", type="password", key="로그인_비번").strip()

    마우스.execute(
        "select * from members where 아이디 = ? and 비밀번호 = ?",
        (아이디, 비밀번호)
    )
    회원 = 마우스.fetchone()  # 일치하는 회원 1건(튜플) 또는 None

    if 회원 is None:
        my.st.warning("모두 입력해주세요!")
    else:
        my.st.write("찾은 아이디:", 회원)
        my.st.session_state["로그인한유저"] = 회원
        my.st.page_link("pages/A-database.py", label="채팅방 이동")

with 가입탭:
    pass
```

### 채팅방 선택 및 메시지 저장/조회 (`pages/A-database.py`)

```python
import sqlite3 as db
import streamlit as st

db저장소 = db.connect("kakao.db")
마우스 = db저장소.cursor()

마우스.execute("""
    create table if not exists msg (
        메시지번호 integer primary key autoincrement,
        채팅방 text,
        보낸사람 text,
        내용 text,
        보낸시간 text
    )
""")

st.title("카카오 채팅방")
채팅방이름 = st.selectbox("방 고르기", ["우리반 단톡방", "점심 메뉴방"])
나 = st.selectbox("누구의 화면인가요?", ["민지", "준호"])
메시지 = st.chat_input("메시지를 입력하세요")

if 메시지 and 메시지.strip():
    마우스.execute(
        "insert into msg (채팅방, 보낸사람, 내용, 보낸시간) values (?, ?, ?, ?)",
        (채팅방이름, 나, 메시지.strip(), "2026-11-24 10:18")
    )
    db저장소.commit()

# 선택한 채팅방의 대화만 DB에서 필터링해 조회
마우스.execute(
    "select 보낸사람, 내용, 보낸시간 from msg where 채팅방 = ?",
    (채팅방이름,)
)

for 보낸사람, 내용, 시간 in 마우스.fetchall():
    아바타 = "🙋" if 보낸사람 == 나 else "👤"
    with st.chat_message(보낸사람, avatar=아바타):
        st.write(f"**{보낸사람}** {시간}")
        st.write(내용)
```

---

## 5. 🛠️ 언제 뭘 쓸까 & 한계

- **고유 식별 번호가 필요할 때** → `INTEGER PRIMARY KEY AUTOINCREMENT` (아이디·전화번호처럼 바뀔 수 있는 값은 기본키로 쓰지 않는다)
- **조회 결과가 최대 1건일 때** → `fetchone()` (여러 행을 돌려면 `fetchall()`을 써야 한다)
- **길이를 예측할 수 없는 본문 vs 제한된 짧은 값** → `TEXT` vs `VARCHAR(글자수)` (SQLite 내부에서는 유연하게 처리되지만 다른 DBMS로 넘어갈 때 구분이 중요하다)
- **같은 `import`·도구가 여러 `.py` 파일에 반복될 때** → `my.py` 모듈 분리 (단, 중복 입력·제약조건 위반 시 앱이 멈추지 않도록 `try/except` 예외 처리를 함께 붙이는 것이 안전하다)

**🔎 스스로 이해 점검하기 (복습 체크 2문항)**

**Q1. `coupons` 테이블에서 `보내는아이디`에 `UNIQUE`를 걸면 안 되고 `쿠폰번호`에만 걸어야 하는 이유는 무엇인가?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: `보내는아이디`에 `UNIQUE`를 걸면 한 사람이 평생 쿠폰을 1번밖에 보낼 수 없게 되지만, `쿠폰번호`는 교환권마다 절대 겹치면 안 되는 값이기 때문이다.
- **해설**: 한 사람이 여러 번 수행할 수 있는 행위 컬럼에는 `NOT NULL`만 지정하고 `UNIQUE`는 제외한다.

</details>

**Q2. SQLite에서 `메시지번호 INTEGER AUTOINCREMENT PRIMARY KEY`라고 쓰면 에러가 나는 이유는?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: SQLite 문법에서는 반드시 `PRIMARY KEY`를 먼저 쓰고 그 뒤에 `AUTOINCREMENT`를 붙여야 하기 때문이다.
- **해설**: `INTEGER PRIMARY KEY AUTOINCREMENT` 순서를 지켜야 정상적으로 테이블이 생성된다.

</details>
