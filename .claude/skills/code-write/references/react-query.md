# React Query Patterns Reference

research/react-query/ 12개 주제에서 추출한 코드 작성 패턴.

## Table of Contents

1. [Server State 원칙](#server-state-원칙)
2. [Query 설계](#query-설계)
3. [Query Orchestration](#query-orchestration)
4. [Mutations](#mutations)
5. [Cache Lifecycle](#cache-lifecycle)
6. [TypeScript 통합](#typescript-통합)
7. [SSR & Hydration](#ssr--hydration)
8. [Lists & Pagination](#lists--pagination)
9. [Offline & Persistence](#offline--persistence)
10. [Performance](#performance)
11. [Core Internals](#core-internals)
12. [Testing & Tooling](#testing--tooling)

---

## Server State 원칙

**DO:**
- server state(원격, 비동기, 공유, stale 가능)와 client state(theme, sidebar 등 동기 UI)를 명확히 분리한다.
- 기본 가정: `staleTime: 0`, `gcTime: 5m`, `retry: 3`(브라우저) / `retry: 0`(서버), `refetchOnWindowFocus: true`.
- 재호출이 시끄러우면 `staleTime`, `refetchOnWindowFocus`, `refetchOnReconnect`를 먼저 검토한다.

**DON'T:**
- React Query를 전역 client state 저장소로 사용하지 않는다. 서버 비동기 동기화 전용.

---

## Query 설계

**DO:**
- queryKey는 데이터 계약이다. 같은 key = 같은 캐시, 같은 refetch 행동.
- queryFn의 모든 의존성을 queryKey에 포함한다 (변수, 필터, 페이지 등).
- `queryOptions()` 팩토리로 queryKey와 queryFn을 co-locate한다. key와 function을 한 곳에서 관리하고 useQuery, prefetchQuery, getQueryData 등 모든 surface에서 재사용한다.
- `QueryFunctionContext`(queryKey, signal, meta, client) 사용: 클로저보다 이식성 높음. queryKey에서 변수를 추출하는 패턴으로 재사용 가능한 queryFn을 만든다.
- queryFn에서 HTTP 에러를 반드시 throw한다. `fetch`는 4xx/5xx에서 자동 throw하지 않으므로 `response.ok` 검사 후 throw. 이 계약이 없으면 React Query는 실패를 인식하지 못한다.
- ESLint `exhaustive-deps`, `prefer-query-options` 규칙 활성화.

**DON'T:**
- queryKey에서 queryFn 의존 변수를 빠뜨리지 않는다 (stale-cache 버그 원인).
- 서로 다른 queryFn에 같은 queryKey를 쓰지 않는다.

---

## Query Orchestration

**DO:**
- 고정 개수 병렬: 여러 `useQuery` 호출. 동적 개수(cardinality가 렌더마다 변함): `useQueries`. hooks 규칙 위반 방지.
- dependent query는 `enabled: !!parentData`로 조건 실행. 단, 본질적으로 waterfall이므로 백엔드 API 재구성으로 병렬화 가능한지 먼저 검토한다.
- loading 구분: `isLoading`(= isPending && isFetching, 최초 로딩) vs `isFetching`(배경 동기화).
- `signal`을 transport layer(fetch, axios)에 반드시 전달하여 실제 abort 구현. signal을 무시한 fetch는 컴포넌트 unmount 후에도 네트워크가 계속 진행된다.
- `cancelQueries({ queryKey })`로 진행 중 fetch를 수동 취소한다.
- polling은 `staleTime`과 독립적 타이머. observer 단위로 동작하며, 고정 간격 또는 함수형으로 동적 변경 가능. `false` 반환 시 polling 중단.
- refetch 시점 구분: mount(`refetchOnMount`), window focus(`refetchOnWindowFocus`), reconnect(`refetchOnReconnect`). 각각 개별 제어 가능.

**DON'T:**
- `enabled: false`를 영구적으로 쓰지 않는다. 조건부 lazy query에만 사용.
- disabled query에서 `refetch()`는 동작하지만 declarative model과 어긋남. `skipToken` 사용 시 `refetch()`는 에러.

---

## Mutations

**DO:**
- 설계 순서: 영향받는 query key 나열 -> 캐시 업데이트 전략 선택.
- 전략 우선순위: `invalidateQueries` > `setQueryData` 직접 쓰기 > optimistic update. invalidate가 가장 보수적이고 안전.
- 공통 캐시 로직은 `useMutation` options에, 호출별 부수효과(toast, redirect)는 `mutate()` options에.
- optimistic update: UI-only 방식(variables/isPending으로 임시 렌더)과 cache 방식(setQueryData) 중 더 단순한 쪽을 선택. 한 화면이면 UI-only, 여러 위젯이 동시 반응이면 cache 방식.
- cache 방식 optimistic update 순서: `cancelQueries` -> snapshot -> optimistic write -> onError rollback -> onSettled invalidate.
- 직렬 실행이 필요하면 `scope.id` 설정.
- mutation callback이 Promise를 반환하면 다음 단계 전에 await된다. `onSuccess`에서 invalidateQueries를 반환하면 mutation은 invalidation 완료까지 pending 유지.
- 여러 query를 invalidate하면 `Promise.all`로 묶는다.
- offline mutation 복원: `setMutationDefaults(key, options)` + `resumePausedMutations()` 조합.

**DON'T:**
- optimistic update에서 불변성을 위반하지 않는다.
- mutation callback을 체이닝하지 않는다. lifecycle 옵션(`onSuccess`/`onError`/`onSettled`) 사용.

---

## Cache Lifecycle

**DO:**
- 파이프라인 이해: Fresh -> Stale(`staleTime` 후) -> Inactive(observer 해제) -> GC(`gcTime` 후).
- `invalidateQueries`: stale 마킹 + active refetch. `refetchQueries`: stale 마킹 없이 강제 fetch.
- `initialData`: 서버 hydrate 데이터 (캐시됨, `dataUpdatedAt` 포함). `placeholderData`: 전환용 임시 데이터 (캐시 안 됨, isPlaceholderData 플래그로 구분).
- query filter는 AND 결합. prefix matching으로 family 단위 무효화. `exact: true`로 정확 매칭.
- structural sharing은 JSON-호환 값에서만 자동 동작. 비JSON 값이면 커스텀 `structuralSharing` 함수로 대체.

**DON'T:**
- `staleTime: 'static'`은 수동 invalidation과 `"always"` refetch 옵션도 차단. 부팅 시 불변 데이터(flags, perms, 정적 참조 테이블)에만 사용.
- `resetQueries`(initialData로 복귀 + refetch)와 `removeQueries`(entry 삭제)를 혼동하지 않는다.
- 캐시 구조는 schema-normalized가 아닌 hierarchical key-value. entity 자동 병합을 기대하지 않는다.

---

## TypeScript 통합

**DO:**
- queryFn을 별도 typed 함수로 추출하여 `Promise<T>` 반환 타입 명시.
- `queryOptions()` 팩토리: `getQueryData(opts.queryKey)` 타입 체인 보존.
- `Register` 인터페이스로 global error/meta/queryKey/mutationKey 타입 등록 (제네릭 산포 방지).
- 조건부 queryFn에는 `skipToken` 사용 (type-safe disable). `enabled: false`보다 타입 좁힘이 정확.
- useQuery 결과의 discriminated union 활용: `if (isSuccess)` 분기 안에서 `data`는 `TData`로 좁혀짐.

**DON'T:**
- `useQuery<T, E>()`에 수동 제네릭 전달 금지. 나머지 추론이 깨짐.
- inline queryFn의 추론에만 의존하지 않는다. 별도 함수 추출이 안전.

---

## SSR & Hydration

**DO:**
- queryClient를 `useState(() => new QueryClient())`로 컴포넌트 안에서 생성하여 요청 간 캐시 격리. 모듈 스코프 금지.
- `HydrationBoundary` + loader-side `prefetchQuery` 우선 (`initialData`보다 prop drilling 없고 dataUpdatedAt이 정확).
- SSR preset에서 `staleTime > 0` 설정 (클라이언트 mount 시 즉시 refetch 방지).
- Server Component는 prefetch 전용. 데이터 렌더는 Client Component에서 useQuery로.
- pending query dehydrate(v5.40.0+): `shouldDehydrateQuery` 확장으로 await 없이 streaming 가능.

**DON'T:**
- 서버 측 `gcTime: 0` 금지 (hydration 전 데이터 GC). 최소 `2 * 1000` 이상.
- error/pending query를 의도 없이 dehydrate하지 않는다 (`shouldDehydrateQuery` 필터).
- Server Component에서 fetchQuery 결과를 직접 렌더하면서 Client Component에서도 같은 데이터를 useQuery하면 revalidation 시 불일치 발생.

---

## Lists & Pagination

**DO:**
- paginated query: `placeholderData: keepPreviousData`로 UI flicker 제거.
- Next 버튼: `isPlaceholderData === true` 또는 `!hasNextPage`일 때 비활성화.
- infinite query: `initialPageParam` 필수. `getNextPageParam`, `getPreviousPageParam` 제공.
- `fetchNextPage` 호출 가드: `hasNextPage && !isFetching`.
- infinite query refetch 시 모든 페이지를 첫 페이지부터 순차적으로 다시 fetch한다. 이를 감안해 `maxPages`로 제한.

**DON'T:**
- `maxPages` 없이 무한 스크롤 구현 금지 (메모리 폭발, refetch 시 전 페이지 순차 fetch).
- `fetchNextPage`를 연속 호출하면 진행 중 refetch를 덮어쓸 위험. `cancelRefetch: false` 또는 가드 패턴 적용.

---

## Offline & Persistence

**DO:**
- `networkMode` 먼저 결정: `online`(기본), `always`(오프라인 무시), `offlineFirst`(캐시 우선).
- `PersistQueryClientProvider` 사용 (수동 persist/restore보다 race condition 안전).
- `gcTime >= maxAge` 보장 (짧은 gcTime은 persist 캐시를 조기 삭제).
- `createAsyncStoragePersister` 우선. sync persister는 deprecated.
- React Native: `onlineManager` <- NetInfo, `focusManager` <- AppState 연결.
- offline mutation: `resumePausedMutations()` + `setMutationDefaults()` 조합으로 앱 재실행 후 pause된 mutation 재개.
- 여러 탭 즉시 동기화: `broadcastQueryClient`로 탭 간 queryClient 상태 브로드캐스트.

**DON'T:**
- `networkMode`를 나중에 추가하지 않는다. 설계 초기에 결정.
- sync persister(`createSyncStoragePersister`)는 deprecated. 새 코드는 async persister 사용.

---

## Performance

**DO:**
- request waterfall이 최대 병목. 부모로 query를 호이스트하거나 prefetch.
- `select`는 tracked props 최적화의 핵심. cache를 바꾸지 않고 subscription 범위를 줄인다.
- 비싼 selector는 `useCallback`으로 메모하거나 stable reference로 관리.
- Suspense 환경: boundary 밖에서 `usePrefetchQuery`, 안에서 `useSuspenseQuery`.
- structural sharing은 JSON-호환 값에서만 동작. 바뀌지 않은 참조를 유지하여 re-render 최소화.

**DON'T:**
- destructuring에서 rest(`{ data, ...rest }`) 사용 금지: tracked props 최적화 무력화.
- code-split 자식의 자체 query = double waterfall 리스크. bundle vs latency 비용 비교 필요.

---

## Core Internals

**DO:**
- `streamedQuery`로 AsyncIterable 기반 queryFn 구현. refetchMode(`reset`/`append`/`replace`)로 스트림 갱신 방식 제어.
- `notifyManager.setBatchNotifyFunction`으로 커스텀 프레임워크(Solid.js 등) 배치 통합.
- `environmentManager.setIsServer`로 비표준 런타임(extension worker 등) 서버 감지 오버라이드.
- `useQuery().promise`와 `React.use()`로 Suspense 통합 (experimental, `experimental_prefetchInRender: true` 필요).

**DON'T:**
- QueryCache/MutationCache를 직접 조작하지 않는다. QueryClient 파사드를 통해 접근.

---

## Testing & Tooling

**DO:**
- 테스트마다 새 QueryClient 생성.
- `retry: false`로 설정 (테스트에서 재시도 불필요).
- msw로 네트워크 mocking.
- `waitFor(() => result.current.isSuccess)`로 비동기 완료 확인.
- ESLint 규칙 전체 활성화: `exhaustive-deps`, `no-rest-destructuring`, `no-unstable-deps`, `no-void-query-fn`, `stable-query-client`, `prefer-query-options`.
- Devtools를 production에서 lazy load: `React.lazy(() => import('@tanstack/react-query-devtools/production'))`.

**DON'T:**
- Jest에서 명시적 `gcTime` 설정 시 `Infinity` 사용. 아니면 타이머 hang.
