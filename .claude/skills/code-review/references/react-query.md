# React Query Review Checklist

research/react-query/ 12개 주제에서 추출한 리뷰 기준.

## Table of Contents

1. [Query 설계](#query-설계)
2. [Query Orchestration](#query-orchestration)
3. [Mutations & Cache](#mutations--cache)
4. [TypeScript 통합](#typescript-통합)
5. [SSR & Hydration](#ssr--hydration)
6. [Lists & Pagination](#lists--pagination)
7. [Offline & Persistence](#offline--persistence)
8. [Performance](#performance)
9. [Testing](#testing)

---

## Query 설계

### CRITICAL

- **queryKey에서 queryFn 의존 변수 누락** — queryFn이 클로저로 변수를 참조하지만 queryKey에 포함 안 됨. stale-cache 버그 원인: 변수가 변해도 같은 캐시 반환. → queryKey에 모든 의존 변수 포함. `exhaustive-deps` ESLint 규칙 활성화.
- **서로 다른 queryFn에 같은 queryKey** — 같은 key에 다른 fetch 함수. 캐시 충돌. → queryKey를 고유하게 분리.
- **queryFn이 HTTP 에러를 throw하지 않음** — `fetch`는 4xx/5xx에서 자동 throw 안 함. error state 미작동. → response.ok 체크 후 throw.

### WARNING

- **queryOptions 미사용** — queryKey와 queryFn이 분리되어 호출 지점마다 재정의. 불일치 리스크. → `queryOptions()` 팩토리로 co-locate.
- **QueryFunctionContext 미활용** — queryFn 내에서 signal을 받지 않아 abort 불가. → `({ queryKey, signal })` 파라미터 사용.

### INFO

- **ESLint prefer-query-options 미활성화** — 코드베이스 전반의 queryOptions 일관성 확보 도구. → 활성화 권장.

---

## Query Orchestration

### WARNING

- **enabled: false 영구 사용** — 쿼리가 절대 실행 안 됨. 조건부 lazy query에만 사용해야 함. → `enabled: !!condition`으로 조건부 실행.
- **dependent query waterfall** — 부모 쿼리 → 자식 쿼리 순차 실행. 백엔드 API 병합으로 해소 가능한지 미검토. → API 병합 가능성 먼저 검토, 불가 시 prefetch 적용.
- **isLoading과 isFetching 혼동** — 배경 refetch 시 loading spinner 표시. → `isLoading`(최초 로딩) vs `isFetching`(배경 동기화) 구분.
- **signal 미전달** — queryFn이 abort signal을 transport layer에 전달하지 않음. 컴포넌트 언마운트 후에도 fetch 진행. → fetch/axios에 signal 전달.

---

## Mutations & Cache

### CRITICAL

- **optimistic update에서 불변성 위반** — `setQueryData` 안에서 기존 캐시 데이터를 직접 mutate. → 새 객체/배열 생성.
- **optimistic update에서 rollback 누락** — onError에서 이전 캐시 복원 없음. 실패 시 UI에 잘못된 데이터 표시. → `cancelQueries` → snapshot → optimistic write → onError rollback → onSettled invalidate 순서 준수.

### WARNING

- **mutation 후 invalidation 누락** — 서버 데이터 변경 후 관련 query를 무효화하지 않음. stale 데이터 표시. → `onSuccess`에서 `invalidateQueries`.
- **mutation callback 체이닝** — `mutateAsync().then().catch()` 패턴. 에러 처리 불일치. → lifecycle 옵션(`onSuccess`/`onError`/`onSettled`) 사용.
- **공통 로직과 호출별 로직 혼재** — 캐시 업데이트와 UI 피드백(toast)이 같은 위치에. → 캐시 로직은 `useMutation` options, UI 피드백은 `mutate()` options.

### INFO

- **불필요한 optimistic update** — `invalidateQueries`로 충분한데 optimistic update 구현. 복잡도 증가. → 전략 우선순위: invalidate > setQueryData > optimistic.

---

## TypeScript 통합

### CRITICAL

- **useQuery에 수동 제네릭 전달** — `useQuery<T, E>()` 형태. 나머지 타입 추론이 깨짐. → 제네릭 제거, queryFn 반환 타입에서 추론.

### WARNING

- **queryFn 반환 타입 미명시** — inline arrow function의 추론에만 의존. 복잡한 변환 시 타입 불일치. → 별도 typed 함수로 추출, `Promise<T>` 반환 타입 명시.
- **조건부 쿼리에서 skipToken 미사용** — `enabled: !!id`로 비활성화하면 data 타입에 undefined 포함. → `queryFn: id ? () => fetch(id) : skipToken`으로 type-safe disable.
- **Register 인터페이스 미활용** — 모든 useQuery/useMutation에 Error/Meta 타입 반복 전달. → `Register` 인터페이스로 global 타입 등록.

---

## SSR & Hydration

### CRITICAL

- **queryClient를 모듈 스코프에서 생성** — 서버에서 요청 간 캐시 오염. → `useState(() => new QueryClient())` 또는 요청별 생성.
- **서버 측 gcTime: 0** — hydration 전에 데이터 GC. 빈 데이터로 hydrate. → 양수 gcTime 설정.

### WARNING

- **SSR에서 staleTime: 0** — 클라이언트 mount 시 즉시 refetch. 서버 렌더 의미 없음. → SSR preset에서 `staleTime > 0`.
- **initialData vs HydrationBoundary 혼용** — initialData는 prop drilling 필요. → `HydrationBoundary` + `prefetchQuery` 패턴 우선.

---

## Lists & Pagination

### CRITICAL

- **maxPages 없는 무한 스크롤** — 메모리 무한 증가 + refetch 시 전 페이지 순차 fetch. → `maxPages` 설정.

### WARNING

- **placeholderData: keepPreviousData 미사용** — 페이지 전환 시 UI 깜빡임. → `placeholderData: keepPreviousData`로 이전 데이터 유지.
- **fetchNextPage 가드 누락** — `hasNextPage` 체크 없이 호출. 불필요한 요청. → `hasNextPage && !isFetching` 가드.
- **infinite query 필수 옵션 누락** — `initialPageParam`, `getNextPageParam` 중 하나 빠짐. 런타임 에러. → 세 옵션 모두 제공.

---

## Offline & Persistence

### WARNING

- **networkMode 미설정** — 오프라인 시나리오에서 기본 `online` 모드가 부적합. → 설계 초기에 networkMode 결정.
- **gcTime < maxAge** — persist 캐시가 gcTime에 의해 조기 삭제. → `gcTime >= maxAge` 보장.
- **수동 persist/restore** — race condition 리스크. → `PersistQueryClientProvider` 사용.

---

## Performance

### CRITICAL

- **rest destructuring 사용** — `const { data, ...rest } = useQuery(...)`. tracked props 최적화 무력화. 모든 업데이트에 리렌더. → 필요한 속성만 개별 destructure.

### WARNING

- **request waterfall** — 부모 렌더 완료 후 자식이 query 시작. → 부모로 query 호이스트 또는 prefetch.
- **code-split 자식의 자체 query** — double waterfall: 코드 다운로드 → query 시작. → bundle vs latency 비용 비교, prefetch 검토.
- **Suspense 환경에서 fetch-on-render** — `useSuspenseQuery`를 boundary 안에서 바로 사용. → boundary 밖 `usePrefetchQuery` + 안에서 `useSuspenseQuery`.

---

## Testing

### WARNING

- **테스트 간 QueryClient 공유** — 테스트 격리 실패. 캐시 오염으로 flaky test. → 테스트마다 새 QueryClient 생성.
- **테스트에서 retry 활성화** — 실패 시 재시도로 테스트 느려짐. → `retry: false` 설정.
- **Jest에서 gcTime 미설정** — 타이머 hang. → `gcTime: Infinity` 명시.
