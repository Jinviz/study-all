# Test Portfolio — 핵심 분석

리서치 기준일: 2026-04-04

## 1. 테스트 포트폴리오는 "몇 종류를 쓰는가"보다 "어디에 시간을 쓰는가"의 문제다

- Google은 pyramid를 통해 큰 테스트 수를 제한하고 작은 테스트를 기본값으로 두라고 말한다.
- Kent C. Dodds는 포트폴리오를 confidence와 ROI 관점에서 다시 보자고 하며 trophy를 제안했다.
- Cypress, Vitest, Playwright의 최신 공식 문서를 보면 실제 프론트엔드 실무는 `component/browser` 레이어의 중요성이 예전보다 훨씬 커졌다.
- 따라서 포트폴리오 설계는 taxonomy 싸움보다 "어떤 리스크를 어떤 비용 구조에서 잡을 것인가"가 핵심이다.

정리:

- 좋은 포트폴리오는 coverage가 아니라 confidence per cost를 최적화한다
- 단일 모델을 교조적으로 따르기보다, 모델이 경고하는 anti-pattern을 피하는 쪽이 실무적으로 중요하다
- 현대 프론트엔드에서는 static, component/integration, sparse e2e의 균형이 핵심이다

## 2. Pyramid 모델

- Google Testing Blog는 unit, integration, e2e의 3층 구조를 제시하고, 보통 `70/20/10`을 첫 추정치로 권한다.
- 같은 글은 `inverted pyramid / ice cream cone`과 `hourglass`를 anti-pattern으로 명시한다.
- 핵심 메시지는 "작고 빠른 테스트가 대다수, 큰 테스트는 소수"다.

### 장점

- 느리고 flaky한 e2e 과투자를 막는 데 강하다
- 작은 테스트의 빠른 피드백과 디버깅 용이성을 강조한다
- 조직 차원에서 테스트 비용이 폭주하는 것을 제어하기 쉽다

### 한계

- static analysis가 모델에 드러나지 않는다
- 프론트엔드에서 가장 중요한 middle layer를 `integration` 하나로만 뭉뚱그린다
- modern browser component testing 같은 레이어가 없던 시절의 감각이 남아 있다
- literal ratio로 받아들이면 UI 앱에서 중간 계층을 과소투자할 수 있다

정리:

- pyramid는 여전히 anti-pattern detector로 유효하다
- 다만 2026년 프론트엔드에 그대로 덮어쓰는 literal recipe로 보기는 어렵다

## 3. Trophy 모델

- Kent는 `static / unit / integration / e2e` 4층으로 trophy를 제시한다.
- 이 모델은 static analysis를 명시적으로 포함하고, "mostly integration"을 통해 ROI가 높은 중간 계층에 무게를 둔다.
- Kent는 pyramid가 비용을 더 잘 보여 주지만, confidence 증가를 충분히 보여 주지 못한다고 비판한다.

### 장점

- TypeScript, ESLint 같은 static layer를 정식 포트폴리오로 끌어올린다
- integration이 unit과 e2e의 trade-off 균형점이라는 점을 잘 설명한다
- 구현 세부보다 collaboration과 user-facing behavior에 더 무게를 둔다

### 한계

- Kent 본인도 test classification 경계가 fuzzy하다고 인정한다
- "mostly integration"이 잘못 읽히면 상위 트리 테스트만 과도하게 늘고 pure logic unit이 비어 버릴 수 있다
- integration 내부에서도 jsdom/browser/full app 차이를 더 잘게 나눠야 하는 현대 프론트엔드 현실은 모델 밖에 있다

정리:

- trophy는 frontend ROI 설명에 더 잘 맞는다
- 하지만 실무 적용 시에는 integration을 다시 component/in-browser/e2e로 분해해 읽는 편이 낫다

## 4. 모델 비교

| 모델 | 중심 메시지 | 강점 | 프론트엔드 한계 |
|---|---|---|---|
| Pyramid | 작은 테스트 다수, 큰 테스트 소수 | 비용 통제, anti-pattern 경고 | static 부재, middle layer가 너무 거칠다 |
| Trophy | static 추가, mostly integration | confidence/ROI 설명이 좋다 | integration이 너무 넓고 해석 여지가 크다 |
| Modern Frontend Portfolio | static + unit + browser component/integration + sparse e2e | 현재 도구 생태계와 리스크 구조에 맞다 | 고정된 보편 도식이 아니라 팀 판단을 요구한다 |

## 5. Modern Frontend Portfolio — 이 저장소 기준 추천 해석

아래는 공식 문서와 앞선 리서치를 합친 [추론]이다.

### 5-1. Static은 기본 전제다

- Kent는 static을 trophy의 맨 아래에 두고 ROI가 큰 계층으로 본다.
- 프론트엔드에서는 TypeScript, ESLint, framework lint, dead code, import boundary 검사가 "테스트 이전"의 기본 안전망 역할을 한다.
- 이 레이어는 business logic을 증명하지는 못하지만, 값 타입 오류나 명백한 misuse를 가장 싸게 막는다.

### 5-2. Unit은 pure logic을 담당한다

- 계산 규칙, reducer, parser, validator, adapter는 여전히 unit이 가장 싸다.
- 다만 UI 앱에서는 unit만으로 wiring 문제나 browser semantics 문제를 잡을 수 없으므로 포트폴리오의 중심은 되기 어렵다.

### 5-3. Component / Integration이 포트폴리오의 중심이다

- Kent의 "mostly integration"과 Testing Library의 "높은 트리에서 현실적인 상호작용" 가이드를 합치면, 실제 프론트엔드 주력은 이 레이어가 된다.
- Vitest는 component testing이 unit과 e2e 사이에 있고 빠르고 디버깅하기 쉬우며, Browser Mode가 DOM simulation이 놓치는 문제를 잡는다고 설명한다.
- Cypress 역시 component test가 빠르고 신뢰도 높으며, e2e는 전체 앱 품질 guardrail로 따로 둬야 한다고 말한다.
- [추론] 현대 프론트엔드에서는 `component + app providers + mocked network + browser semantics` 조합이 가장 ROI가 높은 본체다.

### 5-4. E2E는 소수의 핵심 흐름에 집중한다

- Google은 여전히 e2e를 소수로 두라고 하고, Cypress는 e2e가 cohesive whole을 보지만 setup/maintenance 비용이 높다고 설명한다.
- Playwright도 isolated test, controlled data, controlled third-party dependency를 강조한다.
- 따라서 e2e는 auth, purchase, persistence, routing, page contract, smoke, deploy check처럼 "앱 전체 연결"이 중요한 흐름에만 집중하는 편이 맞다.

정리:

- 현대 프론트엔드 포트폴리오는 trophy 쪽 메시지를 따르되, middle layer를 browser-aware component/integration으로 구체화하는 편이 가장 현실적이다
- pyramid shape는 유지하되, 무게 중심은 unit보다 한 층 위로 올라온다

## 6. 앱 유형별 권장 무게중심

### UI 라이브러리 / 디자인 시스템

- static 강함
- unit 일부
- browser component 매우 강함
- e2e 거의 없거나 docs/smoke 수준

### SPA / dashboard / CRUD app

- static 강함
- unit 중간
- component/integration 가장 큼
- e2e는 핵심 사용자 여정 위주

### SSR / commerce / auth-heavy app

- static 강함
- unit 중간
- component/integration 큼
- e2e 비중이 다른 앱보다 조금 더 큼

### API-heavy but UI-thin app

- static 강함
- unit/contract/API test 비중 상승
- UI component는 상대적으로 축소
- e2e는 smoke와 critical integration 위주

## 7. 비율보다 중요한 운영 원칙

- 고정 퍼센트를 KPI로 두지 않는다
- 한 레이어가 비어 있지 않은지 본다
- 동일 리스크를 여러 레이어에서 중복 검증하지 않는다
- flaky한 상위 테스트를 늘리기보다, 더 낮은 레이어로 내릴 수 있는지 먼저 본다
- unit에 mock이 너무 많아지면 integration으로 올리고, e2e가 세세해지면 integration이나 unit으로 내린다

## 8. 대표 anti-pattern

- Ice cream cone: e2e가 대부분이고 하위 레이어가 비어 있다
- Hourglass: unit은 많지만 middle layer가 비어 있고, 그 위를 e2e로 메운다
- Mock maze: unit 수는 많지만 실제 협업 confidence가 낮다
- Browser blindness: jsdom만으로 포트폴리오를 끝내 실제 브라우저 이슈를 놓친다
- Coverage theater: 숫자를 위해 implementation-detail test를 양산한다

## 9. 실무용 추천안

- baseline: static은 항상 켠다
- pure logic: unit으로 최대한 싸게 검증한다
- UI 본체: component/integration에 가장 많은 투자를 한다
- browser semantics: 필요한 영역은 real browser component test를 둔다
- app contract: e2e는 소수의 critical path와 smoke에 집중한다

## Sources

- https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html
- https://kentcdodds.com/blog/write-tests
- https://kentcdodds.com/blog/static-vs-unit-vs-integration-vs-e2e-tests
- https://docs.cypress.io/app/core-concepts/testing-types
- https://docs.cypress.io/app/faq
- https://vitest.dev/guide/browser/component-testing
- https://vitest.dev/guide/browser/why
- https://playwright.dev/docs/best-practices
- https://playwright.dev/docs/browser-contexts
