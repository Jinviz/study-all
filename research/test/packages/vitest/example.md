# Vitest 예제 모음

---

## 1. 기본 설정과 첫 테스트

```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    // Vite 설정을 그대로 공유
  },
})
```

```ts
// sum.test.ts
import { expect, test } from 'vitest'
import { sum } from './sum.js'

test('adds 1 + 2 to equal 3', () => {
  expect(sum(1, 2)).toBe(3)
})
```

- 출처: .ref/vitest/guide/index.md

---

## 2. 생명주기 — 훅 실행 순서

```ts
describe('User API', () => {
  aroundAll(async (runSuite) => {
    console.log('aroundAll before')
    await runSuite()
    console.log('aroundAll after')
  })

  beforeAll(() => console.log('beforeAll'))

  aroundEach(async (runTest) => {
    console.log('aroundEach before')
    await runTest()
    console.log('aroundEach after')
  })

  beforeEach(() => console.log('beforeEach'))

  test('creates user', () => console.log('test 1'))
  test('updates user', () => console.log('test 2'))

  afterEach(() => console.log('afterEach'))
  afterAll(() => console.log('afterAll'))
})

// 출력:
// aroundAll before
//   beforeAll
//   aroundEach before → beforeEach → test 1 → afterEach → aroundEach after
//   aroundEach before → beforeEach → test 2 → afterEach → aroundEach after
//   afterAll
// aroundAll after
```

- 출처: .ref/vitest/guide/lifecycle.md

---

## 3. Global Setup — provide/inject 패턴

```ts
// globalSetup.ts
export function setup(project) {
  project.provide('apiUrl', 'http://localhost:3000')
}

export function teardown() {
  console.log('Global teardown')
}
```

```ts
// test file에서 inject
import { inject } from 'vitest'
const apiUrl = inject('apiUrl')
```

- 출처: .ref/vitest/guide/lifecycle.md

---

## 4. concurrent 테스트

```ts
describe.concurrent('suite', () => {
  it('concurrent test 1', async ({ expect }) => { /* ... */ })
  it('concurrent test 2', async ({ expect }) => { /* ... */ })
})
```

- concurrent 테스트는 로컬 Test Context의 `expect`를 사용해야 올바른 테스트 감지.
- 출처: .ref/vitest/guide/features.md

---

## 5. 테스트 필터링

```bash
# 파일명 필터
vitest basic

# 파일:라인 지정
vitest basic/foo.test.ts:10

# 테스트명 패턴
vitest -t "creates user"

# 태그 필터
vitest --tags-filter=frontend
```

```ts
// 태그 정의
test('renders a form', { tags: ['frontend'] }, () => { /* ... */ })
```

- 출처: .ref/vitest/guide/filtering.md

---

## 6. 성능 최적화 — isolation 끄기

```ts
// vitest.config.ts
export default defineConfig({
  test: {
    projects: [
      {
        test: {
          name: 'Isolated',
          isolate: true,
          exclude: ['**.non-isolated.test.ts'],
        },
      },
      {
        test: {
          name: 'Non-isolated',
          isolate: false,
          include: ['**.non-isolated.test.ts'],
        },
      },
    ],
  },
})
```

- 출처: .ref/vitest/guide/improving-performance.md

---

## 7. Sharding — CI 분산 실행

```bash
# 3대 머신에 분산
vitest run --reporter=blob --shard=1/3
vitest run --reporter=blob --shard=2/3
vitest run --reporter=blob --shard=3/3

# 결과 합산
vitest run --merge-reports
```

- 출처: .ref/vitest/guide/improving-performance.md

---

## 8. 환경 — 파일별 지정

```ts
// @vitest-environment jsdom

import { expect, test } from 'vitest'

test('test', () => {
  expect(typeof window).not.toBe('undefined')
})
```

- 출처: .ref/vitest/guide/environment.md

---

## 9. 커스텀 환경

```ts
import type { Environment } from 'vitest/runtime'

export default <Environment>{
  name: 'custom',
  viteEnvironment: 'ssr',
  setup() {
    return {
      teardown() {
        // 환경 정리
      }
    }
  }
}
```

- 출처: .ref/vitest/guide/environment.md

---

## 10. 모듈 모킹 — factory 패턴

```ts
import { vi } from 'vitest'
import { answer } from './example.js'

vi.mock(import('./example.js'), async (importOriginal) => {
  const original = await importOriginal()
  return {
    ...original,
    answer: vi.fn(original.answer), // 원본 유지 + 추적
  }
})

expect(answer()).toBe(42)
expect(answer).toHaveBeenCalled()
```

- 출처: .ref/vitest/guide/mocking/modules.md

---

## 11. 모듈 모킹 — spy: true (원본 유지 + 전체 추적)

```ts
import { vi, expect } from 'vitest'
import { Answer } from './answer.js'

vi.mock(import('./answer.js'), { spy: true })

const answer1 = new Answer(42)
expect(answer1.value()).toBe(42)
expect(answer1.value).toHaveBeenCalled()

// 프로토타입 수준 누적 추적
expect(Answer.prototype.value).toHaveBeenCalledTimes(1)
```

- 출처: .ref/vitest/guide/mocking/modules.md

---

## 12. 함수 모킹 — spyOn과 fn

```ts
import { vi, expect } from 'vitest'

// spy: 기존 메서드 추적
const spy = vi.spyOn(messages, 'getLatest')
expect(messages.getLatest()).toEqual(/* ... */)
expect(spy).toHaveBeenCalledTimes(1)

spy.mockImplementationOnce(() => 'access-restricted')

// fn: 새 mock 함수
const callback = vi.fn()
messages.onItem(callback)
messages.addItem({ message: 'test' })
expect(callback).toHaveBeenCalledWith({ message: 'test' })
```

- 출처: .ref/vitest/guide/mocking/functions.md

---

## 13. 타이머 모킹

```ts
import { vi, expect, beforeEach, afterEach } from 'vitest'

beforeEach(() => vi.useFakeTimers())
afterEach(() => vi.clearAllMocks())

test('execute after 2 hours', () => {
  const mock = vi.fn()
  setTimeout(mock, 1000 * 60 * 60 * 2)

  vi.runAllTimers()
  expect(mock).toHaveBeenCalledTimes(1)
})

test('advance by time', () => {
  const mock = vi.fn()
  setTimeout(mock, 1000 * 60 * 60 * 2)

  vi.advanceTimersByTime(2) // 2ms만 진행
  expect(mock).not.toHaveBeenCalled()
})
```

- 출처: .ref/vitest/guide/mocking/timers.md

---

## 14. 날짜 모킹

```ts
const mockDate = new Date(2022, 0, 1)
vi.setSystemTime(mockDate)
expect(new Date().valueOf()).toBe(mockDate.valueOf())
vi.useRealTimers() // 복원
```

- 출처: .ref/vitest/guide/mocking.md

---

## 15. 글로벌 & 환경변수 모킹

```ts
// 전역 변수
vi.stubGlobal('__VERSION__', '1.0.0')
expect(__VERSION__).toBe('1.0.0')

// 환경변수 (자동 복원: unstubEnvs: true)
vi.stubEnv('VITE_ENV', 'staging')
expect(import.meta.env.VITE_ENV).toBe('staging')
```

- 출처: .ref/vitest/guide/mocking.md, .ref/vitest/guide/mocking/globals.md

---

## 16. 네트워크 모킹 — MSW

```ts
import { afterAll, afterEach, beforeAll } from 'vitest'
import { setupServer } from 'msw/node'
import { http, HttpResponse } from 'msw'

const server = setupServer(
  http.get('/api/users/:id', ({ params }) => {
    return HttpResponse.json({ id: params.id, name: 'John' })
  })
)

beforeAll(() => server.listen())
afterEach(() => server.resetHandlers())
afterAll(() => server.close())
```

- 출처: .ref/vitest/guide/mocking/requests.md

---

## 17. 커버리지 설정

```ts
// vitest.config.ts
export default defineConfig({
  test: {
    coverage: {
      provider: 'v8',
      include: ['src/**/*.{ts,tsx}'],
      exclude: ['**/utils/users.ts'],
      reporter: ['text', 'html', 'lcov'],
    },
  },
})
```

```ts
// 코드 무시 주석 (TypeScript에서)
/* v8 ignore next -- @preserve */
function internalHelper() { /* ... */ }
```

- 출처: .ref/vitest/guide/coverage.md

---

## 18. Projects — 환경별 분리

```ts
// vitest.config.ts
export default defineConfig({
  test: {
    projects: [
      {
        extends: true,
        test: {
          name: 'happy-dom',
          root: './shared_tests',
          environment: 'happy-dom',
          setupFiles: ['./setup.happy-dom.ts'],
        },
      },
      {
        test: {
          name: 'node',
          root: './shared_tests',
          environment: 'node',
          setupFiles: ['./setup.node.ts'],
        },
      },
    ],
  },
})
```

- 출처: .ref/vitest/guide/projects.md

---

## 19. Browser Mode — 기본 설정

```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config'
import { playwright } from '@vitest/browser-playwright'

export default defineConfig({
  test: {
    browser: {
      provider: playwright(),
      enabled: true,
      instances: [{ browser: 'chromium' }],
    },
  },
})
```

- 출처: .ref/vitest/guide/browser/index.md

---

## 20. Browser Mode — 컴포넌트 테스트 (React)

```tsx
import { render } from 'vitest-browser-react'
import { page, userEvent } from 'vitest/browser'

test('loads and displays greeting', async () => {
  const screen = render(<Fetch url="/greeting" />)

  await screen.getByText('Load Greeting').click()
  const heading = screen.getByRole('heading')

  await expect.element(heading).toHaveTextContent('hello there')
  await expect.element(screen.getByRole('button')).toBeDisabled()
})
```

- 출처: .ref/vitest/guide/browser/index.md

---

## 21. Browser Mode — Node + Browser 프로젝트 분리

```ts
export default defineConfig({
  test: {
    projects: [
      {
        test: {
          include: ['tests/unit/**/*.test.ts'],
          name: 'unit',
          environment: 'node',
        },
      },
      {
        test: {
          include: ['tests/browser/**/*.test.ts'],
          name: 'browser',
          browser: {
            enabled: true,
            provider: playwright(),
            instances: [{ browser: 'chromium' }],
          },
        },
      },
    ],
  },
})
```

- 출처: .ref/vitest/guide/browser/index.md

---

## 22. Browser Mode — spy:true로 모듈 스파이 (ESM 제한 우회)

```ts
import { vi } from 'vitest'
import * as module from './module.js'

// vi.spyOn(module, 'method') // ❌ Browser Mode에서 불가
vi.mock('./module.js', { spy: true }) // ✅ 대안

vi.mocked(module.method).mockImplementation(() => { /* ... */ })
```

- 출처: .ref/vitest/guide/browser/index.md

---

## 23. 스냅샷 — 인라인 & 파일 지정

```ts
// 인라인 — 실행 시 자동 채워짐
expect(result).toMatchInlineSnapshot()

// 파일 지정 — 확장자 자유
await expect(result).toMatchFileSnapshot('./test/basic.output.html')

// 커스텀 serializer
expect.addSnapshotSerializer({
  serialize(val, config, indentation, depth, refs, printer) {
    return `Pretty foo: ${printer(val.foo, config, indentation, depth, refs)}`
  },
  test(val) {
    return val && Object.prototype.hasOwnProperty.call(val, 'foo')
  },
})
```

- 출처: .ref/vitest/guide/snapshot.md

---

## 24. In-source Testing

```ts
// src/index.ts
export function add(...args: number[]): number {
  return args.reduce((a, b) => a + b, 0)
}

if (import.meta.vitest) {
  const { it, expect } = import.meta.vitest
  it('add', () => {
    expect(add()).toBe(0)
    expect(add(1)).toBe(1)
    expect(add(1, 2, 3)).toBe(6)
  })
}
```

- 출처: .ref/vitest/guide/features.md

---

## 25. 접근성 테스트 (Browser Mode)

```tsx
test('Modal component is accessible', async () => {
  const { getByRole, getByLabelText } = render(
    <Modal isOpen={true} title="Settings"><SettingsForm /></Modal>
  )

  const modal = getByRole('dialog')
  await expect.element(modal).toHaveFocus()
  await expect.element(modal).toHaveAttribute('aria-modal', 'true')

  // Escape로 닫기
  await userEvent.keyboard('{Escape}')
  await expect.element(modal).not.toBeInTheDocument()

  // 포커스 트랩 검증
  const firstInput = getByLabelText(/username/i)
  const lastButton = getByRole('button', { name: /save/i })
  await firstInput.click()
  await userEvent.keyboard('{Shift>}{Tab}{/Shift}')
  await expect.element(lastButton).toHaveFocus()
})
```

- 출처: .ref/vitest/guide/browser/component-testing.md
