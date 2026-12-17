CSS 배경 이미지 속성과 px·%·rem 단위를 익히고, Flex와 시맨틱 태그로 포트폴리오의 헤더와 첫 화면을 만든 기록이다.

---

## 1. 📌 오늘 배운 핵심 3줄 요약

- 배경 이미지는 **높이가 있어야 보이고**, 배너는 보통 `cover` + `no-repeat` + `center` 조합을 쓴다.
- 단위는 px(고정), %(부모 기준), rem(루트 글자 크기의 배수) 세 가지를 구분해서 쓴다.
- 화면은 "누가 보는가"를 먼저 정하고, HTML 구조를 잡은 뒤 CSS를 입힌다.

---

## 2. 💡 핵심 개념 정리

### Part 1. CSS 파일 연결과 배경 이미지

**CSS 파일 분리**

같은 디자인을 여러 페이지에서 쓰려고 CSS를 별도 파일로 만들고, `<head>` 안의 `<link>` 태그로 연결한다. `rel="stylesheet"`는 연결하는 파일이 CSS라는 뜻이다.

```html
<link rel="stylesheet" href="background.css">
```

**배경 이미지**

`background-image: url('경로')`로 넣는다. 이때 상대 경로는 HTML이 아니라 **CSS 파일 위치가 기준**이다. 이미지는 보통 `img` 폴더에 모아둔다.

> 배경 이미지를 줄 때는 반드시 높이를 설정한다. 내용 없는 `div`는 높이가 0이라 이미지가 보이지 않는다.

**배경 속성 3가지**

| 속성 | 기본값 | 배너에서 자주 쓰는 값 |
| --- | --- | --- |
| `background-size` | `auto` (원본 크기) | `cover` |
| `background-repeat` | `repeat` (반복) | `no-repeat` |
| `background-position` | 왼쪽 위 | `center` |

**cover와 contain의 차이**

| 값 | 동작 | 단점 | 어울리는 곳 |
| --- | --- | --- | --- |
| `cover` | 상자를 빈틈없이 채움 | 일부가 잘림 | 배너, 대표 사진 |
| `contain` | 사진 전체를 보여줌 | 빈칸이 생김 | 로고, 상품 전체 |

### Part 2. 단위: px, %, rem

| 단위 | 기준 | 어울리는 곳 |
| --- | --- | --- |
| `px` | 고정값 | 버튼 높이, 아이콘, 작은 여백 |
| `%` | 부모 태그 | 칸 나누기, 막대그래프, 상품 사진 |
| `rem` | 루트(`html`) 글자 크기 | 반응형 크기·여백 |

**% 는 바로 위 부모가 기준**

뷰포트는 지금 브라우저에 보이는 화면 영역이다. `body`는 화면 너비를 채우므로, 바로 아래 상자의 50%는 화면의 약 절반이 된다. 그 안의 상자에 다시 50%를 주면 절반의 절반이 된다.

```text
|<----------- body 100% ----------->|
|<----- 50% ----->|
|<- 50% ->|
```

**rem은 배수**

`rem`의 r은 root다. 루트 글자 크기가 16px이면 `1rem`은 16px, `2rem`은 32px, `10rem`은 160px이다.

**미디어 쿼리**

화면 너비 같은 조건에 따라 다른 CSS를 적용하는 문법이다. 루트 글자 크기만 바꾸면 `rem`으로 만든 크기가 전부 따라 바뀐다.

| 화면 너비 | 루트 글자 크기 | `10rem` 상자 |
| --- | --- | --- |
| 740px 초과 | 16px | 160px |
| 740px 이하 | 12px | 120px |
| 400px 이하 | 8px | 80px |

### Part 3. 포트폴리오 기획과 HTML 구조

**기획: 누가 쓰나**

가장 먼저 정할 것은 사용자다. 오늘의 한 문장은 "채용 담당자가 1분 안에 내가 누구인지, 무엇을 할 수 있는지, 무엇을 만들었는지 알 수 있게"였다.

**MVP (꼭 필요한 최소 기능)**

| 영역 | 담을 내용 |
| --- | --- |
| Home | 사진, 이름, 한 줄 소개, 연락처 버튼 |
| About | 자기소개, 경력, 교육, 프로젝트 경험 |
| Skills | 기술 목록, 그 기술로 만든 것 |
| My work | 프로젝트 카드, GitHub 링크 |
| Contact (선택) | 이메일, GitHub, Notion |

**시맨틱 태그**

이름만 봐도 역할을 알 수 있는 태그다. `div`만 겹겹이 쌓는 것보다 구조를 찾기 쉽다.

```text
div.wrap
 ├─ header
 │   ├─ div.header-logo
 │   └─ nav.header-nav (메뉴)
 └─ main
     ├─ section#home
     ├─ section#about
     └─ section#contact
```

**앵커 이동**

`<a href="#about">`를 누르면 `id="about"`인 곳으로 이동한다. `id`는 문서에서 하나뿐이어야 하고, 공백을 쓸 수 없으며, 대소문자를 구분한다.

**메타 태그와 OG**

`description`은 검색엔진에 알려주는 페이지 설명이다. OG(Open Graph)는 카카오톡 같은 곳에 링크를 공유할 때 뜨는 미리보기의 제목·이미지·주소를 정한다.

**CDN과 CSS 순서**

CDN은 파일을 세계 여러 서버에 복사해 두고 가까운 곳에서 내려받게 하는 방식이다. 아이콘은 Bootstrap Icons를 CDN으로 연결했다.

> 내 CSS 파일은 외부 CSS보다 아래에 연결한다. 우선순위가 같으면 나중에 쓴 규칙이 이긴다.

### Part 4. 레이아웃, 변수, 이름 짓기

**고정 헤더**

`position: fixed`와 `top: 0`으로 스크롤해도 상단에 붙인다. 고정된 요소는 원래 흐름에서 빠지므로 너비를 `100%`로 지정하고, 아래 내용이 가려지지 않게 여백을 준다.

**Flex 정렬 복습**

주축은 항목이 나열되는 방향, 교차축은 그에 수직인 방향이다. `justify-content`는 주축, `align-items`는 교차축을 정렬한다. `flex-direction: column`이면 주축이 세로가 된다.

**공통 가운데 정렬**

`max-width: 1200px`은 그 이상 넓어지지 않게 하고, `margin: 0 auto`는 좌우 여백을 똑같이 나눠 가운데에 둔다. 클래스로 만들어 두면 여러 섹션에 붙여 쓸 수 있다.

**CSS 변수**

반복되는 값을 `:root`에 `--이름`으로 저장하고 `var(--이름)`으로 꺼내 쓴다. 시그니처 색을 바꿀 때 한 곳만 고치면 되고, 팀 작업에서 색 코드가 제각각이 되는 것도 막는다.

**BEM 이름 규칙**

클래스 이름을 `블록__요소--상태` 형태로 짓는 관례다. Block은 독립된 덩어리, Element는 그 안의 부분, Modifier는 상태나 종류다.

```text
product__button--large
product__card--sold-out
home__title--strong
```

**Lighthouse**

브라우저 개발자 도구(F12)에서 웹페이지를 검사해 점수와 개선점을 알려주는 도구다.

| 항목 | 확인하는 것 |
| --- | --- |
| 성능 | 중요한 내용이 얼마나 빨리 뜨는가 |
| 접근성 | 글자와 배경이 잘 구분되는가 등 |
| 권장사항 | 웹 개발의 기본 권장사항을 지켰는가 |
| 검색엔진 최적화(SEO) | 검색엔진이 이해할 기본 정보가 있는가 |

점수는 환경에 따라 달라질 수 있고, 100점이 문제가 전혀 없다는 뜻은 아니다.

---

## 3. ⚠️ 안 될 때 바로 보는 실수 & 함정

### 🟠 동작 무반응

**배경 이미지가 안 보인다** → 높이를 준다. (빈 `div`와 `section`은 높이가 0이다.)

```css
.banner {
  height: 500px;
  background-image: url('img/menu.jpg');
}
```

**메뉴를 눌러도 이동하지 않는다** → `href`에 `#id`를 쓴다. (`href=""`는 이동할 위치가 없다.)

```html
<a href="#about">About</a>
<section id="about"></section>
```

**`ul`에 `align-items: center`를 줘도 메뉴가 위에 붙어 있다** → 부모인 `header`에 준다. (`ul`의 높이가 글자 높이와 같아서 위아래로 움직일 빈 공간이 없다.)

```text
header에 center 없음    header에 center
+------+------+         +------+------+
| logo | ul   |         | logo |      |
| 40px |      |         | 40px | ul   |
+------+------+         +------+------+
```

```css
.header {
  display: flex;
  align-items: center; /* nav 전체를 세로 가운데로 */
}
```

### 🟡 의도와 다른 결과

**메뉴 글자색이 안 바뀐다** → `a`에 직접 색을 준다. (`a`는 브라우저 기본 색이 있어서 부모의 색을 물려받지 않는다.)

```css
.header-nav a {
  color: #ffffff;
}
```

**고정 헤더가 첫 화면 내용을 가린다** → 첫 섹션에 위쪽 여백을 준다. (`fixed` 요소는 자리를 차지하지 않는다.)

```css
#home {
  padding-top: 6rem;
}
```

**400px 이하 스타일이 적용되지 않는다** → 740px 규칙보다 아래에 쓴다. (400px 화면은 두 조건에 모두 해당해 나중 규칙이 이긴다.)

```css
@media (max-width: 740px) { * { font-size: 12px; } }
@media (max-width: 400px) { * { font-size: 8px; } }
```

**`h1`과 본문 글자 크기가 똑같다** → 기준 크기는 `*` 대신 `html`에 준다. (`*`는 모든 태그의 글자 크기를 하나로 덮어쓴다.)

```css
html {
  font-size: 16px;
}
```

---

## 4. 💻 핵심 실습 코드 정리

### 배경 배너

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box; /* 너비에 padding과 border 포함 */
}

.banner {
  height: 500px;                      /* 높이가 있어야 보인다 */
  background-image: url('img/menu.jpg');
  background-size: cover;             /* 빈틈없이 채우기 */
  background-repeat: no-repeat;       /* 반복하지 않기 */
  background-position: center;        /* 사진 가운데를 보여주기 */
}
```

### 단위 비교

```html
<div class="rem-box"></div>

<div class="percent">
  <div class="percent-inner"></div>
</div>

<button class="fixed-button">고정된 버튼</button>
```

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-size: 16px; /* rem 계산의 기준 */
}

.fixed-button {
  height: 40px; /* 화면이 바뀌어도 고정 */
  padding: 4px;
}

.percent {
  width: 50%; /* 부모(body)의 절반 */
  height: 200px;
  background-color: royalblue;
}

.percent-inner {
  width: 50%; /* 부모(.percent)의 절반 */
  height: 200px;
  background-color: mediumspringgreen;
}

.rem-box {
  width: 10rem; /* 16px × 10 = 160px */
  height: 10rem;
  background-color: pink;
}

@media (max-width: 740px) {
  * { font-size: 12px; } /* .rem-box는 120px */
}

@media (max-width: 400px) {
  * { font-size: 8px; } /* .rem-box는 80px */
}
```

### 포트폴리오 HTML

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="커비의 포트폴리오">

  <!-- 링크 공유 미리보기 (주소는 배포 후 교체) -->
  <meta property="og:title" content="커비 포트폴리오">
  <meta property="og:type" content="website">
  <meta property="og:url" content="https://example.com">
  <meta property="og:image" content="https://example.com/preview.jpg">

  <title>Portfolio</title>

  <!-- 외부 CSS 먼저, 내 CSS는 마지막 -->
  <link rel="stylesheet"
        href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.13.1/font/bootstrap-icons.min.css">
  <link rel="stylesheet" href="main.css">
</head>
<body>
  <div class="wrap">
    <header class="header">
      <div class="header-logo">
        <img src="img/profile.jpg" alt="프로필 사진">
        <h1>커비</h1>
      </div>
      <nav class="header-nav">
        <ul>
          <li><a href="#home">Home</a></li>
          <li><a href="#about">About</a></li>
          <li><a href="#skills">Skills</a></li>
          <li><a href="#my-work">My work</a></li>
          <li><a href="#testimonial">Testimonial</a></li>
        </ul>
      </nav>
    </header>

    <main>
      <section id="home" class="max-container">
        <h2>안녕하세요! 잘 부탁드립니다</h2>
        <p><span class="home__title--strong">PERFECT</span> 커비</p>
        <p>AI·AX 풀스택 엔지니어</p>
        <a href="#contact">contact</a>
      </section>
      <section id="about" class="max-container">자기소개</section>
      <section id="skills" class="max-container"></section>
      <section id="my-work" class="max-container"></section>
      <section id="testimonial" class="max-container"></section>
      <section id="contact" class="max-container">
        <h2>연락처</h2>
      </section>
    </main>
  </div>
</body>
</html>
```

### 포트폴리오 CSS

```css
/* CSS 변수: 선언만 해 두고 다음 단계에서 적용 */
:root {
  --color-black: #050a13;
  --color-white: #ffffff;
  --color-blue: #03e8f9;
  --color-primary: var(--color-black); /* 사이트 기본색 */
  --color-accent: var(--color-blue);   /* 강조색 */
}

/* 초기화 */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-size: 16px;
}
ul { list-style: none; }        /* 목록 점 제거 */
a { text-decoration: none; }    /* 밑줄 제거 */
button { border: none; }

/* 공통 가운데 정렬 */
.max-container {
  max-width: 1200px;
  margin: 0 auto;
}

/* 헤더 */
.header {
  width: 100%;
  position: fixed;
  top: 0;
  display: flex;
  justify-content: space-between; /* 로고와 메뉴를 양끝으로 */
  align-items: center;
  padding: 1rem;
  color: #ffffff;
  background-color: #1983fb;
}
.header-logo {
  display: flex;
  align-items: center;
  gap: 1rem;
}
.header-logo img {
  width: 2.5rem;
  height: 2.5rem;
  border-radius: 1rem;
}
.header-nav ul {
  display: flex;
  gap: 2rem;
}
.header-nav a { color: #ffffff; }

/* 첫 화면 */
#home {
  height: 25rem;
  padding-top: 6rem;       /* 고정 헤더에 가리지 않게 */
  display: flex;
  flex-direction: column;  /* 위에서 아래로 */
  justify-content: center; /* 세로 가운데 */
  align-items: center;     /* 가로 가운데 */
}
#home a {
  margin-top: 1rem;
  padding: 0.5rem 1rem;
  color: #ffffff;
  background-color: black;
  border: 2px solid red;
  border-radius: 0.5rem;
}

#about {
  height: 25rem;
  background-color: lightskyblue;
}

.home__title--strong {
  font-size: 2rem;
  font-weight: bold;
}
```

---

## 5. 🛠️ 언제 뭘 쓸까 & 한계

- **배너 이미지** → `cover` (빈틈은 없지만 가장자리가 잘릴 수 있다)
- **절대 변하면 안 되는 크기** → `px` (화면 전체 너비에 쓰면 모바일에서 넘친다)
- **화면에 따라 함께 줄어야 하는 크기** → `rem` (루트를 px로 고정하면 사용자의 브라우저 글자 크기 설정은 반영되지 않는다)
- **가로 가운데 정렬만 필요** → `text-align: center` (세로까지 맞추려면 Flex가 편하다)
- **AI에게 화면을 부탁할 때** → HTML 구조 먼저, CSS는 다음, 한 영역씩 (한 번에 맡기면 멀쩡한 부분까지 바뀔 수 있다)

**🔎 스스로 이해 점검하기 (복습 체크 2문항)**

**Q1. 루트 글자 크기가 12px일 때 `10rem`은 몇 px인가?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: 120px
- **해설**: `rem`은 루트 글자 크기의 배수이므로 12 × 10이다.

</details>

**Q2. 너비 600px 상자 안의 상자가 50%이고, 그 안의 상자도 50%라면 가장 안쪽 너비는?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: 150px
- **해설**: %는 바로 위 부모가 기준이라 600 → 300 → 150이 된다.

</details>
