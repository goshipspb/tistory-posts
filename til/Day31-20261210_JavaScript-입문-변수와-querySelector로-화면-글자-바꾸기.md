클릭에 반응하는 JavaScript의 기본 틀(누구를·언제·무엇을)과 변수, querySelector, textContent로 화면 글자를 바꿔 수량·구독 버튼을 만든 기록이다.

---

## 1. 📌 오늘 배운 핵심 3줄 요약

- JavaScript는 사람이 행동했을 때 화면이 반응하게 만드는 **동작**이고, 코드는 늘 **누구를 · 언제 · 무엇을** 세 칸으로 나눠 생각한다.
- 변수(`let`)는 값을 저장하는 공간이다. 클릭 안에 만들면 매번 초기화되므로, 누적하려면 `<script>` 태그에 만든다.
- 화면 글자를 바꾸려면 `document.querySelector`로 태그를 찾고 `textContent`로 내용을 바꾼다. `console.log`는 개발자만 보는 확인창이다.

---

## 2. 💡 핵심 개념 정리

### Part 1. JavaScript 시작하기

**HTML · CSS · JavaScript의 역할**

웹 화면은 세 가지가 나눠서 만든다. 오늘부터는 마지막 줄의 동작을 다룬다.

| 언어 | 맡은 일 | 비유 |
| --- | --- | --- |
| HTML | 화면의 뼈대(구조) | 몸 |
| CSS | 색·크기 꾸미기 | 옷 |
| JavaScript | 클릭 같은 행동에 반응하고 값을 저장 | 두뇌 |

**`onclick`과 `alert`**

`onclick`은 "클릭하면 이 코드를 실행하라"는 태그 속성이다. `alert('글자')`는 브라우저에 팝업창을 띄운다. `p`, `div`, `button` 어떤 태그에도 달 수 있다.

**누구를 · 언제 · 무엇을**

JavaScript 코드는 이 세 칸으로 정리하면 쉬워진다. AI에게 요청할 때도 같은 틀을 쓴다.

| 칸 | 질문 | div 박스 예시 |
| --- | --- | --- |
| 누구를 | 어느 태그에 | div 태그 |
| 언제 | 어떤 행동을 하면 | 마우스로 클릭하면 |
| 무엇을 | 무엇을 실행하나 | 팝업창 띄우기 |

> 바뀌는 대상이 따로 있으면 "누구를"이 두 개다. 누르는 태그(버튼)와 바뀌는 태그(숫자 글자)를 따로 적는다.

### Part 2. 변수와 상태 기억

**변수**

변수는 값을 저장하는 공간이다. 숫자를 세고, 글자를 읽고, 바꿀 수 있어서 좋아요 수, 다크 모드, 찜하기처럼 **상태를 기억**하는 기능에 쓴다.

```javascript
let count = 0          // 1. 기억할 공간 만들기
count = count + 1      // 2. 오른쪽을 먼저 계산해서 왼쪽에 저장
```

`=`는 "같다"가 아니라 **오른쪽을 계산해서 왼쪽에 저장**하라는 뜻이다. 변수와 숫자는 타입에 상관없이 더할 수 있다.

**`console.log`: 개발자 확인창**

결과를 보여주는 방법은 두 가지다. `console.log`는 `F12`의 콘솔에만 찍히는 개발자용이고, 고객이 보는 화면을 바꾸려면 태그의 내용을 직접 바꿔야 한다.

**변수를 어디에 만드나**

클릭 코드 안에 `let`을 쓰면 클릭할 때마다 코드가 처음부터 다시 실행되어 값이 계속 0으로 돌아간다. `<script>` 태그는 파일이 열릴 때 한 번만 실행되므로, 거기에 만든 변수는 새로고침 전까지 값을 유지한다.

```text
[onclick 안에 let]
클릭1 0 만들기 → +1 → 1
클릭2 0 만들기 → +1 → 1 초기화

[script 태그에 let]
처음 한 번 0 만들기
클릭1 +1 → 1
클릭2 +1 → 2 누적
```

새로고침하면 `<script>`의 변수도 처음으로 돌아간다. 새로고침해도 남기려면 데이터베이스나 브라우저 스토리지에 저장해야 한다.

### Part 3. 태그 찾아서 화면 바꾸기

**`document`와 `querySelector`**

`document`는 현재 열려 있는 HTML 파일이고, `querySelector`는 그 안에서 CSS 선택자로 태그를 찾는 도구다. 찾은 태그는 변수에 담아 쓴다.

| 찾는 기준 | 선택자 | 예시 |
| --- | --- | --- |
| 아이디 | `#이름` | `querySelector('#subscriber-count')` |
| 클래스 | `.이름` | `querySelector('.box1')` |

**`textContent`: 내용 바꾸기**

찾은 태그의 `textContent`에 값을 넣으면 화면의 글자가 바뀐다. 화면 반영은 항상 같은 순서를 따른다.

```text
클릭
 │
 ▼
변수 +1 (처리)
 │
 ▼
querySelector 로 태그 찾기
 │
 ▼
textContent = 변수 (변경)
```

**`style`로 색 바꾸기**

찾은 태그의 `style.backgroundColor = '색'`으로 배경색도 바꿀 수 있다. 구독 버튼을 눌렀을 때 회색으로 바꾸는 데 썼다.

**`if` / `else`로 상태 오가기**

구독처럼 두 상태를 오가는 버튼은 상태를 글자 변수(`'구독'`, `'구독중'`)에 저장하고, `if`로 지금 상태를 확인해서 갈라 처리한다.

**`toLocaleString()`**

숫자 `12900`을 `12,900`처럼 천 단위 쉼표가 붙은 글자로 바꾼다.

**AI 시대의 세 가지 생각 틀**

수업 중 코드를 직접 치지 않더라도 AI를 부리려면 아래 틀로 요청하는 연습이 필요하다고 정리했다.

| 생각 틀 | 묻는 것 |
| --- | --- |
| 구조적 사고 (UML) | 무엇이 필요하고 각각 무슨 일을 하나 |
| 절차적 사고 (Scratch) | 언제 어떤 순서로 움직이나 (순서·조건·반복·이벤트) |
| 구현적 사고 (Python) | 실제로 어떻게 쓰이나 (오류 처리·테스트·함수) |

---

## 3. ⚠️ 안 될 때 바로 보는 실수 & 함정

**🟠 실행 중단·동작 무반응**

- 숫자가 늘지 않고 계속 1이다 → 변수를 `<script>` 태그로 옮긴다 (원인: 클릭 코드 안의 `let`이 클릭마다 0부터 다시 만들어짐)

```html
<script>
  let likeCount = 0   // 파일이 열릴 때 한 번만 만든다
</script>
<button onclick="
  likeCount = likeCount + 1
  console.log('좋아요 수:', likeCount)
">♥</button>
```

- 콘솔에는 값이 올라가는데 화면은 그대로다 → 태그를 찾아 `textContent`를 바꾼다 (원인: `console.log`는 개발자 확인창이라 고객 화면은 안 바뀜)
- 태그를 못 찾는다 → 아이디는 `#`, 클래스는 `.`를 앞에 붙였는지 확인한다 (원인: 선택자 기호가 없으면 그 이름의 태그를 찾음)

**🟡 의도와 다른 결과·배치 어긋남**

- 새로고침했더니 숫자가 처음으로 돌아간다 → 정상 동작이다 (이유: 변수는 새로고침 전까지만 유지되므로, 남기려면 데이터베이스나 스토리지 필요)
- 수량이 0 밑으로 내려간다 → `-` 버튼에 `if (quantity > 0)` 조건을 건다 (원인: 빼기 코드에 한계 검사가 없음)

**⚪ 작업 습관·환경**

- AI에게 "만들어줘"만 입력한다 → 누구를·언제·무엇을과 조건(쓸 언어, 주석 유무)을 함께 적는다 (이유: 요청이 구체적일수록 의도에 맞는 코드가 나옴)

---

## 4. 💻 핵심 실습 코드 정리

### A. 클릭하면 팝업 띄우기

```html
<!-- 누구를: div 박스 / 언제: 클릭하면 / 무엇을: 팝업창 -->
<div class="box" onclick="alert('div도 눌리네?')"></div>

<button onclick="alert('눌렀니?')">눌러봐</button>
<button onclick="alert('안녕하니?')">안녕</button>
```

### B. 변수: 클릭 안에 만들면 초기화된다

```html
<button onclick="
  let likeCount = 0                      // 1. 기억할 공간 만들기
  likeCount = likeCount + 1              // 2. 처리(더하고 저장)
  console.log('좋아요 수:', likeCount)   // 3. 개발자 확인용 출력
">♥</button>
```

```text
(버튼 3번 클릭 시 콘솔)
좋아요 수: 1
좋아요 수: 1
좋아요 수: 1
```

### C. 구독자 수 누적하고 화면에 보이기

```html
<script>
  // 파일이 열릴 때 한 번만 실행되어 새로고침 전까지 값을 유지
  let subscriberCount = 0
</script>

<button onclick="
  subscriberCount = subscriberCount + 1                 // 1. 처리
  console.log('현재 구독자 수:', subscriberCount)       // 2. 개발자 확인용

  // 3. 고객 화면: 태그를 찾아서 내용을 바꾼다
  let foundTag = document.querySelector('#subscriber-count')
  foundTag.textContent = subscriberCount
">🙍</button>
<span>구독자 수:</span><span id="subscriber-count">0</span>
```

```text
(버튼 3번 클릭 시 콘솔)
현재 구독자 수: 1
현재 구독자 수: 2
현재 구독자 수: 3
```

### D. 클래스로 태그 찾기

```html
<button onclick="
  // 문서에서 클래스가 box1, box2인 div를 찾아 콘솔에 출력
  let foundTag1 = document.querySelector('.box1')
  console.log(foundTag1)
  let foundTag2 = document.querySelector('.box2')
  console.log(foundTag2)
">div찾기</button>

<div class="box1">첫번째 박스</div>
<div class="box2">두번째 박스</div>
```

### E. 실습: 상품 수량과 총 금액 바꾸기

```html
<script>
  let quantity = 1          // 현재 수량
  const unitPrice = 12900   // 상품 1개 가격
</script>

<button onclick="
  if (quantity > 0) {  // 0개 밑으로는 내려가지 않게 막는다
    quantity = quantity - 1
    document.querySelector('#quantity').textContent = quantity
    document.querySelector('#total').textContent =
      (unitPrice * quantity).toLocaleString()   // 12900 -> '12,900'
  }
">-</button>

<span id="quantity">1</span>

<button onclick="
  quantity = quantity + 1
  document.querySelector('#quantity').textContent = quantity
  document.querySelector('#total').textContent =
    (unitPrice * quantity).toLocaleString()
">+</button>

<h2><span id="total">12,900</span>원</h2>
```

```text
+ 2번 → 수량 3, 총 금액 38,700원
- 4번 → 수량 2, 1, 0, 0 / 총 금액 25,800, 12,900, 0, 0
```

### F. 실습: 유튜브 구독 버튼

```html
<script>
  let subscriberCount = 1202   // 구독자 수
  let subscribeState = '구독'  // 지금 상태: '구독' 또는 '구독중'
</script>

<button class="subscribe-btn" onclick="
  // 1. 바꿀 태그 두 개 찾기
  let countTag = document.querySelector('.subscriber-count')
  let buttonTag = document.querySelector('.subscribe-btn')

  // 2. 지금 상태를 보고 갈라서 처리
  if (subscribeState === '구독') {
    subscriberCount = subscriberCount + 1
    subscribeState = '구독중'
    buttonTag.style.backgroundColor = '#e5e5e5'     // 회색
  } else {
    subscriberCount = subscriberCount - 1
    subscribeState = '구독'
    buttonTag.style.backgroundColor = 'rosybrown'   // 원래 색
  }

  // 3. 화면에 반영
  countTag.textContent = subscriberCount
  buttonTag.textContent = subscribeState
">구독</button>
<p>구독자 <span class="subscriber-count">1202</span>명</p>
```

```text
(버튼 3번 클릭 시)
1203명 구독중 → 1202명 구독 → 1203명 구독중
```

---

## 5. 🛠️ 언제 뭘 쓸까 & 한계 (실무 선택 기준)

- 클릭해도 값이 쌓여야 한다 → `<script>` 태그의 `let` 변수 (새로고침하면 사라지므로 남길 값은 데이터베이스나 스토리지)
- 화면의 글자를 바꾼다 → `querySelector`로 찾고 `textContent`로 변경 (`console.log`만으로는 고객 화면이 안 바뀜)
- 한 태그만 찾는다 → 아이디 `#` / 같은 모양이 여러 개면 클래스 `.` (`querySelector`는 맞는 첫 번째 태그만 가져옴)
- 두 상태를 오간다(구독 · 구독중) → 상태 변수와 `if` / `else` (상태가 늘어나면 조건이 길어짐)
- AI에게 코드를 시킬 때 → 누구를 · 언제 · 무엇을과 조건을 함께 요청한다 (결과는 직접 눌러 보며 검증)

**🔎 스스로 이해 점검하기 (복습 체크 2문항)**

**Q1. 좋아요 버튼의 `onclick` 안에 `let likeCount = 0`을 쓰면 몇 번을 눌러도 콘솔에 1만 찍히는 이유는?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: 클릭할 때마다 코드가 처음부터 다시 실행되어 변수가 0으로 새로 만들어지기 때문이다.
- **해설**: 값을 누적하려면 한 번만 실행되는 `<script>` 태그에 변수를 만들어야 한다.

</details>

**Q2. 콘솔에는 구독자 수가 올라가는데 화면의 숫자는 그대로일 때, 화면을 바꾸려면 어떤 두 가지를 해야 할까?**

<details>
<summary>정답 & 해설 보기</summary>

- **정답**: `document.querySelector`로 바꿀 태그를 찾고, 찾은 태그의 `textContent`에 새 값을 넣는다.
- **해설**: `console.log`는 개발자용 확인창이라 고객이 보는 화면과는 별개다.

</details>
