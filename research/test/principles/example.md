# Testing Principles — 예제 모음

리서치 기준일: 2026-04-04

아래 예시는 특정 라이브러리 문서를 그대로 옮긴 것이 아니라, 수집한 원칙을 프론트엔드 테스트 코드로 재구성한 synthesis다.

## 1. 구현 세부 대신 사용자 관찰 결과를 검증

```ts
// 나쁨: DOM 구조와 CSS class에 묶임
expect(container.querySelector(".primary")?.classList.contains("disabled")).toBe(true)

// 좋음: 사용자가 보는 상태를 검증
expect(
  screen.getByRole("button", { name: "결제하기" })
).toBeDisabled()
```

왜 나은가:

- 버튼이 `button.primary`가 아니어도 된다
- 스타일 시스템을 바꿔도 "비활성 버튼"이라는 사용자 의미만 유지되면 테스트가 산다

## 2. 테스트는 단독 실행 가능해야 한다

```ts
import { test, expect } from "@playwright/test"

test.beforeEach(async ({ page, request }) => {
  await request.post("/test/seed", {
    data: {
      user: { email: "kim@example.com", plan: "pro" },
      invoices: [],
    },
  })

  await page.goto("/login")
  await page.getByLabel("Email").fill("kim@example.com")
  await page.getByLabel("Password").fill("test-password")
  await page.getByRole("button", { name: "로그인" }).click()
})

test("청구서가 없으면 empty state를 보여준다", async ({ page }) => {
  await page.goto("/billing")
  await expect(page.getByRole("heading", { name: "청구 내역" })).toBeVisible()
  await expect(page.getByText("아직 발행된 청구서가 없습니다")).toBeVisible()
})
```

핵심:

- 이전 테스트가 로그인해 두었기를 기대하지 않는다
- 필요한 상태를 테스트가 직접 seed한다
- `it.only`로 돌려도 통과할 수 있다

## 3. mock은 내부 함수보다 시스템 경계에서 둔다

```ts
// 나쁨: 구현 세부 함수에 강하게 결합
vi.mock("~/features/profile/api", () => ({
  fetchProfile: vi.fn().mockResolvedValue({ name: "Kim" }),
}))

// 좋음: HTTP 경계에서 응답을 통제
server.use(
  http.get("/api/profile", () =>
    HttpResponse.json({ name: "Kim", tier: "pro" })
  )
)

render(<ProfilePage />)

expect(await screen.findByRole("heading", { name: "Kim" })).toBeVisible()
expect(screen.getByText("pro")).toBeVisible()
```

핵심:

- 컴포넌트는 실제 fetch 경로, loading 상태, error handling을 그대로 거친다
- 리팩터링으로 내부 모듈 구조가 바뀌어도 API contract가 같으면 테스트를 유지하기 쉽다

## 4. selector는 의미 또는 explicit contract를 따른다

```ts
// copy 자체가 요구사항이면 text/role을 쓴다
await expect(page.getByRole("button", { name: "삭제" })).toBeVisible()

// copy 변경 가능성이 높으면 explicit contract를 쓴다
await page.getByTestId("dialog-confirm").click()
```

선택 기준:

| 상황 | 권장 selector |
|---|---|
| 접근 가능한 이름이 제품 요구사항 자체다 | `getByRole`, `getByLabelText`, `getByText` |
| 문구는 바뀔 수 있지만 상호작용 지점은 고정돼야 한다 | `getByTestId`, `data-cy`, `data-testid` |
| CSS 구조나 클래스명만 알고 있다 | selector를 다시 설계한다 |

## 5. 시간 기반 대기 대신 조건 기반 대기

```ts
// 나쁨
await page.getByRole("button", { name: "저장" }).click()
await page.waitForTimeout(1000)
await expect(page.getByText("저장되었습니다")).toBeVisible()

// 좋음
await page.getByRole("button", { name: "저장" }).click()
await expect(page.getByRole("status")).toHaveText("저장되었습니다")
```

핵심:

- 성공 조건이 무엇인지 코드에서 바로 읽힌다
- 로컬이 빠르든 CI가 느리든 같은 의도로 동작한다

## 6. broad assertion보다 narrow assertion을 우선

```ts
// 나쁨: 관련 없는 필드 변화까지 실패를 만든다
expect(result).toEqual({
  status: "success",
  message: "저장되었습니다",
  createdAt: "2026-04-04T12:00:00.000Z",
  requestId: "req-123",
})

// 좋음: 지금 검증하려는 invariant만 본다
expect(result.status).toBe("success")
expect(result.message).toBe("저장되었습니다")
```

프론트엔드 DOM에서도 같은 원칙이 적용된다.

```ts
expect(screen.getByRole("status")).toHaveTextContent("저장되었습니다")
expect(screen.getByRole("button", { name: "저장" })).toBeEnabled()
```

## 7. E2E는 "작은 assertion 하나"보다 "한 사용자 story"를 검증한다

```ts
test("사용자가 프로필을 수정하고 성공 메시지를 본다", async ({ page }) => {
  await page.goto("/settings/profile")

  await page.getByLabel("이름").fill("Kim Younghoon")
  await page.getByRole("button", { name: "저장" }).click()

  await expect(page.getByRole("status")).toHaveText("저장되었습니다")
  await expect(page.getByDisplayValue("Kim Younghoon")).toBeVisible()
})
```

핵심:

- 이 테스트는 하나의 사용자 story를 끝까지 본다
- assertion이 2개 이상이어도 같은 flow를 설명하므로 유지보수성이 나쁘지 않다
- 반대로 unrelated scenario를 한 테스트에 섞으면 실패 원인이 흐려진다

## Sources

- https://testing-library.com/docs/guiding-principles
- https://testing-library.com/docs/queries/about
- https://playwright.dev/docs/best-practices
- https://playwright.dev/docs/browser-contexts
- https://docs.cypress.io/app/core-concepts/best-practices
- https://testing.googleblog.com/2012/10/hermetic-servers.html
- https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html
- https://testing.googleblog.com/2024/02/increase-test-fidelity-by-avoiding-mocks.html
- https://testing.googleblog.com/2024/04/prefer-narrow-assertions-in-unit-tests.html
- https://testing.googleblog.com/2024/05/test-failures-should-be-actionable.html
