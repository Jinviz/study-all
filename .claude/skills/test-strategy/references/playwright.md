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

**DON'T:**
- `page.waitForTimeout(ms)` 금지.
- `page.$("css-selector")` 대신 locator 사용.
- `nth()`, `first()` 같은 인덱스 선택 최소화.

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

**DON'T:**
- video 녹화는 기본 off — 필요 시에만 `on-first-retry`.
- CI에서 `workers`를 너무 높게 잡지 않는다 (리소스 경합).
