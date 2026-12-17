프로젝트 규모에 맞는 기술 스택 고르는 법과 AI로 화면을 이어 붙이는 법을 익히고, 새로고침해도 값이 남는 localStorage를 다크 모드와 최근 검색어로 실습했다.

---

## 1. 📌 오늘 배운 핵심 3줄 요약

- AI에게 개발을 맡길 때는 용도에 맞는 **기술 스택**을 함께 알려줘야 과한 구조가 나오지 않는다.
- 화면을 추가할 때는 **기존 코드, 화면 캡처, 동작 설명**을 함께 주고 결과를 직접 눌러 검증한다.
- JavaScript 변수는 새로고침하면 사라지고, `localStorage`에 저장한 값은 브라우저를 껐다 켜도 남는다.

---

## 2. 💡 핵심 개념 정리

### Part 1. 스타터 키트

**스타터 키트**는 프로젝트를 바로 시작할 수 있도록 기본 구조와 설정을 미리 정해둔 묶음이다. **기술 스택**은 그 프로젝트에 쓸 언어와 도구의 조합을 말한다.

| 단계 | 용도 예시 | 기술 스택 |
|---|---|---|
| 간단한 홈페이지 | 랜딩, 이벤트, 포트폴리오 | HTML, JS, CSS, Tailwind(CDN) |
| 읽기 전용 앱 | 블로그, 카탈로그, 뉴스 | Next.js, TypeScript, Tailwind, shadcn/ui |
| 인증 + 폼 앱 | 로그인, 예약, 설문 | 위 구성 + Supabase Auth 또는 Clerk, React Hook Form, Zod |
| 데이터베이스 앱 | 쇼핑몰, 채팅, 협업 도구 | 위 구성 + Supabase, Zustand |

표에 나온 도구의 뜻은 다음과 같다.

- **CDN**: 설치하지 않고 가까운 서버 주소에서 도구를 불러오는 방식
- **TypeScript**: 값의 종류(타입)를 정해 실수를 미리 잡아주는 JavaScript 확장 언어
- **shadcn/ui**: 버튼, 알림창처럼 미리 만들어둔 화면 부품 모음
- **React Hook Form + Zod**: 입력값을 관리하는 도구와 형식을 검사(유효성 검사)하는 도구. 거의 세트로 쓴다.
- **Supabase**: DB 저장, 로그인, 파일 저장, 실시간 기능을 한 번에 주는 백엔드 서비스
- **Zustand**: 여러 화면이 함께 쓰는 값(상태)을 관리하는 도구

**배포**는 다른 사람도 내 사이트에 들어올 수 있게 인터넷에 올리는 일이다. 간단한 페이지는 Netlify, GitHub Pages, Firebase Hosting, Vercel 중에서 고르고, Next.js로 만들었다면 Vercel을 권장한다.

> AI에게 요청할 때는 "무엇을 만들지 + 어떤 기술 스택으로"를 함께 준다. 배포 서비스는 하나만 적는다.

**문제 정의**도 코드보다 먼저 한다. `누가 / 어떤 상황에서 / 무엇 때문에 불편하다`를 한 문장으로 쓰고, 비슷한 서비스를 직접 써 본 뒤 비교표로 차별점을 찾는다.

---

### Part 2. AI와 화면 이어 붙이기

**파일 읽기 권한**은 Claude Code에서 기본으로 승인되어 있어서, "현재 프로젝트를 파악해 줘"라고 하면 폴더의 코드를 읽고 요약해 준다. 처음 보는 코드라면 **Plan 모드**(바로 고치지 않고 계획부터 보는 모드)를 켜고 물어본다.

> 에이전트 기능을 쓸 때도 탐색 결과와 계획은 내가 직접 확인한다. 지시 없이 맡기면 AI에게 끌려가게 된다.

장바구니 다음에 결제하기 페이지를 추가할 때는 **기존 코드 + 원하는 화면 캡처 + 동작 설명**을 함께 준다.

- 파일이 나뉘어 나와서 어려우면 "하나의 페이지에 코드로 추가해 줘"라고 요청한다.
- "전체 코드로 줘"는 붙여넣기는 쉽지만 토큰(AI가 처리하는 글자 단위의 사용량)을 많이 쓴다.
- 받은 뒤에는 담기, 주문하기, 결제 수단별 동작을 직접 눌러 검증한다.

---

### Part 3. localStorage

**localStorage**는 웹사이트가 내 컴퓨터의 브라우저에 정보를 기억해 두는 공간이다. HTML은 화면의 역할만 정할 뿐 값을 저장하지 못하고, JavaScript의 변수는 새로고침하면 초기화된다.

| 하는 일 | 코드 |
|---|---|
| 저장 | `localStorage.setItem(key, value)` |
| 불러오기 | `localStorage.getItem(key)` |
| 삭제 | `localStorage.removeItem(key)` |
| 전체 삭제 | `localStorage.clear()` |

`key`는 값에 붙이는 이름표다. 불러오기와 삭제도 이 이름표로 한다. 저장된 값은 F12 → **애플리케이션(Application)** 탭 → 로컬 저장소에서 확인한다.

**쓰는 곳**: 장바구니, 최근 검색어, 최근 본 상품, 다크 모드, 찜하기, "오늘 하루 보지 않기" 팝업

**문자열만 저장**: 배열(리스트)은 그대로 넣을 수 없다. 저장할 때와 꺼낼 때 변환한다.

```text
배열 ["커피","라떼"]
   │ JSON.stringify()
   ▼
문자열 '["커피","라떼"]' → 저장
   │ JSON.parse()
   ▼
배열 ["커피","라떼"]
```

**`const`와 `let`**: `let`은 값을 다시 대입할 수 있고 `const`는 다시 대입할 수 없다. 저장소에서 꺼내 비교만 할 값은 `const`가 안전하다.

**`classList.toggle`의 반환값**: 클래스를 붙였으면 `true`, 뗐으면 `false`를 돌려준다. 이 값을 **삼항 연산자**(`조건 ? 참일 때 : 거짓일 때`)에 넣으면 `if else`를 줄일 수 있다.

```javascript
const isDark = document.body.classList.toggle('dark')
localStorage.setItem('theme', isDark ? 'dark' : 'light')
darkModeBtn.textContent = isDark ? '☀️ 라이트모드' : '🌙 다크모드'
```

**입력창 다루기**: `.value`는 입력창의 값, `.push()`는 배열 끝에 추가, `.join(', ')`은 배열을 한 문자열로 연결한다. `.trim()`은 앞뒤 공백을 없앤다.

---

## 3. ⚠️ 안 될 때 바로 보는 실수 & 함정

**🔴 치명적 손실·보안 위험**

**비밀번호·개인정보를 localStorage에 저장한다** → 저장하지 않고 서버의 데이터베이스에 둔다. (브라우저를 만지는 사람은 누구나 값을 보고, 고치고, 지울 수 있다.)

**🟠 실행 중단·동작 무반응**

**`ReferenceError: 입력값 is not defined`** → 쓰기 전에 선언한다. (내가 짠 코드와 AI 코드를 섞으면 변수 이름이 어긋나기 쉽다.)

```javascript
const 입력값 = 검색창.value.trim()
```

**첫 방문에서 `join`을 읽을 수 없다는 에러** → 값이 없으면 빈 배열로 시작한다. (저장된 적 없는 key는 `null`을 돌려준다.)

```javascript
const saved = localStorage.getItem('search')
const 검색기록 = saved === null ? [] : JSON.parse(saved)
```

**🟡 의도와 다른 결과**

**배열이 `커피,라떼`라는 글자로 저장된다** → `JSON.stringify()`로 저장하고 `JSON.parse()`로 꺼낸다. (localStorage는 문자열만 담는다.)

**한글 입력 후 Enter를 치면 두 번 실행된다** → 조합 중인 Enter는 무시한다. (한글은 글자를 조합하는 동안에도 키 이벤트가 발생한다.)

```javascript
if (e.isComposing) return
```

**⚪ 작업 습관·환경**

**폴더 지정 없이 "프로젝트를 파악해 줘"라고 한다** → 오늘 작업 폴더 이름을 정확히 지정한다. (관계없는 폴더까지 읽어 토큰이 낭비된다.)

---

## 4. 💻 핵심 실습 코드 정리

### 4-1. 다크 모드 저장

```html
<style>
  body { background-color: #ffffff; color: #111111; transition: background-color 0.3s, color 0.3s; }
  /* body에 dark 클래스가 붙으면 적용 */
  body.dark { background-color: #1a1a1a; color: #f5f5f5; }
</style>

<button id="dark-mode-btn" type="button">🌙 다크모드</button>

<script>
  const darkModeBtn = document.getElementById('dark-mode-btn')

  // 1. 페이지가 열릴 때 저장된 테마 불러오기
  const savedTheme = localStorage.getItem('theme')
  if (savedTheme === 'dark') {
    document.body.classList.add('dark')
    darkModeBtn.textContent = '☀️ 라이트모드'
  }

  // 2. 클릭하면 전환하고 저장하기
  darkModeBtn.addEventListener('click', () => {
    const isDark = document.body.classList.toggle('dark')

    if (isDark) {
      localStorage.setItem('theme', 'dark')
      darkModeBtn.textContent = '☀️ 라이트모드'
    } else {
      localStorage.setItem('theme', 'light')
      darkModeBtn.textContent = '🌙 다크모드'
    }
  })
</script>
```

### 4-2. 최근 본 검색어

코드를 짜기 전에 순서를 `누구를 → 무엇을 → 언제`로 먼저 적는다.

- **누구를**: 검색창, 검색 버튼
- **무엇을**: 최근 검색어를 저장하고 출력
- **언제**: 버튼을 클릭하거나 Enter를 눌렀을 때

```html
<input id="검색창" type="text" placeholder="검색어">
<button id="검색버튼" onclick="
  // 1. 입력값 가져오기 (앞뒤 공백 제거), 빈 값이면 종료
  const 입력값 = 검색창.value.trim()
  if (입력값 === '') return

  // 2. 배열에 추가하고 문자열로 바꿔 저장
  검색기록.push(입력값)
  localStorage.setItem('search', JSON.stringify(검색기록))

  // 3. 화면에 출력하고 입력창 비우기
  결과출력.textContent = 검색기록.join(', ')
  검색창.value = ''
  검색창.focus()
">검색</button>

<h2>최근 본 검색어</h2>
<p id="결과출력"></p>

<script>
  // 누구를
  const 검색창 = document.querySelector('#검색창')
  const 검색버튼 = document.querySelector('#검색버튼')
  const 결과출력 = document.querySelector('#결과출력')

  // 기존 검색어가 있으면 불러오고, 처음이면 빈 배열
  const saved = localStorage.getItem('search')
  const 검색기록 = saved === null ? [] : JSON.parse(saved)
  결과출력.textContent = 검색기록.join(', ')

  // Enter를 눌러도 버튼 클릭과 똑같이 동작
  검색창.addEventListener('keydown', (e) => {
    if (e.isComposing) return // 한글 조합 중 중복 실행 방지
    if (e.key === 'Enter') 검색버튼.click()
  })
</script>
```

---

## 5. 🛠️ 언제 뭘 쓸까 & 한계 (실무 선택 기준)

- **보여주기만 하는 페이지** → HTML + JS + Tailwind (빌드 과정 없이 빨리 완성. 단, Tailwind CDN 방식은 공식 문서상 개발용)
- **읽기 위주 사이트** → Next.js + TypeScript (로그인과 저장 기능이 필요해지면 다음 단계로)
- **다크 모드·최근 검색어처럼 잃어도 괜찮은 값** → localStorage (그 브라우저에만 남는다)
- **계정 정보나 여러 기기에서 같이 볼 값** → 서버 데이터베이스
- **AI가 저장 기능을 빠뜨렸을 때** → "localStorage에 저장해서 유지해 줘"를 덧붙인다

**🔎 스스로 이해 점검하기 (복습 체크 2문항)**

**Q1. 배열 `['커피', '라떼']`를 `setItem`에 그대로 넣으면 무엇이 저장될까?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: 문자열 `커피,라떼`
- **해설**: localStorage는 문자열만 저장하므로 배열이 문자로 바뀐다. 배열 모양을 지키려면 `JSON.stringify()`를 쓴다.

</details>

**Q2. 처음 방문한 사용자에게 `localStorage.getItem('search')`는 무엇을 돌려줄까?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: `null`
- **해설**: 저장한 적 없는 key는 `null`이므로, 빈 배열로 시작하도록 확인해야 `join`에서 에러가 나지 않는다.

</details>
