# React Query Review Checklist

research/react-query/ 12개 주제에서 추출한 리뷰 기준.

## Table of Contents

1. [Server State 원칙](#server-state-원칙)
2. [Query 설계](#query-설계)
3. [Query Orchestration](#query-orchestration)
4. [Mutations & Cache](#mutations--cache)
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

### WARNING

- **server state와 client state 미분리** -- React Query에 theme, sidebar open 같은 동기 UI 상태를 저장. -> server state(원격, 비동기, 공유, stale 가능)만 React Query로, client state는 별도 관리.
- **기본 동작 모델 미숙지** -- 재호출이 잦은 이유를 코드 버그로 오해. -> 기본값(`staleTime: 0`, `gcTime: 5m`, `retry: 3`, `refetchOnWindowFocus: true`)을 먼저 확인하고 의도에 맞게 조정.

---

## Query 설계

### CRITICAL

- **queryKey에서 queryFn 의존 변수 누락** -- queryFn이 클로저로 변수를 참조하지만 queryKey에 포함 안 됨. stale-cache 버그 원인: 변수가 변해도 같은 캐시 반환. -> queryKey에 모든 의존 변수 포함. `exhaustive-deps` ESLint 규칙 활성화.
- **서로 다른 queryFn에 같은 queryKey** -- 같은 key에 다른 fetch 함수. 캐시 충돌. -> queryKey를 고유하게 분리.
- **queryFn이 HTTP 에러를 throw하지 않음** -- `fetch`는 4xx/5xx에서 자동 throw 안 함. error state 미작동. -> response.ok 체크 후 throw. 이 계약이 없으면 React Query는 실패를 인식하지 못한다.

### WARNING

- **queryKey와 queryFn의 deterministic 연결 미확보** -- queryKey가 queryFn의 입력을 정확히 반영하지 않으면 캐시 독립성이 깨짐. -> queryKey를 queryFn의 dependency array로 취급.
- **queryOptions 미사용** -- queryKey와 queryFn이 분리되어 호출 지점마다 재정의. 불일치 리스크. -> `queryOptions()` 팩토리로 co-locate하고 useQuery, prefetchQuery, getQueryData 등 모든 surface에서 재사용.
- **QueryFunctionContext 미활용** -- queryFn 내에서 signal, meta, client를 받지 않아 abort 불가, 추가 맥락 전달 불가. -> `({ queryKey, signal, meta, client })` 파라미터 사용.

### INFO

- **ESLint prefer-query-options 미활성화** -- 코드베이스 전반의 queryOptions 일관성 확보 도구. -> 활성화 권장.
- **ESLint 규칙 전체 미활성화** -- `exhaustive-deps`, `no-rest-destructuring`, `no-unstable-deps`, `no-void-query-fn`, `stable-query-client`, `prefer-query-options` 등 8개 규칙 미적용. -> `recommended` 또는 `recommended-strict` 프리셋 활성화.

---

## Query Orchestration

### WARNING

- **enabled: false 영구 사용** -- 쿼리가 절대 실행 안 됨. mount 시 자동 fetch, background refetch, invalidateQueries, refetchQueries가 모두 무시됨. 조건부 lazy query에만 사용해야 함. -> `enabled: !!condition`으로 조건부 실행.
- **동적 개수 query에서 useQuery 반복 호출** -- hooks 규칙 위반. -> 개수가 렌더마다 달라지면 `useQueries` 사용. `combine`으로 결과를 파생 객체로 합칠 수 있다. 같은 key 중복 시 dedupe 먼저 고려.
- **dependent query waterfall 미검토** -- 부모 쿼리 -> 자식 쿼리 순차 실행이 3가지 유형(serial query, nested component, code split) 중 어디인지 식별 없이 구현. -> 백엔드 API 재구성(병합)으로 해소 가능한지 먼저 검토, 불가 시 prefetch 적용. 비활성 동안 후행 query는 `status: 'pending'`, `fetchStatus: 'idle'`에 머문다.
- **isLoading과 isFetching 혼동** -- 배경 refetch 시 loading spinner 표시. -> `isLoading`(= isPending && isFetching, 최초 로딩) vs `isFetching`(배경 동기화) 구분. lazy query에서는 `isLoading`이 더 정확.
- **signal 미전달** -- queryFn이 abort signal을 transport layer에 전달하지 않음. 컴포넌트 언마운트 후에도 fetch 진행, 성공하면 캐시에 데이터가 남는다. -> fetch/axios에 signal 반드시 전달.
- **disabled/lazy query에서 refetch() 동작 차이 미인지** -- `enabled: false`에서 `refetch()`는 동작하지만 imperative model. `skipToken` 사용 시 `refetch()`는 에러. -> 용도에 맞게 선택.
- **polling interval 고정값만 사용** -- 상태에 따라 interval을 바꿔야 할 때 대응 불가. -> 함수형 `refetchInterval: (query) => ...`으로 동적 변경. `false` 반환 시 polling 중단. 탭 비활성 시 polling도 멈추며, `refetchIntervalInBackground: true`로 유지 가능.

### INFO

- **cancelQueries 미활용** -- 진행 중 fetch를 수동 취소할 수 있는 수단. optimistic update 전 충돌 방지에도 사용. `silent`, `revert` 옵션으로 에러 전파와 state 복원 방식 제어 가능. -> `queryClient.cancelQueries({ queryKey })`.

---

## Mutations & Cache

### CRITICAL

- **optimistic update에서 불변성 위반** -- `setQueryData` 안에서 기존 캐시 데이터를 직접 mutate. -> 새 객체/배열 생성.
- **optimistic update에서 rollback 누락** -- onError에서 이전 캐시 복원 없음. 실패 시 UI에 잘못된 데이터 표시. -> `cancelQueries` -> snapshot -> optimistic write -> onError rollback -> onSettled invalidate 순서 준수.

### WARNING

- **mutation 후 invalidation 누락** -- 서버 데이터 변경 후 관련 query를 무효화하지 않음. stale 데이터 표시. -> `onSuccess`에서 `invalidateQueries`.
- **mutation callback이 Promise 반환 시 await 미인지** -- onSuccess/onError/onSettled 콜백이 Promise를 반환하면 다음 단계 전에 await됨. invalidateQueries를 반환하면 mutation은 invalidation 완료까지 pending 유지. -> 의도치 않은 blocking 주의.
- **invalidateQueries를 Promise.all로 미묶음** -- 여러 query를 invalidate해야 할 때 순차 실행. -> `Promise.all([invalidate1, invalidate2])`로 병렬 처리.
- **mutation callback 체이닝** -- `mutateAsync().then().catch()` 패턴. 에러 처리 불일치. -> lifecycle 옵션(`onSuccess`/`onError`/`onSettled`) 사용.
- **공통 로직과 호출별 로직 혼재** -- 캐시 업데이트와 UI 피드백(toast)이 같은 위치에. -> 캐시 로직은 `useMutation` options, UI 피드백은 `mutate()` options.
- **optimistic update UI-only vs cache 방식 미구분** -- 한 화면에서만 임시 항목을 보여주면 충분한데 cache 방식을 사용해 불필요한 복잡도. -> UI-only(variables/isPending으로 렌더)와 cache(setQueryData) 중 더 단순한 쪽 선택.
- **setMutationDefaults + resumePausedMutations 미조합** -- offline mutation 복원이 필요한데 mutation defaults만 설정하거나 resume만 호출. -> 둘을 함께 설계해야 offline write queue가 완성됨.

### INFO

- **불필요한 optimistic update** -- `invalidateQueries`로 충분한데 optimistic update 구현. 복잡도 증가. -> 전략 우선순위: invalidate > setQueryData > optimistic.

---

## Cache Lifecycle

### WARNING

- **staleTime 세 가지 모드 미구분** -- `0`(기본, 즉시 stale), `Infinity`(수동 무효화 전까지 fresh, invalidateQueries 정상 작동), `'static'`(invalidation/always refetch 모두 차단). -> 용도에 맞는 모드 선택. `'static'`은 feature flag, 권한, 정적 참조 테이블처럼 앱 실행 중 절대 변경되지 않는 데이터에만 사용.
- **gcTime과 staleTime 차원 혼동** -- staleTime은 "데이터가 신선한지", gcTime은 "inactive 캐시를 언제 삭제할지". 독립적 축. -> 두 값을 별도로 설계. gcTime 타이머는 마지막 observer unmount 시점에 시작. 만료 전 새 observer mount 시 타이머 리셋.
- **initialData와 placeholderData 차이 미인지** -- initialData는 캐시에 저장되고 staleTime 동안 fresh. placeholderData는 캐시 안 되고 `isPlaceholderData` 플래그로 구분. -> 부분/가짜 데이터는 placeholderData, 실제 서버 데이터는 initialData. initialData는 캐시에 이미 데이터가 있으면 새 값이어도 무시됨에 주의.
- **structuralSharing 비JSON 데이터 미처리** -- structural sharing은 JSON-호환 값에서만 자동 동작. 바뀌지 않은 부분의 참조를 유지하여 re-render 최소화. Date, Map, Set 등은 항상 "변경됨"으로 판정. -> 비JSON 값이면 커스텀 `structuralSharing` 함수로 대체하거나 `false`로 끄기.
- **캐시 구조를 schema-normalized로 오해** -- React Query는 hierarchical key-value cache. entity 자동 병합이 없음. -> key 설계와 invalidation 전략으로 데이터 정합성 관리.
- **query filter AND 조합 미인지** -- queryKey(prefix matching), type, stale, fetchStatus 등 모든 속성이 AND로 결합. -> 의도한 범위만 매칭하는지 확인. `exact: true`로 정확 매칭 가능.

---

## TypeScript 통합

### CRITICAL

- **useQuery에 수동 제네릭 전달** -- `useQuery<T, E>()` 형태. 나머지 타입 추론이 깨짐. -> 제네릭 제거, queryFn 반환 타입에서 추론.

### WARNING

- **queryFn 반환 타입 미명시** -- inline arrow function의 추론에만 의존. 복잡한 변환 시 타입 불일치. -> 별도 typed 함수로 추출, `Promise<T>` 반환 타입 명시.
- **조건부 쿼리에서 skipToken 미사용** -- `enabled: !!id`로 비활성화하면 data 타입에 undefined 포함. -> `queryFn: id ? () => fetch(id) : skipToken`으로 type-safe disable. 단, skipToken 사용 시 `refetch()`는 에러.
- **Register 인터페이스 미활용** -- 모든 useQuery/useMutation에 Error/Meta 타입 반복 전달. -> `Register` 인터페이스로 global error/meta/queryKey/mutationKey 타입 등록.
- **discriminated union type narrowing 미사용** -- `status`/`isSuccess`/`isError` 분기 없이 `data`에 접근. undefined 가능성 미처리. -> `if (isSuccess)` 분기 안에서 `data`는 `TData`로 좁혀짐.

---

## SSR & Hydration

### CRITICAL

- **queryClient를 모듈 스코프에서 생성** -- 서버에서 요청 간 캐시 오염. -> `useState(() => new QueryClient())` 또는 요청별 생성. SSR 요청 격리 필수. App Router에서는 `getQueryClient()` 함수로 서버는 항상 새로 생성, 브라우저는 싱글톤 유지.
- **서버 측 gcTime: 0** -- hydration 전에 데이터 GC. 빈 데이터로 hydrate. -> 최소 `2 * 1000` 이상 설정.

### WARNING

- **SSR에서 staleTime: 0** -- 클라이언트 mount 시 즉시 refetch. 서버 렌더 의미 없음. -> SSR preset에서 `staleTime > 0`.
- **SSR 3단계 미준수** -- 서버에서 prefetch -> dehydrate(queryClient를 직렬화) -> 클라이언트에서 hydrate(캐시 복원). 이 순서를 건너뛰면 서버 렌더링 데이터가 클라이언트에 전달되지 않음.
- **initialData vs HydrationBoundary 혼용** -- initialData는 prop drilling 필요, dataUpdatedAt이 페이지 로드 시점, 캐시에 이미 데이터 있으면 새 initialData도 무시. HydrationBoundary는 prop drilling 불필요, dataUpdatedAt이 실제 서버 fetch 시점, 더 새로운 데이터로 갱신. -> `HydrationBoundary` + `prefetchQuery` 패턴 우선.
- **Server Component에서 데이터 직접 렌더** -- Server Component에서 fetchQuery 결과를 렌더하면서 Client Component에서도 같은 데이터를 useQuery하면 revalidation 시 불일치 발생. -> Server Component는 prefetch 전용, 데이터 렌더는 Client Component. 중첩 Server Component에서 각각 별도 queryClient로 prefetch 후 `<HydrationBoundary>`로 감싸기 가능.
- **dehydrate 필터 미설정** -- 기본적으로 성공한 쿼리만 dehydrate. error/pending query를 의도 없이 포함하면 문제. -> `shouldDehydrateQuery` 필터로 제어.
- **pending query dehydrate 미활용(v5.40.0+)** -- `shouldDehydrateQuery`를 확장하여 pending 쿼리도 dehydrate 가능. prefetch를 await하지 않고 streaming으로 전달. 클라이언트에서 `useSuspenseQuery`로 해당 Promise를 "use". -> Suspense 경계 차단 없이 백그라운드 prefetch 시작 가능. 단, pending query가 dehydrate되면 storage에 Promise가 저장될 위험 -> persist adapter에서 `defaultShouldDehydrateQuery`로 성공 쿼리만 persist.
- **useSuspenseQueries에서 staleTime 미설정** -- 모든 쿼리 완료 후 컴포넌트 re-mount. 먼저 완료된 쿼리가 stale로 간주되어 재fetch. -> staleTime을 충분히 설정.
- **ReactQueryStreamedHydration 무비판적 사용** -- 실험적 API. 초기 로드에서 워터폴을 해소하지만, 페이지 전환 시 깊은 워터폴이 재발생. -> 워터폴이 깊지 않은 앱이나 DX 우선 시에만 적합.
- **SSR 직렬화 미고려** -- 프레임워크 기본 직렬화는 JSON 안전 값만 지원. Date, Map, Set, BigInt 등 불가. -> superjson 등으로 해결. 커스텀 SSR에서 `JSON.stringify` 직접 사용 시 XSS 취약점 주의.

---

## Lists & Pagination

### CRITICAL

- **maxPages 없는 무한 스크롤** -- 메모리 무한 증가 + refetch 시 전 페이지 순차 fetch. 성능과 메모리 모두 영향. -> `maxPages` 설정. `maxPages > 0`이면 `getNextPageParam`과 `getPreviousPageParam` 모두 정의 필수 (양방향 fetch 필요).

### WARNING

- **infinite query 데이터 구조 불일치** -- `data.pages: TData[]`와 `data.pageParams: unknown[]` 구조를 무시하고 `initialData`/`placeholderData` 제공. -> 반드시 `{ pages: [...], pageParams: [...] }` 구조를 맞춘다. `setQueryData` 수동 업데이트 시에도 동일.
- **placeholderData: keepPreviousData 미사용** -- 페이지 전환 시 UI 깜빡임. -> `placeholderData: keepPreviousData`로 이전 데이터 유지. `keepPreviousData`는 TanStack Query export 유틸 함수.
- **fetchNextPage 가드 누락** -- `hasNextPage` 체크 없이 호출. 불필요한 요청. -> `hasNextPage && !isFetching` 가드.
- **infinite query 필수 옵션 누락** -- `initialPageParam`(첫 페이지 param)은 infinite query 필수 옵션. `getNextPageParam`(다음 페이지 판정) 없으면 `hasNextPage`가 항상 false. -> 필수 옵션 모두 제공. `getPreviousPageParam`은 양방향 스크롤 시 필요.
- **infinite query refetch 시 동작 미인지** -- stale한 infinite query refetch 시 모든 페이지를 첫 페이지부터 순차적으로 다시 fetch. -> 페이지가 많으면 지연 발생. `maxPages`로 완화.
- **fetchNextPage 동시 호출 충돌** -- InfiniteQuery는 단일 캐시 엔트리 공유. 동시에 하나의 fetch만 가능. 연속 호출 시 진행 중 refetch 덮어쓰기 위험. -> `cancelRefetch: false` 또는 `hasNextPage && !isFetching` 가드.

---

## Offline & Persistence

### WARNING

- **networkMode 미설정** -- 오프라인 시나리오에서 기본 `online` 모드가 부적합할 수 있음. `online`(기본, offline 시 pause): 이미 실행 중인 fetch가 offline을 만나면 retry가 멈췄다가 reconnect 후 이어서 계속. `always`: online/offline 무시, AsyncStorage/네트워크 불필요 query에 적합. `offlineFirst`: 한 번 실행 후 실패 시 retry pause, service worker/HTTP cache와 적합. -> 설계 초기에 networkMode 결정.
- **offline UI에서 status만 확인** -- "못 하는 것"/"실패한 것"/"나중에 이어할 것"을 구분 못함. -> `status`(pending/error/success)와 `fetchStatus`(fetching/paused/idle)를 분리하여 설계.
- **gcTime < maxAge** -- persist 캐시가 gcTime에 의해 조기 삭제. -> `gcTime >= maxAge` 강제 보장 (반드시 부등식 충족). 예: `maxAge`가 24시간이면 `gcTime`도 24시간 이상. `buster`로 앱 버전 변경 시 기존 persist 캐시를 강제 무효화 가능.
- **수동 persist/restore** -- race condition 리스크. restore보다 먼저 렌더되면 mount된 query가 경쟁. -> `PersistQueryClientProvider` 사용. restore 완료까지 query가 즉시 fetch를 시작하지 않게 막는다.
- **createSyncStoragePersister 사용** -- deprecated, 다음 major에서 제거 예정. -> `createAsyncStoragePersister` 우선. `localStorage`처럼 동기 storage도 async interface를 만족하므로 async persister로 감쌀 수 있다.
- **onlineManager/focusManager React Native 미연결** -- 기본 listener는 브라우저 전용. React Native에서는 reconnect/refocus semantics 미동작. -> `onlineManager` <- NetInfo, `focusManager` <- AppState 연결. screen-level focus는 React Navigation의 `useFocusEffect`로 별도 관리.
- **broadcastQueryClient 탭 동기화 미검토** -- 같은 origin의 여러 탭에서 queryClient 상태 불일치. -> `broadcastQueryClient`(experimental, minor/patch에서도 breaking change 가능, patch 버전까지 고정 권장)로 탭 간 실시간 동기화. persistence(앱 재시작 복원)와는 별개 기능.
- **PersistQueryClientProvider onSuccess에서 resumePausedMutations 누락** -- offline mutation 복원이 필요한데 restore 완료 후 paused mutation 재개 미호출. -> `onSuccess`에서 `queryClient.resumePausedMutations()` 호출.

### INFO

- **environmentManager 비표준 런타임 미설정** -- extension worker 같은 비표준 런타임에서 server detection이 잘못 잡힐 수 있음. -> `environmentManager.setIsServer()`로 오버라이드. 일반 웹앱에서는 불필요.

---

## Performance

### CRITICAL

- **rest destructuring 사용** -- `const { data, ...rest } = useQuery(...)`. tracked props 최적화 무력화. 모든 업데이트에 리렌더. -> 필요한 속성만 개별 destructure. `@tanstack/query/no-rest-destructuring` lint 규칙으로 검출.

### WARNING

- **request waterfall** -- 3가지 유형: serial query(dependent query 직렬), nested component(부모 로딩 완료 후 자식 렌더), code split(JS chunk 로드 후 query 시작). -> 유형별 해결: API 재구성, hoist, prefetch. Network 탭에서 요청 시작 시점을 확인.
- **tracked props 최적화 미인지** -- query result는 Proxy 기반으로 실제 읽은 필드만 subscribe 대상으로 삼음. `notifyOnChangeProps`를 수동 지정하거나 `'all'`로 smart tracking을 끌 수 있음. -> 읽지 않는 필드(`isFetching`, `isStale` 등)가 변해도 re-render 유발하지 않음을 인지.
- **code-split 자식의 자체 query** -- double waterfall: 코드 다운로드 -> query 시작. hoist하면 parent bundle에 child data-fetching code 포함. -> bundle vs latency 비용 비교. 사용 빈도, chunk 크기, latency, query 중요도 함께 평가.
- **Suspense 환경에서 fetch-on-render** -- `useSuspenseQuery`를 boundary 안에서 바로 사용. -> boundary 밖 `usePrefetchQuery` + 안에서 `useSuspenseQuery`. render-as-you-fetch 패턴이 성능 우위.
- **select 미활용** -- select는 tracked props 최적화의 핵심. cache 원본을 바꾸지 않고 subscription 범위를 줄임. `select`는 `data`가 바뀌거나 함수 reference가 바뀔 때 재실행됨. -> 예: `select: (data) => data.length`로 개수만 구독하면 item 변경 시 re-render 방지. 비싼 selector는 `useCallback`으로 메모하거나 stable reference로 관리.
- **prefetch용 observer에서 re-render 방지 누락** -- parent에서 prefetch용 useQuery를 호출할 때 결과를 사용하지 않는데도 parent가 re-render됨. -> `notifyOnChangeProps: []`로 re-render 방지.

### INFO

- **structural sharing 동작 미인지** -- JSON-호환 값에서만 자동 동작. 바뀌지 않은 부분의 참조를 유지하여 불필요한 re-render 최소화. -> 비JSON 값이면 커스텀 함수로 대체.

---

## Core Internals

### WARNING

- **QueryCache/MutationCache 직접 조작** -- QueryClient 파사드를 우회하여 직접 접근. -> QueryClient를 통해 간접 접근하는 것이 일반적.
- **3-레이어 구조 미인지** -- QueryClient(Facade) -> QueryCache/MutationCache(저장소) -> Observer 계열(구독자). -> useQuery는 내부적으로 QueryObserver를 생성하여 QueryCache의 Query를 구독. Manager 계열(notifyManager, timeoutManager, focusManager, onlineManager, environmentManager)은 환경 추상화 확장 포인트.
- **QueryCache/MutationCache 글로벌 콜백 미활용** -- 전역 에러 로깅/모니터링이 필요한데 개별 쿼리마다 처리. -> QueryCache의 `onError`/`onSuccess`/`onSettled`는 개별 쿼리가 콜백을 덮어써도 항상 호출됨. MutationCache도 동일(`onMutate` 포함, 단 글로벌 onMutate는 context 반환 불가).

### INFO

- **streamedQuery 미활용** -- AsyncIterable에서 데이터를 스트리밍하는 queryFn 헬퍼(**실험적**, minor/patch에서도 breaking change 가능). refetchMode(`reset`/`append`/`replace`)로 스트림 갱신 방식 제어. TData가 배열이 아니면 `reducer`와 `initialValue` 필수. -> `experimental_streamedQuery as streamedQuery` import. 프로덕션 적용 시 버전 고정 필요.
- **notifyManager 커스텀 프레임워크 통합 미설정** -- React 외 프레임워크(Solid.js 등)에서 배치 업데이트 통합 필요. -> `notifyManager.setBatchNotifyFunction(fn)`.
- **Observer 직접 사용 시기 미인지** -- React 외 환경(vanilla JS, Vue 등)에서 TanStack Query를 사용할 때, 또는 프레임워크 어댑터를 직접 만들 때 QueryObserver/QueriesObserver/InfiniteQueryObserver가 핵심.
- **useQuery().promise와 Suspense(experimental)** -- `experimental_prefetchInRender: true`로 `useQuery().promise`를 `React.use()`에 전달하여 Suspense 통합 가능.
- **Devtools production lazy load 미적용** -- 프로덕션에서 디버깅 시 devtools가 필요할 수 있음. -> `React.lazy(() => import('@tanstack/react-query-devtools/production'))`으로 수동 활성화 가능.

---

## Testing & Tooling

### WARNING

- **테스트 간 QueryClient 공유** -- 테스트 격리 실패. 캐시 오염으로 flaky test. -> 테스트마다 새 QueryClient 생성.
- **테스트에서 retry 활성화** -- 기본 3회 재시도 + 지수 백오프. 실패 테스트 타임아웃. -> `retry: false` 설정. 개별 useQuery에서 `retry: 5` 명시하면 defaultOptions보다 우선됨에 주의.
- **Jest에서 gcTime 미설정** -- 타이머 hang. -> `gcTime: Infinity` 명시.

### INFO

- **ESLint plugin 미설정** -- `@tanstack/eslint-plugin-query`의 `recommended` 또는 `recommended-strict` 프리셋 미적용. -> 활성화하여 exhaustive-deps, no-rest-destructuring, no-unstable-deps, no-void-query-fn, stable-query-client 등 자동 검출.
