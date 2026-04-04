# Frontend Test Boundaries — 예제 모음

리서치 기준일: 2026-04-04

아래 예시는 특정 문서를 그대로 옮긴 것이 아니라, 공식 문서의 경계 기준을 프론트엔드 코드베이스에 맞게 재구성한 synthesis다.

## 1. Unit으로 내려야 하는 예시

UI와 무관한 계산은 컴포넌트 안에 두지 말고 unit으로 내리는 편이 낫다.

```ts
export function getSubmitState(input: {
  email: string
  agreed: boolean
}) {
  if (!input.email.includes("@")) return "invalid-email"
  if (!input.agreed) return "needs-consent"
  return "submittable"
}

test("동의하지 않으면 submit 불가", () => {
  expect(getSubmitState({
    email: "kim@example.com",
    agreed: false,
  })).toBe("needs-consent")
})
```

이 경계가 맞는 이유:

- 브라우저 없이도 의미가 있다
- 반환값 계약이 명확하다
- DOM을 띄우는 비용이 없다

## 2. JSDOM component test로 충분한 예시

텍스트/role/disabled 상태 같은 DOM contract는 JSDOM 기반 component test로 충분한 경우가 많다.

```tsx
render(<SignupForm />)

await userEvent.type(screen.getByLabelText("Email"), "invalid-email")
await userEvent.click(screen.getByRole("checkbox", { name: "약관 동의" }))
await userEvent.click(screen.getByRole("button", { name: "가입하기" }))

expect(screen.getByText("이메일 형식이 올바르지 않습니다")).toBeVisible()
expect(screen.getByRole("button", { name: "가입하기" })).toBeDisabled()
```

이 경계가 맞는 이유:

- 보고 싶은 것은 DOM contract다
- CSS layout이나 실제 브라우저 API가 핵심이 아니다
- 사용자는 form validation 결과만 관찰하면 된다

## 3. 높은 트리의 integration test가 필요한 예시

단일 컴포넌트보다 `Router + Query + Page` 협업이 핵심이면 상위 트리 테스트가 맞다.

```tsx
server.use(
  http.get("/api/products", () =>
    HttpResponse.json([
      { id: 1, name: "Laptop", category: "Electronics" },
      { id: 2, name: "Book", category: "Education" },
    ])
  )
)

render(
  <MemoryRouter initialEntries={["/products"]}>
    <AppProviders>
      <ProductsPage />
    </AppProviders>
  </MemoryRouter>
)

expect(await screen.findByText("Laptop")).toBeVisible()
expect(screen.getByText("Book")).toBeVisible()

await userEvent.selectOptions(
  screen.getByLabelText("카테고리"),
  "Electronics"
)

expect(screen.getByText("Laptop")).toBeVisible()
expect(screen.queryByText("Book")).not.toBeInTheDocument()
```

이 경계가 맞는 이유:

- 핵심 리스크가 내부 wiring과 data flow에 있다
- 페이지 전체 URL 진입이나 auth는 아직 필요 없다
- 컴포넌트 하나만 올리면 협업 오류를 놓친다

## 4. Browser component test로 올려야 하는 예시

focus, keyboard, 실제 파일 선택, CSS/브라우저 API가 핵심이면 real browser runner가 더 맞다.

```ts
test("Tab 이동 시 modal 내부에서 focus trap이 유지된다", async ({ mount, page }) => {
  const component = await mount(<SettingsModal open />)

  await page.keyboard.press("Tab")
  await expect(component.getByRole("textbox", { name: "이름" })).toBeFocused()

  await page.keyboard.press("Tab")
  await expect(component.getByRole("button", { name: "저장" })).toBeFocused()
})
```

이 경계가 맞는 이유:

- 실제 focus 이동은 브라우저 semantics 영향을 받는다
- JSDOM만으로는 브라우저 차이를 놓칠 수 있다
- modal accessibility contract를 검증하고 있다

## 5. Browser component test가 맞지만 E2E는 아닌 예시

```ts
test("이미지 업로드 컴포넌트가 미리보기를 표시한다", async ({ mount }) => {
  const component = await mount(<AvatarUploader />)

  await component.getByTestId("file-input").setInputFiles("fixtures/me.png")
  await expect(component.getByAltText("업로드 미리보기")).toBeVisible()
})
```

왜 E2E가 아닌가:

- 전체 페이지 라우팅, 서버 저장, 권한 정책은 관심사가 아니다
- 진짜 브라우저의 file input 동작은 필요하다
- 따라서 component를 real browser에 mount하는 경계가 가장 싸다

## 6. E2E로 올려야 하는 예시

페이지 진입, 서버 데이터, redirect, persistence가 엮이면 전체 앱 경계가 필요하다.

```ts
test("로그인 후 결제 페이지로 이동하면 저장된 장바구니가 복원된다", async ({ page }) => {
  await page.goto("/login")

  await page.getByLabel("Email").fill("kim@example.com")
  await page.getByLabel("Password").fill("test-password")
  await page.getByRole("button", { name: "로그인" }).click()

  await page.goto("/checkout")

  await expect(page.getByRole("heading", { name: "결제" })).toBeVisible()
  await expect(page.getByText("MacBook Pro")).toBeVisible()
  await expect(page.getByText("총 1개 상품")).toBeVisible()
})
```

이 경계가 맞는 이유:

- URL, auth, storage, server response, 화면 연결이 모두 중요하다
- component/integration 수준에서는 이 contract 전체를 보장하지 못한다

## 7. Next.js 페이지를 component test로 끝내면 안 되는 예시

```tsx
// pages/dashboard.tsx
export async function getServerSideProps() {
  return {
    props: {
      user: await loadUserFromSession(),
    },
  }
}

export default function DashboardPage({ user }) {
  return <h1>{user.name}</h1>
}
```

이 경우 component test에서 `DashboardPage`만 직접 렌더하면 `getServerSideProps` 계약은 빠진다.

판단:

- `DashboardPage` 내부 렌더 분기 자체는 component test 가능
- 하지만 페이지 contract 전체, 즉 서버 메서드 + props 주입 + 라우팅까지 보려면 e2e가 맞다

## 8. 경계 선택 미니 체크리스트

- 브라우저 없이 의미가 있으면 `unit`
- mounted tree 안의 UI contract면 `component`
- 내부 협업까지 보면 `integration`
- URL, auth, persistence, server-only path가 걸리면 `e2e`
- focus/layout/browser API가 핵심이면 `real browser`
- text/role/error state만 보면 `jsdom`부터 시도

## Sources

- https://testing-library.com/docs/
- https://testing-library.com/docs/react-testing-library/faq/
- https://github.com/jsdom/jsdom
- https://vitest.dev/guide/browser/why
- https://vitest.dev/guide/browser/component-testing
- https://playwright.dev/docs/test-components
- https://docs.cypress.io/app/core-concepts/testing-types
- https://docs.cypress.io/app/component-testing/get-started
- https://docs.cypress.io/app/component-testing/react/overview
- https://docs.cypress.io/app/faq
