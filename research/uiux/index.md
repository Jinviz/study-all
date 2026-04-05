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

## 추가 리서치 필요 항목

좋은 UX 원칙만으로는 "예쁘고, 덜 AI스럽고, 기억에 남는" 결과가 자동으로 나오지 않는다. 실제 구현 퀄리티를 끌어올리려면 아래 축을 별도로 리서치해야 한다.

| 우선순위 | 주제 | 왜 필요한가 | 리서치 포인트 | 상태 |
|---|---|---|---|---|
| 1 | Typography & Editorial Rhythm | AI스러운 UI는 폰트 선택, 스케일, 행간, 문단 리듬이 평준화되어 보이는 경우가 많다 | 폰트 조합 기준, type scale, line-height, measure, 숫자/모노 사용 규칙, 헤딩-본문 대비 | 예정 |
| 2 | Layout Composition & Spacing Rhythm | 같은 컴포넌트를 써도 레이아웃 리듬이 약하면 템플릿처럼 보인다 | grid, container 폭, 여백 스케일, section rhythm, asymmetry 사용 기준, 정보 밀도 조절 | 예정 |
| 3 | Color, Surface & Depth System | "예쁜 디자인"은 장식보다 색 위계와 surface 계층에서 갈린다 | neutral palette 설계, accent 절제, semantic color, contrast, border/shadow/elevation 규칙, LCH/HSL 활용 | 예정 |
| 4 | Brand Expression & Art Direction | AI가 만든 평균적인 SaaS 화면에서 벗어나려면 브랜드 고유성이 필요하다 | 브랜드 무드 정의, 이미지/일러스트 톤, shape language, signature detail, icon style, visual anchor 설계 | 예정 |
| 5 | Copy, Microcopy & Content Tone | AI스러운 인상은 레이아웃뿐 아니라 문구의 추상성과 과장된 톤에서도 강하게 난다 | CTA 문구, 제목-보조문장 역할 분리, empty/loading/error 카피, 제품 성격에 맞는 tone of voice | 예정 |
| 6 | State Design & Interaction Polish | 정적인 화면만 맞추면 "보기는 괜찮지만 만졌을 때 싼" UI가 된다 | hover/focus/pressed, selection, validation, empty/loading/error, 전환 속도, tactile feedback 기준 | 예정 |
| 7 | Accessibility as Aesthetic Quality | 접근성은 별도 체크리스트가 아니라 결과의 완성도를 끌어올리는 미감 규칙이기도 하다 | 대비와 시인성, focus visibility, target size, motion reduction, zoom/reflow 시 레이아웃 유지 | 예정 |
| 8 | Product Teardown & Anti-pattern Library | 무엇이 좋은지뿐 아니라 무엇이 "AI스럽게" 보이는지 분해해야 재현 가능성이 올라간다 | Linear, Stripe, Apple, Notion 같은 제품 teardown, 카드 모자이크/과한 gradient/장식 아이콘 같은 안티패턴 수집 | 예정 |

## 추천 순서

1. `Typography & Editorial Rhythm`
2. `Layout Composition & Spacing Rhythm`
3. `Color, Surface & Depth System`
4. `Brand Expression & Art Direction`
5. `Product Teardown & Anti-pattern Library`

위 5개가 먼저 정리되면, 현재 있는 `AI × UI/UX`, `Design Reference`, `Animation`, `UI/UX 핵심 원칙` 문서와 결합해 "좋은 UX"에서 "완성도 높은 결과물"까지 연결하기 쉬워진다.

## 원본 소스

- 웹 리서치 — Apple HIG, nngroup.com, lawsofux.com, motion.dev, 공식 문서 등
- `.ref/tailwindcss/` — Tailwind CSS v4 공식 문서 미러
