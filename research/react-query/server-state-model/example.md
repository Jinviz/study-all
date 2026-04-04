# Server State Model & Defaults — 예제 모음

리서치 기준일: 2026-04-04

## 1. 기본 `QueryClient` 설정으로 server-state 기본값을 눈에 보이게 만든다

```tsx
import {
  QueryClient,
  QueryClientProvider,
} from '@tanstack/react-query'

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 30 * 1000,
      gcTime: 10 * 60 * 1000,
      retry: 1,
      refetchOnWindowFocus: false,
    },
  },
})

export function AppProviders({ children }: { children: React.ReactNode }) {
  return (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  )
}
```

- `staleTime: 0`, `gcTime: 5m`, `retry: 3`, `refetchOnWindowFocus: true`가 기본이므로, 팀 차원의 기본값을 잡아 두면 런타임 해석이 쉬워진다.

- 출처: `.ref/react-query/framework/react/guides/important-defaults.md`, `.ref/react-query/framework/react/guides/window-focus-refetching.md`, `.ref/react-query/framework/react/guides/query-retries.md`

## 2. `status`와 `fetchStatus`를 나눠 보면 첫 로딩과 background refetch를 구분할 수 있다

```tsx
import { useQuery } from '@tanstack/react-query'

function Todos() {
  const { status, fetchStatus, data, error } = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  })

  if (status === 'pending') {
    return <p>초기 로딩 중...</p>
  }

  if (status === 'error') {
    return <p>에러: {error.message}</p>
  }

  return (
    <>
      {fetchStatus === 'fetching' ? <p>백그라운드 동기화 중...</p> : null}
      <TodoList items={data} />
    </>
  )
}
```

- `status`는 데이터 유무, `fetchStatus`는 현재 실행 중인 fetch 유무를 뜻한다.
- 성공 화면을 유지한 채 background refetch 상태를 별도로 표현할 수 있다.

- 출처: `.ref/react-query/framework/react/guides/queries.md`

## 3. 같은 key를 쓰는 두 컴포넌트는 같은 캐시 엔트리를 공유한다

```tsx
import { useQuery } from '@tanstack/react-query'

function TodoCount() {
  const { data } = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  })

  return <span>{data?.length ?? 0}</span>
}

function TodoPanel() {
  const { data, isFetching } = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  })

  return (
    <section>
      {isFetching ? <p>새 데이터 확인 중...</p> : null}
      <pre>{JSON.stringify(data, null, 2)}</pre>
    </section>
  )
}
```

- 두 컴포넌트는 각각 query를 호출하지만, 동일한 `['todos']` key를 쓰므로 같은 캐시와 갱신 이벤트를 공유한다.
- 뒤늦게 mount한 컴포넌트는 캐시 데이터를 즉시 읽고 stale이면 background refetch를 건다.

- 출처: `.ref/react-query/framework/react/guides/caching.md`, `.ref/react-query/framework/react/guides/queries.md`

## 4. `Infinity`와 `'static'`은 비슷해 보이지만 invalidation 동작이 다르다

```tsx
const userOptions = {
  queryKey: ['me'],
  queryFn: fetchCurrentUser,
  staleTime: Infinity,
}

const featureFlagOptions = {
  queryKey: ['feature-flags'],
  queryFn: fetchFeatureFlags,
  staleTime: 'static' as const,
}
```

- `Infinity`는 자동 stale refetch를 막지만, `invalidateQueries`는 여전히 동작한다.
- `'static'`은 수동 invalidation과 `"always"` refetch 계열도 막는다.
- 앱 실행 중 바뀔 수 없는 부트스트랩 데이터에만 `'static'`이 맞다.

- 출처: `.ref/react-query/framework/react/guides/important-defaults.md`

## 5. focus refetch는 화면 특성에 따라 끄는 편이 나을 수 있다

```tsx
useQuery({
  queryKey: ['editor-preview', docId],
  queryFn: () => fetchPreview(docId),
  staleTime: 5 * 60 * 1000,
  refetchOnWindowFocus: false,
})
```

- 문서 편집기나 대용량 preview처럼 탭 전환이 잦은 화면은 focus refetch가 UX 노이즈가 될 수 있다.
- 이런 경우 전체를 끄기보다 해당 query에만 끄는 편이 안전하다.

- 출처: `.ref/react-query/framework/react/guides/window-focus-refetching.md`

## 6. 테스트에서는 retry를 꺼서 실패를 짧게 드러낸다

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { renderHook, waitFor } from '@testing-library/react'

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      retry: false,
    },
  },
})

const wrapper = ({ children }: { children: React.ReactNode }) => (
  <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
)

test('실패 상태를 바로 확인한다', async () => {
  const { result } = renderHook(() => useBrokenQuery(), { wrapper })

  await waitFor(() => {
    expect(result.current.isError).toBe(true)
  })
})
```

- 기본 retry 3회가 켜져 있으면 실패 테스트가 느려지고, 실제 에러가 뒤늦게 드러난다.
- 테스트 전용 `QueryClient`를 만들고 retry를 끄는 편이 기본 패턴이다.

- 출처: `.ref/react-query/framework/react/guides/query-retries.md`, `.ref/react-query/framework/react/guides/testing.md`

## 7. client state manager와 함께 써도 역할은 분리된다

```tsx
import { create } from 'zustand'
import { useQuery } from '@tanstack/react-query'

const useUiStore = create<{
  sidebarOpen: boolean
  toggleSidebar: () => void
}>((set) => ({
  sidebarOpen: false,
  toggleSidebar: () => set((state) => ({ sidebarOpen: !state.sidebarOpen })),
}))

function DashboardPage() {
  const sidebarOpen = useUiStore((state) => state.sidebarOpen)
  const toggleSidebar = useUiStore((state) => state.toggleSidebar)

  const projectsQuery = useQuery({
    queryKey: ['projects'],
    queryFn: fetchProjects,
  })

  return (
    <>
      <button onClick={toggleSidebar}>toggle</button>
      <Sidebar open={sidebarOpen} />
      <ProjectsPanel query={projectsQuery} />
    </>
  )
}
```

- `sidebarOpen`은 client state, `projects`는 server state다.
- React Query를 도입해도 동기 UI 상태까지 억지로 옮길 필요는 없다.

- 출처: `.ref/react-query/framework/react/guides/does-this-replace-client-state.md`

## sources

- `.ref/react-query/framework/react/guides/queries.md`
- `.ref/react-query/framework/react/guides/important-defaults.md`
- `.ref/react-query/framework/react/guides/caching.md`
- `.ref/react-query/framework/react/guides/window-focus-refetching.md`
- `.ref/react-query/framework/react/guides/query-retries.md`
- `.ref/react-query/framework/react/guides/testing.md`
- `.ref/react-query/framework/react/guides/does-this-replace-client-state.md`
