# Runtime & Environment — 예제 모음

리서치 기준일: 2026-04-04

아래 예시는 공식 문서의 환경 차이를 프론트엔드 테스트 코드에 맞게 재구성한 synthesis다.

## 1. `node` 환경에 두는 테스트

```ts
import { describe, expect, it } from "vitest"
import { buildCheckoutSummary } from "./buildCheckoutSummary"

describe("buildCheckoutSummary", () => {
  it("할인 가격을 계산한다", () => {
    expect(buildCheckoutSummary({
      subtotal: 10000,
      discountRate: 0.1,
    })).toEqual({
      subtotal: 10000,
      discountAmount: 1000,
      total: 9000,
    })
  })
})
```

왜 `node`가 맞는가:

- DOM이 필요 없다
- 브라우저 대신 계산 규칙만 보면 된다
- 가장 빠르고 deterministic하다

## 2. `jsdom` 환경에 두는 테스트

```tsx
// @vitest-environment jsdom

import { render, screen } from "@testing-library/react"
import userEvent from "@testing-library/user-event"
import { SignupForm } from "./SignupForm"

it("잘못된 이메일이면 에러를 보여준다", async () => {
  render(<SignupForm />)

  await userEvent.type(screen.getByLabelText("Email"), "invalid-email")
  await userEvent.click(screen.getByRole("button", { name: "가입하기" }))

  expect(screen.getByText("이메일 형식이 올바르지 않습니다")).toBeVisible()
})
```

왜 `jsdom`이 맞는가:

- 필요한 건 text/role/error state 같은 DOM contract다
- real browser layout이나 file input은 핵심이 아니다
- 빠른 component/integration 기본값으로 적합하다

## 3. `jsdom`에서 멈추면 안 되는 테스트

```tsx
// 이런 테스트는 jsdom에서 "돌아갈 수는" 있어도 confidence가 부족할 수 있다.
it("Tab 키로 modal focus trap이 유지된다", async () => {
  render(<SettingsModal open />)
  await userEvent.tab()
  expect(screen.getByRole("textbox", { name: "이름" })).toHaveFocus()
})
```

판단:

- 이 테스트는 브라우저 focus semantics 영향을 크게 받는다
- 따라서 결과가 중요하면 browser mode나 component runner로 올리는 편이 낫다

## 4. Vitest Browser Mode로 올리는 예시

```tsx
import { test, expect } from "vitest"
import { userEvent } from "vitest/browser"
import { render } from "vitest-browser-react"

test("키보드로 modal 안을 순환 이동한다", async () => {
  const screen = render(<SettingsModal open />)

  await screen.getByRole("textbox", { name: "이름" }).click()
  await userEvent.keyboard("{Tab}")
  await expect.element(screen.getByRole("button", { name: "저장" })).toHaveFocus()
})
```

왜 browser mode가 맞는가:

- real browser DOM, focus, keyboard semantics가 필요하다
- JSDOM이 놓칠 수 있는 브라우저 차이를 줄인다

## 5. Playwright Component Testing 예시

```tsx
import { test, expect } from "@playwright/experimental-ct-react"
import { AvatarUploader } from "./AvatarUploader"

test("파일 선택 후 미리보기를 보여준다", async ({ mount }) => {
  const component = await mount(<AvatarUploader />)

  await component.getByTestId("file-input").setInputFiles("fixtures/me.png")
  await expect(component.getByAltText("업로드 미리보기")).toBeVisible()
})
```

왜 component runner가 맞는가:

- real browser file input 동작이 필요하다
- 하지만 전체 라우팅, auth, persistence까지는 필요 없다

## 6. Playwright CT의 제약이 드러나는 예시

```tsx
// 나쁨: Node live object를 그대로 browser component에 넘기려는 경우
test("실패 예시", async ({ mount }) => {
  await mount(<ProcessViewer process={process} />)
})
```

판단:

- Playwright CT에서는 테스트는 Node에서, 컴포넌트는 browser에서 돈다
- 그래서 complex live object나 동기 callback은 그대로 넘기기 어렵다
- wrapper/stories를 만들어 plain object contract로 바꾸는 편이 맞다

## 7. Full browser app / E2E로 올리는 예시

```ts
import { test, expect } from "@playwright/test"

test("로그인 후 새로고침해도 세션이 유지된다", async ({ page }) => {
  await page.goto("/login")
  await page.getByLabel("Email").fill("kim@example.com")
  await page.getByLabel("Password").fill("test-password")
  await page.getByRole("button", { name: "로그인" }).click()

  await page.reload()

  await expect(page.getByRole("heading", { name: "대시보드" })).toBeVisible()
})
```

왜 e2e가 맞는가:

- URL, auth, cookie/storage, 새로고침 후 persistence를 같이 봐야 한다
- component/browser test만으로는 이 contract를 보장하지 못한다

## 8. MSW in Node 예시

```ts
// vitest.setup.ts
import { beforeAll, afterEach, afterAll } from "vitest"
import { server } from "./src/mocks/node"

beforeAll(() => server.listen())
afterEach(() => server.resetHandlers())
afterAll(() => server.close())
```

```ts
// src/mocks/node.ts
import { setupServer } from "msw/node"
import { handlers } from "./handlers"

export const server = setupServer(...handlers)
```

왜 이렇게 하는가:

- Node 환경에서는 `msw/node`가 process의 request module을 patching한다
- 테스트 러너 lifecycle에 맞춰 listen/reset/close를 둬야 한다

## 9. MSW in Browser 예시

```ts
// src/mocks/browser.ts
import { setupWorker } from "msw/browser"
import { handlers } from "./handlers"

export const worker = setupWorker(...handlers)
```

```ts
// src/main.tsx
async function enableMocking() {
  if (import.meta.env.MODE !== "development") return

  const { worker } = await import("./mocks/browser")
  await worker.start()
}

await enableMocking()
```

왜 이렇게 하는가:

- browser에서는 Service Worker registration이 비동기다
- 초기 렌더보다 늦게 시작하면 첫 요청을 놓치는 race condition이 생길 수 있다

## 10. 환경 선택 미니 가이드

- reducer, parser, formatter면 `node`
- text/role/error/loading state면 `jsdom`
- focus, keyboard, file input, CSS layout이면 `browser mode` 또는 `CT`
- auth, redirect, persistence, SSR route contract면 `e2e`
- network mocking은 현재 runtime에 맞춰 `msw/node` 또는 `msw/browser`

## Sources

- https://testing-library.com/docs/
- https://vitest.dev/guide/environment
- https://vitest.dev/guide/browser/why
- https://vitest.dev/guide/browser/component-testing
- https://playwright.dev/docs/test-components
- https://playwright.dev/docs/best-practices
- https://github.com/jsdom/jsdom
- https://mswjs.io/docs/integrations/browser
- https://mswjs.io/docs/integrations/node
- https://docs.cypress.io/app/core-concepts/testing-types
- https://docs.cypress.io/app/faq
