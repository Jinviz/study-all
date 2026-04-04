# React Query Patterns Reference

research/react-query/ 11개 주제에서 추출한 코드 작성 패턴.

## Table of Contents

1. [Query 설계](#query-설계)
2. [Query Orchestration](#query-orchestration)
3. [Mutations](#mutations)
4. [Cache Lifecycle](#cache-lifecycle)
5. [TypeScript 통합](#typescript-통합)
6. [SSR & Hydration](#ssr--hydration)
7. [Lists & Pagination](#lists--pagination)
8. [Offline & Persistence](#offline--persistence)
9. [Performance](#performance)
10. [Testing](#testing)

---

## Query 설계

**DO:**
- queryKey는 데이터 계약이다. 같은 key = 같은 캐시, 같은 refetch 행동.
- queryFn의 모든 의존성을 queryKey에 포함한다 (변수, 필터, 페이지 등).
- `queryOptions()` 팩토리로 queryKey와 queryFn을 co-locate한다.
- `QueryFunctionContext`(key, signal, meta) 사용: 클로저보다 이식성 높음.
- queryFn에서 HTTP 에러를 반드시 throw한다 (fetch는 자동 throw 안 함).
- ESLint `exhaustive-deps`, `prefer-query-options` 규칙 활성화.

**DON'T:**
- queryKey에서 queryFn 의존 변수를 빠뜨리지 않는다 (stale-cache 버그 원인).
- 서로 다른 queryFn에 같은 queryKey를 쓰지 않는다.

---

## Query Orchestration

**DO:**
- 고정 개수 병렬: 여러 `useQuery` 호출. 동적 개수: `useQueries`.
- dependent query는 `enabled: !!parentData`로 조건 실행.
- loading 구분: `isLoading`(= isPending && isFetching, 최초) vs `isFetching`(배경 동기화).
- `signal`을 transport layer(fetch, axios)에 전달하여 실제 abort 구현.

**DON'T:**
- `enabled: false`를 영구적으로 쓰지 않는다. 조건부 lazy query에만 사용.
- dependent query를 구현하기 전, 백엔드 API 병합 가능성을 먼저 검토한다 (waterfall 비용).

---

## Mutations

**DO:**
- 설계 순서: 영향받는 query key 나열 → 캐시 업데이트 전략 선택.
- 전략 우선순위: `invalidateQueries` > `setQueryData` 직접 쓰기 > optimistic update.
- 공통 캐시 로직은 `useMutation` options에, 호출별 부수효과(toast, redirect)는 `mutate()` options에.
- optimistic update 순서: `cancelQueries` → snapshot → optimistic write → onError rollback → onSettled invalidate.
- 직렬 실행이 필요하면 `scope.id` 설정.

**DON'T:**
- optimistic update에서 불변성을 위반하지 않는다.
- mutation callback을 체이닝하지 않는다. lifecycle 옵션(`onSuccess`/`onError`/`onSettled`) 사용.

---

## Cache Lifecycle

**DO:**
- 파이프라인 이해: Fresh → Stale(`staleTime` 후) → Inactive(observer 해제) → GC(`gcTime` 후).
- `invalidateQueries`: stale 마킹 + active refetch. `refetchQueries`: stale 마킹 없이 강제 fetch.
- `initialData`: 서버 hydrate 데이터 (캐시됨, `dataUpdatedAt` 포함). `placeholderData`: 전환용 임시 데이터 (캐시 안 됨).
- query filter는 AND 결합. prefix matching으로 family 단위 무효화.

**DON'T:**
- `staleTime: 'static'`은 수동 invalidation도 차단. 부팅 시 불변 데이터(flags, perms)에만 사용.
- `resetQueries`(initialData로 복귀 + refetch)와 `removeQueries`(entry 삭제)를 혼동하지 않는다.

---

## TypeScript 통합

**DO:**
- queryFn을 별도 typed 함수로 추출하여 `Promise<T>` 반환 타입 명시.
- `queryOptions()` 팩토리: `getQueryData(opts.queryKey)` 타입 체인 보존.
- `Register` 인터페이스로 global error/meta 타입 등록 (제네릭 산포 방지).
- 조건부 queryFn에는 `skipToken` 사용 (type-safe disable).

**DON'T:**
- `useQuery<T, E>()`에 수동 제네릭 전달 금지. 나머지 추론이 깨짐.
- inline queryFn의 추론에만 의존하지 않는다. 별도 함수 추출이 안전.

---

## SSR & Hydration

**DO:**
- queryClient를 `useState(() => new QueryClient())`로 컴포넌트 안에서 생성. 모듈 스코프 금지 (요청 간 캐시 오염).
- `HydrationBoundary` + loader-side `prefetchQuery` 우선 (`initialData`보다 prop drilling 없음).
- SSR preset에서 `staleTime > 0` 설정 (클라이언트 mount 시 즉시 refetch 방지).

**DON'T:**
- 서버 측 `gcTime: 0` 금지 (hydration 전 데이터 GC).
- error/pending query를 의도 없이 dehydrate하지 않는다 (`shouldDehydrateQuery` 필터).

---

## Lists & Pagination

**DO:**
- paginated query: `placeholderData: keepPreviousData`로 UI flicker 제거.
- Next 버튼: `isPlaceholderData === true` 또는 `!hasNextPage`일 때 비활성화.
- infinite query: `initialPageParam`, `getNextPageParam`, `getPreviousPageParam` 모두 제공.
- `fetchNextPage` 호출 가드: `hasNextPage && !isFetching`.

**DON'T:**
- `maxPages` 없이 무한 스크롤 구현 금지 (메모리 폭발, refetch 시 전 페이지 순차 fetch).

---

## Offline & Persistence

**DO:**
- `networkMode` 먼저 결정: `online`(기본), `always`(오프라인 무시), `offlineFirst`(캐시 우선).
- `PersistQueryClientProvider` 사용 (수동 persist/restore보다 race condition 안전).
- `gcTime >= maxAge` 설정 (짧은 gcTime은 persist 캐시를 조기 삭제).
- React Native: `onlineManager` ← NetInfo, `focusManager` ← AppState 연결.
- offline mutation: `resumePausedMutations()` + `setMutationDefaults()`.

**DON'T:**
- `networkMode`를 나중에 추가하지 않는다. 설계 초기에 결정.

---

## Performance

**DO:**
- request waterfall이 최대 병목. 부모로 query를 호이스트하거나 prefetch.
- `select`로 re-render 범위 최적화. 비싼 selector는 `useCallback`으로 메모.
- Suspense 환경: boundary 밖에서 `usePrefetchQuery`, 안에서 `useSuspenseQuery`.

**DON'T:**
- destructuring에서 rest(`{ data, ...rest }`) 사용 금지: tracked props 최적화 무력화.
- code-split 자식의 자체 query = double waterfall 리스크. bundle vs latency 비용 비교 필요.

---

## Testing

**DO:**
- 테스트마다 새 QueryClient 생성.
- `retry: false`로 설정 (테스트에서 재시도 불필요).
- msw로 네트워크 mocking.
- `waitFor(() => result.current.isSuccess)`로 비동기 완료 확인.

**DON'T:**
- Jest에서 명시적 `gcTime` 설정 시 `Infinity` 사용. 아니면 타이머 hang.
