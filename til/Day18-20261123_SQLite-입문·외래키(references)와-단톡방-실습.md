파이썬 내장 데이터베이스 SQLite로 영구 저장소를 만들고, 테이블 설계(데이터 모델링) 기준과 제약조건, Streamlit 연동 단톡방까지 구현한 기록이다.

---

## 1. 📌 오늘 배운 핵심 3줄 요약

- 리스트는 프로그램이 끝나면 사라지지만, **SQLite**(`sqlite3`)는 `.db` 파일에 데이터를 영구 저장한다.
- 테이블 설계가 막힐 때는 "한 줄에 무엇을 기록할까?"를 먼저 정하고, 반복되는 정보는 테이블로 나눈다.
- `not null`, `unique`, `check`, `references` 같은 **규칙(제약조건)은 DB에 직접 걸어** 잘못된 데이터 저장을 막는다.

---

## 2. 💡 핵심 개념 정리

### Part 1. SQLite 연결과 기본 SQL 흐름

**SQLite와 커서(Cursor)**

`sqlite3`는 별도 서버 설치 없이 파이썬에 내장된 데이터베이스 관리 프로그램(DBMS)이다. 연결(`connect`)로 `.db` 파일을 열고, 실제 명령(SQL)은 커서(`cursor`)를 통해 실행한다.

```text
파이썬 코드
   │
   ├─ connect("파일.db") ──▶ DB 연결 객체 (con)
   │                             └─ commit()으로 저장 확정 / close()로 종료
   └─ con.cursor()       ──▶ 커서 객체 (cur)
                                 └─ execute()로 SQL 실행 / fetchall()로 조회
```

**기본 SQL 명령 3가지**

| 명령 | 역할 | 핵심 포인트 |
| --- | --- | --- |
| `create table if not exists` | 테이블 생성 | 이미 테이블이 있을 때 중복 생성 에러 방지 |
| `insert into ... values` | 행 추가 | 실행 후 `con.commit()`을 호출해야 디스크에 저장됨 |
| `select ... from ...` | 데이터 조회 | `from`(테이블 선택)이 먼저 실행된 뒤 `select`(열 선택) 수행 |

**주요 SQLite 데이터 타입**

| 타입 | 저장 대상 | 예시 |
| --- | --- | --- |
| `text` | 문자, 긴 글, 날짜 문자열 | 이름, 제목, `created_at` |
| `integer` | 정수 | 글번호(`id`), `is_favorite` |
| `date` | 날짜 | 작성일 |

> SQLite에서 데이터 삽입·수정 후 `con.commit()`을 빠뜨리면 프로그램 재실행 시 데이터가 남아 있지 않는다.

---

### Part 2. 테이블 설계(데이터 모델링) 5가지 기준

어떤 데이터를 어떤 테이블과 열(컬럼)로 나눌지 정하는 과정을 테이블 설계라고 한다.

1. **명사 찾기**: 화면이나 상황(예: 검색어, 작성자, 가게명, 메뉴)에서 저장할 대상을 뽑는다.
2. **한 칸에 하나**: 하나의 컬럼에는 하나의 값만 넣는다.
3. **반복되면 나눈다**: 같은 정보가 여러 줄 반복되면 별도 테이블(예: `rooms`, `room_members`, `messages`)로 분리해 중복과 수정 불편을 막는다.
4. **규칙은 DB에**: 빈 값 금지, 중복 금지, 자기 자신 추가 금지 같은 규칙을 테이블 정의에 넣는다.
5. **누가, 언제, 무엇을 했나**: 작성자(`sender_id`)와 시각(`created_at`)을 함께 남긴다.

```text
[users] 1 ──< [room_members] >── 1 [rooms]
   │                                  │
   └──────────< [messages] >──────────┘
```

---

### Part 3. 테이블 제약조건과 SQLite 설정

잘못된 값이 들어오지 않도록 컬럼 뒤에 제약조건을 붙인다.

| 제약조건 | 의미 | 사용 예시 |
| --- | --- | --- |
| `primary key autoincrement` | 1부터 자동 증가하는 고유 번호 | `id integer primary key autoincrement` |
| `not null` | 빈 값(`NULL`) 저장 금지 | `name text not null` |
| `unique` | 중복 값 금지 (단일·복합 가능) | `unique (user_id, friend_id)` |
| `default` | 값을 안 넣었을 때 기본값 | `default (datetime('now', 'localtime'))` |
| `references` | 다른 테이블의 `id`와 연결(외래키) | `user_id integer not null references users(id)` |
| `check` | 조건식을 만족할 때만 저장 허용 | `check (user_id != friend_id)` |

> SQLite는 기본 상태에서 외래키(`references`) 검사가 꺼져 있으므로 연결 직후 `con.execute("PRAGMA foreign_keys = ON")`을 실행해야 한다.

---

### Part 4. Streamlit 입력 검증과 안전한 SQL 바인딩

**공백 제거와 값 확인**

`st.text_input(...).strip()`으로 앞뒤 공백을 먼저 자른 뒤 `if 검색어:` 또는 `if 메시지 and 메시지.strip():`으로 확인하면 스페이스만 입력해 빈 행이 쌓이는 문제를 막을 수 있다.

**`?` 플레이스홀더 바인딩**

SQL 문자열 안에 f-string(`'{검색어}'`)으로 값을 바로 넣으면 입력값에 작은따옴표(`'`)가 포함될 때 문법 오류가 날 수 있다. `values (?, ?)` 자리에 튜플 `(나, 메시지.strip())`을 넘기면 안전하게 값이 들어간다.

---

## 3. ⚠️ 안 될 때 바로 보는 실수 & 함정

### 🔴 데이터 손실·저장 실패

**`insert`를 실행했는데 다음 실행 때 데이터가 없다** → `con.commit()`을 호출한다. (커밋 전까지는 메모리/트랜잭션에만 머물러 종료 시 반영되지 않는다.)

### 🟠 실행 중단·동작 무반응

**두 번째 실행에서 `table already exists` 에러가 난다** → `create table if not exists 테이블명 (...)`을 쓴다.

**`datetime` 오타나 닫지 않은 SQL 문법으로 테이블 생성이 실패한다** → `datetime('now', 'localtime')` 철자와 괄호를 확인한다. (`dateime`처럼 한 글자만 빠져도 `OperationalError`가 발생한다.)

**외래키(`references`)를 걸었는데 없는 `user_id`가 그대로 들어간다** → 연결 직후 `con.execute("PRAGMA foreign_keys = ON")`을 실행한다.

### 🟡 의도와 다른 결과

**여러 테이블을 복붙해 만들다가 이전 테이블 이름을 그대로 둔다** → `create table if not exists 새테이블명`으로 바꿨는지 확인한다. (이미 앞 테이블이 있으면 `if not exists` 때문에 에러도 없이 조용히 건너뛰어 새 테이블이 아예 안 만들어진다.)

**게시판에서 제목 또는 내용 둘 중 하나만 비어도 경고를 띄우려다 통과된다** → `and` 대신 `or`를 쓴다. (`제목 == "" and 내용 == ""`은 둘 다 비었을 때만 걸린다.)

```python
if 제목 == "" or 내용 == "":
    st.warning("제목과 내용을 입력하세요.")
```

---

## 4. 💻 핵심 실습 코드 정리

### 게시판 등록 및 전체 조회 (`posts.db`)

```python
import sqlite3 as db
import streamlit as st

con = db.connect("posts.db")
cur = con.cursor()

# auto increment가 동작하는 기본키 id와 작성 시각 기본값 설정
cur.execute("""
    create table if not exists posts (
        id integer primary key autoincrement,
        writer text not null,
        title text not null,
        content text not null,
        created_at text default (datetime('now', 'localtime'))
    )
""")

st.title("우리 반 게시판")
작성자 = st.selectbox("누구의 화면인가요?", ["민지", "준호"])
제목 = st.text_input("제목").strip()
내용 = st.text_area("내용").strip()

if st.button("게시글 등록"):
    if 제목 == "" or 내용 == "":
        st.warning("제목과 내용을 입력하세요.")
    else:
        cur.execute(
            "insert into posts (writer, title, content) values (?, ?, ?)",
            (작성자, 제목, 내용)
        )
        con.commit()
        st.success("게시글이 등록 되었습니다!")

cur.execute("select id, writer, title, content from posts order by id")
게시글목록 = cur.fetchall()
st.subheader(f"전체 게시글 ({len(게시글목록)})개")

for 글번호, 작성자, 제목, 내용 in 게시글목록:
    st.write(f"[{글번호}] {제목} - {작성자}")
    st.write(내용)

con.close()
```

### 카톡 DB 스키마 설계 (`kakao.db`)

```python
import sqlite3 as db

con = db.connect("kakao.db")
cur = con.cursor()
con.execute("PRAGMA foreign_keys = ON")  # 외래키 제약조건 활성화

# 1. 프로필: 전화번호 중복 금지
cur.execute("""
    create table if not exists users (
        id integer primary key autoincrement,
        name text not null,
        phone text not null unique,
        status_message text default '',
        created_at text default (datetime('now', 'localtime'))
    )
""")

# 2. 친구 목록: 같은 조합 중복 금지 + 자기 자신 추가 금지
cur.execute("""
    create table if not exists friends (
        id integer primary key autoincrement,
        user_id integer not null references users(id),
        friend_id integer not null references users(id),
        is_favorite integer default 0 check (is_favorite in (0, 1)),
        created_at text default (datetime('now', 'localtime')),
        unique (user_id, friend_id),
        check (user_id != friend_id)
    )
""")

# 3. 1:1 채팅: 보낸 사람과 받는 사람이 같을 수 없음
cur.execute("""
    create table if not exists direct_messages (
        id integer primary key autoincrement,
        sender_id integer not null references users(id),
        receiver_id integer not null references users(id),
        content text not null,
        created_at text default (datetime('now', 'localtime')),
        check (sender_id != receiver_id)
    )
""")

# 4. 단톡방: 방 / 참여자 / 메시지 테이블 분리
cur.execute("""
    create table if not exists rooms (
        id integer primary key autoincrement,
        name text not null,
        created_at text default (datetime('now', 'localtime'))
    )
""")

cur.execute("""
    create table if not exists room_members (
        id integer primary key autoincrement,
        room_id integer not null references rooms(id),
        user_id integer not null references users(id),
        joined_at text default (datetime('now', 'localtime'))
    )
""")

cur.execute("""
    create table if not exists messages (
        id integer primary key autoincrement,
        room_id integer not null references rooms(id),
        sender_id integer not null references users(id),
        content text not null,
        created_at text default (datetime('now', 'localtime'))
    )
""")

con.commit()
con.close()
```

### Streamlit 단톡방 화면 (`PART2_streamlit.py`)

```python
import sqlite3
import streamlit as st

con = sqlite3.connect("kakao6.db")
cur = con.cursor()
con.execute("PRAGMA foreign_keys = ON")

cur.execute("""
    create table if not exists messages (
        id integer primary key autoincrement,
        sender text not null,
        content text not null,
        created_at text default (datetime('now', 'localtime'))
    )
""")

st.title("💬 우리반 단톡방")
나 = st.selectbox("누구의 화면인가요?", ["민지", "준호"])

메시지 = st.chat_input("메시지를 입력하세요")
if 메시지 and 메시지.strip():
    cur.execute(
        "insert into messages (sender, content) values (?, ?)",
        (나, 메시지.strip())
    )
    con.commit()

cur.execute("select sender, content, created_at from messages order by id")

for 보낸사람, 내용, 시간 in cur.fetchall():
    아바타 = "🙋" if 보낸사람 == 나 else "👤"
    with st.chat_message(보낸사람, avatar=아바타):
        # 'YYYY-MM-DD HH:MM:SS'에서 시:분(HH:MM)만 추출
        st.write(f"**{보낸사람}** · {시간[11:16]}")
        st.write(내용)

con.close()
```

---

## 5. 🛠️ 언제 뭘 쓸까 & 한계

- **프로그램이 꺼져도 남아야 하는 데이터** → `sqlite3` (단일 파일 DB라 로컬·소규모 앱에 가볍지만, 동시 접속이 매우 많은 서비스에는 한계가 있다)
- **같은 정보가 여러 행에 반복될 때** → 별도 테이블로 분리하고 `references`로 연결 (`PRAGMA foreign_keys = ON`을 매 연결마다 실행해야 참조 검사가 동작한다)
- **사용자 입력값을 SQL에 넣을 때** → `?` 플레이스홀더 바인딩 사용 (f-string 삽입 시 작은따옴표나 SQL 구문 충돌이 난다)

**🔎 스스로 이해 점검하기 (복습 체크 2문항)**

**Q1. SQLite 테이블에 `references users(id)`를 적었는데도 존재하지 않는 `user_id`가 저장된다면 무엇을 확인해야 하는가?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: DB 연결 직후 `con.execute("PRAGMA foreign_keys = ON")`을 실행했는지 확인한다.
- **해설**: SQLite는 기본적으로 외래키 제약검사가 비활성화되어 있어 연결할 때마다 직접 켜 주어야 한다.

</details>

**Q2. `create table if not exists`를 쓸 때 테이블 이름을 잘못 복붙하면 어떤 문제가 생기는가?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: 이미 존재하는 앞 테이블을 건너뛰어 에러 없이 넘어가기 때문에 새 테이블이 생성되지 않는다.
- **해설**: `if not exists`는 테이블 존재 여부만 보고 조용히 통과하므로 테이블명이 중복되지 않았는지 꼭 확인해야 한다.

</details>
