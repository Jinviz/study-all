# Pagination & Infinite Data — 핵심 포인트

## 1. Paginated Queries

### 1.1 기본 방식: queryKey에 page 포함

- `useQuery({ queryKey: ['projects', page], queryFn: ... })`
- page가 바뀔 때마다 **새로운 쿼리**로 취급 → `pending` ↔ `success` 상태가 반복되며 UI가 깜빡임
- 출처: .ref/react-query/framework/react/guides/paginated-queries.md

### 1.2 placeholderData로 깜빡임 해결

- `placeholderData: keepPreviousData` 또는 `(previousData) => previousData`
- 효과:
  - 키가 바뀌어도 **이전 페이지 데이터를 즉시 표시**하면서 새 데이터를 백그라운드 fetch
  - 새 데이터 도착 시 **끊김 없이 교체**
  - `isPlaceholderData` 플래그로 현재 표시 중인 데이터가 placeholder인지 판별 가능
- `keepPreviousData`는 TanStack Query에서 export하는 유틸 함수
- 출처: .ref/react-query/framework/react/guides/paginated-queries.md

### 1.3 Next Page 버튼 제어 패턴

- `isPlaceholderData`가 true이거나 `data.hasMore`가 false이면 Next 버튼 비활성화
- 새 데이터가 아직 미도착인 상태에서 사용자가 추가 페이지 이동하는 것을 방지
- 출처: .ref/react-query/framework/react/guides/paginated-queries.md

## 2. Infinite Queries

### 2.1 데이터 구조

- `data.pages: TData[]` — fetch된 모든 페이지 배열
- `data.pageParams: unknown[]` — 각 페이지를 fetch할 때 사용된 param 배열
- `initialData` / `placeholderData`를 제공하려면 반드시 `{ pages: [...], pageParams: [...] }` 구조를 맞춰야 함
- 출처: .ref/react-query/framework/react/guides/infinite-queries.md

### 2.2 필수 옵션

| 옵션 | 필수 | 설명 |
|---|---|---|
| `initialPageParam` | O | 첫 페이지 fetch에 사용할 초기 param |
| `getNextPageParam(lastPage, allPages, lastPageParam, allPageParams)` | O | 다음 페이지 param 반환. `undefined`/`null` 반환 시 더 이상 페이지 없음 |
| `getPreviousPageParam(firstPage, allPages, firstPageParam, allPageParams)` | X | 양방향 무한 스크롤 시 필요 |

- 출처: .ref/react-query/framework/react/reference/useInfiniteQuery.md

### 2.3 반환값 (useQuery 대비 추가분)

| 반환값 | 타입 | 설명 |
|---|---|---|
| `fetchNextPage` | function | 다음 페이지 fetch 트리거 |
| `fetchPreviousPage` | function | 이전 페이지 fetch 트리거 |
| `hasNextPage` | boolean | `getNextPageParam`이 non-null 반환 시 true |
| `hasPreviousPage` | boolean | `getPreviousPageParam`이 non-null 반환 시 true |
| `isFetchingNextPage` | boolean | 다음 페이지 fetch 진행 중 |
| `isFetchingPreviousPage` | boolean | 이전 페이지 fetch 진행 중 |
| `isFetchNextPageError` | boolean | 다음 페이지 fetch 실패 |
| `isFetchPreviousPageError` | boolean | 이전 페이지 fetch 실패 |
| `isRefetching` | boolean | 백그라운드 refetch 중 (initial/next/prev 제외) |

- 출처: .ref/react-query/framework/react/reference/useInfiniteQuery.md

### 2.4 Refetch 동작

- stale한 infinite query가 refetch되면 **모든 페이지를 첫 페이지부터 순차적으로** 다시 fetch
- 이유: 데이터가 변경되었을 수 있으므로 오래된 cursor를 사용하면 중복/누락 위험
- queryCache에서 결과가 제거되면 첫 페이지(initialPageParam)부터 다시 시작
- 출처: .ref/react-query/framework/react/guides/infinite-queries.md

### 2.5 동시 fetch 주의사항

- InfiniteQuery는 **단일 캐시 엔트리를 공유** → 동시에 하나의 fetch만 진행 가능
- `fetchNextPage`를 연속 호출하면 진행 중인 refetch를 덮어쓸 위험
- 안전 패턴: `hasNextPage && !isFetching && fetchNextPage()`
- `fetchNextPage({ cancelRefetch: false })`로 기존 fetch를 취소하지 않게 설정 가능 (기본: true)
- 출처: .ref/react-query/framework/react/guides/infinite-queries.md, .ref/react-query/framework/react/reference/useInfiniteQuery.md

## 3. maxPages — 제한된 Infinite Query

### 3.1 목적

- 메모리: 사용자가 수백 페이지를 로드하면 pages 배열이 비대해짐
- 네트워크: refetch 시 모든 페이지를 순차 fetch하므로, 페이지 수가 많으면 지연 발생
- `maxPages`로 캐시에 유지할 최대 페이지 수를 제한하여 해결
- 출처: .ref/react-query/framework/react/guides/infinite-queries.md

### 3.2 동작 규칙

- 새 페이지 fetch 시 반대 방향의 끝 페이지가 제거됨 (fetchNext → 첫 페이지 제거, fetchPrevious → 마지막 페이지 제거)
- `undefined` 또는 `0`이면 무제한 (기본값)
- `maxPages > 0`이면 `getNextPageParam`과 `getPreviousPageParam` 모두 정의 필수 (양방향 fetch 필요)
- 출처: .ref/react-query/framework/react/reference/useInfiniteQuery.md

## 4. Page Param 설계

### 4.1 커서 기반 (API가 cursor 반환)

- `getNextPageParam: (lastPage) => lastPage.nextCursor`
- cursor가 없으면 undefined 반환 → `hasNextPage = false`
- 출처: .ref/react-query/framework/react/guides/infinite-queries.md

### 4.2 오프셋/인덱스 기반 (API가 cursor 미반환)

- `getNextPageParam`의 세 번째 인자 `lastPageParam`을 활용
- `lastPageParam + 1`로 다음 페이지 계산
- 빈 배열 반환 시 undefined → 종료 신호
- `getPreviousPageParam`도 동일 패턴: `firstPageParam - 1`, `<= 1`이면 undefined
- 출처: .ref/react-query/framework/react/guides/infinite-queries.md

## 5. Infinite Query 캐시 수동 조작

### 5.1 구조 유지 원칙

- `setQueryData`로 수동 업데이트 시 **반드시 `{ pages, pageParams }` 구조 유지**
- pages만 변경하고 pageParams는 그대로 유지하는 것이 일반적
- 출처: .ref/react-query/framework/react/guides/infinite-queries.md

### 5.2 주요 조작 패턴

- 첫 페이지 제거: `pages.slice(1)`, `pageParams.slice(1)`
- 특정 항목 필터링: `pages.map(page => page.filter(...))`
- 첫 페이지만 유지: `pages.slice(0, 1)`, `pageParams.slice(0, 1)`
- 출처: .ref/react-query/framework/react/guides/infinite-queries.md

## 6. 페이지 역순 표시

- `select` 옵션으로 data 변환: `pages`와 `pageParams`를 동시에 reverse
- 캐시 자체는 정순 유지, 렌더링만 역순
- 출처: .ref/react-query/framework/react/guides/infinite-queries.md

## 7. 관련 Hook 변형

### 7.1 infiniteQueryOptions

- `useInfiniteQuery`와 동일한 옵션을 **타입 안전 객체**로 생성
- `queryClient.prefetchInfiniteQuery(opts)` 등에 전달 가능
- `queryOptions`의 infinite 버전
- 출처: .ref/react-query/framework/react/reference/infiniteQueryOptions.md

### 7.2 usePrefetchInfiniteQuery

- 렌더 중 prefetch를 발동시키는 훅 (반환값 없음)
- Suspense 경계 **바깥**에서 호출 → 안쪽의 `useSuspenseInfiniteQuery`가 데이터 도착 시 즉시 렌더
- 출처: .ref/react-query/framework/react/reference/usePrefetchInfiniteQuery.md

### 7.3 useSuspenseInfiniteQuery

- `useInfiniteQuery`의 Suspense 변형
- `data`가 반드시 정의됨 (undefined 불가)
- `enabled`, `placeholderData` 옵션 제거 (Suspense에서 무의미)
- `status`는 `success` 또는 `error`만 가능
- query cancellation은 동작하지 않음
- 출처: .ref/react-query/framework/react/reference/useSuspenseInfiniteQuery.md

### 7.4 InfiniteQueryObserver

- 프레임워크 무관(core) 옵저버
- React 외 환경에서 infinite query를 구독할 때 사용
- 옵션은 `useInfiniteQuery`와 동일
- 출처: .ref/react-query/reference/InfiniteQueryObserver.md

## 8. 스크롤 복원

- TanStack Query는 스크롤 복원을 직접 구현하지 않지만, 캐시 덕분에 **자연스럽게 작동**
- 원리: 이전에 fetch한 데이터가 캐시에 남아있어 페이지 복귀 시 **동기적으로 렌더** → 레이아웃 시프트 없음 → 라우터의 스크롤 복원이 정상 동작
- gcTime(기본 5분) 이내이고 GC되지 않았으면 별도 설정 없이 작동
- paginated/infinite query 모두 적용
- 출처: .ref/react-query/framework/react/guides/scroll-restoration.md
