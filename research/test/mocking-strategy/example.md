# Mocking Strategy — 예제 모음

리서치 기준일: 2026-04-04

아래 예시는 특정 문서를 그대로 옮긴 것이 아니라, 수집한 원칙을 프론트엔드 테스트 흐름으로 재구성한 synthesis다.

## 1. network mock은 공유 baseline과 per-test override로 운용

```ts
// vitest.setup.ts
import { afterAll, afterEach, beforeAll } from "vitest"
import { setupServer } from "msw/node"
import { http, HttpResponse } from "msw"

export const server = setupServer(
  http.get("/api/profile", () =>
    HttpResponse.json({ name: "Kim", tier: "pro" })
  )
)

beforeAll(() => server.listen({ onUnhandledRequest: "error" }))
afterEach(() => server.resetHandlers())
afterAll(() => server.close())
```

```tsx
test("프로필 API가 500이면 에러 배너를 보여준다", async () => {
  server.use(
    http.get("/api/profile", () =>
      new HttpResponse(null, { status: 500 })
    )
  )

  render(<ProfilePage />)

  expect(
    await screen.findByRole("alert", { name: "프로필을 불러오지 못했습니다" })
  ).toBeVisible()
})
```

핵심:

- 평소 응답은 baseline handler에 둔다
- 특정 실패 시나리오만 테스트 안에서 override한다
- `afterEach(resetHandlers)`로 다음 테스트에 누수되지 않게 한다

## 2. request 내용을 직접 assert하지 말고 handler가 결과를 만들게 한다

```ts
server.use(
  http.post("/login", async ({ request }) => {
    const form = await request.formData()
    const email = form.get("email")

    if (!email) {
      return HttpResponse.json(
        { message: "Missing email" },
        { status: 400 }
      )
    }

    return HttpResponse.json({ ok: true })
  })
)

render(<LoginPage />)
await userEvent.click(screen.getByRole("button", { name: "로그인" }))

expect(await screen.findByText("Missing email")).toBeVisible()
```

핵심:

- 테스트 본문에서 `request.body.email`을 직접 검사하지 않는다
- 요청이 잘못되면 서버가 어떻게 반응하는지를 모델링한다
- assertion은 화면 결과를 향한다

## 3. e2e에서는 완전 mock과 response patch를 구분한다

```ts
test("실서버를 치지 않고 fruits 응답을 고정한다", async ({ page }) => {
  await page.route("**/api/v1/fruits", async (route) => {
    await route.fulfill({
      json: [{ id: 21, name: "Strawberry" }],
    })
  })

  await page.goto("/fruits")

  await expect(page.getByText("Strawberry")).toBeVisible()
})
```

```ts
test("실제 응답은 유지하되 한 항목만 추가한다", async ({ page }) => {
  await page.route("**/api/v1/fruits", async (route) => {
    const response = await route.fetch()
    const json = await response.json()
    json.push({ id: 100, name: "Loquat" })
    await route.fulfill({ response, json })
  })

  await page.goto("/fruits")

  await expect(page.getByText("Loquat", { exact: true })).toBeVisible()
})
```

선택 기준:

- 응답 전체를 고정해도 되면 full mock
- 나머지 계약은 유지하고 일부만 흔들고 싶으면 response patch

## 4. time mock은 business rule이나 timer logic에만 쓴다

```ts
import { afterEach, beforeEach, expect, it, vi } from "vitest"

function canPurchaseNow() {
  const hour = new Date().getHours()
  return hour >= 9 && hour < 18
}

beforeEach(() => {
  vi.useFakeTimers()
})

afterEach(() => {
  vi.useRealTimers()
})

it("영업시간 안이면 구매 가능", () => {
  vi.setSystemTime(new Date(2026, 3, 4, 13))
  expect(canPurchaseNow()).toBe(true)
})
```

```ts
it("debounce가 지나기 전에는 검색을 보내지 않는다", () => {
  const search = vi.fn()
  scheduleSearch(search)

  vi.advanceTimersByTime(299)
  expect(search).not.toHaveBeenCalled()

  vi.advanceTimersByTime(1)
  expect(search).toHaveBeenCalledTimes(1)
})
```

핵심:

- 시간 자체가 요구사항일 때만 fake timer를 쓴다
- UI 완료 대기에는 `sleep` 대신 조건 기반 assertion을 쓴다
- timer/date는 매 테스트 뒤 복구한다

## 5. module mock은 spy부터 검토하고, full mock은 좁게 쓴다

```ts
import * as mailer from "~/infra/mailer"

vi.spyOn(mailer, "sendWelcomeEmail").mockResolvedValue({
  id: "test-message",
})

await createAccount({ email: "kim@example.com" })

expect(mailer.sendWelcomeEmail).toHaveBeenCalledWith("kim@example.com")
```

```ts
vi.mock(import("~/infra/random"), () => ({
  randomUUID: () => "fixed-id",
}))
```

판단 기준:

- 원래 구현은 유지하고 호출만 관찰하면 `spy`
- nondeterministic host API를 고정해야 하면 narrow full mock
- 같은 파일 내부 함수 호출을 바꿀 수 있다고 기대하면 안 된다

## 6. file system은 manual stub보다 in-memory fs를 쓴다

```ts
// __mocks__/fs.cjs
const { fs } = require("memfs")
module.exports = fs
```

```ts
// __mocks__/fs/promises.cjs
const { fs } = require("memfs")
module.exports = fs.promises
```

```ts
import { beforeEach, expect, it, vi } from "vitest"
import { fs, vol } from "memfs"
import { loadConfig } from "./load-config"

vi.mock("node:fs")
vi.mock("node:fs/promises")

beforeEach(() => {
  vol.reset()
})

it("메모리 파일 시스템에서 설정을 읽는다", async () => {
  fs.writeFileSync("/app/config.json", '{"theme":"light"}')

  await expect(loadConfig("/app/config.json")).resolves.toEqual({
    theme: "light",
  })
})
```

핵심:

- 실제 디스크를 건드리지 않는다
- 파일 상태를 테스트가 완전히 통제한다
- `fs` 계약을 유지하면서도 부작용을 줄인다

## 7. 안 좋은 예시

### 나쁨: API helper를 직접 mock

```ts
vi.mock("~/features/profile/api", () => ({
  fetchProfile: vi.fn().mockResolvedValue({ name: "Kim" }),
}))
```

문제:

- 실제 fetch 경로, HTTP status, parse, retry, error mapping을 모두 건너뛴다
- import 구조가 바뀌면 테스트가 쉽게 깨진다

### 나쁨: request body 자체를 테스트 본문에서 검사

```ts
expect(loginHandler).toHaveBeenCalledWith({
  email: "kim@example.com",
})
```

문제:

- 사용자 관찰 결과가 아니라 구현 세부에 묶인다
- request validation은 handler에서 에러 응답으로 모델링하는 편이 더 production과 닮아 있다

## Sources

- https://playwright.dev/docs/mock
- https://vitest.dev/guide/mocking/requests
- https://vitest.dev/guide/mocking/modules
- https://vitest.dev/guide/mocking/dates
- https://vitest.dev/guide/mocking/timers
- https://vitest.dev/guide/mocking/file-system
- https://mswjs.io/docs/best-practices/avoid-request-assertions
- https://mswjs.io/docs/best-practices/network-behavior-overrides
- https://mswjs.io/docs/integrations/node
