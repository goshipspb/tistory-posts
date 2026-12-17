한 표에 몰려 있던 수강신청 CSV 데이터를 학생·과목·신청 세 테이블로 나누어 중복을 없애고, Pandas `to_sql`·`merge`와 SQL `JOIN`으로 다시 이어 조회한 기록이다.

---

## 1. 📌 오늘 배운 핵심 3줄 요약

- 하나의 표에 학생·과목 정보가 함께 들어가면 중복 저장과 수정 누락이 생기므로, **저장할 때는 테이블을 나누고 보여줄 때 `JOIN`으로 잇는다.**
- `pd.read_csv(..., dtype={"학번": str})`로 코드성 숫자 문자열을 지키고, `drop_duplicates(subset=["학번"])`로 기준 컬럼 중복을 제거한 뒤 `to_sql(..., if_exists="append", index=False)`로 넣는다.
- 나뉜 테이블에서 번호(`과목번호`)만 남았을 때는 `join 테이블 on 기준1 = 기준2`로 연결해 이름(`과목명`)까지 함께 조회한다.

---

## 2. 💡 핵심 개념 정리

### Part 1. 왜 테이블을 나누는가 (중복과 4가지 기준)

**한 표에 다 넣었을 때의 문제**

`수강신청_100줄.csv`처럼 한 줄에 학번·이름·전화번호·학과·과목명·교수·강의실이 모두 들어 있으면, 학생이 과목을 10개 신청할 때 학생 정보도 10번 반복 저장된다. 실제로 CSV 안에도 같은 학번(`2401` 김민지)인데 전화번호가 `010-1111-0001`과 `010-1111-9999`로 어긋난 줄이 섞여 있다.

**테이블을 나누는 4가지 기준**

아래 기준 중 하나라도 보이면 테이블을 분리한다.

1. 같은 값이 여러 줄에 계속 반복된다.
2. 정보 하나(예: 전화번호)를 고치려면 여러 줄을 찾아 고쳐야 한다.
3. 수강신청 한 줄을 지우면 학생이나 과목 정보까지 같이 사라진다.
4. 데이터를 넣을 때 빈칸(`None`)이 생긴다.

**수강신청 3개 테이블 분리 구조**

```text
[students] 1 ──< [enrollments] >── 1 [courses]
  학번(PK)          신청번호(PK)       과목번호(PK)
  이름              학번               과목명(UNIQUE)
  전화번호(UNIQUE)  과목번호           교수
  학과                                 강의실
```

---

### Part 2. Pandas로 CSV 정제 후 DB 적재 (`to_sql` & `merge`)

**`dtype={"학번": str}`과 `drop_duplicates`**

학번이나 전화번호 같은 식별자는 계산할 숫자가 아니므로 읽을 때 `dtype={"학번": str}`로 문자열 타입을 유지한다. 이후 `drop_duplicates(subset=["학번"])`를 쓰면 같은 학번 중 첫 줄만 남기고 나머지는 버린다. (동명이인이 있는 `김민지`도 학번 `2401`과 `2419`로 구분된다.)

**`if_exists="replace"` vs `if_exists="append"`**

| 옵션 | 동작 | 언제 쓰나 |
| --- | --- | --- |
| `replace` | 기존 테이블을 지우고 Pandas 컬럼 구조로 새로 생성 | 제약조건 없이 임시 표를 통째로 넣을 때 |
| `append` | 이미 `CREATE TABLE`로 만든 테이블에 행만 추가 | `PRIMARY KEY`·`UNIQUE` 제약조건을 유지할 때 |

`to_sql(..., index=False)`를 주어야 Pandas의 행 인덱스(`0, 1, 2...`)가 별도 열로 들어가지 않는다.

**`merge()`로 번호 매핑하기**

원본 CSV에는 `과목명`만 있고 `courses` 테이블의 자동 생성된 `과목번호`가 없다. `courses`에서 `과목번호, 과목명`을 `fetchall()`로 꺼내 DataFrame으로 만든 뒤, `데이터.merge(과목번호표, on="과목명")`으로 이어 붙여 `enrollments`용 `학번, 과목번호` 조합을 만든다.

---

### Part 3. `JOIN ... ON`으로 나뉜 표 이어서 조회하기

테이블을 나누면 `enrollments`에는 `학번`과 `과목번호` 숫자만 남기 때문에 `2401` 학생이 무슨 과목을 듣는지 이름만 보고는 알 수 없다. 이때 `JOIN`과 `ON`을 사용해 두 테이블의 같은 `과목번호`끼리 연결한다.

```sql
select
    enrollments.과목번호,
    courses.과목명
from enrollments
join courses on enrollments.과목번호 = courses.과목번호
where 학번 = '2401'
```

> `ON`은 두 테이블에서 어떤 컬럼 값이 같을 때 한 줄로 붙일지 지정하는 기준이다.

---

## 3. ⚠️ 안 될 때 바로 보는 실수 & 함정

### 🟠 실행 중단·동작 무반응

**`drop_duplicates()`에 `subset=["학번"]` 없이 넣었다가 `PRIMARY KEY` 충돌이 난다** → 기본키 기준 열을 `subset=["학번"]`으로 명시한다. (같은 학번인데 전화번호가 다른 행이 있으면 전체 열 비교에서는 다른 행으로 취급되어 둘 다 살아남는다.)

**`to_sql`에 `if_exists="replace"`를 써서 미리 만든 `PRIMARY KEY`·`UNIQUE`가 사라진다** → `CREATE TABLE`로 제약조건을 먼저 만든 뒤 `if_exists="append"`로 데이터만 넣는다.

**앱 재실행 때마다 `append`가 또 돌아서 중복 삽입 에러가 난다** → 실습 스크립트 상단에 `drop table if exists ...`로 초기화하거나 한 번만 적재 스크립트를 실행한다.

### 🟡 의도와 다른 결과

**CSV를 중간에 다시 `pd.read_csv("수강신청_100줄.csv")`로 읽으면서 `dtype={"학번": str}`을 빼먹는다** → `read_csv`를 호출할 때마다 `dtype={"학번": str}`을 유지하거나 처음 읽은 `데이터` 변수를 재사용한다.

**`to_sql`에서 `index=False`를 빼먹어 `index` 열이 생긴다** → `index=False`를 반드시 지정한다. (`append` 모드에서는 테이블 컬럼과 맞지 않아 에러가 난다.)

---

## 4. 💻 핵심 실습 코드 정리

### CSV 읽기, 테이블 정규화, Pandas 적재 및 SQL `JOIN` (`join.py`)

```python
import streamlit as st
import sqlite3 as db
import pandas as pd

# 1. 학번이 숫자로 바뀌지 않도록 문자열로 CSV 읽기
데이터 = pd.read_csv("수강신청_100줄.csv", dtype={"학번": str})

db저장소 = db.connect("school.db")
마우스 = db저장소.cursor()
st.title("join")

# 실습 재실행 시 중복 적재 방지를 위해 기존 테이블 초기화
마우스.execute("drop table if exists students")
마우스.execute("drop table if exists courses")
마우스.execute("drop table if exists enrollments")

# 2. 학생 / 과목 / 수강신청 3개 테이블 생성
마우스.execute("""
    create table if not exists students (
        학번 text primary key,
        이름 text not null,
        전화번호 text not null unique,
        학과 text not null
    )
""")

마우스.execute("""
    create table if not exists courses (
        과목번호 integer primary key autoincrement,
        과목명 text not null unique,
        교수 text not null,
        강의실 text not null
    )
""")

마우스.execute("""
    create table if not exists enrollments (
        신청번호 integer primary key autoincrement,
        학번 text not null,
        과목번호 integer not null
    )
""")

# 3. 각 테이블에 중복 제거 후 append 적재
학생 = 데이터[["학번", "이름", "전화번호", "학과"]].drop_duplicates(subset=["학번"])
학생.to_sql("students", db저장소, if_exists="append", index=False)

과목 = 데이터[["과목명", "교수", "강의실"]].drop_duplicates(subset=["과목명"])
과목.to_sql("courses", db저장소, if_exists="append", index=False)

# courses에서 자동 생성된 과목번호를 꺼내 merge로 연결
마우스.execute("select 과목번호, 과목명 from courses")
과목번호표 = pd.DataFrame(마우스.fetchall(), columns=["과목번호", "과목명"])

신청 = 데이터.merge(과목번호표, on="과목명")
신청 = 신청[["학번", "과목번호"]].drop_duplicates()
신청.to_sql("enrollments", db저장소, if_exists="append", index=False)

db저장소.commit()
st.write(f"수강신청 {len(데이터)}줄 → 학생 {len(학생)}명 / 과목 {len(과목)}개 / 신청 {len(신청)}건")

# 4. JOIN 전: 번호만 조회
st.subheader("민지(2401)가 무슨 과목 듣는지 알려줘")
마우스.execute("select 학번, 과목번호 from enrollments where 학번 = '2401'")
for 학번, 과목번호 in 마우스.fetchall():
    st.write("학번:", 학번, "과목번호:", 과목번호)

# 5. JOIN 후: 과목번호를 기준으로 courses와 연결해 과목명까지 조회
st.subheader("조인 후")
마우스.execute("""
    select
        enrollments.과목번호,
        courses.과목명
    from enrollments
    join courses on enrollments.과목번호 = courses.과목번호
    where 학번 = '2401'
""")
for 과목번호, 과목명 in 마우스.fetchall():
    st.write("과목명:", 과목명, "|| 과목번호:", 과목번호)

db저장소.close()
```

---

## 5. 🛠️ 언제 뭘 쓸까 & 한계

- **한 표에 같은 학생·상품 정보가 반복될 때** → 테이블 분리 + `JOIN` (조회 쿼리는 조금 길어지지만 수정 누락과 데이터 불일치를 막는다)
- **제약조건이 있는 DB 테이블에 DataFrame을 넣을 때** → `if_exists="append"` + `index=False` (단, 기본키 중복이 없도록 `drop_duplicates(subset=[...])`로 먼저 걸러야 한다)
- **학번·우편번호·전화번호처럼 `0`으로 시작하거나 연산하지 않는 숫자** → `dtype={"컬럼": str}` 지정 (`int`로 읽으면 앞자리 `0`이 사라지거나 타입 불일치가 생긴다)

**🔎 스스로 이해 점검하기 (복습 체크 2문항)**

**Q1. `students` 테이블에 넣을 데이터를 뽑을 때 `drop_duplicates()` 대신 `drop_duplicates(subset=["학번"])`을 써야 하는 이유는?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: 같은 학번인데 전화번호 등이 다르게 기록된 행이 있으면 전체 열 비교에서는 다른 행으로 남아 `학번` 기본키 중복 에러가 나기 때문이다.
- **해설**: `subset`으로 기본키 컬럼(`학번`)을 지정해야 학번당 정확히 한 줄만 남길 수 있다.

</details>

**Q2. `CREATE TABLE`로 `PRIMARY KEY`와 `UNIQUE`를 걸어 둔 테이블에 Pandas `to_sql()`로 데이터를 넣을 때 `if_exists` 값은 무엇을 써야 하는가?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: `if_exists="append"` (단, `index=False` 함께 지정)
- **해설**: `replace`를 쓰면 기존 테이블이 삭제되고 제약조건 없는 새 테이블로 덮어써진다.

</details>
