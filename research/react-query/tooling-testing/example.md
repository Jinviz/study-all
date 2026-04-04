# Tooling, Testing — 코드 예제

## 1. Devtools — Floating Mode

```tsx
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      {/* 앱 컴포넌트 */}
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  )
}
```

- 출처: .ref/react-query/framework/react/devtools.md

## 2. Devtools — Embedded Mode

```tsx
import { ReactQueryDevtoolsPanel } from '@tanstack/react-query-devtools'

function App() {
  const [isOpen, setIsOpen] = React.useState(false)

  return (
    <QueryClientProvider client={queryClient}>
      <button onClick={() => setIsOpen(!isOpen)}>
        {`${isOpen ? 'Close' : 'Open'} the devtools panel`}
      </button>
      {isOpen && <ReactQueryDevtoolsPanel onClose={() => setIsOpen(false)} />}
    </QueryClientProvider>
  )
}
```

- 출처: .ref/react-query/framework/react/devtools.md

## 3. Devtools — 프로덕션 lazy load

```tsx
const ReactQueryDevtoolsProduction = React.lazy(() =>
  import('@tanstack/react-query-devtools/production').then((d) => ({
    default: d.ReactQueryDevtools,
  })),
)

function App() {
  const [showDevtools, setShowDevtools] = React.useState(false)

  React.useEffect(() => {
    // @ts-expect-error
    window.toggleDevtools = () => setShowDevtools((old) => !old)
  }, [])

  return (
    <QueryClientProvider client={queryClient}>
      <Example />
      {showDevtools && (
        <React.Suspense fallback={null}>
          <ReactQueryDevtoolsProduction />
        </React.Suspense>
      )}
    </QueryClientProvider>
  )
}
// window.toggleDevtools()로 프로덕션에서도 devtools 활성화
```

- 출처: .ref/react-query/framework/react/devtools.md

## 4. ESLint — Flat Config (recommended)

```js
// eslint.config.js
import pluginQuery from '@tanstack/eslint-plugin-query'

export default [
  ...pluginQuery.configs['flat/recommended'],
]
```

- 출처: .ref/react-query/eslint/eslint-plugin-query.md

## 5. ESLint — Flat Config (recommended-strict)

```js
import pluginQuery from '@tanstack/eslint-plugin-query'

export default [
  ...pluginQuery.configs['flat/recommended-strict'],
]
```

- 출처: .ref/react-query/eslint/eslint-plugin-query.md

## 6. ESLint — 커스텀 규칙 설정

```js
import pluginQuery from '@tanstack/eslint-plugin-query'

export default [
  {
    plugins: {
      '@tanstack/query': pluginQuery,
    },
    rules: {
      '@tanstack/query/exhaustive-deps': 'error',
    },
  },
]
```

- 출처: .ref/react-query/eslint/eslint-plugin-query.md

## 7. exhaustive-deps — 올바른/잘못된 예시

```tsx
// ❌ todoId가 queryKey에 없음
useQuery({
  queryKey: ['todo'],
  queryFn: () => api.getTodo(todoId),
})

// ✅ queryFn 내 변수를 queryKey에 포함
useQuery({
  queryKey: ['todo', todoId],
  queryFn: () => api.getTodo(todoId),
})
```

- 출처: .ref/react-query/eslint/exhaustive-deps.md

## 8. exhaustive-deps — allowlist 옵션

```json
{
  "@tanstack/query/exhaustive-deps": [
    "error",
    {
      "allowlist": {
        "variables": ["api", "config"],
        "types": ["ApiClient", "Config"]
      }
    }
  ]
}
```

- 출처: .ref/react-query/eslint/exhaustive-deps.md

## 9. no-rest-destructuring — 올바른/잘못된 예시

```tsx
// ❌ rest destructuring → 모든 필드 구독 → 불필요한 리렌더
const { data: todos, ...rest } = useQuery({
  queryKey: ['todos'],
  queryFn: () => api.getTodos(),
})

// ✅ 필요한 필드만 구조분해
const { data: todos } = useQuery({
  queryKey: ['todos'],
  queryFn: () => api.getTodos(),
})
```

- 출처: .ref/react-query/eslint/no-rest-destructuring.md

## 10. no-unstable-deps — 올바른/잘못된 예시

```tsx
// ❌ mutation 객체는 참조 불안정 → 무한 루프 위험
const mutation = useMutation({ mutationFn: (v: string) => v })
const callback = useCallback(() => {
  mutation.mutate('hello')
}, [mutation]) // mutation은 매 렌더 새 객체

// ✅ 안정적 참조인 mutate를 직접 사용
const { mutate } = useMutation({ mutationFn: (v: string) => v })
const callback = useCallback(() => {
  mutate('hello')
}, [mutate]) // mutate는 안정적 참조
```

- 출처: .ref/react-query/eslint/no-unstable-deps.md

## 11. no-void-query-fn — 올바른/잘못된 예시

```tsx
// ❌ return 없음 → 캐시에 undefined 저장
useQuery({
  queryKey: ['todos'],
  queryFn: async () => {
    await api.todos.fetch()
  },
})

// ✅ 데이터를 반환
useQuery({
  queryKey: ['todos'],
  queryFn: async () => {
    const todos = await api.todos.fetch()
    return todos
  },
})
```

- 출처: .ref/react-query/eslint/no-void-query-fn.md

## 12. prefer-query-options — queryOptions 사용 강제

```tsx
// ❌ 인라인 옵션
useQuery({
  queryKey: ['get', id],
  queryFn: () => Api.get(`/foo/${id}`),
})

// ✅ queryOptions로 co-locate
function getFooOptions(id) {
  return queryOptions({
    queryKey: ['get', id],
    queryFn: () => Api.get(`/foo/${id}`),
  })
}
useQuery(getFooOptions(id))
```

- 출처: .ref/react-query/eslint/prefer-query-options.md

## 13. prefer-query-options — queryKey 재사용 강제

```tsx
// ❌ queryKey를 직접 작성
queryClient.getQueryData(['todo', id])
queryClient.invalidateQueries({ queryKey: ['todo', id] })

// ✅ queryOptions에서 queryKey 참조
queryClient.getQueryData(todoOptions(id).queryKey)
queryClient.invalidateQueries({ queryKey: todoOptions(id).queryKey })
```

- 출처: .ref/react-query/eslint/prefer-query-options.md

## 14. stable-query-client — 올바른/잘못된 예시

```tsx
// ❌ 매 렌더마다 새 인스턴스 → 캐시 유실
function App() {
  const queryClient = new QueryClient()
  return <QueryClientProvider client={queryClient}><Home /></QueryClientProvider>
}

// ✅ useState로 안정적 인스턴스
function App() {
  const [queryClient] = useState(() => new QueryClient())
  return <QueryClientProvider client={queryClient}><Home /></QueryClientProvider>
}

// ✅ 모듈 스코프
const queryClient = new QueryClient()
function App() {
  return <QueryClientProvider client={queryClient}><Home /></QueryClientProvider>
}
```

- 출처: .ref/react-query/eslint/stable-query-client.md

## 15. infinite-query-property-order — 올바른 순서

```tsx
// ✅ queryFn → getPreviousPageParam → getNextPageParam 순서
useInfiniteQuery({
  queryKey: ['projects'],
  queryFn: async ({ pageParam }) => { ... },
  initialPageParam: 0,
  getPreviousPageParam: (firstPage) => firstPage.previousId ?? undefined,
  getNextPageParam: (lastPage) => lastPage.nextId ?? undefined,
  maxPages: 3,
})
```

- 출처: .ref/react-query/eslint/infinite-query-property-order.md

## 16. mutation-property-order — 올바른 순서

```tsx
// ✅ onMutate → onError → onSettled 순서
useMutation({
  mutationFn: () => Promise.resolve('success'),
  onMutate: async () => { return { backup: 'data' } },
  onError: async () => { /* handle error */ },
  onSettled: () => { /* handle settled */ },
})
```

- 출처: .ref/react-query/eslint/mutation-property-order.md

## 17. Testing — 기본 테스트 설정

```tsx
import { renderHook, waitFor } from '@testing-library/react'

const queryClient = new QueryClient()
const wrapper = ({ children }) => (
  <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
)

const { result } = renderHook(() => useCustomHook(), { wrapper })

await waitFor(() => expect(result.current.isSuccess).toBe(true))
expect(result.current.data).toEqual('Hello')
```

- 출처: .ref/react-query/framework/react/guides/testing.md

## 18. Testing — retry 비활성화

```tsx
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      retry: false,
    },
  },
})
const wrapper = ({ children }) => (
  <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
)
```

- 출처: .ref/react-query/framework/react/guides/testing.md

## 19. Testing — 네트워크 요청 테스트 (nock)

```tsx
const queryClient = new QueryClient()
const wrapper = ({ children }) => (
  <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
)

const expectation = nock('http://example.com')
  .get('/api/data')
  .reply(200, { answer: 42 })

const { result } = renderHook(() => useFetchData(), { wrapper })

await waitFor(() => expect(result.current.isSuccess).toBe(true))
expect(result.current.data).toEqual({ answer: 42 })
```

- 출처: .ref/react-query/framework/react/guides/testing.md

## 20. Testing — Infinite Query 테스트

```tsx
// 모킹: .persist()로 여러 요청 처리
const expectation = nock('http://example.com')
  .persist()
  .query(true)
  .get('/api/data')
  .reply(200, (uri) => {
    const url = new URL(`http://example.com${uri}`)
    const { page } = Object.fromEntries(url.searchParams)
    return generateMockedResponse(page)
  })

const { result } = renderHook(() => useInfiniteQueryCustomHook(), { wrapper })

await waitFor(() => expect(result.current.isSuccess).toBe(true))
expect(result.current.data.pages).toStrictEqual(generateMockedResponse(1))

result.current.fetchNextPage()

await waitFor(() =>
  expect(result.current.data.pages).toStrictEqual([
    ...generateMockedResponse(1),
    ...generateMockedResponse(2),
  ]),
)
```

- 출처: .ref/react-query/framework/react/guides/testing.md
