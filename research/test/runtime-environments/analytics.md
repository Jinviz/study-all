# Runtime & Environment — 핵심 분석

리서치 기준일: 2026-04-04

## 1. 테스트 "종류"와 실행 "환경"은 같은 축이 아니다

- `unit / component / integration / e2e`는 무엇을 검증하느냐의 축이다.
- `node / jsdom / browser mode / full browser app`은 어디에서 어떤 API와 semantics 위에서 돌리느냐의 축이다.
- 같은 component test라도 JSDOM에서 돌릴 수 있고, real browser component runner에서 돌릴 수도 있다.
- 따라서 환경 선택은 테스트 크기보다 "이 리스크가 어떤 runtime semantics에 의존하는가"로 해야 한다.

정리:

- test level과 runtime environment는 분리해서 본다
- 환경은 confidence와 cost를 바꾸는 요인이다
- "어떤 레벨의 테스트인가"만 물으면 부족하고, "어느 환경에서 돌려야 하는가"까지 같이 봐야 한다

## 2. Node 환경

- Vitest에서 `node`는 기본 환경이다.
- 이 환경은 브라우저 DOM이 없고, 순수 JS/TS 실행과 모듈 로딩, 서버 측 유틸리티, parser, reducer, adapter, validation에 가장 잘 맞는다.
- 빠르고 deterministic하며 초기화 비용이 가장 낮다.
- 다만 DOM, layout, focus, pointer/keyboard, accessibility tree, CSS rendering은 이 환경에서 증명할 수 없다.

정리:

- pure logic과 server-side helper는 `node`가 기본값이다
- 브라우저 semantics가 필요한 순간 다른 환경으로 올린다
- `window`/`document`가 필요한 코드라면 node에서 억지로 맞추지 않는다

## 3. JSDOM 환경

- Vitest는 `jsdom`을 브라우저 환경을 emulate하는 environment로 설명한다.
- Testing Library도 DOM Testing Library가 JSDOM과 real browser 모두에서 동작한다고 설명한다.
- jsdom 자체는 Node용 순수 JavaScript 구현이며, 목표도 실제 브라우저 전체가 아니라 "유용한 subset"을 emulate하는 것이다.
- 이 환경은 DOM contract, text/role/label 기반 상호작용, loading/error/empty state, 상위 트리 integration 초안에 잘 맞는다.

### 강점

- setup 비용이 낮다
- Testing Library와 궁합이 좋다
- component/integration 테스트의 기본값으로 쓰기 쉽다

### 한계

- 실제 브라우저가 아니므로 false positive/negative 가능성이 있다
- CSS layout, real browser API behavior, event propagation, focus management, file input 같은 영역은 놓칠 수 있다
- Vitest 환경 문서 기준으로 CSS/asset import는 외부 의존 패키지 체인에 따라 추가 설정이 필요할 수 있다

정리:

- JSDOM은 "브라우저처럼 보이는 Node 환경"이지 브라우저 그 자체는 아니다
- DOM contract 검증에는 강하지만 브라우저 semantics 검증에는 한계가 있다
- 기본값으로 좋지만 최종 confidence의 종착점은 아니다

## 4. Happy DOM은 빠른 대안이지만 confidence trade-off가 있다

- Vitest는 `happy-dom`을 jsdom보다 빠를 수 있지만 일부 API가 부족한 환경으로 설명한다.
- [추론] 따라서 속도가 매우 중요하고 필요한 API가 제한적인 경우에는 유효하지만, 이 저장소의 기준선 environment로 잡기에는 근거가 약하다.

정리:

- `happy-dom`은 "더 빠른 jsdom 대안"에 가깝다
- confidence를 우선하는 리서치 기준에서는 `node -> jsdom -> real browser` 축이 더 중요하다

## 5. Browser Mode / Component Runner 환경

- Vitest는 Browser Mode를 native browser environment로 설명하고, `browser`는 environment가 아니라 별도 mode/project라고 명시한다.
- Vitest component testing은 Browser Mode를 권장하며, 실제 DOM implementation, CSS rendering, browser API 위에서 컴포넌트를 돌린다고 설명한다.
- Playwright component testing도 테스트 코드는 Node에서 돌지만, 컴포넌트는 real browser에서 실행된다고 설명한다.

### 이 환경이 잡는 것

- CSS layout/styling 문제
- real browser API behavior
- accurate event handling/propagation
- proper focus management
- keyboard navigation, accessibility feature
- file input, selection, browser-only object interaction

### 이 환경의 비용/제약

- Node/JSDOM보다 초기화 비용이 크다
- Vitest Browser Mode는 provider와 browser를 띄워야 해서 startup이 느리다
- Playwright CT는 Node와 browser 사이를 넘나들기 때문에 complex live object나 synchronous callback 전달에 제한이 있다

정리:

- browser component runner는 component/integration의 상위 confidence 레이어다
- JSDOM이 놓칠 수 있는 브라우저 semantics를 보완한다
- 전체 앱 라우팅/서버 파이프라인까지는 보지 않는다

## 6. Full Browser App / E2E 환경

- Cypress는 e2e를 real browser로 URL을 방문하고, 프론트엔드부터 백엔드까지 cohesive whole을 검증하는 방식으로 설명한다.
- Playwright도 user-visible behavior, isolated test, controlled data, controlled third-party dependency를 강조한다.
- 이 환경은 라우팅, auth, persistence, storage, redirect, server-only loader/action, SSR data path를 보는 데 필요하다.

### 강점

- 사용자 경험과 가장 가까운 confidence를 준다
- 앱 레이어 간 연결 문제를 실제에 가깝게 본다

### 비용

- setup/run/maintenance 비용이 가장 크다
- 데이터와 외부 의존을 통제하지 않으면 flaky해지기 쉽다
- 실패 원인 위치가 넓어 디버깅 비용이 커진다

정리:

- full browser app 환경은 최상위 guardrail이다
- critical path와 smoke에 집중해야 한다
- component/browser layer에서 잡을 수 있는 문제까지 전부 여기로 올리면 비효율적이다

## 7. 네트워크 mocking도 환경에 따라 interception 모델이 다르다

### Browser의 MSW

- MSW browser integration은 Service Worker를 등록해 network level에서 요청을 가로챈다.
- 앱이 worker script를 host/serve해야 하고, `worker.start()`는 비동기이므로 초기 렌더 전에 기다리는 편이 안전하다.

### Node의 MSW

- MSW node integration은 `http`, `https` 같은 native request module을 patching해 current process의 outgoing traffic을 관찰/조작한다.
- `setupServer(...handlers)` 후 `server.listen()`으로 켜며, 이 API는 synchronous다.
- 테스트 러너에서는 `beforeAll -> listen`, `afterEach -> resetHandlers`, `afterAll -> close` 패턴을 권장한다.

정리:

- 같은 MSW라도 browser와 node는 내부 메커니즘이 다르다
- browser는 Service Worker lifecycle과 static file serving이 중요하다
- node는 test runner lifecycle과 process-local patching이 중요하다

## 8. 환경 선택 매트릭스

| 검증 대상 | 권장 환경 | 이유 |
|---|---|---|
| parser / reducer / formatter / validator | Node | DOM 불필요, 가장 빠름 |
| text/role/error/loading state | JSDOM | DOM contract만 보면 충분한 경우가 많음 |
| focus trap / keyboard nav / file input / CSS layout | Browser Mode / CT | real browser semantics 필요 |
| auth / redirect / storage / route persistence / SSR data path | Full browser app / E2E | URL과 서버 파이프라인 포함 필요 |
| browser에서의 API mocking | Browser + MSW worker | Service Worker 기반 interception |
| node test runner에서의 API mocking | Node + MSW server | process-level interception |

## 9. 운영 원칙

- 기본값은 `node`와 `jsdom`에 둔다
- 브라우저 semantics가 핵심인 테스트만 browser project로 올린다
- page contract와 persistence는 e2e로 남긴다
- 환경이 늘어날수록 파일 분리, 프로젝트 분리, setup 분리가 필요하다
- Vitest에서는 `environment`와 `browser project`를 별개 설정으로 본다

## 10. 자주 생기는 오판

- `jsdom`이 있으니 브라우저 이슈도 다 잡는다고 생각하는 경우
- browser mode를 `environment` 옵션 하나로 켜는 것으로 오해하는 경우
- component runner에서 page-level server contract까지 검증할 수 있다고 보는 경우
- browser MSW와 node MSW를 같은 lifecycle로 다루는 경우
- cost가 큰 browser/e2e 환경을 default로 잡아 전체 피드백 루프를 느리게 만드는 경우

## 11. 실무용 추천안

- pure logic: `node`
- 기본 component/integration: `jsdom`
- focus/layout/browser API/file input: `browser mode` 또는 `Playwright CT`
- route/auth/persistence/server-only path: `e2e`
- network mocking: 테스트가 도는 runtime에 맞춰 `msw/node` 또는 `msw/browser`

## Sources

- https://testing-library.com/docs/
- https://vitest.dev/guide/environment
- https://vitest.dev/guide/browser/why
- https://vitest.dev/guide/browser/component-testing
- https://playwright.dev/docs/test-components
- https://playwright.dev/docs/best-practices
- https://playwright.dev/docs/browser-contexts
- https://github.com/jsdom/jsdom
- https://mswjs.io/docs/integrations/browser
- https://mswjs.io/docs/integrations/node
- https://docs.cypress.io/app/core-concepts/testing-types
- https://docs.cypress.io/app/faq
