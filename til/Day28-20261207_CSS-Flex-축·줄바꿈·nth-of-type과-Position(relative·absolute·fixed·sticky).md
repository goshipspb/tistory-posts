CSS Flex의 주축·교차축과 `flex-wrap`, `nth-of-type` 선택자, 그리고 `position` 속성으로 배지와 고정 장바구니 패널을 배치한 기록이다.

---

## 1. 📌 오늘 배운 핵심 3줄 요약

- Flex는 기본이 가로 방향이며, `flex-direction: column`으로 주축을 세로로 바꾸고 `flex-wrap: wrap`으로 줄바꿈을 허용한다.
- 이미지 위에 `NEW`·`쿠폰` 배지를 겹칠 때는 **부모**에 `position: relative`, 겹칠 **자식**에 `position: absolute`를 준다.
- 화면에 늘 고정할 버튼은 `fixed`, 스크롤하다가 특정 위치에 닿으면 부모 안에서 따라붙는 박스는 `sticky`를 쓴다.

---

## 2. 💡 핵심 개념 정리

### Part 1. Flex 심화, `nth-of-type`, 공통 CSS 분리

**주축과 교차축, 그리고 `flex-wrap`**

Flex에서 **주축**(메인축)은 항목이 줄 서는 방향이고, **교차축**은 주축을 가로지르는 수직 방향이다. `justify-content`는 주축 정렬, `align-items`는 교차축 정렬을 담당한다.

| 속성 | 기본값 | 역할 |
| --- | --- | --- |
| `flex-direction` | `row` (가로) | `column`으로 바꾸면 주축이 세로가 됨 |
| `flex-wrap` | `nowrap` (줄바꿈 안 함) | `wrap`을 주면 넘치는 상자가 다음 줄로 내려감 |
| `justify-content` | `flex-start` | 주축 기준 정렬 (`center`, `space-between` 등) |
| `align-items` | `stretch` | 교차축 기준 정렬 (`flex-end`, `center` 등) |

Flex는 기본적으로 한 줄에 모든 자식을 구겨 넣으려 하므로, 여러 박스를 여러 줄로 배치하려면 `flex-wrap: wrap;`을 함께 쓴다. 또한 `.header`처럼 너비를 지정한 블록 상자는 `margin: 0 auto;`로 화면 가운데에 둘 수 있다.

**`nth-of-type(번호)` 선택자**

같은 부모 안에서 **같은 태그 종류끼리만** 순서를 세어 몇 번째 요소인지 선택한다. 예를 들어 `div`와 `p`가 섞여 있어도 `.box p:nth-of-type(1)`은 첫 번째 `<p>`만 고른다.

**공통 CSS 분리 (`공통CSS.css`)**

파일마다 `<style>` 안에 `* { margin: 0; padding: 0; box-sizing: border-box; }`를 반복해 적으면 중복이 늘어난다. 공통 규칙은 별도 `.css` 파일로 분리해 전체 페이지가 공유한다.

---

### Part 2. CSS `position`: 요소 위치 제어 5가지

모든 태그의 기본값은 `static`이다. `position`을 바꾸면 원래 흐름에서 벗어나거나 특정 기준점에 맞춰 위치를 옮길 수 있다.

| 값 | 기준점 | 원래 자리 유지 | 주요 쓰임새 |
| --- | --- | --- | --- |
| `static` | 기본 흐름 (블록/인라인) | 유지 | 일반 배치 (기본값) |
| `relative` | **원래 자기 위치** | 유지 | `absolute` 자식의 기준점 역할 |
| `absolute` | 가장 가까운 `relative` 조상 (없으면 `body`) | **자리 비우고 떠남** | 이미지 위 `NEW`·`쿠폰` 배지 겹치기 |
| `fixed` | **브라우저 화면(뷰포트)** | **자리 비우고 떠남** | 우측 하단 고정 `상담하기` 버튼 |
| `sticky` | 스크롤 위치 (`top` 등) + **부모 상자 범위** | 유지 | 스크롤 시 따라붙는 주문 예상 금액 창 |

**`relative` + `absolute` 배지 겹치기 원리**

```text
.product-card (position: relative)
+-------------------------------+
|  <img>                        |
|                               |
|             +--------------+  |
|             | 최대 15% 쿠폰 |  | <- span (position: absolute;
+-------------+--------------+--+    right: 10px; bottom: 10px;)
```

`absolute`만 주면 화면(`body`) 기준으로 이동해 카드가 여러 개일 때 엉뚱한 곳에 겹친다. 반드시 카드를 감싼 **상위 태그**(`.product-card`)에 `position: relative`를 주어야 각 카드 이미지 모서리 안에 스티커처럼 붙는다.

**`fixed` vs `sticky`**

`fixed`는 스크롤과 무관하게 뷰포트의 지정 좌표(`right: 50px; bottom: 50px;`)에 계속 떠 있다. 반면 `sticky`는 처음에는 제자리에 있다가 스크롤이 내려와 `top: 10px;` 위치에 닿으면 화면 상단에 붙어 따라오며, 부모 영역이 끝나면 함께 올라간다.

---

## 3. ⚠️ 안 될 때 바로 보는 실수 & 함정

### 🟡 의도와 다른 결과·배치 어긋남

**`position: absolute` 배지가 카드 밖 화면 구석으로 날아간다** → 겹칠 기준이 되는 **상위 부모 태그**에 `position: relative;`를 준다. (형제 태그에 주거나 빼먹으면 `body` 기준으로 붙는다.)

```css
.product-card { position: relative; width: 300px; height: 400px; }
.product-card span { position: absolute; right: 10px; bottom: 10px; }
```

**`position: sticky`를 줬는데 스크롤해도 따라오지 않는다** → `top: 10px;`처럼 붙을 기준 좌표를 반드시 적고, sticky 요소를 감싼 부모에 충분한 높이가 있는지 확인한다.

**`flex` 상자에서 박스가 10개인데 한 줄에 찌그러져서 나온다** → 부모에 `flex-wrap: wrap;`을 추가한다. (기본값이 `nowrap`이라 줄이 안 바뀐다.)

**CSS 너비 값에 `px` 단위를 빠뜨린다** → `width: 150;`이 아니라 `width: 150px;`처럼 단위를 붙인다.

**`<ul>` 안에 `<li>` 없이 `<select>`를 바로 넣는다** → `<li><select>...</select></li>`처럼 `<li>`로 감싸야 목록 구조와 Flex 간격이 바르게 먹는다.

**`nth-of-type(2)`가 두 번째 자식 요소를 고른다고 착각한다** → 부모 안의 모든 태그가 아니라 **같은 종류의 태그끼리만** 순서를 센다.

---

## 4. 💻 핵심 실습 코드 정리

### Flex 방향 전환과 줄바꿈 (`오전수업/A-flex.html`)

```css
.box {
  width: 200px;
  height: 200px;
}
.박스목록 {
  display: flex;
  flex-wrap: wrap;        /* 공간이 모자라면 다음 줄로 넘기기 */
  justify-content: center;
  height: 2000px;
}
.방향 {
  display: flex;
  flex-direction: column; /* 주축을 세로로 변경 */
  justify-content: center;
  align-items: flex-end;  /* 교차축(가로) 오른쪽 끝 정렬 */
}
.정렬 {
  justify-content: space-between;
}
```

### 헤더 양끝 정렬과 `nth-of-type` (`오전수업/B-flexTest 튜터님.html`, `C-셀렉트.html`)

```css
/* 공통CSS.css */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```

```html
<style>
  ul { list-style: none; }
  .header {
    display: flex;
    justify-content: space-between;
    width: 1000px;
    margin: 0 auto; /* 블록 요소 가로 가운데 정렬 */
    padding: 20px;
    border: 2px solid red;
  }
  .header ul {
    display: flex;
    gap: 20px;
  }
</style>

<header class="header">
  <ul>
    <li>홈</li>
    <li>추천</li>
    <li>집들이</li>
    <li>커뮤니티</li>
  </ul>
  <ul>
    <li>4</li>
    <li>세모모양</li>
    <li>
      <select>
        <option>질레트</option>
        <option>수향미</option>
      </select>
    </li>
  </ul>
</header>
```

```css
/* C-셀렉트.html: 같은 부모 안에서 같은 태그끼리만 순서 계산 */
.box p:nth-of-type(1) { color: red; }
.box div:nth-of-type(2) { background-color: lightgreen; }
```

### `relative` + `absolute` 상품 쿠폰 배지 (`태그위치2(relative,absolute).html`)

```html
<style>
  .product-card {
    position: relative; /* 자식 absolute의 기준점 */
    width: 300px;
    height: 400px;
  }
  .product-card img {
    width: 300px;
    height: 400px;
  }
  .product-card span {
    padding: 10px 8px;
    position: absolute; /* 줄 흐름에서 빠져 카드 위에 겹침 */
    right: 10px;
    bottom: 10px;
    background-color: pink;
    color: white;
    border-radius: 5px;
  }
</style>

<div class="product-card">
  <img src="https://example.com/product.jpg" alt="상품 이미지">
  <span>최대 15% 쿠폰</span>
</div>
```

### `fixed` 버튼과 `sticky` 장바구니 요약 박스 (`태그위치3(fixed).html`, `sticky실습.html`)

```css
/* 뷰포트 우측 하단에 항상 고정되는 상담 버튼 */
.btn {
  position: fixed;
  right: 50px;
  bottom: 50px;
}

/* 장바구니 우측 주문 예상 금액: 부모(.주문예상금액) 높이 안에서 sticky 동작 */
.outline {
  display: flex;
  height: 2500px;
  width: fit-content;
}
.주문예상금액 {
  height: 800px;
}
.가격과배송비 {
  position: sticky;
  top: 10px;
  padding: 20px;
  width: 200px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  background-color: white;
  border: 2px solid lightgray;
  border-radius: 10px;
}
```

---

## 5. 🛠️ 언제 뭘 쓸까 & 한계

- **여러 카드가 화면 폭을 넘길 때** → 부모에 `display: flex; flex-wrap: wrap;` (기본값 `nowrap`에서는 줄바꿈되지 않고 항목이 찌그러진다)
- **고정 폭 상자를 화면 가운데 둘 때** → `margin: 0 auto;` (`width`가 정해진 블록 요소에만 가로 중앙 정렬이 적용된다)
- **이미지 위에 배지·라벨을 겹칠 때** → 부모 `relative` + 자식 `absolute` (`absolute` 요소는 자리를 비우므로 다른 내용과 겹치지 않게 여백·위치를 잡아야 한다)
- **스크롤해도 화면에 붙일 때** → 뷰포트 전체 고정은 `fixed`, 특정 섹션 안에서만 따라오게 할 때는 `sticky` (`sticky`는 부모 높이가 충분히 크지 않으면 따라붙는 구간 없이 바로 지나간다)

**🔎 스스로 이해 점검하기 (복습 체크 2문항)**

**Q1. 상품 카드 3개에 `<span>최대 15% 쿠폰</span>`을 각각 이미지 오른쪽 아래에 겹치려는데, 모두 화면 맨 오른쪽 아래 한 곳에 겹쳐 버렸다. 무엇이 빠졌는가?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: 각 카드를 감싸는 부모(`.product-card`)에 `position: relative;`가 빠졌다.
- **해설**: `absolute` 요소는 조상 중 `relative`가 없으면 `body`를 기준으로 잡기 때문이다.

</details>

**Q2. `div`와 `p`가 번갈아 들어 있는 `.box` 안에서 `.box p:nth-of-type(1)`을 쓰면 어떤 요소가 선택되는가?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: `.box` 안에 있는 첫 번째 `<p>` 태그가 선택된다.
- **해설**: `nth-of-type`은 같은 부모 안에서 같은 종류의 태그(`p`)끼리만 순서를 센다.

</details>
