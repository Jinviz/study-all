# Cache Lifecycle & Invalidation — 핵심 포인트

## 1. 캐시 수명주기 모델

### 1.1 상태 전이: Fresh → Stale → Inactive → GC

- 쿼리 데이터는 fetch 완료 시점부터 **fresh** 상태
- `staleTime` 경과 후 **stale** 상태로 전이 (기본값: `0` = 즉시 stale)
- stale 쿼리는 다음 트리거에서 자동 백그라운드 refetch: mount, window focus, reconnect
- 모든 observer가 unmount되면 **inactive** 상태로 전환
- inactive 쿼리는 `gcTime` 경과 후 캐시에서 **GC(제거)** (기본값: 5분 = `300_000ms`)
- 출처: .ref/react-query/framework/react/guides/caching.md

### 1.2 staleTime 세 가지 모드

| 값 | 동작 | invalidateQueries 영향 |
|---|---|---|
| `0` (기본) | 즉시 stale, 트리거마다 refetch | 정상 작동 |
| `Infinity` | 수동 무효화 전까지 fresh | 정상 작동 (stale로 전환 가능) |
| `'static'` | 앱 실행 중 절대 refetch 안 함 | **무효화도 무시** |

- `'static'`은 `refetchOnMount`, `refetchOnWindowFocus`, `refetchOnReconnect`의 `"always"` 옵션도 차단
- 용도: 부팅 시 1회 fetch하는 feature flag, 권한, 정적 참조 테이블
- 출처: .ref/react-query/framework/react/guides/important-defaults.md

### 1.3 gcTime과 inactive 쿼리

- observer가 0개인 쿼리 = inactive
- gcTime 타이머는 **마지막 observer unmount 시점**에 시작
- gcTime 만료 전 새 observer가 mount하면 타이머 리셋, 캐시 데이터 즉시 반환 + 백그라운드 refetch
- gcTime 만료 시 캐시 엔트리 자체가 삭제됨 (다음 mount는 hard loading)
- 출처: .ref/react-query/framework/react/guides/caching.md

### 1.4 structuralSharing

- fetch 결과를 이전 데이터와 구조적으로 비교하여 실제 변경이 없으면 **동일 참조 유지**
- useMemo/useCallback 안정성에 기여, JSON-호환 값에서만 동작
- 비JSON 값이면 항상 "변경됨"으로 처리 → 커스텀 함수로 대체 가능
- 출처: .ref/react-query/framework/react/guides/important-defaults.md

## 2. Initial Data vs Placeholder Data

### 2.1 initialData

- **캐시에 저장됨** — 실제 데이터처럼 취급
- 기본적으로 "방금 fetch한 것"으로 간주 → staleTime 동안 fresh
- `initialDataUpdatedAt`: 실제 데이터 생성 시각(JS 타임스탬프)을 전달하면, staleTime과 조합하여 refetch 필요 여부를 자동 판단
- 함수 형태 가능 → 쿼리 초기화 시 1회만 실행 (비용 절감)
- 다른 쿼리 캐시에서 가져오기: `queryClient.getQueryData()`로 리스트 → 단건 추출
- 출처: .ref/react-query/framework/react/guides/initial-query-data.md

### 2.2 placeholderData

- **캐시에 저장되지 않음** — 실제 데이터 도착 전 임시 표시용
- 쿼리 상태가 `pending`이 아닌 `success`로 시작 (isPlaceholderData = true)
- 함수 형태: `(previousData, previousQuery) => ...` — 키 전환 시 이전 데이터를 유지하며 트랜지션
- 부분/미리보기 데이터에 적합 (예: 리스트 → 상세 전환 시 제목만 미리 표시)
- 출처: .ref/react-query/framework/react/guides/placeholder-query-data.md

### 2.3 선택 기준

| 기준 | initialData | placeholderData |
|---|---|---|
| 캐시 저장 | O | X |
| staleTime 영향 | O (fresh로 시작) | X |
| 부분/가짜 데이터 | 비권장 | 적합 |
| 키 전환 트랜지션 | X | O (previousData 함수) |
| 로딩 상태 | skip (데이터 있음) | skip (success + isPlaceholderData) |

## 3. Query Filters

### 3.1 QueryFilters 속성

| 속성 | 타입 | 설명 |
|---|---|---|
| `queryKey` | `QueryKey` | prefix 매칭 (포함 관계) |
| `exact` | `boolean` | true면 정확히 일치하는 키만 |
| `type` | `'active' \| 'inactive' \| 'all'` | observer 유무 기준 (기본: `all`) |
| `stale` | `boolean` | true=stale만, false=fresh만 |
| `fetchStatus` | `'fetching' \| 'paused' \| 'idle'` | 현재 fetch 상태 |
| `predicate` | `(query: Query) => boolean` | 최종 커스텀 필터 |

- 모든 속성은 AND 조합으로 동작
- 출처: .ref/react-query/framework/react/guides/filters.md

### 3.2 MutationFilters 속성

| 속성 | 타입 | 설명 |
|---|---|---|
| `mutationKey` | `MutationKey` | prefix 매칭 |
| `exact` | `boolean` | 정확 매칭 |
| `status` | `MutationStatus` | 뮤테이션 상태 필터 |
| `predicate` | `(mutation: Mutation) => boolean` | 커스텀 필터 |

- 출처: .ref/react-query/framework/react/guides/filters.md

### 3.3 유틸 함수

- `matchQuery(filters, query)` → boolean: 쿼리가 필터와 매칭되는지 판정
- `matchMutation(filters, mutation)` → boolean: 뮤테이션 매칭 판정
- 출처: .ref/react-query/framework/react/guides/filters.md

## 4. 캐시 조작 4종: Invalidate / Refetch / Reset / Remove

### 4.1 invalidateQueries

- **동작**: stale로 마킹 + 활성 쿼리 백그라운드 refetch
- stale 마킹은 `staleTime` 설정을 **오버라이드**함
- `refetchType` 옵션으로 refetch 범위 제어:
  - `'active'` (기본): 활성 쿼리만 refetch
  - `'inactive'`: 비활성만
  - `'all'`: 전부
  - `'none'`: refetch 없이 stale 마킹만
- `cancelRefetch` (기본 true): 진행 중 요청을 취소하고 새 요청 발행
- 출처: .ref/react-query/reference/QueryClient.md, .ref/react-query/framework/react/guides/query-invalidation.md

### 4.2 refetchQueries

- **동작**: 조건에 맞는 쿼리를 즉시 refetch (stale 마킹 없이)
- `stale: true` 필터로 stale 쿼리만 선택 가능
- disabled observer만 가진 쿼리는 refetch 대상에서 제외
- `staleTime: 'static'` 쿼리도 refetch 대상에서 제외
- 출처: .ref/react-query/reference/QueryClient.md

### 4.3 resetQueries

- **동작**: 쿼리를 초기 상태로 되돌림
  - `initialData`가 있으면 해당 값으로 복원
  - 활성 쿼리는 refetch
- `removeQueries`와 차이: subscriber를 유지함 (UI 업데이트 트리거)
- `invalidateQueries`와 차이: 데이터를 초기 상태로 교체함 (invalidate는 기존 데이터 유지 + stale 마킹)
- 출처: .ref/react-query/reference/QueryClient.md

### 4.4 removeQueries

- **동작**: 캐시에서 쿼리 엔트리 자체를 완전 삭제
- subscriber도 함께 제거 → 컴포넌트가 mount 중이면 새 쿼리처럼 hard loading 발생
- GC 타이머 대기 없이 즉시 삭제
- 출처: .ref/react-query/reference/QueryClient.md

### 4.5 cancelQueries

- 진행 중인 fetch 요청을 취소
- optimistic update 시 충돌 방지 용도로 주로 사용
- `silent` 옵션으로 에러 전파 없이 조용히 취소 가능
- 출처: .ref/react-query/reference/QueryClient.md

### 4.6 비교표

| 메서드 | stale 마킹 | refetch | 데이터 변경 | subscriber 유지 |
|---|---|---|---|---|
| `invalidateQueries` | O | 활성만(기본) | X (기존 유지) | O |
| `refetchQueries` | X | O | fetch 결과로 | O |
| `resetQueries` | X | 활성만 | initialData로 복원 | O |
| `removeQueries` | - | X | 삭제 | X |

## 5. QueryClient 캐시 접근 메서드

### 5.1 동기 읽기/쓰기

- `getQueryData(queryKey)` → data | undefined: 캐시된 데이터 즉시 반환
- `setQueryData(queryKey, updater)`: 동기적 캐시 업데이트, updater 함수로 이전 값 기반 변경 가능
  - updater가 undefined 반환 시 업데이트 취소
  - **불변성 필수**: oldData를 직접 변경하면 안 됨
  - 사용되지 않는 쿼리는 gcTime(5분) 후 GC됨
- `getQueriesData(filters)` → `[queryKey, data][]`: 필터 매칭 쿼리의 키+데이터 쌍 배열
- `setQueriesData(filters, updater)`: 매칭 쿼리 일괄 업데이트 (새 엔트리 생성 안 함)
- 출처: .ref/react-query/reference/QueryClient.md

### 5.2 비동기 fetch

- `fetchQuery(options)`: fetch + 캐시. 데이터가 유효하면 캐시 반환, 아니면 네트워크 fetch. 에러 시 throw
- `prefetchQuery(options)`: fetchQuery와 동일하지만 데이터를 반환하지 않고, 에러도 throw하지 않음
- `ensureQueryData(options)`: 캐시에 있으면 반환, 없으면 fetchQuery 실행. `revalidateIfStale: true`면 stale 데이터를 반환하면서 백그라운드 refetch
- 출처: .ref/react-query/reference/QueryClient.md

### 5.3 상태 조회

- `getQueryState(queryKey)` → QueryState | undefined: `dataUpdatedAt`, `error`, `status` 등 전체 상태 접근
- `isFetching(filters)` → number: 현재 fetch 중인 쿼리 수
- 출처: .ref/react-query/reference/QueryClient.md

## 6. QueryClient 기본값 설정

### 6.1 글로벌 defaultOptions

- `new QueryClient({ defaultOptions: { queries: { staleTime: ... }, mutations: { ... } } })`
- `setDefaultOptions(options)`: 런타임에 글로벌 기본값 동적 변경 (기존 값 덮어쓰기)
- 출처: .ref/react-query/reference/QueryClient.md

### 6.2 키별 setQueryDefaults / setMutationDefaults

- `setQueryDefaults(queryKey, options)`: 특정 키 패턴에 기본 옵션 설정
- 등록 순서 중요: **일반적인 키 → 구체적 키** 순서로 등록해야 구체적 키가 우선 적용
- 여러 defaults가 매칭되면 등록 순서대로 **merge**
- 출처: .ref/react-query/reference/QueryClient.md

## 7. QueryCache 내부

### 7.1 역할

- 모든 쿼리의 데이터, 메타 정보, 상태를 저장하는 저장소
- 보통 직접 사용하지 않고 QueryClient를 통해 접근
- 출처: .ref/react-query/reference/QueryCache.md

### 7.2 글로벌 콜백

- `onError(error, query)`: 쿼리 에러 시 호출 (전역 에러 로깅에 유용)
- `onSuccess(data, query)`: 쿼리 성공 시 호출
- `onSettled(data, error, query)`: 성공/에러 무관하게 호출
- 출처: .ref/react-query/reference/QueryCache.md

### 7.3 메서드

- `find(filters)` → Query | undefined: 단일 쿼리 인스턴스 조회 (state.dataUpdatedAt 등 내부 상태 접근)
- `findAll(filters)` → Query[]: 매칭 쿼리 인스턴스 배열
- `subscribe(callback)` → unsubscribe: 캐시 변경 구독 (query.setState, removeQueries 등 추적)
- `clear()`: 캐시 전체 초기화
- 출처: .ref/react-query/reference/QueryCache.md
