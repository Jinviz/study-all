# Package: Playwright — 핵심 분석

리서치 기준일: 2026-04-04

## 1. Playwright는 "브라우저 자동화 라이브러리"보다 테스트 프레임워크에 가깝다

- Playwright Test는 end-to-end test framework로 소개되며, test runner, assertions, isolation, parallelization, rich tooling을 함께 제공한다.
- Chromium, WebKit, Firefox를 로컬과 CI에서 함께 다룰 수 있고, mobile emulation도 프로젝트 설정으로 묶어 운용할 수 있다.
- 따라서 Playwright를 도입한다는 것은 단순히 `page.click()` API를 쓰는 것이 아니라, 실행 모델과 보고 체계까지 한 번에 가져오는 선택에 가깝다.

정리:

- Playwright의 중심은 "real browser 기반의 통합 테스트 런타임"이다
- 브라우저 자동화, test runner, report/trace를 따로 조합하지 않아도 된다
- E2E가 기본 축이지만 API, component, setup orchestration까지 같은 모델 안에 있다

## 2. 기본 실행 모델은 `browser shared, context/page/request isolated`다

- Playwright는 browser context를 clean-slate environment로 보고, 테스트마다 새 context와 기본 page를 준다.
- 이 격리 모델은 local storage, session storage, cookies를 테스트 간에 분리해 reproducibility를 높인다.
- built-in fixtures 기준으로 `browser`는 리소스 최적화를 위해 공유되고, `context`, `page`, `request`는 테스트 실행마다 분리된다.
- 하나의 테스트 안에서 여러 context를 직접 만들어 multi-user scenario도 재현할 수 있다.

정리:

- Playwright의 test isolation은 hook 규율보다 runtime 기본값에 가깝다
- state leak를 막는 기본 단위는 test file이 아니라 browser context다
- multi-user flow가 필요하면 test 하나 안에서 context를 늘린다

## 3. 작성 모델의 핵심은 locator + web-first assertion이다

- Playwright는 locators를 auto-waiting과 retry-ability의 중심으로 둔다.
- 권장 locator는 `getByRole`, `getByText`, `getByLabel`, `getByPlaceholder`, `getByAltText`, `getByTitle`, `getByTestId` 순서의 user-facing / explicit contract 축이다.
- locator는 사용할 때마다 최신 DOM에서 다시 찾아 re-render 이후에도 새 요소를 잡는다.
- strictness가 기본값이라, click 같은 단일 target action은 여러 요소가 매치되면 바로 실패한다.
- `first`, `last`, `nth`로 strictness를 우회할 수는 있지만 문서가 권장하지 않는다.
- assertion도 async matcher 중심이라 `toBeVisible`, `toHaveText`, `toHaveURL` 같은 matcher가 조건이 만족될 때까지 기다린다.

정리:

- Playwright test code의 본체는 selector보다 locator contract다
- user-facing locator와 web-first assertion을 같이 써야 Playwright의 강점이 살아난다
- manual wait와 broad CSS selector는 Playwright 철학과 어긋난다

## 4. E2E, API, component를 한 패키지 안에서 묶지만 무게중심은 다르다

### 4-1. E2E는 기본 모드다

- `@playwright/test`의 기본 서사는 URL에 들어가서 action을 수행하고 상태를 assert하는 E2E 흐름이다.
- config, projects, retries, reports, trace, CI 가이드도 모두 이 흐름을 중심에 둔다.

### 4-2. API testing은 보조 수단이 아니라 first-class fixture다

- `request` fixture는 `baseURL`, `extraHTTPHeaders` 같은 설정을 그대로 받아 isolated `APIRequestContext`를 제공한다.
- API-only 테스트도 가능하고, UI test 앞에서 서버 상태를 준비하거나 뒤에서 post-condition을 검증하는 용도로도 쓸 수 있다.
- 즉 Playwright의 API testing은 E2E를 대체하기보다 E2E를 안정적으로 보조하는 위치가 강하다.

### 4-3. Component testing은 real browser 기반이지만 experimental이다

- 문서 제목 자체가 `Components (experimental)`이다.
- CT에서는 test는 Node.js에서 돌고 component는 real browser에 mount된다. 그래서 real click, real layout, visual regression, tracing 같은 Playwright 장점을 가져온다.
- 대신 복잡한 live object나 synchronous callback을 그대로 넘길 수 없어 wrapper/story 파일을 두는 패턴이 권장된다.

정리:

- Playwright는 E2E-first package다
- API testing은 state setup/검증용으로 매우 강하다
- component testing은 가치가 크지만, 현재 문서 기준으로는 experimental 전제를 유지해야 한다

## 5. 테스트 스케일링의 기본 도구는 hooks보다 fixtures와 projects다

- Playwright는 fixtures를 "테스트가 필요한 환경만 제공하는 방식"으로 설명한다.
- fixtures의 장점은 setup/teardown의 한곳 관리, 재사용, lazy execution, composability, grouping 단순화다.
- test-scoped fixture는 각 테스트마다 teardown되고, worker-scoped fixture는 worker 생명주기와 함께 간다.
- projects는 browser/device만이 아니라 environment, timeout, retries, smoke/default split, setup dependency를 표현하는 논리적 그룹이다.
- project dependencies를 쓰면 setup project가 먼저 돌고, 이후 dependent projects가 병렬 실행된다.

정리:

- Playwright에서 공통 준비를 `beforeEach`에만 쌓기 시작하면 금방 한계가 온다
- 재사용 가능한 환경은 fixture로, 실행 topology는 project로 올리는 편이 맞다
- setup은 global side effect보다 dependency project로 다루는 쪽이 추적성과 trace 관점에서 낫다

## 6. 인증 기본 패턴은 `storageState` 재사용이다

- auth 문서는 `playwright/.auth` 디렉터리를 만들고 `.gitignore`에 추가하라고 권한다.
- browser state 파일에는 민감한 cookies와 headers가 들어갈 수 있으므로 저장소에 커밋하면 안 된다.
- shared account 전략은 서버 상태를 건드리지 않는 테스트에 권장되고, setup project에서 한 번 로그인한 뒤 각 project가 `storageState`를 재사용한다.
- 서버 상태를 바꾸는 테스트는 parallel worker별로 다른 계정을 쓰는 전략이 권장된다. 이때 worker-scoped fixture가 `parallelIndex`별 storageState 파일을 만든다.

정리:

- auth는 "매 테스트 로그인"보다 "한 번 저장한 state 재사용"이 기본값이다
- shared mutable state가 있으면 account도 worker 단위로 분리해야 한다
- auth artifact는 편의 자산이 아니라 민감 정보로 취급해야 한다

## 7. CI 운영 모델은 `config + webServer + trace + report` 조합으로 본다

- config 문서는 top-level runner option과 `use` option을 분리하고, `forbidOnly`, `retries`, `workers`, `projects`, `webServer`, `trace`를 중심 설정으로 제시한다.
- `webServer`는 로컬 dev server를 띄운 뒤 테스트를 돌리는 표준 방법이며, `reuseExistingServer: !process.env.CI`가 권장 패턴으로 나온다.
- `baseURL`을 같이 두면 `page.goto('/login')` 같은 상대 경로 사용이 쉬워진다.
- Trace Viewer는 CI 실패 디버깅의 핵심 도구로 설명되며, CI에서는 `trace: 'on-first-retry'`가 권장된다.
- HTML report는 browser/pass/fail/flaky 기준으로 결과를 필터링하고 trace attachment를 여는 진입점이 된다.
- GitHub Actions 예시는 checkout, dependencies, browser install, test run, report artifact upload까지 기본 파이프라인을 바로 제공한다.

정리:

- Playwright CI는 "브라우저 설치 후 테스트 실행"만이 아니라 artifact 관찰 흐름까지 포함해 설계하는 편이 맞다
- local/CI 차이는 `reuseExistingServer`, `workers`, `retries`, `trace`에서 주로 드러난다
- trace와 HTML report를 켜 두면 실패를 다시 재현하지 않고도 원인 추적이 쉬워진다

## 8. 이 저장소 기준 실무용 해석

아래는 수집한 문서를 바탕으로 한 [추론]이다.

- 프론트엔드 앱에서는 Playwright를 "핵심 사용자 여정 E2E + API precondition/postcondition + 선택적 browser component test" 패키지로 읽는 편이 자연스럽다.
- selector 안정성과 flaky control의 대부분은 별도 기법이 아니라 Playwright 기본 모델인 locator, isolation, retries, trace를 제대로 쓰는 문제다.
- 팀 규모가 커질수록 test file보다 fixture/project 구조가 유지보수성의 핵심이 된다.

## 9. 실무용 체크리스트

- `@playwright/test` config에 `forbidOnly`, `retries`, `workers`, `projects`, `trace`, `webServer` 기준이 정리돼 있는가
- locator가 role/text/label/testid contract를 따르는가
- 공통 준비가 hook 뭉치가 아니라 fixture/project dependency로 관리되는가
- auth state가 `.gitignore` 아래에서 관리되고, shared account와 per-worker account를 구분하는가
- API request를 state setup/검증에 활용하고 있는가
- CI에서 HTML report와 trace artifact를 남기고 있는가
- component testing이 필요하다면 experimental 전제를 감수하고 wrapper/story 패턴을 둘 준비가 되어 있는가

## Sources

- 출처: .ref/playwright/src/intro-js.md
- 출처: .ref/playwright/src/writing-tests-js.md
- 출처: .ref/playwright/src/browser-contexts.md
- 출처: .ref/playwright/src/locators.md
- 출처: .ref/playwright/src/best-practices-js.md
- 출처: .ref/playwright/src/api-testing-js.md
- 출처: .ref/playwright/src/test-components-js.md
- 출처: .ref/playwright/src/test-fixtures-js.md
- 출처: .ref/playwright/src/auth.md
- 출처: .ref/playwright/src/test-configuration-js.md
- 출처: .ref/playwright/src/test-projects-js.md
- 출처: .ref/playwright/src/test-retries-js.md
- 출처: .ref/playwright/src/test-webserver-js.md
- 출처: .ref/playwright/src/trace-viewer.md
- 출처: .ref/playwright/src/ci-intro.md
