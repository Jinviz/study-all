# Package: Playwright — 예제 모음

리서치 기준일: 2026-04-04

아래 예시는 `.ref/playwright` 문서를 바탕으로 실무용 기본 패턴만 재구성한 synthesis다.

## 1. 기본 `playwright.config.ts`

```ts
import { defineConfig, devices } from "@playwright/test"

export default defineConfig({
  testDir: "tests",
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 1 : 0,
  workers: process.env.CI ? 2 : undefined,
  reporter: "html",
  use: {
    baseURL: "http://127.0.0.1:3000",
    trace: "on-first-retry",
  },
  projects: [
    {
      name: "chromium",
      use: { ...devices["Desktop Chrome"] },
    },
    {
      name: "firefox",
      use: { ...devices["Desktop Firefox"] },
    },
  ],
  webServer: {
    command: "npm run dev",
    url: "http://127.0.0.1:3000",
    reuseExistingServer: !process.env.CI,
  },
})
```

핵심:

- CI 정책은 `forbidOnly`, `retries`, `workers`, `trace`에서 대부분 드러난다
- `baseURL`과 `webServer`를 같이 두면 local/CI 실행 흐름이 단순해진다
- multi-browser는 `projects`가 기본 진입점이다

## 2. E2E test는 locator와 web-first assertion으로 쓴다

```ts
import { test, expect } from "@playwright/test"

test("사용자가 로그인 후 대시보드를 본다", async ({ page }) => {
  await page.goto("/login")

  await page.getByLabel("이메일").fill("kim@example.com")
  await page.getByLabel("비밀번호").fill("password")
  await page.getByRole("button", { name: "로그인" }).click()

  await expect(page).toHaveURL(/dashboard/)
  await expect(page.getByRole("heading", { name: "대시보드" })).toBeVisible()
})
```

핵심:

- `page.goto("/login")`는 `baseURL` 전제에서 상대 경로를 쓴다
- `getByRole`, `getByLabel`이 기본 locator다
- `toHaveURL`, `toBeVisible` 같은 async matcher가 manual wait를 대체한다

## 3. APIRequestContext로 precondition을 만든 뒤 UI를 검증할 수 있다

```ts
import { test, expect } from "@playwright/test"

test("API로 만든 초안이 목록 상단에 보인다", async ({ page, request }) => {
  const response = await request.post("/api/posts", {
    data: {
      title: "Draft from API",
      status: "draft",
    },
  })

  expect(response.ok()).toBeTruthy()

  await page.goto("/posts")
  await expect(page.getByRole("row").first()).toContainText("Draft from API")
})
```

사용 포인트:

- UI만으로 seed하지 않아도 된다
- 같은 config의 `baseURL`과 headers를 API fixture가 공유할 수 있다
- post-condition 검증에도 같은 방식으로 request를 붙일 수 있다

## 4. 공통 준비는 hook보다 fixture로 올리는 편이 낫다

```ts
import { test as base } from "@playwright/test"

class BillingPage {
  constructor(private readonly page: import("@playwright/test").Page) {}

  async goto() {
    await this.page.goto("/billing")
  }

  async payNow() {
    await this.page.getByRole("button", { name: "결제하기" }).click()
  }
}

export const test = base.extend<{ billingPage: BillingPage }>({
  billingPage: async ({ page }, use) => {
    const billingPage = new BillingPage(page)
    await billingPage.goto()
    await use(billingPage)
  },
})
```

```ts
import { expect } from "@playwright/test"
import { test } from "../playwright/fixtures"

test("청구서 결제를 시작한다", async ({ billingPage, page }) => {
  await billingPage.payNow()
  await expect(page.getByRole("heading", { name: "결제 확인" })).toBeVisible()
})
```

핵심:

- setup/teardown을 fixture 안에 묶어 재사용한다
- 테스트는 환경 준비보다 행위와 assertion에 집중한다
- 페이지 단위 helper는 fixture와 결합할 때 가장 깔끔하다

## 5. shared account auth는 setup project + `storageState`가 기본값이다

```ts
// tests/auth.setup.ts
import { test as setup, expect } from "@playwright/test"

setup("authenticate", async ({ page }) => {
  await page.goto("/login")
  await page.getByLabel("이메일").fill(process.env.E2E_EMAIL!)
  await page.getByLabel("비밀번호").fill(process.env.E2E_PASSWORD!)
  await page.getByRole("button", { name: "로그인" }).click()
  await expect(page.getByRole("button", { name: "프로필" })).toBeVisible()
  await page.context().storageState({ path: "playwright/.auth/user.json" })
})
```

```ts
// playwright.config.ts
projects: [
  { name: "setup", testMatch: /.*\\.setup\\.ts/ },
  {
    name: "chromium",
    use: {
      ...devices["Desktop Chrome"],
      storageState: "playwright/.auth/user.json",
    },
    dependencies: ["setup"],
  },
]
```

핵심:

- 로그인은 한 번만 수행하고 상태를 재사용한다
- setup project를 dependency로 두면 실행 순서가 명시적이다
- `playwright/.auth`는 `.gitignore` 아래에 둬야 한다

## 6. 서버 상태를 바꾸는 테스트는 worker별 계정을 나눈다

```ts
import { test as base } from "@playwright/test"
import fs from "node:fs"
import path from "node:path"

export const test = base.extend<{}, { workerStorageState: string }>({
  storageState: ({ workerStorageState }, use) => use(workerStorageState),

  workerStorageState: [async ({ browser }, use) => {
    const id = test.info().parallelIndex
    const fileName = path.resolve(test.info().project.outputDir, `.auth/${id}.json`)

    if (fs.existsSync(fileName)) {
      await use(fileName)
      return
    }

    const account = await acquireAccount(id)
    const page = await browser.newPage({ storageState: undefined })

    await page.goto("/login")
    await page.getByLabel("이메일").fill(account.email)
    await page.getByLabel("비밀번호").fill(account.password)
    await page.getByRole("button", { name: "로그인" }).click()
    await page.context().storageState({ path: fileName })

    await page.close()
    await use(fileName)
  }, { scope: "worker" }],
})
```

핵심:

- `parallelIndex`를 worker별 식별자로 쓴다
- retry나 병렬 실행 중에도 계정 충돌을 줄일 수 있다
- shared mutable state가 있는 E2E에는 이 패턴이 더 안전하다

## 7. Component testing은 real browser 기반이지만 wrapper를 두는 편이 낫다

```tsx
import { test, expect } from "@playwright/experimental-ct-react"
import { ButtonForTest } from "./Button.story"

test("버튼 클릭 이벤트가 발생한다", async ({ mount }) => {
  let clicked = false

  const component = await mount(
    <ButtonForTest
      title="Submit"
      onClick={() => {
        clicked = true
      }}
    />
  )

  await expect(component).toContainText("Submit")
  await component.click()
  expect(clicked).toBeTruthy()
})
```

핵심:

- import 자체가 `experimental-ct-*` 패키지다
- component는 real browser에 mount되므로 layout/event/focus 계열 confidence가 높다
- 복잡한 runtime object를 그대로 넘기기 어렵기 때문에 story/wrapper 레이어가 유용하다

## 8. trace와 report는 실패 후 조사 흐름의 기본 도구다

```bash
pnpm exec playwright test --trace on
pnpm exec playwright show-report
pnpm exec playwright show-trace test-results/example/trace.zip
```

운영 포인트:

- 로컬 디버깅에서는 `--trace on`으로 바로 trace를 본다
- CI에서는 보통 config에서 `trace: "on-first-retry"`를 둔다
- HTML report는 trace attachment를 여는 기본 진입점이다

## Sources

- 출처: .ref/playwright/src/writing-tests-js.md
- 출처: .ref/playwright/src/api-testing-js.md
- 출처: .ref/playwright/src/test-fixtures-js.md
- 출처: .ref/playwright/src/auth.md
- 출처: .ref/playwright/src/test-components-js.md
- 출처: .ref/playwright/src/test-configuration-js.md
- 출처: .ref/playwright/src/test-projects-js.md
- 출처: .ref/playwright/src/test-webserver-js.md
- 출처: .ref/playwright/src/trace-viewer.md
