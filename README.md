# RubyKaigi 한국어 번역본

RubyKaigi 공식 스케줄을 한국어로 번역한 비공식 아카이브.

**Live**: https://joungsik.github.io/rubykaigi-ko/

## 연도별

- [RubyKaigi 2026](./2026/) — 4월 22일(수) ~ 24일(금), Hakodate Arena

## 구성

```
rubykaigi-ko/
├── index.html            # 최신 연도로 리다이렉트
├── 2026/
│   ├── index.html        # 한국어 스케줄 페이지
│   ├── rubykaigi2026-raw.json         # 원본 영문 데이터
│   └── rubykaigi2026-translated.json  # 영문 + 한국어 병합 데이터
└── README.md
```

## 기능

- Day 1 / Day 2 / Day 3 탭으로 스케줄 확인
- 세션 카드 클릭 시 한국어 초록 + 원문 초록 + 스피커 소개 펼침
- ⭐ 별 아이콘으로 "내 스케줄" 담기 (localStorage 저장)
- 같은 시간대에 여러 세션을 담으면 경고 표시
- "내 스케줄" 탭에서 `인쇄 / PDF 저장` 버튼으로 PDF 출력

## 데이터 출처

- https://rubykaigi.org/2026/schedule/day1/
- https://rubykaigi.org/2026/schedule/day2/
- https://rubykaigi.org/2026/schedule/day3/

## 비고

- 번역은 의역 포함, 오역이 있을 수 있습니다. PR 환영합니다.
- RubyKaigi는 Ruby Association의 상표이며, 이 저장소는 비공식 커뮤니티 프로젝트입니다.
