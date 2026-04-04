# Core Internals & Extensibility — 코드 예제

## 1. QueryClient 생성 — 커스텀 캐시 주입

```tsx
import { QueryClient, QueryCache, MutationCache } from '@tanstack/react-query'

const queryCache = new QueryCache({
  onError: (error, query) => console.error('Query error:', error),
  onSuccess: (data, query) => console.log('Query success:', query.queryKey),
})

const mutationCache = new MutationCache({
  onError: (error) => console.error('Mutation error:', error),
})

const queryClient = new QueryClient({
  queryCache,
  mutationCache,
  defaultOptions: {
    queries: { staleTime: Infinity },
  },
})
```

- 출처: .ref/react-query/reference/QueryClient.md, .ref/react-query/reference/QueryCache.md, .ref/react-query/reference/MutationCache.md

## 2. QueryCache — 글로벌 콜백

```tsx
const queryCache = new QueryCache({
  onError: (error) => {
    console.log(error)
  },
  onSuccess: (data) => {
    console.log(data)
  },
  onSettled: (data, error) => {
    console.log(data, error)
  },
})
```

- 출처: .ref/react-query/reference/QueryCache.md

## 3. QueryCache — 쿼리 인스턴스 조회 & 구독

```tsx
// 단일 쿼리 인스턴스 조회
const query = queryCache.find({ queryKey: ['posts'] })
console.log(query?.state.dataUpdatedAt)

// 매칭 쿼리 전체 조회
const queries = queryCache.findAll({ queryKey: ['posts'] })

// 캐시 변경 구독
const unsubscribe = queryCache.subscribe((event) => {
  console.log(event.type, event.query)
})
```

- 출처: .ref/react-query/reference/QueryCache.md

## 4. MutationCache — 글로벌 콜백 (4종)

```tsx
const mutationCache = new MutationCache({
  onMutate: (variables, mutation) => {
    // mutationFn 실행 전 호출
    console.log('Starting mutation:', mutation.mutationId)
  },
  onError: (error, variables, onMutateResult, mutation) => {
    console.error('Mutation failed:', error)
  },
  onSuccess: (data, variables, onMutateResult, mutation) => {
    console.log('Mutation succeeded:', data)
  },
  onSettled: (data, error, variables, onMutateResult, mutation) => {
    console.log('Mutation settled')
  },
})
```

- 출처: .ref/react-query/reference/MutationCache.md

## 5. MutationCache — 전체 mutation 조회 & 구독

```tsx
// 모든 mutation 인스턴스 조회
const mutations = mutationCache.getAll()

// 캐시 변경 구독
const unsubscribe = mutationCache.subscribe((event) => {
  console.log(event.type, event.mutation)
})
```

- 출처: .ref/react-query/reference/MutationCache.md

## 6. QueryObserver — React 없이 쿼리 구독

```tsx
const observer = new QueryObserver(queryClient, { queryKey: ['posts'] })

const unsubscribe = observer.subscribe((result) => {
  console.log(result)
  unsubscribe()
})
```

- 출처: .ref/react-query/reference/QueryObserver.md

## 7. QueriesObserver — 복수 쿼리 동시 구독

```tsx
const observer = new QueriesObserver(queryClient, [
  { queryKey: ['post', 1], queryFn: fetchPost },
  { queryKey: ['post', 2], queryFn: fetchPost },
])

const unsubscribe = observer.subscribe((result) => {
  console.log(result) // 결과 배열
  unsubscribe()
})
```

- 출처: .ref/react-query/reference/QueriesObserver.md

## 8. InfiniteQueryObserver — infinite query 구독

```tsx
const observer = new InfiniteQueryObserver(queryClient, {
  queryKey: ['posts'],
  queryFn: fetchPosts,
  getNextPageParam: (lastPage) => lastPage.nextCursor,
  getPreviousPageParam: (firstPage) => firstPage.prevCursor,
})

const unsubscribe = observer.subscribe((result) => {
  console.log(result)
  unsubscribe()
})
```

- 출처: .ref/react-query/reference/InfiniteQueryObserver.md

## 9. streamedQuery — AsyncIterable 스트리밍

```tsx
import { experimental_streamedQuery as streamedQuery } from '@tanstack/react-query'

const query = queryOptions({
  queryKey: ['data'],
  queryFn: streamedQuery({
    streamFn: fetchDataInChunks,
  }),
})
// data는 수신된 모든 청크의 배열
// 첫 청크 전: pending, 이후: success, 스트림 종료까지: fetchStatus 'fetching'
```

- 출처: .ref/react-query/reference/streamedQuery.md

## 10. streamedQuery — refetchMode & 커스텀 reducer

```tsx
const query = queryOptions({
  queryKey: ['chat'],
  queryFn: streamedQuery({
    streamFn: fetchChatStream,
    refetchMode: 'append',    // refetch 시 기존 데이터에 추가
  }),
})

// 커스텀 reducer 예시 (TData가 배열이 아닌 경우)
const query = queryOptions({
  queryKey: ['stats'],
  queryFn: streamedQuery({
    streamFn: fetchStatsStream,
    reducer: (acc, chunk) => ({ ...acc, ...chunk }),
    initialValue: {},
  }),
})
```

- 출처: .ref/react-query/reference/streamedQuery.md

## 11. notifyManager — 테스트에서 React.act 래핑

```ts
import { notifyManager } from '@tanstack/react-query'
import { act } from 'react-dom/test-utils'

notifyManager.setNotifyFunction(act)
```

- 출처: .ref/react-query/reference/notifyManager.md

## 12. notifyManager — 프레임워크 배치 함수 설정

```ts
// Solid.js 통합
import { notifyManager } from '@tanstack/query-core'
import { batch } from 'solid-js'

notifyManager.setBatchNotifyFunction(batch)
```

- 출처: .ref/react-query/reference/notifyManager.md

## 13. notifyManager — 커스텀 스케줄러

```ts
import { notifyManager } from '@tanstack/react-query'

// 마이크로태스크로 스케줄
notifyManager.setScheduler(queueMicrotask)

// 다음 프레임 전에 스케줄
notifyManager.setScheduler(requestAnimationFrame)

// 지연 스케줄
notifyManager.setScheduler((cb) => setTimeout(cb, 10))
```

- 출처: .ref/react-query/reference/notifyManager.md

## 14. timeoutManager — 커스텀 TimeoutProvider

```tsx
import { timeoutManager, QueryClient } from '@tanstack/react-query'
import { CustomTimeoutProvider } from './CustomTimeoutProvider'

// QueryClient 생성 전에 호출 필수
timeoutManager.setTimeoutProvider(new CustomTimeoutProvider())

export const queryClient = new QueryClient()
```

- 출처: .ref/react-query/reference/timeoutManager.md

## 15. timeoutManager — setTimeout/clearTimeout

```tsx
import { timeoutManager } from '@tanstack/react-query'

const timeoutId = timeoutManager.setTimeout(
  () => console.log('ran at:', new Date()),
  1000,
)

timeoutManager.clearTimeout(timeoutId)
```

- 출처: .ref/react-query/reference/timeoutManager.md

## 16. focusManager — 커스텀 이벤트 리스너

```tsx
import { focusManager } from '@tanstack/react-query'

focusManager.setEventListener((handleFocus) => {
  if (typeof window !== 'undefined' && window.addEventListener) {
    window.addEventListener('visibilitychange', handleFocus, false)
  }

  return () => {
    window.removeEventListener('visibilitychange', handleFocus)
  }
})
```

- 출처: .ref/react-query/reference/focusManager.md

## 17. focusManager — 수동 포커스 상태 설정

```tsx
import { focusManager } from '@tanstack/react-query'

focusManager.setFocused(true)     // 수동 포커스
focusManager.setFocused(false)    // 수동 언포커스
focusManager.setFocused(undefined) // 기본 체크로 복원

// 구독
const unsubscribe = focusManager.subscribe((isVisible) => {
  console.log('isVisible', isVisible)
})
```

- 출처: .ref/react-query/reference/focusManager.md

## 18. onlineManager — React Native NetInfo 통합

```tsx
import NetInfo from '@react-native-community/netinfo'
import { onlineManager } from '@tanstack/react-query'

onlineManager.setEventListener((setOnline) => {
  return NetInfo.addEventListener((state) => {
    setOnline(!!state.isConnected)
  })
})
```

- 출처: .ref/react-query/reference/onlineManager.md

## 19. onlineManager — 수동 온라인 상태 설정 & 구독

```tsx
import { onlineManager } from '@tanstack/react-query'

onlineManager.setOnline(true)    // 온라인
onlineManager.setOnline(false)   // 오프라인

const isOnline = onlineManager.isOnline()

const unsubscribe = onlineManager.subscribe((isOnline) => {
  console.log('isOnline', isOnline)
})
```

- 출처: .ref/react-query/reference/onlineManager.md

## 20. environmentManager — 서버 감지 오버라이드

```tsx
import { environmentManager } from '@tanstack/react-query'

// 브라우저 확장 worker 등 비전통적 환경
environmentManager.setIsServer(() => {
  return typeof window === 'undefined' && !('chrome' in globalThis)
})

// 기본 복원
import { isServer } from '@tanstack/react-query'
environmentManager.setIsServer(() => isServer)
```

- 출처: .ref/react-query/reference/environmentManager.md
