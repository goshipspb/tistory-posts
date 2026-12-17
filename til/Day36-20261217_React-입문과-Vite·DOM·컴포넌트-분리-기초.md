HTML만으로 반복되는 UI를 관리할 때 겪는 유지보수 한계를 짚고, React의 등장 이유와 Vite 프로젝트 생성, DOM·Port·컴포넌트 분리 기초를 정리했다.

## 1. 📌 오늘 배운 핵심 3줄 요약

- **React를 쓰는 이유**: 반복되는 UI 태그를 하나로 묶어 관리하고, 데이터 변화에 맞춰 화면을 효율적으로 다시 그리기 위해서다.
- **프로젝트 구성과 실행**: Node.js와 `npm`으로 Vite 기반 React 프로젝트를 생성(`npm create vite@latest`)하고 `npm run dev`로 개발 서버를 실행한다.
- **컴포넌트 분리**: 중복되거나 코드가 길어지는 UI를 대문자로 시작하는 함수형 컴포넌트(`Profile.jsx`)로 분리해 `export`/`import`로 재사용한다.

---

## 2. 💡 핵심 개념 정리

### Part 1. HTML의 한계와 React의 등장

기존 HTML만으로 쇼핑몰 상품 카드나 프로필 카드를 여러 곳에 배치하면, 버튼 하나를 추가하거나 구조를 바꿀 때마다 모든 복사본을 일일이 찾아 수정해야 한다. `document.createElement()`와 `querySelector()`로 DOM을 직접 조작하는 방식도 요소가 많아질수록 관리가 번거로워진다.

| 기술 | 핵심 역할 | 비유 |
| :--- | :--- | :--- |
| HTML | 화면의 뼈대와 구조 정의 | 건물의 골조 |
| CSS | 색상, 여백, 배치 등 화면 꾸밈 | 인테리어 |
| JavaScript | 클릭, 스크롤 등 사용자 동작 처리 | 전기·수도 설비 |
| React | 복잡한 화면과 데이터 변화를 효율적으로 관리 | 규격화된 조립식 모듈 |

> React는 **"데이터가 바뀌면 그에 맞게 화면을 다시 그려 주는 도구"**이며, 한 곳만 고쳐도 연결된 모든 UI에 일괄 반영되어 유지보수 실수를 줄여 준다.

**React를 이해하는 3가지 핵심 개념**

- **컴포넌트(Component)**: 화면을 구성하는 독립적인 부품(레고 블록)이자, 반복되는 태그를 하나로 묶은 함수(`function`)다.
- **상태 관리(State)**: 다크 모드 여부, 로그인 상태, 최근 본 목록 등 화면에 필요한 데이터를 기억하고 관리하는 공간이다.
- **렌더링(Rendering)**: 기억하고 있는 데이터(상태)에 맞춰 실제 화면을 그려 주는 과정이다.

**AI 워크플로우 1단계: 탐색(정보 수집) 팁**

- AI에게 코드 작성을 요청하기 전, 사용할 기술과 **정확한 버전**을 먼저 확인하고 **공식 문서 URL**을 참고 자료로 함께 제공하면 버전 불일치 오류를 줄일 수 있다.
- GitHub 저장소 구조를 파악할 때는 **gitingest**에 저장소 URL을 넣어 AI가 읽기 좋은 요약본으로 변환해 활용할 수 있다.
- Claude Code에서 특정 파일을 지정해 설명을 들을 때는 `@파일경로`로 대상을 명확히 짚어 주는 것이 효과적이다.

---

### Part 2. Node.js, npm, Webpack과 Vite

React 프로젝트는 HTML·CSS·JS 파일을 수동으로 만들고 연결하는 대신, 도구가 자동으로 폴더 구조와 실행 환경을 잡아 준다.

- **Node.js & npm**: Node.js는 JavaScript를 브라우저 밖에서도 실행할 수 있게 해 주는 환경이며, `npm`(Node Package Manager)은 스마트폰 앱스토어처럼 필요한 개발 도구와 라이브러리를 설치·관리하는 도구다.
- **번들링(Bundling)**: 여러 개로 나뉜 JS, JSX, CSS, 이미지 파일의 연결 관계를 분석해 브라우저가 실행하기 좋은 묶음(bundle)으로 합치고 최적화하는 작업이다.
- **Webpack vs Vite**: **Webpack**은 전통적인 번들러로 프로젝트 규모가 커질수록 빌드와 수정 반영 속도가 느려지는 단점이 있었다. **Vite**는 이를 개선해 개발 서버 구동과 화면 반영을 훨씬 빠르게 처리해 주는 최신 빌드 도구다.

**Vite 기반 React 프로젝트 주요 폴더·파일 구조**

| 경로 / 파일명 | 역할 |
| :--- | :--- |
| `node_modules/` | `npm`으로 설치한 라이브러리 소스 코드 보관 폴더 (용량이 매우 큼) |
| `public/` | 이미지, 아이콘 등 변하지 않는 정적 파일 보관 폴더 |
| `src/` | 실제 React 화면 코드(`App.jsx`, `main.jsx`, `App.css` 등)를 작성하는 공간 |
| `index.html` | 브라우저가 가장 먼저 여는 단일 진입 페이지 (`<div id="root"></div>` 포함) |
| `package.json` | 설치된 라이브러리 목록과 실행 명령어(`scripts`)를 기록한 설정 파일 |
| `*.config.js` | Vite, ESLint 등 개발 도구의 동작 규칙을 정하는 설정 파일 |

---

### Part 3. DOM, localhost·Port, React 첫 화면 렌더링 흐름

**DOM (Document Object Model)**

브라우저가 HTML 문서를 읽고, 어떤 태그 안에 어떤 태그가 들어 있는지 부모·자식·형제 관계의 **나무(트리) 구조**로 기억하는 형태다. JavaScript가 DOM을 수정하면 화면도 즉시 바뀌지만, 원래 작성한 HTML 파일 자체가 수정되는 것은 아니다.

```text
body (부모)
 └─ div
     ├─ h1 ── "우리 반"   (형제)
     └─ button ── "좋아요 0" (형제)
```

**IP, localhost, Port**

- **IP 주소**: 인터넷상에서 내 컴퓨터를 찾아오는 고유 주소다(아파트의 몇 동).
- **localhost**: 외부 인터넷이 아닌 **내 컴퓨터 자체**를 가리키는 주소다.
- **Port (예: `5173`)**: 컴퓨터 안에서 동시에 실행 중인 여러 프로그램(메신저, 브라우저, Vite 서버 등) 중 누구와 통신할지 구분하는 번호다(아파트의 몇 호).

**React 첫 화면이 뜨기까지 (`npm run dev` 실행 흐름)**

```text
[npm run dev] (Vite:5173)
      │
      ▼
[index.html]   (#root 빈자리)
      │
      ▼
[src/main.jsx] (root에 App 연결)
      │
      ▼
[src/App.jsx]  (JSX 화면 반환)
      │
      ▼
[브라우저 화면 출력]
```

---

### Part 4. 컴포넌트(Component) 분리와 재사용

반복되는 UI 블록은 별도의 컴포넌트 파일로 분리해 태그처럼 호출할 수 있다.

- **첫 글자 대문자 규칙**: `<button>`, `<div>` 같은 기존 HTML 태그와 구분하기 위해 내가 만든 컴포넌트 이름은 반드시 **대문자**로 시작해야 한다(예: `Profile`, `<Profile />`).
- **JSX에서 `className` 사용**: JavaScript에 이미 `class`라는 예약어가 존재하므로, JSX 안에서는 HTML의 `class` 대신 `className` 속성을 사용한다.
- **내보내기와 가져오기**: 다른 파일에서 컴포넌트를 쓰려면 `export default Profile;`로 내보내고, 사용하는 쪽에서 `import Profile from "../component/Profile";`로 불러온다.
- **컴포넌트 분리 기준**: 같은 UI 구조가 여러 곳에서 **중복·반복**되거나, 한 파일에 코드가 너무 많이 쌓여 **가독성**이 떨어질 때 분리한다.

---

## 3. ⚠️ 안 될 때 바로 보는 실수 & 함정

**🟠 실행 중단·동작 무반응**

- **터미널에서 `node -v` / `npm -v`를 인식하지 못함** → Node.js 설치 후 PC를 재부팅해 환경 변수를 반영하고, 터미널 종류가 PowerShell이 아닌 **Command Prompt(`cmd`)**인지 확인한다 (설치 직후 환경 변수가 현재 터미널 세션에 적용되지 않는 경우가 많다).
- **기존 파일이 들어 있는 폴더에서 `npm create vite@latest` 실행 시 오류** → 반드시 아무 파일도 없는 **빈 새 폴더**를 만든 뒤 프로젝트를 생성한다 (기존 파일과 충돌하면 생성 과정이 중단된다).
- **공유받은 React 프로젝트에서 `npm run dev` 실패** → `npm install`을 먼저 실행한 뒤 `npm run dev`를 입력한다 (용량 문제로 `node_modules` 폴더를 제외하고 공유하기 때문이다).
- **컴포넌트를 만들었는데 다른 파일에서 자동완성·불러오기가 안 됨** → 컴포넌트 파일 저장(`Ctrl + S`) 여부와 하단 `export default 컴포넌트명;` 작성 여부를 확인한다 (내보내기가 없으면 외부 파일에서 참조할 수 없다).

**🟡 의도와 다른 결과·배치 어긋남**

- **JSX에 `class="프로필카드"`를 썼더니 스타일이 안 먹거나 경고가 뜸** → `className="프로필카드"`로 변경한다 (JSX는 JavaScript 문법이므로 `class` 예약어와 충돌한다).
- **컴포넌트를 `<profile />`처럼 소문자로 호출함** → `<Profile />`처럼 첫 글자를 대문자로 바꾼다 (소문자로 시작하면 React가 사용자 정의 컴포넌트가 아닌 일반 HTML 태그로 해석한다).

---

## 4. 💻 핵심 실습 코드 정리

### 1) HTML만으로 반복 UI를 만들 때의 한계 (`html불편.html`)

```html
<!-- 같은 상품 카드 구조를 탭마다 복사·붙여넣기 해야 함 -->
<div class="신상품탭">
  <div class="상품카드">
    <img src="" alt="">상품명
    <h3>이름</h3>
    <p>가격</p>
  </div>
</div>

<div class="알뜰쇼핑탭">
  <div class="상품카드">
    <img src="" alt="">상품명
    <h3>이름</h3>
    <p>가격</p>
    <!-- 담기 버튼을 추가하려면 모든 카드에 일일이 붙여넣어야 함 -->
    <button>담기</button>
  </div>
</div>
```

### 2) Vite로 React 프로젝트 생성 및 개발 서버 실행

```bash
# 1. Node.js 및 npm 버전 확인
node -v
npm -v

# 2. 빈 폴더 안에서 Vite + React 프로젝트 생성 (React -> JavaScript 선택)
npm create vite@latest day36-20261217

# 3. 생성된 프로젝트 폴더로 이동 후 개발 서버 실행
npm run dev
```

### 3) 프로필 카드 컴포넌트 분리 (`Profile.jsx`) 및 재사용 (`App.jsx`)

```jsx
// component/Profile.jsx

// 기본 컴포넌트: 첫 글자는 반드시 대문자로 작성
function Profile() {
  return (
    // HTML의 class 대신 className 사용
    <div className="프로필카드">
      <img
        src="https://raw.githubusercontent.com/ErynaHome/AI_AX_Fullstack/main/park-jiwoo.png"
        alt=""
      />
      <span>NEW</span>
      <h1>이준호</h1>
      <p>Frontend Developer</p>
      <ul>
        <li>HTML</li>
        <li>CSS</li>
        <li>React</li>
      </ul>
      <button>팔로우</button>
    </div>
  );
}

// props로 이름, 직업, 이미지 주소를 받아 카드마다 다른 내용을 표시하는 확장 형태
export function Profile2({ name, job, image }) {
  return (
    <div className="프로필카드">
      <img src={image} alt={name} />
      <span>NEW</span>
      <h1>{name}</h1>
      <p>{job}</p>
      <ul>
        <li>HTML</li>
        <li>CSS</li>
        <li>React</li>
      </ul>
      <button>팔로우</button>
    </div>
  );
}

// 다른 파일에서 사용할 수 있도록 기본 내보내기
export default Profile;
```

```jsx
// src/App.jsx
import Profile from "../component/Profile"; // 분리한 컴포넌트 불러오기
import "./App.css";

function App() {
  return (
    <div>
      <h2>프로필 카드</h2>

      {/* 만든 컴포넌트를 태그처럼 여러 번 재사용 */}
      <Profile></Profile>
      <Profile></Profile>
      <Profile></Profile>
    </div>
  );
}

export default App;
```

---

## 5. 🛠️ 언제 뭘 쓸까 & 한계 (실무 선택 기준)

- **단순 정적 안내 페이지 1-2장** → HTML + CSS만으로 충분 (Node.js·Vite 빌드 환경 세팅이 오히려 과함).
- **동일한 카드·헤더·버튼이 여러 화면에서 반복되고 데이터가 자주 바뀔 때** → React 컴포넌트 분리 (한 곳 수정으로 전체 반영, 단 초기 폴더 구조와 `npm` 이해 필요).
- **새 프로젝트 번들러 선택** → Webpack 대신 **Vite** 선택 (대규모 프로젝트에서도 개발 서버 구동과 수정 반영이 빠름).
- **GitHub 프로젝트를 처음 분석하거나 AI에게 질문할 때** → `gitingest`로 구조 요약 후 공식 문서 URL·버전을 함께 제공 (무작정 코드 생성 요청 시 버전 불일치로 오류가 나기 쉬움).

**🔎 스스로 이해 점검하기 (복습 체크 2문항)**

**Q1. React에서 사용자 정의 컴포넌트(예: `Profile`)의 첫 글자를 반드시 대문자로 작성해야 하는 이유는?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: `<div>`, `<button>` 같은 기본 HTML 태그와 개발자가 만든 컴포넌트를 구분하기 위해서다.
- **해설**: 소문자로 시작하면 React가 이를 컴포넌트가 아닌 일반 HTML 태그로 인식해 정상 렌더링되지 않는다.

</details>

**Q2. 팀원에게 React 프로젝트 압축 파일을 받아 `npm run dev`를 실행했는데 오류가 난다면 가장 먼저 확인·실행해야 할 명령어는?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: `npm install`
- **해설**: `node_modules` 폴더는 용량이 커서 공유 시 제외하는 경우가 많으므로, `package.json`에 기록된 라이브러리를 먼저 설치해야 개발 서버가 실행된다.

</details>