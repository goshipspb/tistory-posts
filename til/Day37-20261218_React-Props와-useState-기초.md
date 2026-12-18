같은 모양의 컴포넌트에 서로 다른 내용을 넣는 Props와, 버튼을 누를 때 화면 숫자를 바꾸는 useState를 실습 코드로 정리했다.

## 1. 📌 오늘 배운 핵심 3줄 요약

- **Props**: 컴포넌트를 부를 때 `이름=값`으로 데이터를 넘기면, 같은 틀로 내용이 다른 화면을 만들 수 있다.
- **컴포넌트 배치**: 유튜브 영상, Header, Footer처럼 덩어리 단위로 파일을 나누고 태그처럼 조립한다.
- **useState**: React가 값을 기억하게 하고, 값이 바뀌면 화면을 다시 그리게 만드는 함수다.

---

## 2. 💡 핵심 개념 정리

### Part 1. 컴포넌트로 화면 조립하기

**컴포넌트**는 여러 태그를 함수로 묶어 내가 직접 만든 태그다. 함수는 값을 하나만 반환할 수 있으므로, 여러 태그는 바깥 태그 하나로 감싸서 반환한다.

```text
main.jsx
  └─ <Hello />
       ├─ <Header />
       ├─ <h1> 본문 </h1>
       └─ <Footer />
```

- **내보내기와 가져오기**: `export default`로 내보낸 컴포넌트만 다른 파일에서 `import`해 쓸 수 있다.
- **이름 맞추기**: 파일명과 함수명은 `Coffee.jsx` - `Coffee`처럼 똑같이 맞추는 것이 관례다. 찾기 쉽고 헷갈리지 않는다.
- **`rfc` 단축키**: VS Code에 React 스니펫(자동완성 코드 조각) 확장이 있으면 `rfc` 입력으로 함수형 컴포넌트 틀이 만들어진다.
- **외부 영상 넣기**: 유튜브의 `<iframe>` 공유 코드도 컴포넌트로 감싸면 `<YouTube />` 한 줄로 재사용할 수 있다. 영상이 외부 재생을 허용하는지 먼저 확인한다.

---

### Part 2. Props: 컴포넌트에 데이터 넘기기

**Props**는 부모 컴포넌트가 자식 컴포넌트에게 넘기는 값이다. 태그에 적은 속성들이 객체 하나로 묶여 함수에 전달된다.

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
| `name='투썸커피'` | 속성 전달 | 부모가 값을 넘긴다 |
| `{ name, price }` | 구조분해 | 객체에서 값을 꺼낸다 |
| `<h3>{name}</h3>` | 중괄호 바인딩 | 태그 내용에 변수를 넣는다 |
| `className={style}` | 속성 바인딩 | 태그 속성에 변수를 넣는다 |

> Props를 쓰는 이유는 **틀은 하나로 두고 내용만 바꿔 끼우기** 위해서다.

---

### Part 3. useState: 값이 바뀌면 화면 다시 그리기

**상태(State)**는 컴포넌트가 기억하는 값이다. `let`으로 만든 일반 변수는 값을 바꿔도 React가 알지 못해 화면이 그대로다. 화면에 보여줄 값이 바뀌어야 한다면 `useState`를 쓴다.

```jsx
const [num, setNum] = useState(0);
```

| 부분 | 의미 |
| :--- | :--- |
| `num` | 지금 화면의 값 |
| `setNum` | 새 값을 알리고 다시 그리게 하는 함수 |
| `useState(0)` | 처음 값은 `0` |

처음 값에는 숫자뿐 아니라 `[]`, `{}`, `'문자'`, `true`, `false`, `null`도 넣을 수 있다.

```text
[버튼 클릭]
     │
     ▼
setNum(num + 1)  새 값 알림
     │
     ▼
컴포넌트 다시 실행  num = 새 값
     │
     ▼
바뀐 부분만 화면에 반영
```

- **이벤트 연결**: `onClick={increase}`처럼 함수 이름만 넘긴다. HTML과 달리 `onClick`의 C가 대문자다.
- **다시 그리기**: React는 페이지를 새로고침하지 않고 바뀐 부분만 화면에 반영한다.

---

## 3. ⚠️ 안 될 때 바로 보는 실수 & 함정

**🟠 실행 중단·동작 무반응**

- **컴포넌트 안에서 자기 자신을 호출해 탭이 멈춤** → `Hello` 안의 `<Hello />`를 지운다 (자신을 끝없이 다시 그린다).

```jsx
return (
  <div>
    <Header />
    <h1>hello Main Page</h1>
    <Footer />
  </div>
);
```

- **버튼을 누르기도 전에 함수가 실행됨** → `onClick={increase()}`를 `onClick={increase}`로 바꾼다 (괄호를 붙이면 화면을 그릴 때 바로 실행된다).

**🟡 의도와 다른 결과·배치 어긋남**

- **`console.log(num)`이 화면보다 한 박자 늦음** → 새 값을 변수에 담아 찍는다 (`num`은 이번에 그린 화면의 값이라 `setNum` 직후에도 그대로다).

```js
const nextNum = num + 1;
setNum(nextNum);
console.log(nextNum); // 화면에 나올 값
```

- **Props 없이 `<Coffee />`를 썼더니 `가격: 원`만 보임** → 기본값을 지정한다 (넘기지 않은 값은 `undefined`라 화면에 아무것도 안 나온다).

```jsx
function Coffee({ name = '이름 없음', price = '0' }) {
```

- **`main.jsx`에서 import만 했는데 화면이 안 바뀜** → `render()` 안의 태그를 `<World />`처럼 바꾼다 (실제로 그리는 것은 `render`에 넣은 컴포넌트다).

---

## 4. 💻 핵심 실습 코드 정리

### 1) 유튜브 영상 컴포넌트 (`component/Youtube.jsx`)

```jsx
function YouTube() {
  return (
    <iframe
      width="560"
      height="315"
      src="https://www.youtube.com/embed/GSO5I8wWBWA"
      title="YouTube video player"
      frameBorder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      referrerPolicy="strict-origin-when-cross-origin"
      allowFullScreen // JSX에서는 속성 이름을 camelCase로 쓴다
    ></iframe>
  );
}

export default YouTube;
```

### 2) Props를 받는 커피 카드 (`component/Coffee.jsx`, `App.jsx`)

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

### 4) Header, Footer 조립 (`Hello.jsx`)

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

### 5) 좋아요 버튼 (`World.jsx`, `main.jsx`)

```jsx
// World.jsx
import { useState } from 'react';

export default function World() {
  const [num, setNum] = useState(0); // 처음 값 0

  function increase() {
    setNum(num + 1);
  }

  function decrease() {
    if (num > 0) { // 0 아래로는 내려가지 않는다
      setNum(num - 1);
    }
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

```jsx
// main.jsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import './index.css';
import World from './World.jsx';

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <World /> {/* 여기에 넣은 컴포넌트가 화면에 나온다 */}
  </StrictMode>,
);
```

---

## 5. 🛠️ 언제 뭘 쓸까 & 한계 (실무 선택 기준)

- **부모가 정해 준 값을 보여주기만 할 때** → Props (자식은 받은 값을 직접 고치지 않는다).
- **클릭·입력에 따라 컴포넌트 안에서 값이 바뀔 때** → `useState` (새로고침하면 처음 값으로 돌아간다).
- **화면에 안 보이는 계산용 임시 값** → `let`, `const` 일반 변수 (다시 그릴 필요가 없다).
- **이전 값을 기준으로 연달아 여러 번 바꿀 때** → `setNum((prev) => prev + 1)` (`setNum(num + 1)`을 세 번 불러도 1만 늘어난다).
- **모든 곳에서 똑같은 Header, Footer** → 컴포넌트 분리 (한 파일만 고치면 된다).

**🔎 스스로 이해 점검하기 (복습 체크 2문항)**

**Q1. `<Coffee name='이디야커피' price='2000' />`의 값은 `Coffee` 함수에서 어떻게 받는가?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: `function Coffee({ name, price })`
- **해설**: 속성들이 객체 하나로 전달되므로 구조분해로 필요한 값을 꺼낸다.

</details>

**Q2. `num`이 `0`일 때 `setNum(num + 1); console.log(num);`을 실행하면 콘솔에 무엇이 찍히는가?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: `0`
- **해설**: `setNum`은 다음 화면을 예약할 뿐, 지금 실행 중인 코드의 `num`은 바꾸지 않는다.

</details>
