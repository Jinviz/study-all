# Accessibility Assertions — 예제 모음

리서치 기준일: 2026-04-04

아래 예시는 특정 문서를 그대로 옮긴 것이 아니라, 수집한 원칙을 프론트엔드 테스트 흐름으로 재구성한 synthesis다.

## 1. interactive element는 `role + name`을 기본값으로 둔다

```tsx
render(<SaveForm />)

const saveButton = screen.getByRole("button", { name: /save/i })
await userEvent.click(saveButton)

expect(saveButton).toBeDisabled()
expect(screen.getByRole("status")).toHaveTextContent("Saving...")
```

핵심:

- 버튼을 CSS class나 test id로 찾지 않는다
- query 자체가 "이 요소가 버튼으로 인식되고 이름이 Save인가"를 검증한다
- 그 뒤 disabled/status 같은 상태 assertion을 붙인다

## 2. password input은 `label`로 찾는다

```tsx
render(<LoginForm />)

await userEvent.type(screen.getByLabelText("Email"), "kim@example.com")
await userEvent.type(screen.getByLabelText("Password"), "secret-password")
await userEvent.click(screen.getByRole("button", { name: "Sign in" }))
```

이유:

- password input은 implicit role이 없어서 `getByRole("textbox")`에 기대면 안 된다
- 이 경우 label query가 더 정확하다

## 3. role filter 자체로 semantic state를 드러낼 수 있다

```tsx
render(<SettingsTabs />)

const activeTab = screen.getByRole("tab", { selected: true })
const saveToggle = screen.getByRole("button", { pressed: true })

expect(activeTab).toHaveTextContent("Profile")
expect(saveToggle).toHaveTextContent("Autosave")
```

핵심:

- `selected`, `pressed`, `checked`, `current` 같은 상태는 query 단계에서 바로 좁힐 수 있다
- assertion 본문이 더 짧아지고 의도가 분명해진다

## 4. semantic matcher로 form 오류를 검증한다

```tsx
test("이메일 필드가 required/invalid/error semantics를 노출한다", async () => {
  const { getByRole } = render(<SignupForm />)

  const email = getByRole("textbox", { name: "Email" })
  const submit = getByRole("button", { name: "Create account" })

  await userEvent.click(submit)

  await expect.element(email).toBeRequired()
  await expect.element(email).toBeInvalid()
  await expect.element(email).toHaveAccessibleErrorMessage("Email is required")
})
```

핵심:

- 단순히 `"이메일은 필수입니다"` 텍스트가 보이는지만 보지 않는다
- assistive technology가 읽을 수 있는 error semantics까지 함께 본다

## 5. accessible name과 description을 직접 검증할 수 있다

```tsx
const { getByRole } = render(
  <>
    <button aria-describedby="save-help">
      Save
    </button>
    <p id="save-help">
      Saves changes without publishing them
    </p>
  </>
)

const saveButton = getByRole("button", { name: "Save" })

await expect.element(saveButton).toHaveAccessibleName("Save")
await expect.element(saveButton).toHaveAccessibleDescription(
  "Saves changes without publishing them"
)
```

핵심:

- `aria-describedby` 연결이 실제 accessible description으로 계산되는지 본다
- raw attribute 존재 여부보다 사용자/스크린리더 관점에 가깝다

## 6. dialog는 속성만이 아니라 focus와 keyboard flow까지 본다

```tsx
test("설정 모달이 접근 가능한 dialog contract를 만족한다", async () => {
  const { getByRole, getByLabelText } = render(
    <SettingsModal isOpen={true} />
  )

  const dialog = getByRole("dialog", { name: "Settings" })

  await expect.element(dialog).toHaveFocus()
  await expect.element(dialog).toHaveAttribute("aria-modal", "true")

  const firstField = getByLabelText("Username")
  const saveButton = getByRole("button", { name: "Save" })

  await firstField.click()
  await userEvent.keyboard("{Shift>}{Tab}{/Shift}")
  await expect.element(saveButton).toHaveFocus()

  await userEvent.keyboard("{Escape}")
  await expect.element(dialog).not.toBeInTheDocument()
})
```

핵심:

- `role="dialog"`만 있으면 끝이 아니다
- focus 이동, trap, dismiss key 같은 상호작용 contract를 같이 확인해야 한다
- 이런 검증은 real browser component test가 특히 유리하다

## 7. axe scan은 원하는 상태에 도달한 뒤 필요한 영역만 돌린다

```ts
import { test, expect } from "@playwright/test"
import AxeBuilder from "@axe-core/playwright"

test("열린 내비게이션 메뉴에 자동 검출 가능한 접근성 위반이 없다", async ({
  page,
}) => {
  await page.goto("https://your-site.example")
  await page.getByRole("button", { name: "Navigation Menu" }).click()
  await page.locator("#navigation-menu-flyout").waitFor()

  const results = await new AxeBuilder({ page })
    .include("#navigation-menu-flyout")
    .withTags(["wcag2a", "wcag2aa", "wcag21a", "wcag21aa"])
    .analyze()

  expect(results.violations).toEqual([])
})
```

핵심:

- 페이지 전체를 무조건 한 번에 돌리기보다, 지금 검증하려는 영역을 scope로 좁힌다
- interaction 뒤 상태가 바뀌는 UI는 `analyze()` 전에 원하는 상태를 먼저 만든다

## 8. aria snapshot은 큰 구조 회귀에만 제한적으로 쓴다

```ts
await expect(page.getByRole("banner")).toMatchAriaSnapshot(`
  - banner:
    - heading "Dashboard" [level=1]
    - navigation:
      - link "Overview"
      - link "Billing"
      - link "Settings"
`)
```

좋은 용도:

- landmark 구조
- heading hierarchy
- stable한 navigation/list structure

피해야 할 용도:

- 작은 버튼 하나의 이름 검증
- 자주 바뀌는 동적 콘텐츠 전체

## 9. 안 좋은 예시

### 나쁨: `testid`와 raw attribute만 본다

```tsx
const email = screen.getByTestId("email-input")
expect(email).toHaveAttribute("aria-invalid", "true")
```

문제:

- 사용자가 어떻게 요소를 찾는지 반영하지 않는다
- accessible error message나 label association은 놓치기 쉽다

### 나쁨: axe 결과 전체를 snapshot으로 저장한다

```ts
const results = await new AxeBuilder({ page }).analyze()
expect(results.violations).toMatchSnapshot()
```

문제:

- 구현 세부 HTML까지 끌려 들어와 brittle하다
- 정말 보고 싶은 건 `violations`가 비었는지, 혹은 특정 known issue만 남았는지다

### 나쁨: dialog 속성만 보고 상호작용은 보지 않는다

```tsx
expect(screen.getByRole("dialog")).toHaveAttribute("aria-modal", "true")
```

문제:

- 실제로 focus가 옮겨졌는지, Escape로 닫히는지, 탭 순환이 맞는지 알 수 없다

## 10. 실무용 배치안

1. 기본 query는 `role + name`, form 예외는 `label`로 간다.
2. semantic matcher가 있으면 raw `aria-*` 비교보다 matcher를 우선 쓴다.
3. focus/keyboard/dialog는 browser mode나 e2e에 배치한다.
4. axe scan은 targeted assertion을 대체하지 않고 보완한다.
5. 수동 평가가 필요한 항목을 별도로 남긴다.

## Sources

- https://testing-library.com/docs/queries/about/
- https://testing-library.com/docs/queries/byrole/
- https://testing-library.com/docs/queries/bylabeltext/
- https://playwright.dev/docs/locators
- https://playwright.dev/docs/api/class-locatorassertions
- https://playwright.dev/docs/accessibility-testing
- https://playwright.dev/docs/aria-snapshots
- https://vitest.dev/api/browser/assertions.html
- https://vitest.dev/guide/browser/component-testing
