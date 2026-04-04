# Cache Lifecycle & Invalidation — 코드 예제

## 1. 캐시 수명주기 시나리오

캐시 상태 전이 전체 흐름 (mount → cache hit → inactive → GC).

```tsx
// 1) 첫 mount — hard loading → fetch → 캐시 저장 → 즉시 stale (staleTime: 0)
const { data } = useQuery({ queryKey: ['todos'], queryFn: fetchTodos })

// 2) 두 번째 mount — 캐시 데이터 즉시 반환 + 백그라운드 refetch
const { data } = useQuery({ queryKey: ['todos'], queryFn: fetchTodos })

// 3) 둘 다 unmount → inactive → gcTime(5분) 타이머 시작

// 4) 5분 내 재mount → 캐시 히트 + 백그라운드 refetch, 타이머 리셋

// 5) 최종 unmount 후 5분 경과 → 캐시 엔트리 GC 삭제
```

- 출처: .ref/react-query/framework/react/guides/caching.md

## 2. staleTime 설정

```tsx
// 2분간 fresh 유지 — 이 기간 동안 mount/focus/reconnect에서 refetch 안 함
useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
  staleTime: 2 * 60 * 1000,
})

// 수동 무효화 전까지 영원히 fresh
useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
  staleTime: Infinity,
})

// 앱 실행 중 절대 refetch 안 함 (invalidateQueries도 무시)
useQuery({
  queryKey: ['feature-flags'],
  queryFn: fetchFeatureFlags,
  staleTime: 'static',
})
```

- 출처: .ref/react-query/framework/react/guides/important-defaults.md

## 3. initialData — 기본 사용

```tsx
// 즉시 데이터 표시, staleTime: 0이므로 mount 시 바로 refetch
const { data } = useQuery({
  queryKey: ['todos'],
  queryFn: () => fetch('/todos'),
  initialData: initialTodos,
})
```

- 출처: .ref/react-query/framework/react/guides/initial-query-data.md

## 4. initialData + initialDataUpdatedAt

initialData의 실제 생성 시각을 알려주어 staleTime과 조합.

```tsx
const { data } = useQuery({
  queryKey: ['todos'],
  queryFn: () => fetch('/todos'),
  initialData: initialTodos,
  staleTime: 60 * 1000, // 1분
  initialDataUpdatedAt: initialTodosUpdatedTimestamp, // eg. 1608412420052
})
// initialData가 1분 이내면 fresh → refetch 안 함
// 1분 초과면 stale → mount 시 refetch
```

- 출처: .ref/react-query/framework/react/guides/initial-query-data.md

## 5. initialData — 다른 쿼리 캐시에서 가져오기

리스트 쿼리 캐시에서 단건 데이터를 추출하여 초기값으로 사용.

```tsx
const { data } = useQuery({
  queryKey: ['todos', todoId],
  queryFn: () => fetch(`/todos/${todoId}`),
  initialData: () =>
    queryClient.getQueryData(['todos'])?.find((d) => d.id === todoId),
  initialDataUpdatedAt: () =>
    queryClient.getQueryState(['todos'])?.dataUpdatedAt,
})
```

- 출처: .ref/react-query/framework/react/guides/initial-query-data.md

## 6. initialData — 조건부 캐시 활용

소스 쿼리가 너무 오래됐으면 initialData를 사용하지 않고 hard loading.

```tsx
const { data } = useQuery({
  queryKey: ['todo', todoId],
  queryFn: () => fetch(`/todos/${todoId}`),
  initialData: () => {
    const state = queryClient.getQueryState(['todos'])
    // 10초 이내 데이터만 초기값으로 사용
    if (state && Date.now() - state.dataUpdatedAt <= 10 * 1000) {
      return state.data.find((d) => d.id === todoId)
    }
    // undefined 반환 → hard loading
  },
})
```

- 출처: .ref/react-query/framework/react/guides/initial-query-data.md

## 7. placeholderData — 정적 값

```tsx
function Todos() {
  const { data, isPlaceholderData } = useQuery({
    queryKey: ['todos'],
    queryFn: () => fetch('/todos'),
    placeholderData: placeholderTodos,
  })
  // isPlaceholderData === true일 때 실제 데이터 fetch 진행 중
}
```

- 출처: .ref/react-query/framework/react/guides/placeholder-query-data.md

## 8. placeholderData — 키 전환 트랜지션

queryKey 변경 시 이전 데이터를 유지하며 로딩 스피너 방지.

```tsx
const { data } = useQuery({
  queryKey: ['todos', id],
  queryFn: () => fetch(`/todos/${id}`),
  placeholderData: (previousData, previousQuery) => previousData,
})
// id가 1→2로 바뀌면, id=1의 데이터를 placeholder로 표시하며 id=2 fetch
```

- 출처: .ref/react-query/framework/react/guides/placeholder-query-data.md

## 9. placeholderData — 다른 쿼리 캐시에서

```tsx
function BlogPost({ blogPostId }) {
  const queryClient = useQueryClient()
  const { data } = useQuery({
    queryKey: ['blogPost', blogPostId],
    queryFn: () => fetch(`/blogPosts/${blogPostId}`),
    placeholderData: () => {
      return queryClient
        .getQueryData(['blogPosts'])
        ?.find((d) => d.id === blogPostId)
    },
  })
}
```

- 출처: .ref/react-query/framework/react/guides/placeholder-query-data.md

## 10. QueryFilters 활용

```tsx
// 모든 쿼리 취소
await queryClient.cancelQueries()

// 'posts'로 시작하는 비활성 쿼리 제거
queryClient.removeQueries({ queryKey: ['posts'], type: 'inactive' })

// 활성 쿼리만 refetch
await queryClient.refetchQueries({ type: 'active' })

// 'posts'로 시작하는 활성 쿼리만 refetch
await queryClient.refetchQueries({ queryKey: ['posts'], type: 'active' })
```

- 출처: .ref/react-query/framework/react/guides/filters.md

## 11. MutationFilters 활용

```tsx
// 전체 진행 중 mutation 수
await queryClient.isMutating()

// mutationKey로 필터
await queryClient.isMutating({ mutationKey: ['post'] })

// predicate로 특정 mutation 찾기
await queryClient.isMutating({
  predicate: (mutation) => mutation.state.variables?.id === 1,
})
```

- 출처: .ref/react-query/framework/react/guides/filters.md

## 12. invalidateQueries — prefix 매칭

```tsx
queryClient.invalidateQueries({ queryKey: ['todos'] })

// 아래 두 쿼리 모두 무효화됨 (prefix 매칭)
useQuery({ queryKey: ['todos'], queryFn: fetchTodoList })
useQuery({ queryKey: ['todos', { page: 1 }], queryFn: fetchTodoList })
```

- 출처: .ref/react-query/framework/react/guides/query-invalidation.md

## 13. invalidateQueries — exact 매칭

```tsx
queryClient.invalidateQueries({ queryKey: ['todos'], exact: true })

// 무효화됨
useQuery({ queryKey: ['todos'], queryFn: fetchTodoList })

// 무효화 안 됨 (서브키가 있으므로)
useQuery({ queryKey: ['todos', { type: 'done' }], queryFn: fetchTodoList })
```

- 출처: .ref/react-query/framework/react/guides/query-invalidation.md

## 14. invalidateQueries — predicate 매칭

```tsx
queryClient.invalidateQueries({
  predicate: (query) =>
    query.queryKey[0] === 'todos' && query.queryKey[1]?.version >= 10,
})

// 무효화됨: ['todos', { version: 20 }], ['todos', { version: 10 }]
// 무효화 안 됨: ['todos', { version: 5 }]
```

- 출처: .ref/react-query/framework/react/guides/query-invalidation.md

## 15. invalidateQueries — refetchType 제어

```tsx
// stale로만 마킹, refetch 안 함
await queryClient.invalidateQueries({
  queryKey: ['posts'],
  refetchType: 'none',
})

// 비활성 쿼리까지 전부 refetch
await queryClient.invalidateQueries({
  queryKey: ['posts'],
  refetchType: 'all',
})
```

- 출처: .ref/react-query/reference/QueryClient.md

## 16. resetQueries

```tsx
// initialData가 있는 쿼리는 해당 값으로 복원, 활성 쿼리는 refetch
queryClient.resetQueries({ queryKey: ['todos'], exact: true })
```

- 출처: .ref/react-query/reference/QueryClient.md

## 17. setQueryData — 동기적 캐시 업데이트

```tsx
// 값으로 직접 설정
queryClient.setQueryData(['todos'], newTodos)

// updater 함수로 이전 값 기반 업데이트 (불변성 유지 필수)
queryClient.setQueryData(['todos'], (old) => [...old, newTodo])
```

- 출처: .ref/react-query/reference/QueryClient.md

## 18. ensureQueryData

```tsx
// 캐시에 있으면 즉시 반환, 없으면 fetch
const data = await queryClient.ensureQueryData({
  queryKey: ['todos'],
  queryFn: fetchTodos,
})

// stale이면 반환하면서 백그라운드 refetch
const data = await queryClient.ensureQueryData({
  queryKey: ['todos'],
  queryFn: fetchTodos,
  revalidateIfStale: true,
})
```

- 출처: .ref/react-query/reference/QueryClient.md

## 19. QueryClient 기본값 설정

```tsx
// 글로벌 기본값
const queryClient = new QueryClient({
  defaultOptions: {
    queries: { staleTime: Infinity },
  },
})

// 런타임 변경
queryClient.setDefaultOptions({
  queries: { staleTime: Infinity },
})

// 키별 기본값 (일반 → 구체적 순서로 등록)
queryClient.setQueryDefaults(['posts'], { queryFn: fetchPosts })
```

- 출처: .ref/react-query/reference/QueryClient.md

## 20. QueryCache 글로벌 콜백 & 구독

```tsx
const queryCache = new QueryCache({
  onError: (error) => console.log(error),
  onSuccess: (data) => console.log(data),
  onSettled: (data, error) => console.log(data, error),
})

// 캐시 변경 구독
const unsubscribe = queryCache.subscribe((event) => {
  console.log(event.type, event.query)
})

// 쿼리 인스턴스 직접 조회
const query = queryCache.find(['posts'])
console.log(query.state.dataUpdatedAt)
```

- 출처: .ref/react-query/reference/QueryCache.md
