# Test Strategy Reference

research/test/ (principles, portfolio, frontend-boundaries, mocking-strategy, reliability, accessibility) 에서 추출.

## Table of Contents

1. [테스트 원칙](#테스트-원칙)
2. [포트폴리오 설계](#포트폴리오-설계)
3. [경계 선택](#경계-선택)
4. [Mock 전략](#mock-전략)
5. [신뢰성](#신뢰성)
6. [접근성 테스트](#접근성-테스트)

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

## Mock 전략

**우선순위: real → fake → MSW → vi.mock**

**DO:**
- HTTP 경계에서 MSW로 mock — 내부 함수 mock X.
- **baseline 핸들러 + per-test override** 패턴: `handlers.ts`에 success, test에서 `server.use()`로 에러.
- 핸들러 내에서 request 검증 → 400/500 반환. 테스트에서 request body assert X.
- 관찰 가능한 결과(UI, state)를 assert.
- 핸들러를 도메인별로 그룹화 (`handlers/user.ts`, `handlers/checkout.ts`).
- time mock은 비즈니스 로직용(debounce, TTL). 비동기 UI 대기에 쓰지 않는다.

**DON'T:**
- `vi.mock("~/api.ts", () => ({ fetchUser: vi.fn(...) }))` — 내부 함수 mock 지양.
- 테스트에서 request body를 직접 assert하지 않는다 → UI 결과를 검증.
- 같은 파일 내 함수 간 호출은 mock이 안 됨 — DI 또는 파일 분리.

---

## 신뢰성

**셀렉터 안정성 순서:**
1. `getByRole("button", { name: "Save" })` — 시맨틱 (최선)
2. `getByLabelText("이메일")` — 레이블 기반
3. `getByTestId("submit-btn")` — 명시적 testid
4. CSS/index — 최후 수단

**DO:**
- Playwright locator auto-wait, Testing Library `waitFor`/`findBy` 사용.
- strictness 활용 — 중복 매칭 시 즉시 실패 (Playwright 기본).
- retry는 triage 도구: 횟수 낮게(1), 범위 좁게, 일시적 인프라 이슈에만.
- 병렬 격리: worker별 데이터 분리 (다른 테스트 계정, DB).

**DON'T:**
- `await page.waitForTimeout(500)` 금지.
- retry: 5 같은 높은 재시도 금지 — 근본 원인 찾기.
- `nth()`, `first()` 같은 인덱스 기반 선택 지양.

---

## 접근성 테스트

**DO:**
- **role + accessible name**이 기본 쿼리: `getByRole("button", { name: "Save" })`.
- form control: `getByLabelText` (password 등 role이 모호한 경우).
- 시맨틱 assertion: `toHaveAccessibleName`, `toBeRequired`, `toBeInvalid`.
- 자동화: 구조 이슈 (label 연결, contrast, duplicate ID). 수동: 의미/사용성.
- `aria-snapshot`: 큰 구조 회귀(landmark, heading hierarchy) 용.
- focus/keyboard/Escape → real browser 필요.

**DON'T:**
- `getByTestId`로 접근성 요소를 찾지 않는다.
- raw aria 속성 assert 대신 시맨틱 matcher 사용.
