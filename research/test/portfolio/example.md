# Test Portfolio — 예제 모음

리서치 기준일: 2026-04-04

아래 예시는 특정 회사의 실측 비율이 아니라, 수집한 모델을 프론트엔드 실무 흐름으로 재구성한 synthesis다.

## 1. 회원가입 기능 하나를 포트폴리오로 분해하면

### Static

- `SignupFormProps` 타입 정합성
- ESLint / framework lint
- dead import, unreachable branch, hook misuse

### Unit

- 이메일 validator
- 비밀번호 강도 규칙
- 서버 에러 코드를 사용자 메시지로 바꾸는 adapter

```ts
test("약한 비밀번호는 weak를 반환", () => {
  expect(getPasswordStrength("1234")).toBe("weak")
})
```

### Component / Integration

- 사용자가 폼을 채우면 validation message가 보이는지
- submit 중 버튼이 비활성화되는지
- 성공 시 success state가 렌더되는지
- 서버 409 응답을 받으면 "이미 가입된 이메일"을 보여주는지

```tsx
server.use(
  http.post("/api/signup", () =>
    HttpResponse.json(
      { code: "EMAIL_TAKEN" },
      { status: 409 }
    )
  )
)

render(
  <AppProviders>
    <SignupPage />
  </AppProviders>
)

await userEvent.type(screen.getByLabelText("Email"), "kim@example.com")
await userEvent.type(screen.getByLabelText("Password"), "StrongPass123!")
await userEvent.click(screen.getByRole("button", { name: "가입하기" }))

expect(await screen.findByText("이미 가입된 이메일입니다")).toBeVisible()
```

### E2E

- 실제 `/signup` 진입
- 회원 생성 후 `/welcome` redirect
- session cookie 저장
- 첫 로그인 상태로 onboarding 진입

```ts
test("회원가입 후 onboarding으로 이동한다", async ({ page }) => {
  await page.goto("/signup")
  await page.getByLabel("Email").fill("kim@example.com")
  await page.getByLabel("Password").fill("StrongPass123!")
  await page.getByRole("button", { name: "가입하기" }).click()

  await expect(page).toHaveURL(/\/welcome/)
  await expect(page.getByRole("heading", { name: "환영합니다" })).toBeVisible()
})
```

핵심:

- 순수 규칙은 unit으로
- 대부분의 UI 분기와 서버 응답 처리는 component/integration으로
- 실제 redirect와 session은 e2e로

## 2. 디자인 시스템 패키지 예시

이 경우 pyramid보다 "browser component 중심 trophy 해석"이 더 잘 맞는다.

| 레이어 | 투자 강도 | 이유 |
|---|---|---|
| Static | 높음 | public API와 타입 안정성이 중요 |
| Unit | 중간 | token 계산, utility 함수 |
| Browser Component | 매우 높음 | hover, focus, keyboard, layout, a11y |
| E2E | 낮음 | 앱 전체 흐름보다 isolated UI contract가 중요 |

예:

- `Button`, `Dialog`, `Combobox`, `Tooltip`는 browser component test를 많이 둔다
- storybook/docs smoke 정도만 e2e로 둔다

## 3. SaaS 대시보드 예시

이 경우 가장 일반적인 현대 프론트엔드 포트폴리오는 아래와 비슷하다.

| 레이어 | 투자 강도 | 대표 대상 |
|---|---|---|
| Static | 높음 | TS, ESLint, boundary lint |
| Unit | 중간 | formatter, permission, reducer |
| Component/Integration | 가장 높음 | pages, forms, filters, loading/error states |
| Browser Component | 선택적 높음 | focus, file input, measurement, DnD |
| E2E | 낮음~중간 | auth, billing, export, routing smoke |

핵심:

- "페이지 대부분"은 integration에서 검증
- "브라우저 특성"이 있는 일부만 browser component로 상승
- "사업상 핵심 여정"만 e2e

## 4. Commerce / SSR 앱 예시

SSR, auth, persistence가 강하면 e2e 비중이 조금 더 올라간다.

| 레이어 | 투자 강도 | 대표 대상 |
|---|---|---|
| Static | 높음 | 타입, 라우트 규칙, lint |
| Unit | 중간 | pricing, coupon, stock rule |
| Component/Integration | 높음 | PDP, cart panel, error states |
| Browser Component | 중간 | gallery, zoom, focus trap, file input |
| E2E | 중간 | login, cart restore, checkout, order confirmation |

주의:

- checkout의 세부 할인 규칙까지 e2e로만 잡지 않는다
- 반대로 cart restore, payment redirect, order persistence는 e2e가 꼭 필요하다

## 5. 안 좋은 포트폴리오 예시

### Ice cream cone

- Cypress/Playwright 시나리오 수백 개
- unit 거의 없음
- component/integration 거의 없음
- 결과: 느림, flaky, 디버깅 어려움

### Hourglass

- unit은 많음
- UI 협업 테스트가 비어 있음
- 대신 상단 e2e가 커짐
- 결과: wiring 버그가 늦게 잡힘

### Coverage theater

- 숫자를 위해 getter/setter, trivial render, CSS class까지 테스트
- refactor 때 테스트가 대량으로 깨짐
- confidence보다 maintenance cost가 커짐

## 6. 저장소에 적용할 때의 기본 배치안

이 저장소의 이후 `sample/` 영역에서 프론트엔드 예제를 만든다면, 출발점은 아래가 적절하다.

1. `static`은 항상 포함한다.
2. 순수 함수/규칙은 `unit`으로 먼저 내린다.
3. 화면 동작의 대부분은 `component/integration`에서 검증한다.
4. 브라우저 고유 semantics가 있는 상호작용은 `browser component`를 별도 둔다.
5. `e2e`는 로그인, 라우팅, persistence, 핵심 사용자 여정만 남긴다.

## Sources

- https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html
- https://kentcdodds.com/blog/write-tests
- https://kentcdodds.com/blog/static-vs-unit-vs-integration-vs-e2e-tests
- https://docs.cypress.io/app/core-concepts/testing-types
- https://docs.cypress.io/app/faq
- https://vitest.dev/guide/browser/component-testing
- https://vitest.dev/guide/browser/why
- https://playwright.dev/docs/best-practices
- https://playwright.dev/docs/browser-contexts
