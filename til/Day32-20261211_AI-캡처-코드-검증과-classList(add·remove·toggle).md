캡처 한 장으로 AI에게 카페 주문 화면을 만들게 한 뒤 오동작을 직접 찾아 고쳐 보고, 클릭할 때 디자인을 붙였다 떼는 JavaScript classList(add·remove·toggle)를 익힌 하루의 기록이다.

---

## 1. 📌 오늘 배운 핵심 3줄 요약

- 캡처 이미지만 AI에 넣으면 **모양은 똑같아도 동작이 틀리는** 코드가 나온다. 하나씩 눌러 보고, 값을 기억하는 JavaScript에서 고칠 곳을 직접 찾아 그 부분만 수정 요청하는 검증 능력이 필요하다.
- 코드를 직접 치지 않더라도 **누가 · 언제 · 누구를 · 무엇을** 네 단어와 쓸 도구 이름(`querySelector`, `toggle` 등)만 적어 주면 AI 결과의 질이 크게 달라진다.
- `classList`는 요소의 클래스 이름표 목록이다. `add`로 붙이고 `remove`로 떼며, 둘을 합친 `toggle`은 한 번 누르면 켜지고 다시 누르면 꺼지는 스위치처럼 동작한다.

---

## 2. 💡 핵심 개념 정리

### Part 1. AI가 만든 코드 검증하기

**캡처 한 장 프롬프트의 결과**

카페 음료 옵션 화면(HOT/ICED, 사이즈, 샷 추가, 담기, 장바구니)을 캡처해 "이대로 만들어줘"라고만 입력하면 겉모습은 거의 똑같이 나온다. 수업에서는 HTML을 이미 배운 뒤라 HTML·CSS·JavaScript로 나왔지만, 아무 배경 없이 요청하면 React나 Next 코드로 나오는 경우도 많다고 했다. 문제는 직접 실행해 보면 동작이 어긋난다는 점이다.

| 확인 항목 | 캡처만 넣고 나온 AI 코드의 증상 |
|---|---|
| HOT/ICED 클릭 | 모양은 같은데 눌러도 반응 없음 (완성본은 이미지·이름이 바뀜) |
| 장바구니 시작 숫자 | 처음부터 1로 시작 (0이어야 함) |
| 담기 버튼 | 클래스명이 `close`, 알림은 "상품 선택을 취소합니다" |
| 샷 `+` 버튼 | 5샷에서 아무 안내 없이 멈춤 |
| 하트 클릭 | 검은 큰 하트가 작아지고 두 번째 클릭에는 회색이 됨 |
| 장바구니 이동 | 완성본은 화면이 넘어가는데 AI 코드는 이동하지 않음 |

> 캡처는 모양만 전달한다. 어떤 클릭에 무엇이 바뀌는지는 전달하지 못하므로 동작은 사람이 하나씩 눌러서 확인해야 한다.

**HTML · CSS · JavaScript의 역할 구분**

고칠 곳을 찾으려면 세 언어가 맡은 일을 알아야 어디를 열지 정해진다.

| 언어 | 하는 일 | 못 하는 일 |
|---|---|---|
| HTML | 화면의 뼈대(구조) | 저장, 디자인, 동작 |
| CSS | 색·크기 같은 꾸미기 | 값 저장, 값 비교, 행동 |
| JavaScript | 값을 저장하고 클릭에 반응 | (화면 틀은 HTML이 담당) |

**고칠 곳을 찾는 순서**

```text
증상: 장바구니가 1로 시작한다
   │
   ▼
값을 기억하는 곳은 JavaScript
   │
   ▼
<script>에서 cart, cartCount 검색
   │
   ▼
let cart = 1  →  0 으로 수정
   │
   ▼
저장 → F5 → 눌러서 다시 확인
```

코드를 직접 치지 않더라도 "어디를 바꿔야 하는지"까지 찾을 수 있으면 AI를 비서처럼 부릴 수 있다는 것이 수업의 기준이었다. 간단한 수정은 직접 하는 쪽이 AI 비용도, 기다리는 시간도 아낀다.

**`getElementById`에서 `querySelector`로**

AI는 학습 데이터 때문에 옛 방식을 줄 때가 있다. 옛 방식은 이름은 직관적이지만 기준마다 함수가 달라 외울 것이 많다. 요즘 표준은 CSS 선택자 문법 하나로 모두 찾는 `querySelector`다. 이런 코드를 보면 "위 코드의 getElementById를 querySelector로 변경해 줘"처럼 바꿀 부분만 지정해 요청한다.

| 찾는 기준 | 옛 방식 | 표준 방식 |
|---|---|---|
| 아이디 | `getElementById('cartCount')` | `querySelector('#cartCount')` |
| 클래스 | `getElementsByClassName('size')` | `querySelectorAll('.size')` |
| 태그 | `getElementsByTagName('button')` | `querySelectorAll('button')` |

**프롬프트 4단어: 누가 · 언제 · 누구를 · 무엇을**

코드가 어렵다면 이 네 가지만 채워도 된다. 쓸 언어와 도구까지 덧붙이면 결과의 질이 크게 달라진다.

| 질문 | 하트 버튼 예시 |
|---|---|
| 누가 | 하트 버튼 |
| 언제 | 클릭했을 때 |
| 누구를(바뀌는 대상) | 버튼 안의 하트 글자 |
| 무엇을 | 빨간색으로 바꾼다 |

**수정 요청은 작게, 하나씩**

문제를 하나 찾을 때마다 전체 코드를 다시 달라고 하면 토큰 사용량이 크게 늘어난다. 메인·회원·결제 화면까지 커지면 비용 부담이 더 커진다. 수업에서 Gemini에 실제로 요청한 문장은 아래처럼 한 번에 하나씩이었다.

- "주문하기 눌렀을 때 주문이 완료되었습니다. 아래 총 금액은 없애 줘"
- "현재 코드에서 주문하고 나면 장바구니 메뉴는 삭제해 줘"
- "장바구니 비었습니다 밑에 아이스 아메리카노 담기 버튼 없애 주고"
- "최소 높이 설정해 줘"

> 문제를 발견하면 고칠 부분만 찾아 그 부분만 요청한다. 같은 요청도 모델마다 알아듣는 정도가 달라서 결과를 비교하며 확인해야 한다.

**반응형과 `rem`**

화면 너비가 좁아질 때 스타일을 바꾸는 규칙이 미디어 쿼리다(수업 코드는 `max-width: 380px`). 픽셀로 일일이 줄이면 바꿀 곳이 끝없이 늘어나므로 "기본 브라우저 사이즈를 16px로 고정하고 rem 단위로 변경해 줘"라고 요청하면 수정 범위가 크게 줄어든다.

**AI는 요청하지 않은 것까지 가져온다**

Gemini에 장바구니 화면 캡처를 줬더니 요청하지 않은 Tailwind CSS와 구글 폰트, 애니메이션까지 넣어 왔다. 아래쪽 구분선이 빠졌고, 주문 완료 창에 굳이 총 금액을 띄웠으며, 주문 뒤에도 장바구니가 비워지지 않았다. AI는 학습한 내용을 기준으로 알아서 판단하므로 의도와 다를 수 있다는 전제로 읽어야 한다. 참고로 Tailwind는 클래스 이름을 붙이는 것만으로 디자인을 완성하는 방식이며, 실무에서 매우 많이 쓴다는 설명이 있었다.

### Part 2. `classList`로 디자인 붙였다 떼기

**classList: 클래스 이름표 목록**

`classList`는 한 요소에 붙은 CSS 클래스 이름표 목록이다. 명찰을 달았다 뗐다 하듯 이름표를 붙이면 그 클래스의 디자인이 적용되고, 떼면 사라진다. HOT을 떼고 ICED를 붙이는 식의 디자인 전환이 이 원리다.

```text
<span id="heart">          ♡ 기본
   │ classList.add('on')
   ▼
<span id="heart" class="on"> ♥ 빨강
   │ classList.remove('on')
   ▼
class 가 없어져 기본 디자인으로 복귀
```

**왜 JavaScript가 필요한가**

CSS의 `:active`는 마우스를 누르는 동안만 적용되고 떼면 원래대로 돌아간다. 한 번 클릭한 상태를 유지하려면 클릭에 반응하는 JavaScript가 클래스를 붙여야 한다. 붙은 결과는 F12 개발자 도구의 요소(Elements) 탭에서 `span` 태그를 열어 두고 버튼을 눌러 보면 `class="on"`이 생겼다 사라지는 것으로 확인할 수 있다.

**`document`와 `querySelector`**

`document`는 현재 열려 있는 내 HTML 파일이고, `querySelector`는 그 안에서 대상을 찾는 도구다. 바꾸기 전에 먼저 찾아서 변수에 담아 두는 순서를 지킨다.

**`add` · `remove` · `toggle`**

| 코드 | 의미 | 비유 |
|---|---|---|
| `classList.add('on')` | 이름표 붙이기 | 켜기 |
| `classList.remove('on')` | 이름표 떼기 | 끄기 |
| `classList.toggle('on')` | 있으면 떼고 없으면 붙이기 | 스위치 |

`toggle`은 `add`와 `remove`를 합친 것이다. `toggle`이 없다면 "지금 `on`이 붙어 있니?"를 확인하는 `if`문을 직접 써야 한다. 다크 모드나 카카오톡 알림 설정의 슬라이드 스위치가 이 방식이다. 외우기 어렵다면 AI에게 "HTML, JavaScript로 해 주고 디자인은 toggle 기준으로 해 줘"라고만 적어도 원하는 결과를 더 빨리 얻는다.

> 오늘 기억할 단어는 세 개다. `document`가 무엇인지, `querySelector`가 무엇인지, `toggle`이 무엇인지만 알면 AI가 준 코드를 읽고 고칠 곳을 찾을 수 있다.

---

## 3. ⚠️ 안 될 때 바로 보는 실수 & 함정

**🟠 실행 중단·동작 무반응**

- 샷 `+`를 계속 눌러도 5샷에서 아무 반응이 없다 → 한도에 닿으면 이유를 알려 주는 메시지를 넣는다 (고객은 반응이 없으면 고장 났다고 느끼고 다른 앱으로 간다)

```javascript
function changeShot(value) {
  // 최대 5샷에 닿으면 안내 문구를 먼저 보여 줌
  if (value > 0 && shot >= 5) {
    alert('최대 5샷까지만 추가할 수 있습니다.')
    return
  }
  shot += value
  if (shot < 0) shot = 0
  document.querySelector('#shotCount').textContent = shot
  updatePrice()
}
```

- HOT/ICED를 눌러도 화면이 안 바뀐다 → 그 버튼의 `onclick`과 연결된 함수만 찾아 수정 요청한다 (겉모습은 같아도 동작 연결이 빠졌을 수 있음)

**🟡 의도와 다른 결과·배치 어긋남**

- 장바구니가 시작부터 1로 나온다 → 초기값을 0으로 고친다 (값은 HTML이 아니라 JavaScript 변수가 기억하므로 `<script>`를 수정)

```javascript
let cart = 0 // 처음 들어왔을 때 장바구니는 비어 있어야 한다
```

- 담기 버튼을 눌렀는데 "상품 선택을 취소합니다"가 나온다 → 알림 문구와 클래스명을 의도에 맞게 바꾼다 (AI가 `close`라는 이름을 임의로 붙였고, 이름만 바꾸면 디자인이 사라질 수 있어 CSS의 같은 클래스명도 함께 바꿔야 함)

```html
<button class="cart-btn" onclick="alert('상품 선택을 추가합니다.')">
  담기
</button>
```

- 하트에 `background-color`를 줬더니 칸 전체가 칠해져 하트가 가려진다 → 배경색 대신 글자색(`color`)을 쓴다 (배경색은 글자 모양이 아니라 `span` 박스 전체에 적용됨)

```css
.on {
  color: red; /* background-color: aqua 는 박스 전체가 칠해짐 */
}
```

**⚪ 작업 습관·환경**

- 문제를 발견할 때마다 코드 전체를 다시 요청한다 → 고칠 부분만 찾아서 하나씩 요청한다 (전체 코드를 주고받을수록 토큰 사용량이 늘어난다)
- AI가 준 코드를 믿고 그대로 쓴다 → 복사해 직접 저장하고 Live Server로 실행해 버튼마다 눌러 본다 (모양이 같아도 동작·클래스명·라이브러리가 다를 수 있다)
- 요청하지 않은 라이브러리가 섞여 들어온다 → `<head>`와 `<script src>`를 훑어 확인한다 (Tailwind, 구글 폰트가 대표적)
- 결제 화면을 만들 때 결제 성공만 처리한다 → 결제 취소와 중간에 끊긴 경우의 처리까지 알고 있어야 한다 (포트원 같은 서비스의 API를 쓰면 결제창 자체는 금방 열리지만 완성도는 예외 처리에서 갈린다)

---

## 4. 💻 핵심 실습 코드 정리

### A. 디자인 붙이기: 카페 아메리카노 옵션 화면

HOT/ICED, 사이즈, 샷 개수에 따라 클래스와 가격을 바꾸는 JavaScript 핵심부다.

```javascript
// 기본 가격 및 옵션
let basePrice = 5000
let shot = 0
let cart = 0 // 처음에는 장바구니가 비어 있다

// HOT / ICED 선택: 모든 버튼에서 active를 떼고, 선택한 버튼에만 붙인다
function selectTemp(temp) {
  const buttons = document.querySelectorAll('.temperature button')
  buttons.forEach(btn => {
    btn.classList.remove('active')
  })

  const productImage = document.querySelector('#productImage')
  const productName = document.querySelector('#productName')

  if (temp === 'HOT') {
    buttons[0].classList.add('active')
    productImage.textContent = '☕'
    productName.textContent = '카페 아메리카노'
  } else {
    buttons[1].classList.add('active')
    productImage.textContent = '🥤'
    productName.textContent = '아이스 카페 아메리카노'
  }
}

// 사이즈 선택: 클릭한 버튼(button)에만 active를 옮기고 가격을 갱신
function selectSize(button, price) {
  document.querySelectorAll('.size').forEach(btn => {
    btn.classList.remove('active')
  })
  button.classList.add('active')
  basePrice = price
  updatePrice()
}

// 가격 계산: 기본 가격 + 샷 개수 x 500원
function updatePrice() {
  const total = basePrice + (shot * 500)
  document.querySelector('#price').textContent =
    total.toLocaleString('ko-KR') + '원' // 5000 -> '5,000원'
}

// 장바구니: 상단 아이콘과 하단 버튼 숫자를 함께 갱신
function addCart() {
  cart++
  document.querySelector('#cartCount').textContent = cart
  document.querySelector('#bottomCart').textContent = cart
  alert('장바구니에 담았습니다!')
}
```

### A-2. 디자인 붙이기 2: 장바구니 화면

삭제 버튼이 여러 개여도 목록 전체에 클릭 이벤트를 한 번만 걸고, 클릭된 대상에 `remove-btn` 클래스가 붙어 있는지 확인해 처리한다.

```javascript
const itemContainer = document.querySelector('#itemContainer')
const totalPriceEl = document.querySelector('#totalPrice')

// 총 주문 금액 다시 계산: 각 항목의 data-price 값을 더한다
function updateTotalPrice() {
  const items = itemContainer.querySelectorAll('.cart-item')
  let total = 0
  items.forEach(item => {
    total += Number(item.dataset.price) // 문자열을 숫자로 바꿔 더함
  })
  totalPriceEl.textContent = total.toLocaleString('ko-KR') + '원'

  // 모두 지웠다면 빈 장바구니 문구를 보여 준다
  if (items.length === 0) {
    itemContainer.innerHTML =
      '<li class="empty-message">장바구니에 담긴 음료가 없습니다.</li>'
  }
}

// 삭제(✕) 클릭: remove-btn이 붙은 곳이면 가장 가까운 .cart-item 한 줄을 지운다
itemContainer.addEventListener('click', (e) => {
  if (e.target.classList.contains('remove-btn')) {
    e.target.closest('.cart-item').remove()
    updateTotalPrice()
  }
})
```

### B. classListTest: 하트 버튼

```html
<style>
  /* 시작하는 디자인 */
  .like { font-size: 3rem; }
  /* 끝나는 디자인 */
  .on { color: red; }
</style>

<!-- 1. 누르면 안의 하트에 on 클래스를 붙인다 -->
<button class="like" onclick="
  // 하트 span 찾기
  let 찾은태그 = document.querySelector('#heart')
  // 이름표 붙이기
  찾은태그.classList.add('on')
"><span id="heart">♡</span></button>

<!-- 2. 하트 떼기: on 클래스를 뗀다 -->
<button onclick="
  let 찾은태그2 = document.querySelector('#heart')
  찾은태그2.classList.remove('on')
">하트떼기</button>

<!-- 3. add와 remove를 합친 toggle: 있으면 떼고 없으면 붙인다 -->
<button onclick="
  let 찾은태그3 = document.querySelector('#heart')
  찾은태그3.classList.toggle('on')
">하트 토글</button>
```

---

## 5. 🛠️ 언제 뭘 쓸까 & 한계 (실무 선택 기준)

- 화면 시안을 AI에 줄 때 → 캡처 한 장보다 HTML 구조, CSS, JavaScript 순으로 나눠 요청한다 (결과를 검증하고 고치기 쉽다)
- 요청이 막막할 때 → 누가·언제·누구를·무엇을 네 단어와 쓸 도구 이름만이라도 적는다 (결과의 질이 크게 달라진다)
- 클릭한 뒤에도 디자인을 유지해야 할 때 → `classList`로 클래스를 붙이고 뗀다 (`:active`는 누르는 동안만 유지)
- 한 번 누르면 켜지고 다시 누르면 꺼지는 UI → `toggle` (다크 모드, 알림 스위치. 상태가 세 가지 이상이면 `add`·`remove`와 조건문을 함께 써야 함)
- 오류를 찾았을 때 → 고칠 부분만 하나씩 요청한다 (전체 코드를 매번 주고받으면 토큰 비용이 커짐)
- AI의 역할 → 맹신하지 않고 비서로 쓴다 (복사해서 직접 실행하고 검증하는 단계까지는 사람의 몫)

**🔎 스스로 이해 점검하기 (복습 체크 2문항)**

**Q1. AI가 만든 장바구니 화면이 처음부터 1로 시작한다. 어디를 열어서 무엇을 확인해야 하는가?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: `<script>` 안에서 장바구니 값을 담은 변수(`cart`)와 화면 숫자를 바꾸는 `cartCount`를 검색해 초기값을 0으로 고친다.
- **해설**: HTML은 구조, CSS는 꾸미기만 맡고 값을 기억하는 일은 JavaScript가 하므로, 값이 틀리면 JavaScript에서 찾는다.

</details>

**Q2. 하트 버튼을 누를 때마다 빨강과 기본이 번갈아 바뀌게 하고 싶다. `add`와 `remove` 대신 쓸 수 있는 한 줄 코드는?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: `찾은태그.classList.toggle('on')`
- **해설**: `toggle`은 클래스가 이미 붙어 있으면 떼고 없으면 붙인다. `add`와 `remove`에 `if`문을 더한 동작을 한 줄로 처리한다.

</details>
