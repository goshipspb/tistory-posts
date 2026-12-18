# tistory-posts

AX 풀스택 개발 국비교육을 받으며 배운 내용을 정리하는 공부 기록 저장소입니다.
티스토리 블로그에 올릴 TIL(Today I Learned)과 복습 글을 마크다운으로 모아 둡니다.

📝 **블로그: [anao.tistory.com](https://anao.tistory.com/)**

## 학습 흐름

2026년 10월 28일부터 기록하고 있습니다.

| 구간 | 기간 | 주제 |
| --- | --- | --- |
| Day 01 ~ 07 | 10.28 ~ 11.05 | Python 기초: 자료형, 조건문, 반복문, 리스트, 딕셔너리, 함수 |
| Day 08 ~ 09 | 11.09 ~ 11.10 | AI 리터러시, 프롬프트, Streamlit 기초 |
| Day 10 ~ 12 | 11.11 ~ 11.13 | Pandas 데이터 전처리, 예외 처리 |
| Day 13 ~ 17 | 11.16 ~ 11.20 | 머신러닝 입문: 선형회귀, 다중회귀, 로지스틱 회귀 |
| Day 18 ~ 23 | 11.23 ~ 11.30 | SQLite: 테이블 설계, CRUD, 외래키, JOIN, 정규화 |
| Day 24 ~ 30 | 12.01 ~ 12.09 | HTML / CSS: 태그, 선택자, 박스 모델, Flex, Position, 트랜지션 |
| Day 31 ~ 35 | 12.10 ~ 12.16 | JavaScript: DOM 조작, localStorage, 비동기, fetch, axios |
| Day 36 ~ | 12.17 ~ | React 입문: Vite, 컴포넌트 분리 |

## 폴더 구조

```text
tistory-posts/
├── til/              # 하루 수업 내용을 정리한 TIL (Day번호-날짜_주제.md)
├── review/           # 여러 날의 내용을 묶은 복습 글
├── outputs/          # TIL을 시각화한 요약 이미지와 HTML
├── daily-quiz-bot/   # 평일 아침 복습 퀴즈 (quiz-날짜.md + 출제 기록)
└── weekly-quiz-bot/  # 토요일 주간 학습 회고 (review-날짜.md + 출제 기록)
```

## 복습 퀴즈 봇

TIL을 바탕으로 복습 문제를 자동으로 만들어 둡니다.

| 폴더 | 언제 | 안에 있는 것 |
| --- | --- | --- |
| `daily-quiz-bot/` | 평일 아침 | `quiz-YYYYMMDD.md`: 문제 3개(오류 찾기 · 빈칸 · 직접 짜기)와 정답, 풀면서 나온 질문 · 헷갈린 점 정리 |
| `weekly-quiz-bot/` | 토요일 아침 | `review-YYYYMMDD.md`: 한 주 요약, 이번 주 헷갈린 부분, 종합 문제 |

- 각 폴더의 `quiz-history.md`에 어떤 문제를 냈는지 한 줄씩 기록하고, 최근에 낸 개념은 피해서 출제합니다.
- 문제는 수업 코드를 외우지 않아도 풀 수 있게 개념 중심으로 새로 구성합니다.

## TIL 구성

모든 글은 다음 순서로 되어 있습니다.

1. 📌 핵심 3줄 요약
2. 💡 핵심 개념 정리
3. ⚠️ 안 될 때 바로 보는 실수 & 함정
4. 💻 핵심 실습 코드 정리
5. 🛠️ 언제 뭘 쓸까 & 한계 (이해 점검 문항 포함)

## 바로 보기

- [티스토리 블로그](https://anao.tistory.com/)
- [TIL 전체 목록](til/)
- [복습 글](review/)
- [아침 복습 퀴즈](daily-quiz-bot/)
- [주간 학습 회고](weekly-quiz-bot/)
- [Day28 CSS Flex · Position 요약 자료](outputs/Day28_20261207/)
