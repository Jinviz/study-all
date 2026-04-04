# Reliability & Flake Control — 예제 모음

리서치 기준일: 2026-04-04

아래 예시는 수집한 원칙을 프론트엔드 테스트 코드와 CI 설정으로 재구성한 synthesis다.

## 1. Testing Library에서는 `findBy*`와 `waitFor`로 성공 조건을 적는다

```ts
import { render, screen, waitFor } from "@testing-library/react"
import userEvent from "@testing-library/user-event"
import { vi } from "vitest"

test("저장 후 성공 상태를 표시한다", async () => {
  const saveProfile = vi.fn().mockResolvedValue({ ok: true })
  render(<ProfileForm saveProfile={saveProfile} />)

  await userEvent.click(screen.getByRole("button", { name: "저장" }))

  await waitFor(() => expect(saveProfile).toHaveBeenCalledTimes(1))
  expect(await screen.findByRole("status")).toHaveTextContent("저장되었습니다")
})
```

핵심:

- `waitFor`는 callback이 throw하지 않을 때까지 재시도한다
- `findByRole`은 "나타날 때까지 기다린다"는 의도를 바로 드러낸다
- `setTimeout` 기반 대기보다 CI 속도 차이에 덜 흔들린다

## 2. selector는 의미를 먼저 쓰고, 필요할 때만 explicit contract를 둔다

```ts
// copy가 요구사항이면 의미 기반 selector
screen.getByRole("button", { name: "삭제" })

// copy가 자주 바뀌면 explicit contract
screen.getByTestId("billing-submit")
```

```js
// Cypress에서도 같은 원칙을 적용
cy.contains("삭제").click()
cy.get("[data-cy=billing-submit]").click()
```

선택 기준:

- 문구가 바뀌면 실패해야 한다: role/label/text
- 문구는 바뀔 수 있지만 클릭 지점 contract는 유지돼야 한다: `data-testid`, `data-cy`
- CSS class, DOM depth, index 기반 선택: 가능하면 제거

## 3. Playwright locator는 좁고 유일해야 한다

```ts
import { test, expect } from "@playwright/test"

test("특정 사용자 행만 다시 전송한다", async ({ page }) => {
  await page.goto("/admin/invites")

  const row = page.getByRole("row").filter({ hasText: "kim@example.com" })

  await row.getByRole("button", { name: "재전송" }).click()
  await expect(page.getByRole("status")).toHaveText("초대 메일을 다시 보냈습니다")
})
```

왜 이렇게 쓰는가:

- `row` scope를 먼저 좁혀서 복수 매치를 줄인다
- `nth(0)` 같은 index selector보다 페이지 변화에 강하다
- assertion도 retryable matcher를 써서 manual polling을 줄인다

## 4. Playwright CI 기본값은 "낮은 retry + 첫 retry에만 trace"가 무난하다

```ts
import { defineConfig } from "@playwright/test"

export default defineConfig({
  retries: process.env.CI ? 1 : 0,
  workers: process.env.CI ? 2 : undefined,
  use: {
    trace: "on-first-retry",
  },
})
```

운영 포인트:

- retry를 1 정도로 두면 flaky 여부를 분류하기 쉽다
- trace를 모든 테스트에 남기면 느려지므로 실패 조사에 필요한 순간만 남긴다
- CI worker 수는 "최대치"보다 외부 상태 격리 수준에 맞춰 잡는다

## 5. 병렬 worker는 test data도 분리해야 한다

```ts
import { test as base } from "@playwright/test"

type WorkerFixtures = {
  dbUserName: string
}

export const test = base.extend<{}, WorkerFixtures>({
  dbUserName: [
    async ({}, use, testInfo) => {
      const dbUserName = `e2e-user-${testInfo.workerIndex}`
      await createUserInTestDatabase(dbUserName)
      await use(dbUserName)
      await deleteUserFromTestDatabase(dbUserName)
    },
    { scope: "worker" },
  ],
})
```

핵심:

- 병렬 worker가 같은 계정이나 row를 건드리면 flaky race가 생긴다
- worker index를 데이터 키로 쓰면 충돌을 줄이기 쉽다
- retry가 새 worker에서 돌더라도 깨끗한 상태를 다시 만들 수 있다

## 6. Vitest는 retry 조건과 병렬도 조절을 같이 본다

```ts
import { defineConfig } from "vitest/config"

export default defineConfig({
  test: {
    retry: {
      count: 2,
      delay: 300,
      condition: /ECONNREFUSED|ETIMEDOUT/i,
    },
    maxWorkers: process.env.CI ? "50%" : undefined,
    pool: process.env.CI ? "forks" : "threads",
  },
})
```

운영 포인트:

- retry는 timeout/connection 계열처럼 transient signature가 있을 때만 좁게 건다
- CI에서 너무 많은 worker는 속도보다 shared resource contention을 만들 수 있다
- `threads`에서 hang나 native module 문제가 보이면 `forks`로 되돌린다

## 7. 재현이 어려우면 먼저 병렬성을 낮춰 디버그한다

```bash
vitest --inspect-brk --no-file-parallelism
pnpm exec playwright test tests/profile.spec.ts --workers=1 --trace on
```

핵심:

- flaky triage의 첫 단계는 "환경을 단순화해서 관찰 가능성을 높이는 것"이다
- 병렬 상태에서만 나는 race인지, 단독 실행에서도 나는 결정론적 버그인지 먼저 갈라야 한다
- trace와 debugger는 retry 횟수보다 원인 분리에 더 직접적이다

## 8. Cypress에서는 숫자 대기보다 네트워크/DOM 조건을 기다린다

```js
cy.intercept("POST", "/api/profile").as("saveProfile")

cy.get("[data-cy=profile-save]").click()
cy.wait("@saveProfile")
cy.get("[role=status]").should("have.text", "저장되었습니다")
```

왜 나은가:

- `cy.wait(1000)`보다 실제 완료 조건과 직접 연결된다
- Cypress query/assertion retry-ability를 활용하므로 CI 속도 편차에 덜 민감하다
- 실패 시 어느 단계가 끝나지 않았는지 더 명확하게 남는다

## Sources

- https://testing-library.com/docs/dom-testing-library/api-async/
- https://testing-library.com/docs/queries/about/
- https://docs.cypress.io/app/core-concepts/best-practices
- https://docs.cypress.io/app/core-concepts/retry-ability
- https://docs.cypress.io/app/guides/test-retries
- 출처: .ref/playwright/src/best-practices-js.md
- 출처: .ref/playwright/src/test-assertions-js.md
- 출처: .ref/playwright/src/locators.md
- 출처: .ref/playwright/src/test-retries-js.md
- 출처: .ref/playwright/src/trace-viewer.md
- 출처: .ref/playwright/src/test-parallel-js.md
- 출처: .ref/vitest/config/retry.md
- 출처: .ref/vitest/guide/debugging.md
- 출처: .ref/vitest/guide/common-errors.md
- 출처: .ref/vitest/config/maxworkers.md
