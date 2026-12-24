컴포넌트 분리와 Props를 복습하고, React Router로 주소마다 화면을 연결한 뒤, JSX 규칙과 조건부 렌더링, useState 좋아요 토글까지 실습한 하루를 정리했다.

## 1. 📌 오늘 배운 핵심 3줄 요약

- **컴포넌트 분리 복습**: 반복되는 카드와 표시(`Ice`, `Badge`)를 컴포넌트로 빼고, Props(구조분해)로 값만 바꿔 쓴다. 분리 기준은 재사용이다.
- **React Router**: 주소가 바뀌면 화면을 바꾼다. `BrowserRouter`가 주소를 관리하고, `Routes`와 `Route`가 "이 주소는 이 화면"을 정하고, `Link`로 클릭 이동한다.
- **JSX와 조건부 렌더링**: JSX 규칙 4가지를 지키고, 화면 전체는 `if`, 둘 중 하나는 `? :`, 보이거나 숨길 때는 `&&`를 쓴다. 클릭으로 바뀌는 값은 `useState`로 만든다.

---

## 2. 💡 핵심 개념 정리

### Part 1. 프로젝트 시작과 파일 규칙

**프로젝트 만들기**: 터미널에서 아래 명령어로 Vite 프로젝트를 만든다. 질문이 나오면 프로젝트 이름은 기본값으로 엔터를 누르고, ESLint(문법 오타와 에러를 잡아 주는 도구)는 선택한다.

```bash
npm create vite@latest
```

- **명령어 앞의 `npm`**: `create`만 쓰면 안 되고 앞에 `npm`을 붙여야 한다.
- **터미널 종류**: 명령어가 반응하지 않으면 터미널을 `Command Prompt`(CMD)로 바꿔서 다시 시도한다.
- **정리 작업**: 만들어진 `App.css`, `index.css`, `App.jsx`의 기본 내용은 모두 지우고 시작한다.
- **실행 위치**: `npm run dev`는 `package.json`이 있는 폴더에서 실행해야 한다. `package.json`은 프로그램 설정과 받아야 할 라이브러리를 적어 둔 파일이다.
- **변환 사이트**: HTML 코드를 넣으면 React 코드로(또는 반대로, TypeScript로도) 바꿔 주는 사이트가 있다. 변환 결과를 비교하며 공부할 때 쓸 수 있다.

**CSS는 어디에 쓰나**

| 파일 | 담는 디자인 |
| :--- | :--- |
| `index.css` | 모든 화면에 공통으로 들어가는 디자인 (여백 초기화, 링크 밑줄 제거 등) |
| `App.css` | 내가 만든 컴포넌트들의 디자인. 어렵다면 일단 여기에 쓴다 |
| `header.css`, `footer.css` 등 | 컴포넌트마다 따로 관리하고 싶을 때 |

**이름 규칙**: 파일 이름, 함수 이름, 가져올 때 쓰는 이름이 대소문자까지 똑같아야 한다. 한 군데만 소문자로 쓰면 React가 파일을 찾지 못한다.

> 공통 디자인(`padding`, `margin` 초기화, `box-sizing: border-box`)은 `index.css`, 컴포넌트 디자인은 `App.css`. 이것만 기억해도 된다.

---

### Part 2. 컴포넌트 분리와 Props: Ice, Badge

**분리 과정**: 이디야 메뉴 화면에서 반복되는 부분을 찾았다. 이미지, 설명, `NEW` 표시가 한 덩어리로 계속 나온다. 먼저 컴포넌트 없이 HTML처럼 세 개를 복사해 만들어 보면 반복이 눈에 보이고, 그때 `Ice` 컴포넌트로 뺀다.

- **`components` 폴더**: 컴포넌트를 모아 두는 폴더다. 컴포넌트는 "하나의 독립적인 부품"이라는 뜻이다.
- **파일 이름은 대문자로 시작**: `Ice.jsx`처럼 쓴다. 에디터의 단축어(`rfc`)로 컴포넌트 틀을 자동으로 만들 수도 있다.
- **저장은 필수**: 새 파일을 만들고 `Ctrl+S`로 저장해야 `App`에서 불러올 수 있다.
- **Props**: 컴포넌트 안에 있던 고정된 이미지와 이름을 비우고, 쓰는 쪽에서 값만 바꿔 넘긴다. 속성 이름은 `image`, `name`처럼 정하고, 태그 이름과 같은 이름은 피한다.

**구조분해**는 넘어온 Props에서 필요한 값만 쉽게 꺼내는 문법이다. 원래는 Props 객체 하나로 받아 `props.image`처럼 꺼내지만, 한 곳에 다 담겨 있어 어렵기 때문에 `{ image, name }`으로 바로 꺼낸다. 배열도 같은 방식으로 쉽게 꺼낼 수 있다.

```text
기본   function Ice(props)
       → props.image, props.name

쉽게   function Ice({ image, name })
       → image, name
```

- **AI에게 시킬 때**: "React 파일은 props 할 때 구조분해해 줘"라고 요청한다. 단어가 기억나지 않으면 "외부에서 데이터 전달할 때 데이터 쉽게 꺼내기"라고 말해도 알아듣는다.

**Badge**: 컴포넌트 안에서도 `NEW`, `DECAFE`처럼 색깔과 글자만 다르고 틀은 같은 **표시**가 반복된다. 이런 표시는 `Badge`로 따로 빼고, `색상`과 `이름`을 Props로 받는다. 한 카드에 표시가 하나만 붙을 수도 있고 두 개가 붙을 수도 있어서 독립 컴포넌트가 편하다.

**분리 기준은 재사용**이다. 반복적으로 두세 번 이상 쓰이는 것, 다른 화면에서도 쓰일 것을 컴포넌트로 뺀다. 너무 잘게 쪼개면 컴포넌트 관리가 안 되니 "나눌까?"를 판단하며 정한다.

**카드 위에 표시 띄우기 (CSS)**

- **테스트 선을 먼저**: 새 영역을 디자인할 때는 `border`로 빨간 선부터 그려서 범위를 확인한다. 확인이 끝나면 지운다.
- **단위는 `rem`**: `1rem`은 16px이다. 예를 들어 `20rem`은 320px이다. 반응형을 만들 때는 `rem`을 쓰고, 계산은 개발자 도구에서 드래그해 확인하면 된다.
- **`span`은 너비가 안 먹는다**: `span`은 글자 크기만큼만 차지하는 태그라 `width`가 적용되지 않는다. 크기는 `padding`으로 조절하고, `border-radius: 100%`로 동그랗게 만든다. 찌그러지면 `padding`을 조금씩 조절한다.
- **위치 변경은 `position`**: `absolute`로 띄운 태그는 부모를 기준으로 움직인다. 부모(`.ice`)에 `position: relative`를 주고, 자식에는 `top`, `right` 같은 값을 줘야 실제로 움직인다. 부모에 기준이 없으면 `body`를 기준으로 움직인다.

---

### Part 3. React Router: 주소에 따라 화면 바꾸기

**한 줄로 정리**: 주소가 바뀌면 화면을 바꾼다. 홈 주소로 오면 홈만, 로그인 주소로 오면 로그인 화면만, 장바구니 주소로 오면 장바구니 화면만 보여 준다.

| 개념 | 한 줄 정리 |
| :--- | :--- |
| 컴포넌트 | 화면 만들기 |
| `useState` | 값이 바뀌면 화면 바꾸기 |
| React Router | 주소가 바뀌면 화면 바꾸기 |

**왜 필요한가**: React는 HTML 파일이 하나뿐이고, 필요할 때마다 컴포넌트를 바꿔 끼워 화면을 만든다. 그러면 기존에 보던 화면이 사라질 수 있어서, "이 주소일 때는 이 화면"이라고 URL을 설정해 화면을 기억시켜야 한다.

- **별도 설치**: Router는 기본 React 라이브러리에 들어 있지 않다. 개발 서버가 켜져 있으면 터미널을 끄고 새 터미널에서 설치한다. `i`는 `install`의 단축 명령어다.

```bash
npm i react-router-dom
```

- **Next와의 차이**: 나중에 배울 Next에서는 `pages` 폴더에 파일을 만들면 URL이 자동으로 설정된다. React는 아직 우리가 직접 설정해야 한다.

| 이름 | 하는 일 |
| :--- | :--- |
| `BrowserRouter` | "주소 관리해". `main.jsx`에서 `App`을 감싼다 |
| `Routes` | 주소 목록을 모아 놓는 곳 |
| `Route path element` | 이 주소(`path`)일 때 이 화면(`element`)을 보여 준다 |
| `Link to` | 고객이 클릭하면 `to`의 주소로 이동하는 메뉴 버튼. `a` 태그와 비슷하다 |

```text
주소창에 /mypage 입력
        │
        ▼
BrowserRouter   주소를 감시
        │
        ▼
Routes          path 목록에서 찾기
        │  path='/mypage'
        ▼
<Mypage />      이 화면을 출력
```

- **핵심은 두 가지**: 어디로 이동할까(`Link`의 `to`, `Route`의 `path`), 해당 주소에서 무엇을 보여 줄까(`Route`의 `element`).
- **주소 `/`는 메인 페이지**: `localhost` 뒤에 슬래시만 있는 주소가 가장 위의 메인 페이지다.
- **Link가 필요한 이유**: 주소창에 직접 입력하면 확인은 되지만, 고객에게 주소를 치게 할 수는 없다. 클릭해서 이동하게 하려고 `nav` 안에 `Link`를 쓴다. 이동할 때 화면만 보지 말고 주소창의 URL도 같이 바뀌는지 확인한다.
- **Link와 import**: `Link`, `Routes`, `Route`, `BrowserRouter`는 모두 `react-router-dom`에 들어 있는 태그다. 주소와 관련된 태그는 반드시 import해야 한다.
- **Link 디자인**: `className`을 달면 디자인을 줄 수 있다.
- **pages와 components**: 컴포넌트는 화면 안의 작은 조각이고, 한 주소에 대응하는 전체 화면은 `pages` 폴더에 둔다.
- **라우팅 설계**: 프로젝트를 시작할 때 어떤 화면이 필요하고 어떤 주소를 쓸지 먼저 설계한다. 이 설계를 잘하는 것이 중요하다.
- **다른 라이브러리**: 실무에서는 전체 상태 관리(Zustand), 아이콘(react-icons), 슬라이드(Swiper), 입력 관리(React Hook Form), 검증(Zod) 같은 라이브러리도 많이 쓴다. 오늘은 가장 기본만 다뤘다.

> 주소를 이용해서 화면을 관리하려면 설정이 꼭 필요하다. 그 설정이 `BrowserRouter`다.

---

### Part 4. JSX와 조건부 렌더링

**JSX**는 자바스크립트 안에 HTML처럼 쓰는 문법이다. 기존 자바스크립트는 화면 하나를 만들려면 태그를 찾고, `createElement`로 만들고, 내용을 넣고, 붙이는 과정이 길었다.

```text
[JavaScript]  태그 찾기 → createElement
              → 내용 넣기 → append
[JSX]         <h1>{title}</h1>
```

- **값 끼우기와 계산**: 변수를 만들고 중괄호 `{ }`로 가져온다. 태그 안에서 계산도 가능하다. 커피 가격 4500원에 2잔이면 `{price * 2}`로 9000원이 나온다.

| 규칙 | 설명 |
| :--- | :--- |
| `return` 결과는 1개 | 함수는 결과를 하나만 돌려줄 수 있어서, 여러 태그는 `<div>` 하나로 묶는다 |
| 모든 태그는 닫는다 | `<input type='text' />`, 이미지처럼 내용이 없는 태그도 `/`로 닫는다 |
| `className`으로 디자인 | HTML의 `class`는 `className`으로 쓴다 |
| 이벤트는 카멜표기법 | `on` + `Click`처럼 두 단어가 합쳐지면 뒤 단어의 첫 글자를 대문자로 쓴다 (`onClick`) |

**조건부 렌더링**은 조건에 따라 화면에 보여 주는 내용을 다르게 하는 것이다. 재고가 있으면 구매하기, 없으면 품절, 좋아요를 눌렀으면 빨간 하트, 로그인했으면 마이페이지처럼 상황마다 다른 화면이 필요할 때 쓴다.

| 방법 | 언제 쓰나 | 모양 |
| :--- | :--- | :--- |
| `if`문 | 조건에 따라 화면 전체를 바꿔야 할 때 (메인에서 상세 페이지로) | 함수 안, `return` 위에서 분기 |
| `? :` (삼항 연산자) | 둘 중 하나는 무조건 보여줄 때 | `조건 ? 참일 때 : 거짓일 때` |
| `&&` | 보이거나 숨길 때 | `조건 && 보여줄태그` |

```text
조건 ? <A /> : <B />
   true  → A 출력
   false → B 출력

조건 && <A />
   true  → A 출력
   false → 아무것도 출력 안 함
```

- **삼항 연산자**는 `if`문을 짧게 쓴 것이다. 태그뿐 아니라 컴포넌트 이름도 넣을 수 있어서 "이럴 땐 이 페이지, 저럴 땐 저 페이지"도 가능하다.
- **JSX 안에서는 왜 `? :`와 `&&`인가**: `{ }` 안에는 값이 하나 나오는 식만 들어간다. `if`는 문장이라 못 들어가고, 값을 돌려주는 `? :`와 `&&`가 그 자리를 대신한다.

> 한 줄 기준: 화면 전체를 바꾸면 `if`, 둘 중 하나를 꼭 보여주면 `? :`, 숨기거나 보이면 `&&`.

**좋아요 토글과 useState**: 좋아요가 `true`이면 빨간 하트, `false`이면 빈 하트를 보여 주고, 버튼을 누를 때마다 바꾼다. 일반 변수의 값을 바꿔도 React는 모르기 때문에 화면이 그대로다. 그래서 `useState`를 쓴다. `use`(사용)와 `State`(상태)가 합쳐진 이름으로, 상태값이 바뀌면 화면을 다시 그린다.

```text
const [like, setLike] = useState(true)

like      값을 가져다 쓸 때
setLike   값을 바꾸고 화면도 다시 그림
```

- **두 가지 일**: 값 읽기와, 값 변경 후 화면 다시 그리기. 그래서 이름이 둘이다.
- **`!like`**: `!`는 값을 뒤집는다. `true`면 `false`, `false`면 `true`가 된다.
- **클릭할 때 실행**: `onClick={() => setLike(!like)}`처럼 함수를 넘긴다.

---

## 3. ⚠️ 안 될 때 바로 보는 실수 & 함정

**🟠 실행 중단·동작 무반응**

- **프로젝트가 만들어지지 않거나 실행이 안 됨** → ① 명령어 앞에 `npm`이 있는지(`npm create vite@latest`), ② 터미널이 CMD(Command Prompt)인지, ③ 폴더 안에 다른 파일이 없는지(비어 있어야 한다), ④ 터미널 위치가 `package.json`이 있는 프로젝트 폴더인지 확인한다 (같은 이름 폴더가 겹쳐 있으면 엉뚱한 위치에서 실행해 React를 실행하는 파일을 못 찾는다).
- **받은 압축 파일을 풀어서 실행했더니 안 됨** → `npm install`(또는 `npm i`)을 한 번 실행한다 (`node_modules`, 즉 React를 실행하는 라이브러리가 압축 파일에는 빠져 있다).
- **`Link`나 `Routes`를 썼더니 에러가 나고 화면이 안 뜸** → `react-router-dom`에서 import했는지 확인하고, `main.jsx`에서 `App`을 `BrowserRouter`로 감싼다 (`F12`를 눌러 콘솔의 에러 문구를 보면 원인이 나온다).

```jsx
import { Link, Routes, Route } from 'react-router-dom';
```

- **`Route`에서 에러가 남** → `element`를 채운다 (`<Route path='/login' element={<Login />} />`처럼 어떤 화면을 보여 줄지 빠져 있으면 에러다).

**🟡 의도와 다른 결과·배치 어긋남**

- **하트를 클릭해도 안 바뀜** → `useState`와 `set` 함수를 썼는지, 화면에 쓴 변수 이름이 `useState`에서 만든 이름과 똑같은지 확인한다 (일반 변수를 바꾸면 화면이 안 바뀌고, `like`로 만들어 놓고 다른 이름을 쓰면 안 된다).

```jsx
const [like, setLike] = useState(true);
<button onClick={() => setLike(!like)}>
```

- **재고가 0인데 화면에 `0`이 찍힘** → `&&` 앞에는 숫자 대신 비교식을 쓴다 (`0`은 거짓이지만 "아무것도 출력 안 함"이 아니라 숫자 `0` 그대로 출력된다).

```jsx
{/* 재고수량이 0이면 화면에 0이 나온다 */}
{재고수량 && <p>재고 있음</p>}

{/* 비교식을 쓰면 true 또는 false라서 안전하다 */}
{재고수량 > 0 && <p>재고 있음</p>}
```

- **주소를 입력했는데 화면이 비어 있음** → `Link`의 `to`와 `Route`의 `path` 철자를 똑같이 맞춘다 (일치하는 주소가 없으면 아무것도 출력되지 않고, 콘솔에 `No routes matched location` 경고만 뜬다).

**⚪ 작업 습관·환경**

- **화면에 아무것도 안 나올 때** → 순서대로 점검한다: ① `import`가 됐는지(대부분 여기가 원인), ② 변수 이름을 잘못 가져오지 않았는지, ③ 브라우저와 터미널을 껐다가 다시 켠다, ④ `F12`의 콘솔 에러 문구를 확인한다.
- **새로 만든 컴포넌트를 불러왔는데 안 보임** → `Ctrl+S`로 저장하고, 파일 이름과 함수 이름의 대소문자를 맞춘다 (저장하지 않으면 `App`에서 호출할 수 없다).
- **린트에서 `'React' is defined but never used` 오류가 여러 개 뜸** → 안 쓰는 `import React`와 import한 뒤 쓰지 않은 컴포넌트(`Ice`, `App2` 등)를 지운다 (요즘 Vite 환경의 JSX는 `import React` 없이 동작한다).
- **같은 컴포넌트를 여러 번 쓰는데 안에 `id='NEW'`가 있음** → `className='new'`로 바꾼다 (`id`는 한 화면에서 하나만 있어야 해서, 반복해서 쓰는 컴포넌트에는 `className`이 맞다).
- **AI가 만든 화면에 이상한 입력(빈 칸 등)도 그냥 추가됨** → 입력 검증 조건을 프롬프트에 넣고 직접 확인한다 (AI가 만든 결과를 그대로 믿으면 잘못된 입력이 올라가도 모른다).

---

## 4. 💻 핵심 실습 코드 정리

### 1) 공통 CSS와 컴포넌트 CSS (`index.css`, `App.css`)

```css
/* index.css : 웹사이트 전체에 공통으로 적용하는 디자인 */
* {
  padding: 0;
  margin: 0;
  /* 너비를 계산할 때 패딩과 마진을 같이 계산 */
  box-sizing: border-box;
  font-size: 16px;
}

a {
  /* a 태그 밑줄 없애기 */
  text-decoration: none;
}

ul {
  /* 점 없애기 */
  list-style: none;
}
```

```css
/* App.css : 내가 만든 컴포넌트들의 디자인 */
.ice {
  position: relative; /* 자식 span이 이 카드를 기준으로 움직인다 */
  width: 16rem;
  padding: 2.5rem;
  border: 1px solid red; /* 범위 확인용 테스트 선 (확인 후 지운다) */
}

.ice span {
  position: absolute; /* 띄워서 위치를 직접 지정 */
  top: 1.5rem;
  right: 3rem;

  padding: 1.2rem;

  background-color: royalblue;
  border-radius: 100%; /* 동그랗게 */

  font-weight: bold;
  color: white;
}

.ice img {
  width: 10rem;
}
```

### 2) 구조분해로 Props 받기 (`components/Ice.jsx`, `components/Badge.jsx`)

```jsx
// components/Ice.jsx
// 구조분해: 넘어온 Props에서 image, name만 바로 꺼낸다
export default function Ice({ image, name }) {
  return (
    <div className='ice'>
      <img src={image} alt='' /> <span className='new'>NEW</span>
      <p>{name}</p>
    </div>
  );
}
```

```jsx
// App.jsx에서 쓰는 모습 (이미지 주소는 예시)
<Ice image='https://example.com/ice1.png' name='ICED 애플뱅쇼(EX)' />
<Ice image='https://example.com/ice2.png' name='HOT 애플뱅쇼(L)' />
```

```jsx
// components/Badge.jsx
// 색상은 클래스 이름으로, 이름은 화면에 보일 글자로 쓴다
export default function Badge({ 색상, 이름 }) {
  return <div className={색상}>{이름}</div>;
}
```

### 3) 주소에 따라 화면 바꾸기 (`main.jsx`, `App.jsx`, `pages/Mypage.jsx`)

```jsx
// main.jsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { BrowserRouter } from 'react-router-dom';
import './index.css';
import App from './App.jsx';

// 리액트 시작하는 지점
// 수업에서는 이 자리의 컴포넌트를 App → App2 → App3 → Todo 순서로 바꿔 가며 실습했다
createRoot(document.getElementById('root')).render(
  <StrictMode>
    {/* BrowserRouter: 주소 관리해! */}
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>,
);
```

```jsx
// App.jsx : 어떤 화면을 보여줄지 결정하는 곳
import { Link, Routes, Route } from 'react-router-dom';
import './App.css';
import Home from './pages/Home';
import Login from './pages/Login';
import Cart from './pages/Cart';
import Mypage from './pages/Mypage';

function App() {
  return (
    <div>
      {/* Link: 누르면 주소가 바뀌는 메뉴 버튼 */}
      <nav>
        <Link to='/'>홈</Link>
        <Link to='/login'>로그인</Link>
        <Link to='/cart'>장바구니</Link>
        <Link to='/mypage'>마이페이지</Link>
      </nav>
      <hr />

      {/* Routes: 주소 목록, Route: 이 주소에서 보여줄 화면 */}
      <Routes>
        <Route path='/' element={<Home />} />
        <Route path='/login' element={<Login />} />
        <Route path='/cart' element={<Cart />} />
        <Route path='/mypage' element={<Mypage />} />
      </Routes>
    </div>
  );
}

export default App;
```

```jsx
// pages/Mypage.jsx (Home, Login, Cart도 같은 모양)
export default function Mypage() {
  return <div>Mypage 화면 입니다!</div>;
}
```

| 주소 | 화면에 나오는 글자 |
| :--- | :--- |
| `/` | Home 화면입니다! |
| `/login` | Login화면입니다! |
| `/cart` | Cart 화면입니다! |
| `/mypage` | Mypage 화면 입니다! |

### 4) JSX 규칙 확인 (`App2.jsx`)

```jsx
// App2.jsx
export default function App2() {
  const title = '나의 리액트강의';
  const price = 4500;

  // return 안은 div 하나로 묶는다 (결과는 1개)
  return (
    <div>
      <h2>JSX 문법</h2>
      {/* { } 안에 계산식을 쓸 수 있다 */}
      <p>커피 주문 가격: 4500원, 2잔 주문: {price * 2}원</p>
      {/* 태그는 꼭 닫는다 */}
      <input type='text' />
      <h3>{title}</h3>
    </div>
  );
}
```

```text
커피 주문 가격: 4500원, 2잔 주문: 9000원
```

### 5) 조건부 렌더링과 좋아요 토글 (`App3.jsx`)

```jsx
// App3.jsx
import { useState } from 'react';

export default function App3() {
  const login = false;
  const 재고수량 = 10;
  const 세일 = true;

  // 클릭할 때마다 바뀌는 값은 useState로 기억한다
  const [like, setLike] = useState(true);

  return (
    <div>
      {/* ? : → 하트 둘 중 하나는 반드시 보인다 */}
      <button onClick={() => setLike(!like)}>
        {like ? <span>♥️</span> : <span>🖤</span>}
      </button>

      {/* && → 세일이 true일 때만 보인다 */}
      {세일 && <p>할인 중!</p>}

      {/* 재고수량이 있으면 구매하기, 없으면 품절 */}
      {재고수량 > 0 ? <button>구매하기</button> : <p>품절!</p>}

      {/* 로그인 상태에 따라 버튼 하나만 보인다 */}
      {login ? <button>로그아웃</button> : <button>로그인</button>}
    </div>
  );
}
```

처음 화면에는 ♥️, `할인 중!`, `구매하기` 버튼, `로그인` 버튼이 나온다. 하트를 클릭하면 `like`가 뒤집혀 🖤로 바뀐다.

### 6) 오늘의 과제: AI 프롬프트로 Todo 화면 만들기 (`Todo.jsx`)

강사가 보여 준 Todo 화면을 캡처 이미지를 그대로 넣지 않고, 말로 설명해서 AI에게 만들게 한다. 몇 번 만에 같은 결과가 나왔는지와 사용한 프롬프트를 함께 제출한다.

- **화면 동작**: 가운데에 모바일 앱처럼 팝업 형태로 뜬다. `오늘의 할 일`과 `완료된 목록`이 탭으로 나뉜다. 항목을 클릭하면 완료된 목록으로 넘어가고, 완료된 항목은 체크와 취소선이 생긴다. 쓰레기통을 누르면 삭제된다. 항목이 없으면 "아직 항목이 없습니다"가 보인다. 입력하고 엔터를 누르면 목록에 추가된다.
- **하드코딩으로 하고 싶다면**: 컴포넌트를 어떻게 나눌지, 탭에 무엇을 넣을지 고민하며 직접 만든다. 이 경우에도 실행 순서(누르면 어떻게 동작하고 어떻게 추가되는지)는 확인한다.

**프롬프트 사례에서 나온 팁**

- **구조 → 디자인 → 기능 → 수정** 순서로 나눠 요청한 경우가 3번 만에 끝나는 등 효율적이었다. 한 번에 다 요구하기보다 단계별로 끊는다.
- **카카오톡처럼 널리 알려진 서비스는 비유로 쓴다.** AI가 대략적인 모양을 알고 있어서 한두 번 만에 비슷하게 나온다. "모바일 느낌", "하단에 입력창과 보내기 버튼"처럼 분위기와 배치를 함께 적는다.
- **정확한 용어를 쓴다.** "여백을 줘"는 안쪽인지 바깥쪽인지 헷갈려 한다. "패딩을 줘"처럼 말하면 알아듣는다. `플레이스홀더`, `flex로 가로 배치`, "박스는 컴포넌트로" 같은 용어도 도움이 된다.
- **짧게 시작해도 된다.** 눈에 보이는 대로 간단히 쓰고, 결과를 보며 수정을 반복하는 것이 바이브 코딩의 기본이다.
- **결과가 먼저, 코드는 나중에.** 결과가 눈에 보이고 궁금해질 때 코드를 돌아봐도 된다. 다만 입력 검증처럼 놓치기 쉬운 부분은 직접 확인한다.

---

## 5. 🛠️ 언제 뭘 쓸까 & 한계 (실무 선택 기준)

- **화면 전체를 다른 모습으로 바꿀 때(메인에서 상세 페이지로)** → `if`문 (JSX의 `{ }` 안에는 못 쓰니 `return` 위에서 분기한다).
- **둘 중 하나는 꼭 보여줄 때(로그인/로그아웃, 구매하기/품절)** → `? :` (조건이 겹겹이 중첩되면 읽기 어려워진다).
- **조건이 맞을 때만 보이게 할 때(할인 중 표시)** → `&&` (앞에 숫자를 두면 `0`이 출력되니 `> 0` 같은 비교식을 쓴다).
- **클릭이나 입력으로 바뀌는 값** → `useState` (수업의 `login`, `재고수량`처럼 고정된 값이면 일반 변수로 충분하다).
- **주소마다 다른 화면이 필요할 때** → React Router (`react-router-dom` 설치가 필요하고, `BrowserRouter` 안에서만 동작한다). 한 주소에 대응하는 전체 화면은 `pages`에, 반복되는 조각은 `components`에 둔다.
- **AI로 화면을 만들 때** → 구조, 디자인, 기능, 수정 순서로 나눠 요청한다 (결과가 빨리 나오지만 입력 검증 같은 예외 처리는 직접 확인해야 한다).

**🔎 스스로 이해 점검하기 (복습 체크 2문항)**

**Q1. 주소창에 `/mypage`를 입력했을 때 `Mypage` 화면이 나오게 하려면, `main.jsx`와 `App.jsx`에는 각각 무엇이 있어야 하는가?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: `main.jsx`에서 `App`을 `BrowserRouter`로 감싸고, `App.jsx`의 `Routes` 안에 `<Route path='/mypage' element={<Mypage />} />`를 적는다.
- **해설**: `BrowserRouter`가 주소를 관리하고, `Route`가 "이 주소에서는 이 화면"을 연결하기 때문이다.

</details>

**Q2. 좋아요를 일반 변수 `like`로 만들고 버튼에서 값을 뒤집었더니 클릭해도 하트가 그대로다. 어떻게 고치는가?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: `const [like, setLike] = useState(true);`로 만들고, `onClick={() => setLike(!like)}`로 값을 바꾼다.
- **해설**: 일반 변수가 바뀐 것은 React가 모르기 때문에, `useState`의 `set` 함수로 바꿔야 값 변경과 화면 다시 그리기가 함께 일어난다.

</details>
