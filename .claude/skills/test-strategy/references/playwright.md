# Playwright Patterns Reference

research/test/packages/playwright/ 에서 추출.
E2E 테스트 작성 시 참조.

## Table of Contents

1. [격리 모델](#격리-모델)
2. [Locator & Assertion](#locator--assertion)
3. [설정](#설정)
4. [Fixtures & Projects](#fixtures--projects)
5. [인증 패턴](#인증-패턴)
6. [API 테스트](#api-테스트)
7. [CI/디버깅](#ci디버깅)
8. [신뢰성 & 병렬화](#신뢰성--병렬화)

---

## 격리 모델

**DO:**
- 브라우저 공유, context/page는 테스트마다 격리.
- 각 테스트가 새 context + page를 받음 (storage, cookie, session 클린).
- 다중 사용자 시나리오: 한 테스트 안에서 여러 context 생성.

**DON'T:**
- 테스트 간 페이지/컨텍스트 공유 금지.
- 전역 상태에 의존하는 테스트 금지.

---

## Locator & Assertion

**DO:**
- 시맨틱 locator 우선: `page.getByRole()`, `getByText()`, `getByLabel()`, `getByTestId()`.
- locator는 auto-wait + auto-retry — 수동 대기 불필요.
- web-first assertion: `await expect(locator).toBeVisible()`, `toHaveText()` — 조건 충족까지 poll.
- strictness: 중복 매칭 시 즉시 실패 (Playwright 기본).
- chaining/filtering으로 scope를 좁힌다 — CSS/XPath보다 user-facing attribute + explicit contract 우선.

**접근성 assertion:**
- `toHaveAccessibleName`, `toHaveAccessibleDescription`, `toHaveAccessibleErrorMessage`, `toHaveRole` 사용.
- role locator가 사용자와 assistive technology가 페이지를 인식하는 방식에 가깝다.
- role locator는 accessibility audit/conformance test를 대체하지 않는다.
- `aria-snapshot`은 landmark, heading hierarchy, nav/list 같은 큰 accessibility tree contract의 구조 회귀 확인용. 기본값은 targeted assertion.
- axe 기반 자동화는 poor color contrast, unlabeled control, duplicate ID를 잡을 수 있다. 다만 violations 전체를 snapshot으로 저장하면 구현 세부 변경에 brittle.

**DON'T:**
- `page.waitForTimeout(ms)` 금지.
- `page.$("css-selector")` 대신 locator 사용.
- `nth()`, `first()` 같은 인덱스 선택 최소화 — 페이지 변경 시 의도와 다른 요소를 클릭할 수 있다.
- 전체 accessibility tree나 violations 배열을 거대한 snapshot으로 묶지 않는다.

---

## 설정

**핵심 config 항목:**
```typescript
// playwright.config.ts
export default defineConfig({
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 1 : 0,
  workers: process.env.CI ? 2 : undefined,
  use: {
    baseURL: "http://localhost:3000",
    trace: "on-first-retry",
  },
  webServer: {
    command: "npm run dev",
    url: "http://localhost:3000",
    reuseExistingServer: !process.env.CI,
  },
});
```

**DO:**
- `forbidOnly: !!process.env.CI` — CI에서 `.only` 실수 방지.
- `retries: CI ? 1 : 0` — 로컬은 0, CI는 1회만.
- `trace: "on-first-retry"` — 첫 재시도 시 trace 기록.
- `webServer` + `baseURL`로 서버 자동 시작.

---

## Fixtures & Projects

**DO:**
- hooks(`beforeEach`) 대신 **fixture**로 재사용 가능한 환경 구성.
- test-scoped fixture: 테스트마다 생성/정리.
- worker-scoped fixture: worker당 1회 (DB 연결 등).
- **projects**로 환경 분리: chromium / firefox / mobile / auth setup.
- `dependencies`로 프로젝트 간 실행 순서 제어 (예: setup → tests).

**DON'T:**
- `globalSetup`에 복잡한 로직 넣지 않는다 — fixture/project가 더 유연.

---

## 인증 패턴

**DO:**
- setup project에서 1회 로그인 → `storageState` 파일 저장 (`.auth/` 디렉토리, gitignore).
- 다른 프로젝트에서 `storageState`를 재사용하여 로그인 건너뛰기.
- mutable 상태가 있으면 `parallelIndex`로 worker별 계정 분리.

```typescript
// auth.setup.ts
import { test as setup } from "@playwright/test";

setup("authenticate", async ({ page }) => {
  await page.goto("/login");
  await page.getByLabel("이메일").fill("test@example.com");
  await page.getByLabel("비밀번호").fill("password");
  await page.getByRole("button", { name: "로그인" }).click();
  await page.waitForURL("/dashboard");
  await page.context().storageState({ path: ".auth/user.json" });
});
```

---

## API 테스트

**DO:**
- `request` fixture로 API 직접 호출 — UI 없이 precondition 데이터 생성.
- postcondition 검증: UI 테스트 후 API로 서버 상태 확인.
- API 테스트는 browser context 불필요 — 가볍고 빠름.

---

## CI/디버깅

**DO:**
- `trace: "on-first-retry"` + HTML report가 CI 디버깅 기본.
- 로컬: `--trace on`으로 Trace Viewer 활용.
- HTML report는 `npx playwright show-report`로 열기.
- 스크린샷: `toHaveScreenshot()`으로 시각적 회귀 테스트 (optional).
- HTML report는 flaky test를 필터링해 보여 준다. `passed`/`flaky`/`failed` 구분 활용.
- Trace Viewer로 DOM snapshot, action log, console, network를 한 번에 재구성해 조사.
- trace, report, console log에 credentials/token 같은 민감 정보가 담길 수 있다 — trusted artifact store나 암호화 사용.

**DON'T:**
- video 녹화는 기본 off — 필요 시에만 `on-first-retry`.
- CI에서 `workers`를 너무 높게 잡지 않는다 (리소스 경합).
- 모든 테스트에 `trace: "on"` 설정 금지 — 성능 비용이 큼. `on-first-retry`가 기본.

---

## 신뢰성 & 병렬화

**DO:**
- worker failure 후 worker 재기동됨 — worker-local fixture와 test data 초기화를 분명히 한다.
- `workerIndex`로 worker별 DB 사용자/test data 분리.
- `fullyParallel: true`일 때 test-level 분산, 아니면 file-level 분산 — 파일 크기 편차가 크면 shard 불균형.
- retry 시 실패한 테스트를 깨끗한 worker에서 다시 실행.
- serial group 실패 후 그룹 전체를 함께 retry — 독립 테스트보다 비용과 불안정성이 크므로 가능하면 isolated test로 분리.
- actionability log로 locator 매치 수, visible/stable/enabled 상태 확인.
- flaky 대응: 단독 실행 재현 → auto-wait/retryable assertion 적용 → selector 안정화 → shared state 격리 → artifact 수집 → 마지막으로 low-count retry.

**DON'T:**
- retry만 올려서 flaky를 숨기지 않는다.
- serial group을 남용하지 않는다 — isolated test가 기본.
