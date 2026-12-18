React를 쓰는 이유(새로고침 없는 화면)부터 컴포넌트 분리, Props로 값 넘기기, useState로 화면 다시 그리기까지 오늘 수업 흐름을 실습 코드와 함께 정리했다.

## 1. 📌 오늘 배운 핵심 3줄 요약

- **React를 쓰는 이유**: 화면 전체를 다시 읽지 않고 바뀐 부분만 고쳐서 깜빡임 없이 보여 주고, 같은 UI를 한 곳에서 관리하기 위해서다.
- **컴포넌트와 Props**: 반복되는 태그를 컴포넌트로 묶고, Props로 컴포넌트마다 다른 내용과 스타일을 넘긴다.
- **useState**: 일반 변수는 값이 바뀌어도 React가 모르므로, `useState`로 값을 기억시켜 바뀔 때 화면을 다시 그리게 한다.

---

## 2. 💡 핵심 개념 정리

### Part 1. React를 쓰는 이유: 새로고침 없는 화면

HTML만 쓰던 방식은 동작이 일어날 때마다 문서를 위에서 아래로 다시 읽는다. 네이버의 뉴스 문구가 몇 초마다 바뀌는 것, 유튜브의 좋아요 버튼, 카카오톡의 새 메시지를 이 방식으로 만들면 그때마다 페이지 전체가 다시 로딩된다. 화면이 깜빡이고, 영상이 처음부터 재생되고, 쓰던 글이 사라진다.

```text
[HTML]  버튼 클릭
  → 문서 처음부터 다시 읽기
  → 화면 깜빡, 영상·입력 초기화

[React] 버튼 클릭
  → 바뀐 부분만 교체
  → 나머지는 그대로 유지
```

> React를 한 줄로 말하면 **새로고침 없이 페이지 보기**다. 여기에 "왜"를 붙여 설명할 수 있으면 충분하다.

**수정할 곳이 많아지는 문제**: 커피 가격이 1,500원에서 2,000원으로 바뀌면 메뉴판, 배너, 영수증, 포스기, 키오스크를 모두 고쳐야 한다. 데이터가 수백만 건인 서비스에서 일일이 고치면 빠뜨리는 곳이 생겨 사람마다 다른 내용을 보게 된다. 한 곳을 고치면 쓰인 모든 곳에 반영되게 하려고 페이스북에서 React가 나왔다고 소개했다.

**정적 페이지와 동적 페이지**: 정적 페이지는 한 번 만들면 그대로 유지되는 페이지고, 동적 페이지는 날짜, 날씨, 주식, 제목처럼 필요할 때마다 바뀌는 페이지다. 동적으로 만들려면 JavaScript가 필요하다. React는 화면을 JavaScript로 그때그때 만들어 쓰기 때문에 HTML 파일이 `index.html` 하나뿐이다.

---

### Part 2. 실행 순서와 파일 역할

| 파일 | 역할 |
| :--- | :--- |
| `index.html` | 화면이 들어갈 자리(`<div id="root">`)만 있는 단일 HTML |
| `main.jsx` | React를 시작하고 `root`에 화면을 연결 |
| `App.jsx` | 전체 화면을 구성하는 대표 컴포넌트 |
| 컴포넌트 파일 | 반복되는 화면 조각, 내가 만든 태그 |

```text
npm run dev   (주소가 열림)
      │
      ▼
index.html    <div id="root">
      │  <script src="main.jsx">
      ▼
main.jsx      root에 App 연결
      │
      ▼
App.jsx       Coffee, Profile 등 조립
      │
      ▼
컴포넌트      태그를 만들어 돌려줌
```

- **App 이름은 자유**: 대표 컴포넌트의 이름은 바꿔도 된다. 대신 `main.jsx`에 바뀐 이름을 알려 줘야 한다. 수업에서는 `Hello.jsx`를 만들어 대표 컴포넌트로 지정해 봤다.
- **왜 나누나**: 모든 화면을 `main` 하나에 넣으면 코드가 너무 길어진다. 그래서 `main`은 연결만 하고, 화면 구성은 `App`과 작은 컴포넌트로 나눈다.
- **막힐 때 기억할 것**: 시작은 `App`이고, 컴포넌트에 값을 넘기고 싶으면 Props를 쓴다.

---

### Part 3. 컴포넌트: 내가 직접 만든 태그

**컴포넌트**는 여러 태그를 함수로 묶어 만든, 이름을 내가 정한 태그다. 기존 JavaScript나 Python의 함수는 실행할 문장만 묶었지만, React에서는 태그도 함수로 묶을 수 있다.

| 규칙 | 이유 |
| :--- | :--- |
| 파일명과 함수명을 같게 (`Coffee.jsx`, `Coffee`) | 필수 문법은 아니지만 관례다. 수업에서 에러 원인으로 자주 지적됐다 |
| 첫 글자는 대문자 | `<div>` 같은 HTML 태그와 구분하기 위해서다 |
| `return`에는 태그 하나만 | 함수는 값을 하나만 돌려준다. 여러 태그는 `<div>` 하나로 감싼다 |
| `export default`로 내보내고 `import`로 가져오기 | 내보내지 않으면 다른 파일이 쓸 수 없다 |
| `class` 대신 `className` | JavaScript의 예약어 `class`와 겹치기 때문이다 |

**분리 기준**: 같은 UI가 반복될 때(상품 카드), 여러 페이지에 공통으로 들어갈 때(헤더, 푸터), 한 파일이 너무 길어질 때 컴포넌트로 뺀다.

**분리하면 좋은 점**: 재사용, 유지보수(한 곳만 수정), 가독성(화면 구조를 파악하기 쉬움), 협업(파일이 나뉘어 Git 병합 충돌이 줄어듦)이다.

**폴더 정리 방식 (수업에서 소개한 예)**

```text
src/
 ├─ main.jsx
 ├─ Hello.jsx        (전체 조립)
 └─ component/
     ├─ layout/      (공통 레이아웃)
     │   ├─ Header.jsx
     │   └─ Footer.jsx
     └─ user/        (기능별 폴더)
         ├─ User.jsx
         └─ user.css
```

- 기능(도메인)별 폴더에 JSX와 CSS를 같이 두면 팀원끼리 파일이 겹치지 않아 충돌이 줄어든다.
- 대표 컴포넌트가 이들을 불러와 조립해 `main`에 넘긴다.
- CSS는 `import './user.css'`처럼 경로를 문자열로 적어 가져온다.

**유튜브 영상 컴포넌트**: 유튜브 공유 → 퍼가기에서 나오는 `<iframe>` 코드를 컴포넌트로 감싸면 영상 설정(자동 재생 등)을 바꿀 때 한 곳만 고치면 된다. 영상에 따라 유튜브 밖에서는 재생되지 않는 경우가 있으니, 쓰기 전에 YouTube API 공식 문서에서 외부 공유 조건을 확인한다. 쇼츠는 영상 주소(video ID) 방식이 달라서 같은 방법으로는 안 된다.

**JSX 주석**: JSX 안의 `{/* */}` 주석은 지저분하다. `return` 위쪽에서 `//` 주석을 쓰는 편이 깔끔하다.

---

### Part 4. Props: 컴포넌트마다 다른 값 넘기기

**Props**는 컴포넌트를 쓰는 쪽(`App`)이 속성처럼 넘기는 값이다. 태그에 적은 속성들이 객체 하나로 묶여 컴포넌트 함수에 전달된다.

```text
<Coffee name='투썸커피' price='4500' />
              │
              ▼
{ name: '투썸커피', price: '4500' }
              │
              ▼
function Coffee({ name, price })
```

| 문법 | 이름 | 하는 일 |
| :--- | :--- | :--- |
| `name='투썸커피'` | 속성 전달 | 컴포넌트를 쓰는 쪽에서 값을 넘긴다 |
| `{ name, price }` | 구조분해 | 넘어온 객체에서 키로 값을 꺼낸다 |
| `<h3>{name}</h3>` | 바인딩 | 태그 안에 변수 값을 끼워 넣는다 |
| `className={style}` | 속성 바인딩 | 태그 속성에도 변수 값을 넣는다 |

- **속성 이름은 직접 짓는다**: `name`, `price`, `style`처럼 원하는 이름을 쓴다. 속성끼리는 쉼표 없이 공백으로 구분한다(HTML 속성과 같다).
- **중괄호가 붙는 이유**: 넘어온 값이 키와 값으로 된 객체(딕셔너리)라서, 파이썬 딕셔너리처럼 중괄호로 꺼낸다. 이 문법을 구조분해라고 한다. 어렵다면 "넘겨 준 값을 받아서 내용에 끼워 넣는구나" 정도로 이해해도 된다.
- **스타일도 넘길 수 있다**: 내용뿐 아니라 클래스 이름도 Props로 넘긴다. 값을 안 넘기면 디자인이 적용되지 않아서, 어떤 카드만 디자인을 줄 수도 있다.

> Props를 쓰는 이유는 하나다. **같은 틀의 컴포넌트마다 다른 내용을 넣기 위해서**다.

---

### Part 5. useState: 값이 바뀌면 화면 다시 그리기

**일반 변수의 한계**: `let`으로 만든 변수는 값이 바뀌어도 React에 알리지 않는다. 콘솔의 숫자는 늘어나는데 화면의 숫자는 그대로인 이유다. React는 페이지를 한 번 그린 뒤 바뀐 부분만 고치기 때문에, 어떤 값이 바뀌었는지 알려 줘야 한다. 그 역할을 하는 것이 `useState`다.

```jsx
const [num, setNum] = useState(0);
```

| 부분 | 의미 |
| :--- | :--- |
| `num` | 값을 기억하는 변수. 읽을 때 쓴다 |
| `setNum` | 값을 바꾸고 React에 알리는 함수 |
| `useState(0)` | 처음 값은 `0` |

```text
[버튼 클릭]
     │
     ▼
setNum(num + 1)   새 값을 알림
     │
     ▼
컴포넌트 다시 실행  num = 새 값
     │
     ▼
바뀐 부분만 화면에 반영
```

- **이름 규칙**: 값을 바꾸는 함수 이름은 `set` + 변수명으로 짓는 것이 관례다. 값을 바꿀 때는 `num`을 직접 고치지 않고 반드시 `setNum`을 쓴다.
- **처음 값**: 숫자뿐 아니라 `[]`, `{}`, `'문자'`, `true`와 `false`(다크 모드 켜고 끄기), `null`도 넣을 수 있다.
- **변수와 함수의 위치**: JavaScript 변수와 함수는 `return` 위에 쓴다. `return` 안에는 태그를 쓴다.
- **import 확인**: `useState`를 쓰려면 위쪽에 `import { useState } from 'react';`가 있어야 한다.
- **이벤트 연결**: `onClick={increase}`처럼 함수 이름만 넘긴다. `onClick`의 `C`는 대문자다.
- **`return`의 두 가지 뜻**: 값을 돌려준다는 뜻도 있고 함수를 끝낸다는 뜻도 있다. 조건에 맞으면 일찍 끝낼 때 쓴다. 한 줄짜리 `if`는 중괄호를 생략할 수 있다.

---

## 3. ⚠️ 안 될 때 바로 보는 실수 & 함정

**🟠 실행 중단·동작 무반응**

- **컴포넌트에서 태그를 두 개 이상 돌려주니 빨간 줄이 뜸** → `<div>` 하나로 감싼다 (함수는 값을 하나만 돌려줄 수 있다).

```jsx
return (
  <div>
    <iframe src="https://www.youtube.com/embed/GSO5I8wWBWA" title="영상"></iframe>
    <h3>야구 영상</h3>
  </div>
);
```

- **`onClick`에 문장을 적었더니 에러가 나거나, 클릭 전에 함수가 실행됨** → `onClick={increase}`처럼 함수 이름만 `{ }`로 넘긴다 (따옴표 안의 문장은 문자열로 취급되고, `increase()`처럼 괄호를 붙이면 화면을 그릴 때 바로 실행된다).
- **컴포넌트를 만들었는데 불러오기가 안 되거나 에러가 남** → 파일명과 함수명이 같은지, 아래쪽에 `export default 컴포넌트명;`이 있는지 확인한다 (내보내지 않으면 다른 파일이 쓸 수 없다).
- **프로젝트를 받아 실행했더니 "배치 파일이 없습니다" 같은 메시지가 나옴** → `node_modules` 폴더가 있는지 보고, 없으면 `npm install`을 먼저 실행한다 (용량이 커서 공유할 때 빼는 폴더다).

```bash
npm install
npm run dev
```

**🟡 의도와 다른 결과·배치 어긋남**

- **버튼을 누르면 콘솔 숫자는 늘어나는데 화면 숫자는 그대로임** → 일반 변수를 `useState`로 바꾼다 (일반 변수가 바뀌어도 React는 모르기 때문이다). `useState`를 쓸 때 기존 `let num`을 그대로 두면 이름이 겹쳐 빨간 줄이 뜨니 주석 처리하거나 지운다.
- **`setNum(num + 1)` 바로 아래의 `console.log(num)`이 한 박자 늦게 찍힘** → 새 값을 변수에 담아 찍는다 (`num`은 이번에 그린 화면의 값이라 `setNum` 직후에도 그대로다).

```js
const nextNum = num + 1;
setNum(nextNum);
console.log(nextNum); // 화면에 나올 값
```

- **`<Coffee />`처럼 Props 없이 쓰니 `가격: 원`만 보임** → 기본값을 지정한다 (넘기지 않은 값은 `undefined`라 아무것도 나오지 않는다).

```jsx
function Coffee({ style, name = '이름 없음', price = 0 }) {
```

---

## 4. 💻 핵심 실습 코드 정리

### 1) 유튜브 영상 컴포넌트 (`component/Youtube.jsx`, `App.jsx`)

```jsx
// component/Youtube.jsx
function YouTube() {
  return (
    // 여러 태그는 div 하나로 감싸서 돌려준다
    <div>
      <iframe
        width="560"
        height="315"
        src="https://www.youtube.com/embed/GSO5I8wWBWA"
        title="YouTube video player"
        allowFullScreen // JSX에서는 속성 이름을 camelCase로 쓴다
      ></iframe>
      <h3>야구 영상</h3>
      <p>조회수 100만 회</p>
    </div>
  );
}

export default YouTube;
```

```jsx
// App.jsx
import YouTube from './component/Youtube';

function App() {
  return (
    <div>
      <YouTube />
      <YouTube /> {/* 컴포넌트를 한 번 고치면 두 영상에 모두 반영된다 */}
    </div>
  );
}

export default App;
```

### 2) Props를 받는 커피 카드 (`component/Coffee.jsx`, `App.jsx`, `App.css`)

```jsx
// component/Coffee.jsx
function Coffee({ style, name, price }) {
  return (
    <div className={style}>
      <h3>{name}</h3>
      <p>가격: {price}원</p>
    </div>
  );
}

export default Coffee;
```

```jsx
// App.jsx
import './App.css';
import Coffee from './component/Coffee';

function App() {
  return (
    <div>
      {/* style='coffee'를 넘긴 카드만 빨간 테두리가 생긴다 */}
      <Coffee style='coffee' name='만렙커피' price='2800' />
      <Coffee name='이디야커피' price='2000' />
      <Coffee name='투썸커피' price='4500' />
    </div>
  );
}

export default App;
```

```css
/* App.css */
.coffee {
  border: 2px solid red;
  padding: 20px;
}
```

### 3) 프로필 카드에 이름 넘기기 (`component/Profile.jsx`, `App.jsx`)

어제 만든 `Profile` 컴포넌트의 고정된 이름을 Props로 바꿨다.

```jsx
// component/Profile.jsx (핵심 부분만)
function Profile({ name }) {
  return (
    <div className="프로필카드">
      <h1>{name}</h1>
      <p>Frontend Developer</p>
      <button>팔로우</button>
    </div>
  );
}

export default Profile;
```

```jsx
// App.jsx (return 안)
<Profile name='홍길동' />
<Profile name='김영희' />
<Profile name='이철수' />
```

### 4) 대표 컴포넌트 지정과 Header, Footer 조립 (`main.jsx`, `Hello.jsx`)

```jsx
// component/Header.jsx
export default function Header() {
  return <div>Header</div>;
}
```

```jsx
// component/Footer.jsx
export default function Footer() {
  return <div>Footer</div>;
}
```

```jsx
// Hello.jsx
import Header from './component/Header';
import Footer from './component/Footer';

function Hello() {
  return (
    <div>
      <Header />
      <h1>hello Main Page</h1>
      <Footer />
    </div>
  );
}

export default Hello;
```

```jsx
// main.jsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import './index.css';
import Hello from './Hello.jsx'; // 대표 컴포넌트를 알려 준다

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <Hello /> {/* 여기에 넣은 컴포넌트가 화면에 나온다 */}
  </StrictMode>,
);
```

### 5) 좋아요 버튼: 일반 변수에서 useState로 (`World.jsx`)

먼저 일반 변수로 만들면 콘솔 값만 늘어나고 화면은 그대로다.

```jsx
// 화면이 바뀌지 않는 버전
export default function World() {
  let num = 0; // 일반 변수

  function increase() {
    num = num + 1;
    console.log(num); // 콘솔에는 1, 2, 3 ... 으로 찍힌다
  }

  return (
    <div>
      <h2>좋아요 : {num}</h2>
      <button onClick={increase}>1씩 증가</button>
    </div>
  );
}
```

`useState`로 바꾸면 값이 바뀔 때마다 화면이 다시 그려진다.

```jsx
// World.jsx
import { useState } from 'react';

export default function World() {
  const [num, setNum] = useState(0); // 처음 값 0

  function increase() {
    setNum(num + 1); // 값을 바꾸고 React에 알린다
  }

  function decrease() {
    if (num <= 0) return; // 0 이하이면 함수를 바로 끝낸다
    setNum(num - 1);
    // if (num > 0) { setNum(num - 1); } 로 써도 결과는 같다
  }

  return (
    <div>
      <h2>좋아요 : {num}</h2>
      <button onClick={increase}>1씩 증가</button>
      <button onClick={decrease}>1씩 감소</button>
    </div>
  );
}
```

---

## 5. 🛠️ 언제 뭘 쓸까 & 한계 (실무 선택 기준)

- **같은 UI가 반복되거나 여러 페이지에 공통으로 들어갈 때** → 컴포넌트 분리 (한 곳을 고치면 전체에 반영된다. 이름과 `export`, `import` 연결을 맞춰야 한다).
- **컴포넌트마다 내용이나 스타일을 다르게 하고 싶을 때** → Props (받은 값은 읽기만 하고, 받는 쪽에서 직접 고치지 않는다).
- **클릭이나 입력에 따라 화면의 값이 바뀔 때** → `useState` (새로고침하면 처음 값으로 돌아간다).
- **이전 값을 기준으로 연달아 여러 번 바꿀 때** → `setNum((prev) => prev + 1)` (`setNum(num + 1)`을 세 번 불러도 1만 늘어난다).
- **여럿이 함께 개발할 때** → 기능별 폴더에 JSX와 CSS를 같이 두고, 공통 레이아웃은 `layout` 폴더에 모은다 (충돌이 줄어든다).
- **코드가 어려울 때** → 코드를 외우기보다 "왜 쓰는지"를 설명할 수 있게 하고, 파일을 AI에 주고 "초보자도 이해할 수 있게 5줄로 분석해 줘"라고 요청한다 (실행이 안 되면 `@파일경로`로 대상을 정확히 지정해 이유를 물어본다).

**🔎 스스로 이해 점검하기 (복습 체크 2문항)**

**Q1. `Coffee` 컴포넌트를 세 번 썼더니 세 개가 모두 같은 내용으로 나온다. 서로 다른 내용으로 나오게 하려면 무엇을 써야 하는가?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: Props. 쓰는 쪽에서 `<Coffee name='이디야커피' price='2000' />`처럼 값을 넘기고, 컴포넌트에서 `{ name, price }`로 받아 `{name}`으로 끼워 넣는다.
- **해설**: 컴포넌트는 같은 틀을 찍어 내므로, 컴포넌트마다 다른 내용을 넣으려면 값을 넘겨야 한다.

</details>

**Q2. 버튼을 누르면 콘솔의 `num`은 늘어나는데 화면의 숫자는 그대로다. 왜 그런가?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: 일반 변수가 바뀐 것을 React가 모르기 때문이다. `useState`로 값을 기억시키고 `setNum`으로 바꾸면 화면이 다시 그려진다.
- **해설**: React는 페이지를 한 번 그린 뒤 바뀐 부분만 고치므로, 어떤 값이 바뀌었는지 알려 줘야 한다.

</details>
