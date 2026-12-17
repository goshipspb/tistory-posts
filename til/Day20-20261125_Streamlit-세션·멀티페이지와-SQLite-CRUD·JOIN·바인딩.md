Streamlit 멀티페이지와 `st.session_state`로 로그인 상태를 공유하고, SQLite의 CRUD(`insert`·`select`·`update`·`delete`), `JOIN`, `LIKE`, `?` 바인딩과 `IntegrityError` 처리까지 완성한 기록이다.

---

## 1. 📌 오늘 배운 핵심 3줄 요약

- `st.session_state`는 페이지를 옮기거나 화면이 새로고침돼도 유지되는 딕셔너리 상자이며, 접근 전 키 존재 여부를 먼저 확인해야 한다.
- 서비스의 4대 기본 기능인 **CRUD**(Create·Read·Update·Delete)를 SQL의 `insert`·`select`·`update`·`delete`로 구현하되, `update`와 `delete`에는 반드시 `where` 조건을 붙인다.
- SQL 값 전달은 f-string 대신 **`?` 바인딩**을 써야 `"it's me"` 같은 작은따옴표 입력도 안전하게 들어가고, `check(length(trim(내용)) > 0)` 같은 DB 제약을 `try/except IntegrityError`로 받을 수 있다.

---

## 2. 💡 핵심 개념 정리

### Part 1. 멀티페이지와 `st.session_state`

**`pages/` 폴더와 페이지 이동**

Streamlit에서 여러 화면을 연결할 때는 메인 파일(`main.py`) 옆에 **`pages` 폴더**를 만들고 그 안에 하위 페이지를 둔다. 항상 메인 파일 위치(`streamlit run main.py`)를 기준으로 경로를 찾는다.

| 이동 방식 | 동작 시점 | 어울리는 곳 |
| --- | --- | --- |
| `st.page_link("pages/1_회원가입.py", label="...")` | 사용자가 링크를 직접 클릭할 때 | 상단/하단 이동 메뉴 |
| `st.switch_page("pages/2_채팅목록.py")` | 파이썬 코드가 실행될 때 즉시 이동 | 로그인 성공 직후, 입장 버튼 클릭 후 |

**`st.session_state` (페이지 간 데이터 공유)**

파이썬 일반 변수(`로그인아이디`)는 다른 `.py` 페이지로 넘어가지 않는다. 접속한 동안 상태(state)를 유지하려면 딕셔너리 형태의 `st.session_state["로그인한유저"]`에 저장해 두고 꺼내 쓴다.

```text
[main.py] 로그인 성공
   └─ st.session_state["로그인한유저"] = 회원
          │
          ▼  (페이지 이동 후에도 유지)
[pages/2_채팅목록.py]  ──▶ 회원[3] 이름 출력
[pages/3_채팅방.py]    ──▶ 회원[1] 아이디로 메시지 작성
[pages/6_상품목록.py]  ──▶ 회원[1] 장바구니 담기
```

> 다른 페이지에서 바로 URL로 들어오는 경우를 대비해 `if "로그인한유저" not in st.session_state: st.session_state["로그인한유저"] = None`으로 먼저 초기화하고, `회원 is None`이면 `st.stop()`으로 아래 코드 실행을 멈춘다.

---

### Part 2. CRUD 완성과 SQL 주요 문법

**CRUD와 SQL 대응**

| 기능 | SQL 키워드 | 오늘 실습 예시 |
| --- | --- | --- |
| Create (만들기) | `insert into` / `insert or ignore into` | 회원가입, 방 만들기, 메시지 전송, 장바구니 담기 |
| Read (읽기) | `select ... from ... where ...` | 중복 검사, 친구·상품 검색(`like`), `join` 조회 |
| Update (고치기) | `update 테이블 set 컬럼=값 where ...` | 메시지 수정(`수정됨 = 1`), 장바구니 수량 `+-`, 상품 가격 수정 |
| Delete (지우기) | `delete from 테이블 where ...` | 메시지 삭제, 장바구니 항목 삭제 및 전체 비우기 |

**`LIKE` 패턴 검색 (`%` 와일드카드)**

| 패턴 | 의미 | 예시 (`검색어 = '고양이'`) |
| --- | --- | --- |
| `'%검색어%'` | 어디든 포함 | `'고양이 머그컵'`, `'고양이 키링'` |
| `'%검색어'` | 검색어로 끝남 | `'귀여운 고양이'` |
| `'검색어%'` | 검색어로 시작함 | `'고양이 간식'` |

**`JOIN`으로 최신 가격 연결**

장바구니(`cart`)와 상품(`products`) 테이블이 나뉘어 있을 때, `products`의 가격이 바뀌어도 장바구니에서 최신 가격을 보여 주려면 두 테이블을 `상품명`으로 연결해 조회한다.

```sql
select c.장바구니번호, c.상품명, p.가격, c.수량
from cart c
join products p on c.상품명 = p.상품명
where c.회원아이디 = ?
```

---

### Part 3. DB 제약조건 심화, `?` 바인딩, Streamlit UI

**DB 레벨 검사: `check(length(trim(내용)) > 0)`**

안쪽 괄호부터 읽는다. `trim(내용)`으로 앞뒤 공백을 제거한 뒤 `length(...) > 0`인지 확인하므로, 스페이스(`"   "`)만 넣으면 DB가 `sqlite3.IntegrityError`를 내며 저장을 막는다. 파이썬에서는 `try ... except db.IntegrityError as e:`로 잡을 수 있다.

**`?` 파라미터 바인딩과 1칸 튜플**

`"it's me"`처럼 작은따옴표가 들어간 문장을 f-string SQL에 넣으면 문법 오류가 난다. `?` 자리에 튜플로 값을 넘기면 안전하다. 값이 1개뿐인 튜플은 반드시 뒤에 쉼표를 붙여 `("자유방",)`처럼 적어야 튜플로 인식된다.

**Streamlit 화면 구성 도구**

- **반복문 안 위젯 `key`**: `for`문 안에서 `st.button("삭제", key=f"삭제_{번호}")`처럼 고유 `key`를 주어야 여러 버튼이 서로 충돌하지 않는다.
- **`st.popover("수정")`**: 클릭 시 위에 덮이는 작은 팝업 창을 열어 수정 입력칸과 저장 버튼을 배치한다.
- **`st.rerun()`**: `insert`·`update`·`delete` 후 `commit()`까지 마친 뒤 호출하면 화면을 즉시 다시 그려 변경 결과를 바로 보여 준다.

---

## 3. ⚠️ 안 될 때 바로 보는 실수 & 함정

### 🔴 데이터 손실 위험

**`delete from msg`나 `update msg set ...`에 `where`를 빼먹는다** → 반드시 `where 메시지번호 = ?`처럼 기본키 조건을 붙인다. (`where`가 없으면 테이블의 모든 행이 삭제되거나 한꺼번에 덮어써진다.)

### 🟠 실행 중단·동작 무반응

**`st.session_state["로그인한유저"]`를 초기화 검사 없이 바로 읽어서 `KeyError`가 난다** → `st.session_state.get("로그인한유저")`를 쓰거나 `"로그인한유저" not in st.session_state`를 먼저 확인한다.

**`?`가 1개인데 `(검색어)`처럼 쉼표 없이 넘겨 `ProgrammingError`가 난다** → `(검색어,)`처럼 쉼표를 붙여 1개짜리 튜플로 만든다.

**`for`문 안의 버튼·입력창에 `key`를 안 넣어 `DuplicateWidgetID` 에러가 난다** → `key=f"담기_{상품번호}"`처럼 고유한 값을 붙인다.

**`db저장소.close`나 `st.divider` 뒤에 `()`를 빠뜨린다** → 함수 호출이므로 반드시 `db저장소.close()`, `st.divider()`로 괄호를 붙인다.

### 🟡 의도와 다른 결과

**DB를 수정했는데 화면에 바로 안 바뀌고 한 박자 늦게 반영된다** → `db저장소.commit()` 직후 `st.rerun()`을 호출한다.

**테스트용 `update` 코드를 파일 맨 아래에 그대로 두어 새로고침마다 값이 덮어써진다** → 일회성 DB 초기화·수정 스크립트(`상품넣기.py`, `setup.py`)는 앱 파일과 분리해 한 번만 실행한다.

---

## 4. 💻 핵심 실습 코드 정리

### 연습 DB 제약조건·바인딩·예외처리 (`Day20_practice/setup.py`)

```python
import sqlite3 as db

db저장소 = db.connect("practice.db")
커서 = db저장소.cursor()

커서.execute("""
    create table if not exists 회원 (
        아이디 text primary key,
        비밀번호 text not null,
        이름 text not null,
        전화번호 text not null unique
    )
""")
커서.execute("insert or ignore into 회원 values ('minsu', '1234', '민수', '010-1111-1111')")
커서.execute("insert or ignore into 회원 values ('jiyu', '5678', '지유', '010-2222-2222')")

# 공백만 있는 내용 차단 + 수정 여부(0/1) 제한
커서.execute("""
    create table if not exists msg (
        번호 integer primary key autoincrement,
        방이름 text not null,
        보낸사람 text not null,
        내용 text not null check(length(trim(내용)) > 0),
        보낸시간 text default (datetime('now', 'localtime')),
        수정됨 integer default 0 check(수정됨 in (0, 1))
    )
""")

# 작은따옴표가 포함된 문자열도 ? 바인딩으로 안전하게 삽입
커서.execute("insert into msg (방이름, 보낸사람, 내용) values (?, ?, ?)", ("자유방", "jiyu", "it's me"))
db저장소.commit()

# 공백 문자열은 DB check 제약조건이 막아 IntegrityError 발생
try:
    커서.execute("insert into msg (방이름, 보낸사람, 내용) values (?, ?, ?)", ("자유방", "minsu", "   "))
except db.IntegrityError as e:
    print("DB가 막았어요:", e)

# 1개 값 바인딩 시 튜플 쉼표 필수
커서.execute("select * from msg where 방이름 = ?", ("자유방",))
전체조회 = 커서.fetchall()
for num, 조회결과 in enumerate(전체조회, start=1):
    print(num, "번째 내용입니다.", 조회결과)

db저장소.close()
```

### 로그인·회원가입 중복 확인 (`main.py`, `pages/1_회원가입.py`)

```python
# main.py
import streamlit as st
import sqlite3 as db

db저장소 = db.connect("kakao.db")
마우스 = db저장소.cursor()

마우스.execute("""
    create table if not exists members (
        회원번호 integer primary key autoincrement,
        아이디 text not null unique,
        비밀번호 text not null,
        이름 text not null,
        전화번호 text not null unique
    )
""")

if "로그인한유저" not in st.session_state:
    st.session_state["로그인한유저"] = None

st.title("💛 카카오 로그인")
아이디 = st.text_input("아이디").strip()
비밀번호 = st.text_input("비밀번호", type="password").strip()

if st.button("로그인"):
    마우스.execute(
        "select * from members where 아이디 = ? and 비밀번호 = ?",
        (아이디, 비밀번호)
    )
    회원 = 마우스.fetchone()
    if 회원 is None:
        st.warning("아이디 또는 비밀번호를 확인해주세요")
    else:
        st.session_state["로그인한유저"] = 회원
        st.switch_page("pages/2_채팅목록.py")

st.page_link("pages/1_회원가입.py", label="아직 회원이 아니라면? 회원가입")
```

```python
# pages/1_회원가입.py (아이디/전화번호 중복 검사 후 저장)
if st.button("가입하기"):
    if 아이디 == "" or 비밀번호 == "" or 이름 == "" or 전화번호 == "":
        st.warning("아이디, 비밀번호, 이름, 전화번호는 꼭 입력하세요!")
    else:
        마우스.execute(
            "select * from members where 아이디 = ? or 전화번호 = ?",
            (아이디, 전화번호)
        )
        이미있음 = 마우스.fetchone()

        if 이미있음 is not None:
            st.warning("이미 사용 중인 아이디 또는 전화번호예요!")
        else:
            마우스.execute(
                "insert into members (아이디, 비밀번호, 이름, 전화번호) values (?, ?, ?, ?)",
                (아이디, 비밀번호, 이름, 전화번호)
            )
            db저장소.commit()
            st.success(f"{이름}님 가입 완료!")
```

### 채팅방 CRUD: 수정(`st.popover`)·삭제·전송 (`pages/3_채팅방.py`)

```python
회원 = st.session_state.get("로그인한유저")
if 회원 is None:
    st.title("카카오 채팅방")
    st.write("로그인 부터 하세요!")
    st.page_link("main.py", label="로그인하러 가기")
    st.stop()

나 = 회원[1]
채팅방이름 = st.session_state.get("채팅방")
if not 채팅방이름:
    st.warning("채팅방을 먼저 선택하세요.")
    st.page_link("pages/2_채팅목록.py", label="채팅목록가기", icon="⬅️")
    st.stop()

st.title(채팅방이름)
st.page_link("pages/2_채팅목록.py", label="채팅목록가기", icon="⬅️")

마우스.execute(
    "select 메시지번호, 보낸사람, 내용, 보낸시간 from msg where 채팅방 = ?",
    (채팅방이름,)
)

for 메시지번호, 보낸사람, 내용, 시간 in 마우스.fetchall():
    아바타 = "🙋" if 보낸사람 == 나 else "👤"
    with st.chat_message(보낸사람, avatar=아바타):
        st.write(f"**{보낸사람}**  {시간}")
        st.write(내용)

        if 보낸사람 == 나:
            with st.popover("수정"):
                새내용 = st.text_input("수정할 내용", value=내용, key=f"수정칸{메시지번호}").strip()
                if st.button("저장", key=f"저장{메시지번호}"):
                    if 새내용 == "":
                        st.warning("수정 할 내용을 입력하세요!")
                    else:
                        마우스.execute(
                            "update msg set 내용 = ?, 수정됨 = 1 where 메시지번호 = ? and 보낸사람 = ?",
                            (새내용, 메시지번호, 나)
                        )
                        db저장소.commit()
                        st.rerun()

            if st.button("삭제", key=f"삭제{메시지번호}"):
                마우스.execute(
                    "delete from msg where 메시지번호 = ? and 보낸사람 = ?",
                    (메시지번호, 나)
                )
                db저장소.commit()
                st.rerun()

메시지 = st.chat_input("메시지를 입력하세요")
if 메시지 and 메시지.strip():
    마우스.execute(
        "insert into msg (채팅방, 보낸사람, 내용) values (?, ?, ?)",
        (채팅방이름, 나, 메시지.strip())
    )
    db저장소.commit()
    st.rerun()
```

### 장바구니 담기(UPSERT 흐름)와 `JOIN` 합계 (`pages/6_상품목록.py`, `pages/7_장바구니.py`)

```python
# 6_상품목록.py: 장바구니에 없으면 insert, 있으면 수량 + 1
if st.button("[장바구니 담기]", key=f"담기_{상품번호}"):
    마우스.execute(
        "select * from cart where 회원아이디 = ? and 상품명 = ?",
        (회원[1], 상품명)
    )
    있음확인 = 마우스.fetchone()

    if not 있음확인:
        마우스.execute(
            "insert into cart (회원아이디, 상품명, 가격) values (?, ?, ?)",
            (회원[1], 상품명, 가격)
        )
        st.info(f"{상품명}을(를) 장바구니에 담았어요!")
    else:
        마우스.execute(
            "update cart set 수량 = 수량 + 1 where 회원아이디 = ? and 상품명 = ?",
            (회원[1], 상품명)
        )
        st.warning(f"{상품명}을(를) 추가로 담았어요!")
    db저장소.commit()
```

```python
# 7_장바구니.py: products와 join해 최신 가격 기준으로 합계 계산 및 수량/삭제 처리
마우스.execute("""
    select c.장바구니번호, c.상품명, p.가격, c.수량
    from cart c
    join products p on c.상품명 = p.상품명
    where c.회원아이디 = ?
""", (회원[1],))
장바구니상품 = 마우스.fetchall()

총금액 = 0
for 번호, 상품명, 가격, 개수 in 장바구니상품:
    with st.container(border=True):
        상품금액 = 가격 * 개수
        총금액 += 상품금액

        왼쪽, 오른쪽 = st.columns([1, 2])
        왼쪽.write(f"{상품명}")
        오른쪽.write(f"{가격} * {개수}개 = {상품금액}")

        if st.button("➖", key=f"빼기_{번호}"):
            if 개수 <= 1:
                st.warning("1개보다 줄일 수 없어요! 빼려면 [삭제]를 누르세요!", icon="⚠️")
            else:
                마우스.execute(
                    "update cart set 수량 = 수량 - 1 where 회원아이디 = ? and 장바구니번호 = ?",
                    (회원[1], 번호)
                )
                db저장소.commit()
                st.rerun()

        if st.button("➕", key=f"더하기_{번호}"):
            마우스.execute(
                "update cart set 수량 = 수량 + 1 where 회원아이디 = ? and 장바구니번호 = ?",
                (회원[1], 번호)
            )
            db저장소.commit()
            st.rerun()

        if st.button("🗑️삭제", key=f"삭제_{번호}"):
            마우스.execute(
                "delete from cart where 회원아이디 = ? and 장바구니번호 = ?",
                (회원[1], 번호)
            )
            db저장소.commit()
            st.rerun()
```

---

## 5. 🛠️ 언제 뭘 쓸까 & 한계

- **사용자가 눌러서 이동하는 메뉴** → `st.page_link()` (로그인 처리 후 조건부 이동에는 `st.switch_page()`를 쓴다)
- **로그인 상태·선택한 방 이름처럼 페이지 간 공유 값** → `st.session_state` (브라우저 탭을 새로 열거나 서버가 재시작되면 초기화되므로 영구 데이터는 DB에 저장한다)
- **중복을 막으며 초기 더미 데이터를 넣을 때** → `insert or ignore into` (이미 기본키/유니크가 겹치면 오류 대신 조용히 건너뛴다)
- **장바구니처럼 상품 가격 변동이 생길 수 있는 조회** → `join`으로 `products` 테이블의 현재 가격 참조 (단, 실제 주문 완료 내역은 당시 가격을 고정해 별도 저장해야 나중에 가격이 바뀌어도 과거 영수증이 변하지 않는다)

**🔎 스스로 이해 점검하기 (복습 체크 2문항)**

**Q1. SQLite에서 `cur.execute("select * from msg where 방이름 = ?", ("자유방",))`처럼 값이 하나뿐인데도 뒤에 쉼표(`,`)를 붙이는 이유는?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: 파이썬에서 `("자유방")`은 일반 문자열로 취급되고, `("자유방",)`처럼 쉼표를 붙여야 `execute()`가 요구하는 튜플로 인식되기 때문이다.
- **해설**: 쉼표 없이 문자열을 넘기면 글자 하나하나를 파라미터로 쪼개려다 개수가 맞지 않아 `ProgrammingError`가 발생한다.

</details>

**Q2. `7_장바구니.py`에서 `cart` 테이블만 조회하지 않고 `products` 테이블과 `join`해서 `p.가격`을 가져오는 이유는?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: `products` 테이블의 상품 가격이 `update`로 변경되었을 때 장바구니 화면에도 최신 가격이 바로 반영되도록 하기 위해서다.
- **해설**: 장바구니에 담아 둔 옛 가격(`c.가격`) 대신 기준 상품 테이블(`p.가격`)을 연결해 조회하는 방식이다.

</details>
