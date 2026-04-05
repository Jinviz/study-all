# UI/UX Research Index

웹 리서치 + `.ref` 기반. UI/UX 원칙, 애니메이션, 디자인 레퍼런스, 패키지 정리.

인덱스 작성일: 2026-04-04
최근 업데이트: 2026-04-05

## 주제 목록

| # | 주제 | 디렉터리 | 범위 | 상태 |
|---|---|---|---|---|
| 1 | AI × UI/UX | `ai` | AI에게 디자인/구현 맡기기, 디자인 시스템+시각 레퍼런스+검증 조합, "AI스러운 결과" 원인과 대응 | 완료 (2026-04-04) |
| 2 | Animation | `animation` | 애니메이션 역할(반응성·연속성·위계·상태전달), 좋은 애니메이션 원칙, reduced motion 대응 | 완료 (2026-04-04) |
| 3 | Design Reference | `design` | 레퍼런스 사이트 용도별 분류(UX 리서치용, 비주얼 인스피레이션용), 활용 기준 | 완료 (2026-04-04) |
| 4 | UI/UX 핵심 원칙 | `uiux` | Nielsen 10 Usability Heuristics, Laws of UX, 인지·의사결정·시각 법칙 | 완료 (2026-04-04) |
| 5 | Package: Motion | `packages/motion` | Motion(구 Framer Motion), 선언적 API, spring/tween, WAAPI 기반 성능 | 완료 (2026-04-04) |
| 6 | Package: Tailwind CSS | `packages/tailwindcss` | Tailwind CSS v4, utility-first, variant-first, token-first, @theme·@source·@utility 지시어 | 완료 (2026-04-04) |
| 7 | Typography & Editorial Rhythm | `typography` | 폰트 패밀리 선택, type scale, line-height, measure, 숫자/mono 규칙, heading-body 대비 | 완료 (2026-04-05) |
| 8 | Color, Surface & Depth System | `color` | neutral palette 설계, accent 절제, semantic color, contrast, border/shadow/elevation 규칙, OKLCH/HSL 활용 | 완료 (2026-04-05) |
| 9 | Brand Expression & Art Direction | `brand` | 브랜드 무드, visual anchor, shape language, icon style, illustration/image 역할, signature detail | 완료 (2026-04-05) |
| 10 | Product Teardown & Anti-pattern Library | `teardown` | 제품 teardown 축, 대표 제품 관찰 포인트, 반복되는 UI 안티패턴과 교정 규칙 | 완료 (2026-04-05) |
| 11 | Accessibility as Aesthetic Quality | `accessibility` | 대비와 시인성, focus visibility, target size, motion reduction, zoom/reflow 시 레이아웃 유지 | 완료 (2026-04-05) |

## 추가 리서치 필요 항목

좋은 UX 원칙만으로는 "예쁘고, 덜 AI스럽고, 기억에 남는" 결과가 자동으로 나오지 않는다. 실제 구현 퀄리티를 끌어올리려면 아래 축을 별도로 리서치해야 한다.

| 우선순위 | 주제 | 왜 필요한가 | 리서치 포인트 | 상태 |
|---|---|---|---|---|
| 1 | Layout Composition & Spacing Rhythm | 같은 컴포넌트를 써도 레이아웃 리듬이 약하면 템플릿처럼 보인다 | grid, container 폭, 여백 스케일, section rhythm, asymmetry 사용 기준, 정보 밀도 조절 | 예정 |
| 2 | Copy, Microcopy & Content Tone | AI스러운 인상은 레이아웃뿐 아니라 문구의 추상성과 과장된 톤에서도 강하게 난다 | CTA 문구, 제목-보조문장 역할 분리, empty/loading/error 카피, 제품 성격에 맞는 tone of voice | 예정 |
| 3 | State Design & Interaction Polish | 정적인 화면만 맞추면 "보기는 괜찮지만 만졌을 때 싼" UI가 된다 | hover/focus/pressed, selection, validation, empty/loading/error, 전환 속도, tactile feedback 기준 | 예정 |

## 추천 순서

1. `Layout Composition & Spacing Rhythm`
2. `Copy, Microcopy & Content Tone`
3. `State Design & Interaction Polish`

현재 `Typography & Editorial Rhythm`, `Color, Surface & Depth System`, `Brand Expression & Art Direction`, `Product Teardown & Anti-pattern Library`, `Accessibility as Aesthetic Quality`까지 정리되었고, 남은 최상위 우선순위는 `Layout Composition & Spacing Rhythm`이다. 이 순서대로 쌓으면 기존 `AI × UI/UX`, `Design Reference`, `Animation`, `UI/UX 핵심 원칙` 문서와 결합해 "좋은 UX"에서 "완성도 높은 결과물"까지 연결하기 쉬워진다.

## 원본 소스

- 웹 리서치 — Apple HIG, nngroup.com, lawsofux.com, motion.dev, 공식 문서 등
- `.ref/tailwindcss/` — Tailwind CSS v4 공식 문서 미러
