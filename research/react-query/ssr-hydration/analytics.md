# Prefetching, SSR & Suspense — 핵심 포인트

## 1. Prefetching 기본

### 1.1 prefetchQuery / prefetchInfiniteQuery

- `queryClient.prefetchQuery(options)` — 캐시를 미리 채워 이후 useQuery가 즉시 데이터를 반환하도록 함
- 기본 `staleTime`을 사용하여 캐시 데이터가 fresh이면 재fetch하지 않음
- `Promise<void>` 반환 — 데이터를 반환하지 않음. 데이터가 필요하면 `fetchQuery` 사용
- 에러를 throw하지 않음 — useQuery에서 graceful retry가 일어나므로
- prefetch한 쿼리가 useQuery로 사용되지 않으면 `gcTime` 후 GC
- 출처: .ref/react-query/framework/react/guides/prefetching.md

### 1.2 Infinite Query prefetch

- 기본적으로 첫 페이지만 prefetch
- `pages` 옵션으로 여러 페이지 prefetch 가능 (이때 `getNextPageParam`도 필수)
- 출처: .ref/react-query/framework/react/guides/prefetching.md

## 2. Prefetch 패턴 4가지

### 2.1 이벤트 핸들러에서

- `onMouseEnter` / `onFocus`에서 `queryClient.prefetchQuery()` 호출
- staleTime 설정 권장 — hover마다 불필요한 refetch 방지
- 출처: .ref/react-query/framework/react/guides/prefetching.md

### 2.2 컴포넌트에서 (워터폴 해소)

- 부모 컴포넌트에서 자식이 필요한 쿼리를 미리 시작하여 request waterfall 제거
- 방법들:
  - `useQuery`로 결과를 무시 (`notifyOnChangeProps: []`로 리렌더 방지)
  - `usePrefetchQuery` 훅 — Suspense 경계 앞에서 사용
  - queryFn 내부에서 `queryClient.prefetchQuery()` 호출
  - useEffect 내 prefetch (단, useSuspenseQuery와 같은 컴포넌트면 suspend 후에야 실행)
- 출처: .ref/react-query/framework/react/guides/prefetching.md

### 2.3 라우터 통합

- 라우트 정의에서 데이터 의존성을 선언하여 라우트 전환 시 자동 prefetch
- 블로킹 vs 논블로킹 선택 가능:
  - `await prefetchQuery(...)` — 데이터 도착까지 라우트 렌더 차단
  - `prefetchQuery(...)` (await 없이) — 즉시 렌더, 백그라운드 fetch
  - 혼합 가능: 핵심 데이터만 await, 부가 데이터는 논블로킹
- 출처: .ref/react-query/framework/react/guides/prefetching.md

### 2.4 서버 렌더링 중 (loader/getServerSideProps)

- SSR 가이드에서 상세 다룸
- 출처: .ref/react-query/framework/react/guides/prefetching.md

## 3. 조건부 Prefetch & 코드 스플리팅

- `React.lazy`로 지연 로드하는 컴포넌트의 데이터를 부모에서 미리 fetch
- queryFn 내부에서 결과를 검사하여 조건부 prefetch 가능
- 트레이드오프: prefetch 코드가 부모 번들에 포함됨. 해당 컴포넌트가 자주 렌더되면 이득, 드물면 손해
- 효과: `getFeed() → JS for <Component> + getGraphDataById()` 병렬화
- 출처: .ref/react-query/framework/react/guides/prefetching.md

## 4. SSR 기본 개념

### 4.1 SSR이 해결하는 문제

- 클라이언트 렌더링: Markup → JS → Query (3 라운드트립)
- 서버 렌더링: Markup(with content AND data) → JS (2 라운드트립, 콘텐츠 즉시 표시)
- 출처: .ref/react-query/framework/react/guides/ssr.md

### 4.2 SSR 3단계

1. **서버에서 prefetch** — 렌더 전에 데이터를 fetch
2. **dehydrate** — queryClient를 직렬화 가능한 형태로 변환하여 마크업에 임베드
3. **클라이언트에서 hydrate** — 직렬화된 데이터를 React Query 캐시에 복원
- 출처: .ref/react-query/framework/react/guides/ssr.md

### 4.3 queryClient 생성 규칙 (SSR)

- **앱 내부**에서 생성 (파일 루트 레벨에서 생성 금지)
- `React.useState(() => new QueryClient(...))`로 생성하여 요청 간 데이터 격리
- 파일 루트에서 생성하면 **모든 사용자/요청이 캐시를 공유** → 보안/성능 문제
- SSR 시 `staleTime`을 0보다 크게 설정 권장 — 클라이언트에서 즉시 refetch 방지
- 출처: .ref/react-query/framework/react/guides/ssr.md

## 5. initialData 방식 vs Hydration API 방식

### 5.1 initialData 방식 (간편)

- `getServerSideProps`/`loader`에서 데이터를 fetch → props로 전달 → `initialData`로 설정
- 장점: 설정 최소
- 단점:
  - 깊은 컴포넌트까지 prop drilling 필요
  - 여러 곳에서 같은 쿼리를 사용하면 모든 곳에 initialData 전달 필요 (누락 시 깨짐)
  - `dataUpdatedAt`이 페이지 로드 시점 기준 — 실제 fetch 시점이 아님
  - 캐시에 이미 데이터가 있으면 **새 initialData가 더 신선해도 무시됨**
- 출처: .ref/react-query/framework/react/guides/ssr.md

### 5.2 Hydration API 방식 (권장)

- loader에서 별도 `queryClient` 생성 → `prefetchQuery` → `dehydrate(queryClient)` 반환
- 클라이언트: `<HydrationBoundary state={dehydratedState}>` 로 감싸기
- 장점:
  - 컴포넌트 트리 어디서든 useQuery로 즉시 데이터 접근 (prop drilling 불필요)
  - `dataUpdatedAt`이 실제 서버 fetch 시점 기준
  - 캐시에 이미 있어도 더 새로운 데이터로 갱신
- 실제로 3개의 queryClient가 관여: loader용, 서버 렌더용, 클라이언트 렌더용
- 출처: .ref/react-query/framework/react/guides/ssr.md

## 6. dehydrate / hydrate / HydrationBoundary API

### 6.1 dehydrate

- `dehydrate(queryClient, options?)` → `DehydratedState`
- 기본: 성공한 쿼리만 포함 (`defaultShouldDehydrateQuery`)
- `shouldDehydrateQuery`: 쿼리별 포함 여부 제어
- `shouldDehydrateMutation`: 기본적으로 paused mutation만 포함
- `serializeData`: 커스텀 직렬화 함수
- `shouldRedactErrors`: 에러 숨기기 (기본: 모든 에러 숨김)
- 출처: .ref/react-query/framework/react/reference/hydration.md

### 6.2 hydrate

- `hydrate(queryClient, dehydratedState, options?)` — 직접 사용하는 저수준 API
- 이미 캐시에 있는 쿼리는 **더 새로운 데이터일 때만** 덮어쓰기
- `deserializeData`: 커스텀 역직렬화 함수
- 출처: .ref/react-query/framework/react/reference/hydration.md

### 6.3 HydrationBoundary

- `<HydrationBoundary state={dehydratedState}>` — 선언적 hydrate
- 가장 가까운 `useQueryClient()`의 queryClient에 데이터 주입
- **쿼리만** dehydrate 가능 (mutation은 불가)
- update timestamp 기반으로 병합 — 더 최신 데이터만 적용
- 출처: .ref/react-query/framework/react/reference/hydration.md

## 7. SSR 에러 처리

### 7.1 기본 전략: Graceful Degradation

- `prefetchQuery`는 에러를 throw하지 않음
- `dehydrate`는 성공한 쿼리만 포함
- 실패한 쿼리는 클라이언트에서 재시도 → 로딩 상태로 서버 렌더
- 출처: .ref/react-query/framework/react/guides/ssr.md

### 7.2 중요 콘텐츠 에러 처리

- `fetchQuery`를 사용하면 에러 시 throw → try/catch로 404/500 응답 가능
- `shouldDehydrateQuery: () => true`로 실패한 쿼리도 dehydrate 가능
- 출처: .ref/react-query/framework/react/guides/ssr.md

## 8. SSR 직렬화 주의사항

- 프레임워크 기본 직렬화는 JSON 안전 값만 지원 (undefined, Error, Date, Map, Set, BigInt 등 불가)
- queryFn 반환값에도 동일 제약 적용
- superjson, Serialize JavaScript, devalue 등 라이브러리로 해결 가능
- 커스텀 SSR에서 `JSON.stringify`를 직접 사용하면 **XSS 취약점** — `<script>` 이스케이프 필수
- 출처: .ref/react-query/framework/react/guides/ssr.md

## 9. SSR 메모리 관리

- 서버에서 요청마다 queryClient를 생성하면 gcTime 동안 메모리 점유
- 서버의 gcTime 기본값은 `Infinity` — 요청 완료 시 자동 정리
- gcTime을 명시적으로 설정하면 수동으로 `queryClient.clear()` 호출 필요
- `gcTime: 0` 금지 — hydration 전에 데이터가 GC되어 hydration 에러 발생. 최소 `2 * 1000` 권장
- 출처: .ref/react-query/framework/react/guides/ssr.md

## 10. Server Components & Next.js App Router

### 10.1 Server Component = 또 다른 형태의 loader

- Server Component는 서버에서만 실행 — 초기 로드 + **페이지 전환 모두**
- React Query 관점에서 "데이터를 prefetch하는 장소"로 취급
- Server Component에서 fetchQuery 결과를 렌더하면서 Client Component에서도 같은 데이터를 useQuery하면 revalidation 시 **불일치** 발생 위험
- 원칙: Server Component는 prefetch 전용, 데이터 렌더는 Client Component에서
- 출처: .ref/react-query/framework/react/guides/advanced-ssr.md

### 10.2 queryClient 생성 (App Router)

- 서버: 항상 새로 생성 (`isServer` 체크)
- 브라우저: 싱글톤 유지 (Suspense 중 재생성 방지)
- `useState` 대신 `getQueryClient()` 함수 사용 — Suspense boundary 아래에 있지 않으면 React가 client를 버릴 수 있음
- 출처: .ref/react-query/framework/react/guides/advanced-ssr.md

### 10.3 중첩 Server Component에서 prefetch

- 여러 SC에서 각각 별도 `queryClient`를 생성하여 prefetch 후 `<HydrationBoundary>`로 감싸기 가능
- 단, await 순서에 따라 서버 측 워터폴 발생 가능
- Next.js의 parallel routes를 사용하면 자동 병렬화
- 출처: .ref/react-query/framework/react/guides/advanced-ssr.md

### 10.4 단일 queryClient 대안 (react.cache)

- `cache(() => new QueryClient())`로 요청 스코프 싱글톤 생성
- 장점: 유틸 함수 등 어디서든 접근 가능
- 단점: `dehydrate()` 호출 시마다 전체 캐시를 직렬화 → 불필요한 중복
- 출처: .ref/react-query/framework/react/guides/advanced-ssr.md

## 11. Streaming

### 11.1 기본 스트리밍 (Suspense boundary 기반)

- Next.js app router는 `<Suspense>` 경계 단위로 준비된 콘텐츠를 즉시 스트리밍
- `await prefetchQuery()` 패턴과 호환 — await가 resolve되면 해당 Suspense 영역 스트리밍
- 출처: .ref/react-query/framework/react/guides/advanced-ssr.md

### 11.2 Pending Query 스트리밍 (v5.40.0+)

- `shouldDehydrateQuery`를 확장하여 `pending` 상태 쿼리도 dehydrate 가능
- prefetch를 **await하지 않고** dehydrate → 클라이언트로 Promise가 전달됨
- 클라이언트에서 `useSuspenseQuery`로 해당 Promise를 "use"
- 용도: Suspense 경계를 차단하지 않으면서 백그라운드 prefetch 시작 (예: infinite query 2페이지 선 prefetch)
- 출처: .ref/react-query/framework/react/guides/advanced-ssr.md

### 11.3 ReactQueryStreamedHydration (실험적)

- `@tanstack/react-query-next-experimental` 패키지
- Client Component에서 `useSuspenseQuery`만 호출하면 prefetch 없이도 SSR 스트리밍 작동
- 장점: prefetch 코드 제거 → DX/코드 복잡도 감소
- 단점: 초기 로드에서는 워터폴 해소되지만, **페이지 전환 시 깊은 워터폴 재발생**
  - `getServerSideProps`보다도 나쁨 (data + code fetch 병렬화 불가)
- 워터폴이 깊지 않은 앱이나 DX 우선 시 적합
- 출처: .ref/react-query/framework/react/guides/advanced-ssr.md, .ref/react-query/framework/react/guides/suspense.md

### 11.4 Persist Adapter와 스트리밍

- pending query가 dehydrate되면 storage에 Promise가 저장될 위험
- `dehydrateOptions: { shouldDehydrateQuery: defaultShouldDehydrateQuery }`로 성공 쿼리만 persist
- 출처: .ref/react-query/framework/react/guides/advanced-ssr.md

## 12. Suspense Hooks

### 12.1 useSuspenseQuery

- `useQuery`와 동일하지만 `enabled`, `placeholderData`, `throwOnError` 옵션 제거
- `data`가 반드시 defined (TypeScript에서 undefined 체크 불필요)
- `status`는 `success` | `error`만 가능
- 조건부 활성화 불가 → 의존적 쿼리는 동일 컴포넌트 내에서 **직렬 fetch**
- query cancellation 미지원
- 출처: .ref/react-query/framework/react/reference/useSuspenseQuery.md

### 12.2 useSuspenseQueries

- 여러 쿼리를 병렬로 suspend
- 주의: **모든 쿼리가 완료된 후** 컴포넌트 re-mount → 먼저 완료된 쿼리가 stale 상태로 재fetch될 수 있음 → staleTime 충분히 설정
- 출처: .ref/react-query/framework/react/reference/useSuspenseQueries.md

### 12.3 usePrefetchQuery / usePrefetchInfiniteQuery

- 렌더 중 prefetch 전용 훅 (반환값 없음)
- Suspense 경계 **바깥**에서 호출 → 안쪽의 useSuspenseQuery가 데이터 즉시 사용
- Suspense 환경에서 `useQuery`로 prefetch하면 suspend 후에 실행될 수 있어 부적합
- 출처: .ref/react-query/framework/react/reference/usePrefetchQuery.md

### 12.4 throwOnError 기본 동작

- 캐시에 이전 성공 데이터가 있으면 에러를 ErrorBoundary로 throw하지 않음
- 기본값: `(error, query) => typeof query.state.data === 'undefined'`
- 모든 에러를 ErrorBoundary로 보내려면 수동 throw 필요: `if (error && !isFetching) throw error`
- 출처: .ref/react-query/framework/react/guides/suspense.md

### 12.5 ErrorBoundary 리셋

- `QueryErrorResetBoundary` 컴포넌트 또는 `useQueryErrorResetBoundary` 훅 사용
- `react-error-boundary`의 `onReset`과 연동하여 "다시 시도" 패턴 구현
- 출처: .ref/react-query/framework/react/guides/suspense.md

### 12.6 useQuery().promise + React.use() (실험적)

- `experimental_prefetchInRender: true` 설정 필요
- `useQuery`에서 `promise` 필드를 꺼내어 `React.use(query.promise)`로 suspend
- 출처: .ref/react-query/framework/react/guides/suspense.md

## 13. SSR과 워터폴 관계

### 13.1 초기 로드

- SSR: 서버에서 모든 데이터를 prefetch → 마크업에 포함 → 클라이언트는 JS만 로드
- 워터폴: Markup → JS (2단계로 축소)
- 출처: .ref/react-query/framework/react/guides/ssr.md

### 13.2 SPA 전환

- SSR 혜택은 **초기 로드에만** 적용
- 링크 클릭으로 페이지 전환 시 클라이언트 워터폴 재발생
- 프레임워크의 라우트 기반 prefetch (Next.js, Remix)가 코드+데이터를 병렬 fetch하여 완화
- Server Components는 전환 시에도 서버에서 실행 → 워터폴 추가 해소 가능
- 출처: .ref/react-query/framework/react/guides/ssr.md

### 13.3 의존적 쿼리 prefetch

- loader에서 `fetchQuery`로 첫 쿼리 결과를 받고, 그 결과 기반으로 두 번째 `prefetchQuery` 호출
- 서버 측 워터폴은 남지만, 지연이 낮은 서버 환경에서는 수용 가능
- 출처: .ref/react-query/framework/react/guides/ssr.md

## 14. Fetch-on-render vs Render-as-you-fetch

- **Fetch-on-render**: 컴포넌트 mount 시 fetch → suspend (useSuspenseQuery 기본 동작)
- **Render-as-you-fetch**: 라우트/이벤트 시점에 prefetch 시작 → 컴포넌트 mount 전에 이미 fetch 진행 중
- Render-as-you-fetch가 성능 우위 — 라우터 통합 또는 이벤트 기반 prefetch로 달성
- 출처: .ref/react-query/framework/react/guides/suspense.md
