# Test Strategy Reference

research/test/ (principles, portfolio, frontend-boundaries, mocking-strategy, reliability, accessibility) 에서 추출.

## Table of Contents

1. [테스트 원칙](#테스트-원칙)
2. [포트폴리오 설계](#포트폴리오-설계)
3. [경계 선택](#경계-선택)
4. [환경 선택 매트릭스](#환경-선택-매트릭스)
5. [Mock 전략](#mock-전략)
6. [신뢰성](#신뢰성)
7. [접근성 테스트](#접근성-테스트)

---

## 테스트 원칙

**DO:**
- 목표는 커버리지 퍼센트가 아니라 **신뢰도 + 빠른 피드백**.
- **관찰 가능한 사용자 행동**을 테스트한다 (DOM 구조, CSS 클래스, 내부 상태 X).
- 각 테스트는 **독립 실행** 가능해야 함 (`it.only` 통과).
- **좁은 assertion**: 하나의 불변식에 집중. 전체 객체 equals 비교 X.
- **조건부 대기**: `waitFor`/`findBy`/locator auto-wait 사용. sleep 금지.
- 테스트 이름 + 실패 메시지 = 디버깅 방향.

**DON'T:**
- `querySelector(".primary-btn")` 같은 구현 세부사항 셀렉터 금지.
- 테스트 순서 의존 금지 — 테스트 간 상태 공유 X.
- 넓은 assertion (`toEqual(entireObject)`) 대신 필요한 속성만 검증.

---

## 포트폴리오 설계

**DO:**
- Static(TS, lint)은 항상 켜둔다 — 가장 저렴한 안전망.
- Unit: 순수 로직 (validator, formatter, reducer).
- **Component/Integration이 포트폴리오 중심** — UI 리스크 대비 ROI 최고.
- **ROI 최고 조합: component + providers + mocked network(MSW) + browser semantics(jsdom/browser mode).**
- E2E: critical user journey, 인증, 퍼시스턴스, 다중 페이지 라우팅만.
- 아이스크림 콘(전부 e2e) / 모래시계(unit + e2e, 중간 없음) 피하기.

**DON'T:**
- 고정 퍼센트를 KPI로 쓰지 않는다. 각 레이어가 존재하는지(gap) 확인.
- 같은 리스크를 두 레벨에서 중복 테스트하지 않는다.

**앱 유형별 프로필:**
- 디자인 시스템 → 브라우저 component 테스트 중심
- SaaS → component/integration 중심
- 커머스 → e2e 약간 더 (결제/인증 플로우)

---

## 경계 선택

| 대상 | 레벨 | 환경 |
|------|------|------|
| 순수 함수, reducer, validator, adapter | unit | vitest, node |
| 단일 UI (props/events/states) | component | vitest, jsdom |
| 복수 컴포넌트 + router + store + MSW | integration | vitest, jsdom + msw |
| URL 진입, 인증, 퍼시스턴스, 다중 페이지, 서버 전용 | e2e | playwright, real browser |

**jsdom vs real browser 판단:**
- jsdom 충분: text, role, disabled state, error message
- real browser 필요: focus, keyboard navigation, file input, layout, a11y semantics

**DO:**
- 가능하면 낮은 레벨로 내린다 (DOM 필요 없으면 unit으로 추출).
- 같은 리스크를 두 레벨에서 테스트하지 않는다.

---

## 환경 선택 매트릭스

test level(무엇을 검증하느냐)과 runtime environment(어디에서 돌리느냐)는 분리된 축이다.
환경 선택은 테스트 크기보다 **"이 리스크가 어떤 runtime semantics에 의존하는가"** 로 결정한다.

| 검증 대상 | 권장 환경 | 이유 |
|---|---|---|
| parser / reducer / formatter / validator | Node | DOM 불필요, 가장 빠름 |
| text / role / error / loading state | JSDOM | DOM contract만 보면 충분 |
| focus trap / keyboard nav / file input / CSS layout | Browser Mode / CT | real browser semantics 필요 |
| auth / redirect / storage / route / SSR data path | Full browser app / E2E | URL + 서버 파이프라인 포함 필요 |
| browser에서의 API mocking | Browser + MSW worker | Service Worker 기반 interception |
| node test runner에서의 API mocking | Node + MSW server | process-level interception |

**운영 원칙:**
- 기본값은 `node`와 `jsdom`에 둔다.
- 브라우저 semantics가 핵심인 테스트만 browser project로 올린다.
- page contract와 persistence는 e2e로 남긴다.
- 환경이 늘면 파일 분리, 프로젝트 분리, setup 분리가 필요하다.
- JSDOM은 "브라우저처럼 보이는 Node 환경"이지 브라우저가 아니다 — 최종 confidence의 종착점은 아니다.

**자주 생기는 오판:**
- jsdom이면 브라우저 이슈도 다 잡는다고 생각하는 경우.
- browser mode를 environment 옵션 하나로 켤 수 있다고 오해하는 경우.
- browser MSW와 node MSW를 같은 lifecycle로 다루는 경우.
- cost가 큰 환경을 기본값으로 잡아 전체 피드백 루프를 느리게 만드는 경우.

---

## Mock 전략

**우선순위: real → fake → MSW → vi.mock**

**DO:**
- HTTP 경계에서 MSW로 mock — 내부 함수 mock X.
- **baseline 핸들러 + per-test override** 패턴: `handlers.ts`에 success, test에서 `server.use()`로 에러.
- 핸들러 내에서 request 검증 → 400/500 반환. 테스트에서 request body assert X.
- 관찰 가능한 결과(UI, state)를 assert.
- 핸들러를 도메인별로 그룹화 (`handlers/user.ts`, `handlers/checkout.ts`).
- time mock은 비즈니스 로직용(debounce, TTL). 비동기 UI 대기에 쓰지 않는다.
- browser MSW는 Service Worker 기반(worker.start(), 비동기), node MSW는 process-level patching(server.listen(), 동기) — lifecycle을 혼동하지 않는다.

**DON'T:**
- `vi.mock("~/api.ts", () => ({ fetchUser: vi.fn(...) }))` — 내부 함수 mock 지양.
- 테스트에서 request body를 직접 assert하지 않는다 → UI 결과를 검증.
- 같은 파일 내 함수 간 호출은 mock이 안 됨 — DI 또는 파일 분리.
- `server.resetHandlers(nextHandlers)` — 인자를 넘기면 baseline 핸들러가 사라지고 넘긴 핸들러만 남는다. per-test override는 반드시 `server.use()`를 쓰고, `resetHandlers()`는 인자 없이 호출해 baseline으로 복원한다.

---

## 신뢰성

**셀렉터 안정성 순서:**
1. `getByRole("button", { name: "Save" })` — 시맨틱 (최선)
2. `getByLabelText("이메일")` — 레이블 기반
3. `getByTestId("submit-btn")` — 명시적 testid
4. CSS/index — 최후 수단

selector는 구현 세부가 아니라 **테스트 contract**다. flaky한 selector의 전형은 CSS class, DOM depth, index, 복수 매치 허용이다.

**DO:**
- Playwright locator auto-wait, Testing Library `waitFor`/`findBy` 사용.
- strictness 활용 — 중복 매칭 시 즉시 실패 (Playwright 기본).
- retry는 triage 도구: 횟수 낮게(1), 범위 좁게, 일시적 인프라 이슈에만.
- 병렬 격리: worker별 데이터 분리 (다른 테스트 계정, DB).
- flaky 대응 순서: (1) 단독 실행으로 재현 확인 → (2) 고정 대기를 auto-wait/retryable assertion으로 교체 → (3) selector를 semantic/testid contract로 교체 → (4) shared state(cache, DB, cookie, clock)를 worker/test 단위 격리 → (5) trace/screenshot artifact로 실패 순간 확인 → (6) 마지막으로 low-count retry.
- CI 병렬화는 isolation이 준비된 뒤에 올린다. shard 균형은 파일 개수보다 파일 크기 편차에 좌우된다.
- flaky가 retry 후 통과해도 "해결"이 아니라 "분류"된 것으로 취급한다.

**DON'T:**
- `await page.waitForTimeout(500)` 금지.
- retry: 5 같은 높은 재시도 금지 — 근본 원인 찾기.
- `nth()`, `first()` 같은 인덱스 기반 선택 지양.
- retry만 올려서 flaky를 숨기지 않는다 — 신뢰도 문제를 숨길 뿐 해결하지 못한다.
- shared state를 가진 serial flow는 retry 비용이 커지므로 가능하면 분리한다.

---

## 접근성 테스트

접근성 assertion은 "자동 인증"이 아니라 **빠른 의미 계약 검증**이다. zero violations = "기계가 잡을 수 있는 큰 문제를 아직 못 봤다" 정도로 읽는다.

**쿼리 우선순위:**
1. `getByRole("button", { name: "Save" })` — role + accessible name (기본값)
2. `getByLabelText("이메일")` — form control, password 등 implicit role 없는 경우
3. `getByText("...")` — forms 바깥 비상호작용 요소
4. `getByAltText("...")` — 이미지 대체 텍스트 검증
5. `getByTestId("...")` — semantic query 불가능할 때만 (최후 수단)

`getByRole`로 못 찾는다면 UI가 비접근적일 가능성이 있다. placeholder는 label 대체재가 아니라 최후의 차선책이다.

**DO:**
- 시맨틱 assertion: `toHaveAccessibleName`, `toHaveAccessibleDescription`, `toHaveAccessibleErrorMessage`, `toBeRequired`, `toBeInvalid`.
- role query의 semantic state filter 활용: `checked`, `selected`, `pressed`, `current`, `busy`, `description`.
- 자동화가 잘 잡는 영역: label-control association, accessible name/description/error, required/invalid state, color contrast, duplicate ID.
- 자동화가 잡지 못하는 영역(수동 평가 필요): 대체 텍스트의 유용성, screen reader announcement 흐름, 복합 태스크의 보조기기 수행 가능성.
- `aria-snapshot`: landmark, heading hierarchy, nav/list 같은 큰 구조의 회귀 확인용. 기본값은 targeted assertion이다.
- focus/keyboard/Escape/dialog focus trap → real browser 필요.
- `hidden: true` 옵션은 숨김 상태 자체가 요구사항일 때만 사용 (예: `aria-hidden` 확인).

**DON'T:**
- `getByTestId`로 접근성 요소를 찾지 않는다.
- raw aria 속성 assert 대신 시맨틱 matcher 사용.
- dialog에서 `aria-modal="true"`만 보고 focus 이동과 Escape dismiss는 확인하지 않는 패턴.
- axe zero violations만으로 접근성 테스트를 끝냈다고 보는 패턴.
- 전체 accessibility tree나 violations 배열을 거대한 snapshot으로 묶는 패턴.
