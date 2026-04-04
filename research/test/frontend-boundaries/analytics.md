# Frontend Test Boundaries — 핵심 분석

리서치 기준일: 2026-04-04

## 1. 프론트엔드 테스트 경계는 파일 단위가 아니라 "검증하고 싶은 계약"으로 나눈다

- Testing Library는 테스트를 컴포넌트 트리 구조보다 사용자가 기능을 경험하는 방식 기준으로 조직하라고 권한다.
- 같은 문맥에서 "트리의 충분히 높은 위치"에서 테스트해 현실적인 사용자 상호작용을 재현하는 편이 좋다고 말한다.
- 따라서 프론트엔드의 테스트 경계는 `Button.tsx 하나`, `Page.tsx 하나` 같은 파일 크기보다, "이 변경 위험이 어디에서 관찰 가능한가"로 정해야 한다.
- child component를 전부 개별 테스트하는 습관은 종종 구현 분해를 테스트에 복제하는 셈이다.

정리:

- 테스트 레벨은 코드 구조보다 외부 계약이 먼저다
- 너무 낮은 레벨은 구현 세부에 묶이고, 너무 높은 레벨은 디버깅 비용이 커진다
- 기본값은 "사용자 상호작용을 재현할 만큼 충분히 높게, 하지만 전체 시스템까지는 불필요하게 끌어올리지 않기"다

## 2. 프론트엔드에서 보는 4개 경계

이 문서에서는 아래 4개를 실무용 기본 경계로 둔다.

| 경계 | 주 검증 대상 | 보통 쓰는 환경 | 주로 잡는 리스크 |
|---|---|---|---|
| Unit | 순수 함수, reducer, selector, parser, validation | Node | 계산 오류, 분기 누락, 상태 전이 오류 |
| Component | 단일 UI 단위의 contract | JSDOM 또는 real browser component runner | 렌더 결과, 상호작용, loading/error/empty state |
| Integration | 여러 컴포넌트/상태/라우터/네트워크 협업 | JSDOM 상위 트리 또는 browser mode/component runner | 협업 경계, data flow, wiring 오류 |
| E2E | 실제 URL, 브라우저, 서버, persistence를 포함한 전체 흐름 | real browser + app runtime | 화면 간 연결, auth, routing, storage, network, server-only 로직 |

## 3. Unit 경계

- Cypress FAQ는 unit test는 code에 집중하고, returned result를 직접 검사하며, 짧게 유지되는 쪽이라고 설명한다.
- 프론트엔드에서 이 경계는 UI 바깥으로 분리 가능한 계산 로직에 가장 잘 맞는다.
- formatter, parser, permission rule, reducer, state machine, adapter는 가능하면 여기로 끌어내리는 편이 좋다.
- 반대로 unit test를 유지하려고 DOM, jsdom, 복잡한 mock이 대량으로 들어오기 시작하면 경계를 잘못 잡았을 가능성이 크다.

정리:

- 순수 계산은 가능한 한 unit으로 내린다
- unit이 DOM이나 브라우저 시뮬레이션에 과도하게 의존하면 component/integration으로 올려 본다
- unit은 빠른 피드백을 담당하고, 사용자 체감 동작을 직접 증명하는 책임까지 지지는 않는다

## 4. Component 경계

- Cypress는 component test를 "앱 전체 URL 방문" 대신 컴포넌트를 mount해서 그 기능만 집중적으로 검증하는 방식으로 설명한다.
- Vitest는 component testing이 unit과 e2e 사이에 위치하며, 개별 컴포넌트를 더 빠르고 디버깅하기 쉽게 검증한다고 정리한다.
- 좋은 component test는 props 입력, render 결과, emitted event, user interaction, loading/error/empty state처럼 "컴포넌트 contract"를 본다.
- state 변수, private method, child component identity, CSS class명 같은 internals는 기본 검증 대상이 아니다.

정리:

- component test의 주제는 "이 컴포넌트가 어떤 입력에 어떤 UI/이벤트를 내는가"다
- child component를 다 세는 대신 상위 contract가 유지되는지 본다
- design system, form section, modal, picker, table 같은 UI 단위에 잘 맞는다

## 5. Integration 경계

- Testing Library FAQ는 현실적인 상호작용을 위해 충분히 높은 트리 위치에서 테스트하는 편이 낫다고 한다.
- Cypress는 component/e2e 외에도 API/unit/accessibility 등을 조합할 수 있다고 설명하며, FAQ에서는 side effect가 DOM, storage, network, file system, database로 퍼질수록 e2e 쪽으로 이동한다고 말한다.
- [추론] 프론트엔드에서 integration은 "여러 내부 협력 객체를 함께 올린 상위 트리 테스트"로 보는 것이 실무적으로 가장 유용하다.
- 예를 들어 `Page + Router + QueryClient + Form + MSW`까지는 integration으로 두고, 여전히 외부 결제사/실서버/배포 환경까지는 끌어오지 않는 식이다.

정리:

- integration은 앱 내부 협업을 본다
- 보통 component test를 더 높은 트리에서 실행한 형태와 겹친다
- 경계 기준은 "내가 통제하는 내부 wiring까지 볼 것인가"다

## 6. E2E 경계

- Cypress는 E2E를 브라우저에서 백엔드까지, 그리고 필요한 경우 third-party integration까지 포함해 앱 전체가 cohesive whole로 동작하는지 확인하는 테스트로 정의한다.
- FAQ에서는 "브라우저 같은 external system이 코드를 호출한다면 end-to-end를 고려하라", "unit test에 jsdom과 많은 mocking이 필요하면 e2e로 다시 쓰는 편이 나을 수 있다"고 말한다.
- React/Next.js component testing 문서에서도 `getServerSideProps`/`getStaticProps` 같은 server-side 메서드는 component test 안에서 실행되지 않으므로, 페이지 전체 검증은 e2e를 권한다.
- 따라서 URL 진입, redirect, auth, persistence, multi-screen flow, server-only loader, cache revalidation, 실제 브라우저 저장소/쿠키 연동은 e2e 경계가 맞다.

정리:

- E2E는 앱 전체 연결의 guardrail이다
- critical path, deployment smoke, auth/purchase/persistence에 집중한다
- 로컬 계산이나 단일 컴포넌트 분기까지 전부 E2E에 몰아넣으면 비용이 급격히 커진다

## 7. 환경 경계: Node, JSDOM, Browser Mode, Full Browser App

| 환경 | 무엇을 제공하나 | 잘 맞는 범위 | 놓치기 쉬운 것 |
|---|---|---|---|
| Node only | JS 런타임만 | unit | DOM, layout, focus, browser API |
| JSDOM | Node 안에서 DOM/HTML subset 시뮬레이션 | component/integration 초안, DOM contract 검증 | 실제 브라우저와의 차이, layout/CSS, 일부 API 차이 |
| Browser Mode / CT | 실제 브라우저에서 mounted component 실행 | browser API, focus, CSS, event, accessibility, file input | 앱 전체 라우팅/서버 파이프라인 |
| Full E2E | 실제 브라우저 + URL + 앱 런타임 | 화면 간 연결, persistence, auth, server-only 로직 | 빠른 피드백, 세밀한 실패 위치 |

- jsdom은 Node용 순수 JavaScript 구현이며, 목표도 "브라우저의 일부 subset을 emulate"하는 것이다.
- Testing Library 역시 DOM Testing Library가 JSDOM과 real browser 둘 다에서 동작한다고 설명한다.
- Vitest는 simulated DOM 도구들이 유용하지만 실제 브라우저가 아니므로 false positive/negative가 날 수 있고, 더 높은 confidence가 필요하면 browser mode를 쓰라고 말한다.
- Vitest component testing 문서는 Browser Mode가 CSS rendering, browser API, event propagation, focus management, accessibility feature에서 simulation이 놓치는 문제를 잡는다고 명시한다.
- Cypress component testing과 Playwright component testing도 모두 real browser에서 mounted component를 돌린다.

정리:

- JSDOM은 기본값으로 충분한 경우가 많지만 브라우저 그 자체는 아니다
- focus, layout, file input, pointer/keyboard, browser API, accessibility는 real browser 쪽이 안전하다
- 전체 라우팅과 서버 로직까지 필요하면 component runner가 아니라 E2E로 간다

## 8. JSDOM에서 멈춰도 되는 경우 vs 브라우저로 올려야 하는 경우

### JSDOM에서 충분한 경우

- 텍스트/role/label 기반 DOM contract 확인
- props 변화에 따른 분기 렌더링
- loading/error/empty 상태
- form validation message 노출
- 라우터/스토어/query client를 포함한 상위 트리 협업 검증

### 브라우저로 올려야 하는 경우

- CSS layout, overflow, sticky, measurement, drag-like interaction
- 실제 focus 이동, keyboard navigation, file input, selection, clipboard
- 브라우저 API 의존 로직
- 접근성 상호작용을 실제 브라우저 semantics에 더 가깝게 확인해야 할 때

### E2E로 올려야 하는 경우

- URL 진입부터 redirect, auth, persistence, multi-page flow까지 검증
- server-only loader/action/SSR data path
- 브라우저 저장소, 쿠키, 캐시, 네트워크 계층과 화면 연결
- 프레임워크 페이지 단위 전체 contract

## 9. 프론트엔드에서 자주 나오는 경계 오판

- `Button` 내부 state를 직접 읽으려는 테스트
- component tree를 모두 개별 테스트해서 상위 상호작용과 하위 구현을 중복 검증하는 구조
- jsdom에서 layout/focus/browser API 문제까지 증명하려는 시도
- page-level server data path를 component test로 끝내려는 시도
- 단순 formatter 버그까지 e2e로만 잡으려는 구성

## 10. 실무용 결정 규칙

- 이 로직이 브라우저 없이도 의미가 있으면 unit부터 본다
- 사용자가 한 mounted tree 안에서 관찰하는 contract면 component를 우선 본다
- 여러 내부 협업을 같이 봐야 하지만 전체 앱까지는 필요 없으면 integration 수준의 상위 트리 테스트로 간다
- URL, auth, persistence, server-side 메서드, multi-screen flow가 걸리면 e2e로 올린다
- jsdom에서 충분한지 헷갈리면 "실제 브라우저 semantics가 결과를 바꿀 수 있는가"를 먼저 묻는다

## Sources

- https://testing-library.com/docs/
- https://testing-library.com/docs/react-testing-library/faq/
- https://github.com/jsdom/jsdom
- https://vitest.dev/guide/browser/
- https://vitest.dev/guide/browser/why
- https://vitest.dev/guide/browser/component-testing
- https://playwright.dev/docs/test-components
- https://docs.cypress.io/app/core-concepts/testing-types
- https://docs.cypress.io/app/component-testing/get-started
- https://docs.cypress.io/app/component-testing/react/overview
- https://docs.cypress.io/app/faq
