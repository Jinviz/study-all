# React Query Research Index

`.ref/react-query` 기반 리서치 목차. React 문서, core reference, plugins, ESLint 자료를 함께 보고 실무 학습 순서대로 정리한다.

인덱스 작성일: 2026-04-04
문서 축: `.ref/react-query` (`framework/react`, `reference`, `plugins`, `eslint`)
소스 볼륨: guides 38개, React reference 20개, core reference 12개, eslint 9개, plugins 5개

## 주제 목록

| #   | 주제                                     | 예상 디렉터리         | 범위                                                                                                                                       | 상태              |
| --- | ---------------------------------------- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ----------------- |
| 1   | Server State Model & Defaults            | `server-state-model`  | overview, quick-start, important-defaults, comparison, client-state와의 경계, stale/fresh, gcTime, retry, refetch trigger                  | 완료 (2026-04-04) |
| 2   | Query Design                             | `query-design`        | queries, query-keys, query-functions, query-options, default query fn, queryKey/queryFn co-location, 옵션 팩토리 설계                      | 완료 (2026-04-04) |
| 3   | Query Orchestration                      | `query-orchestration` | parallel/dependent/disabled queries, polling, background fetching indicators, networkMode, query cancellation                              | 완료 (2026-04-04) |
| 4   | Cache Lifecycle & Invalidation           | `cache-lifecycle`     | caching, initial/placeholder data, filters, invalidate/refetch/reset/remove, QueryClient defaults와 캐시 수명                              | 완료 (2026-04-04) |
| 5   | Mutation Workflow & Cache Updates        | `mutations`           | useMutation, invalidations from mutations, updates from mutation responses, optimistic updates, mutation callback/rollback 패턴            | 완료 (2026-04-04) |
| 6   | Pagination & Infinite Data               | `lists`               | paginated queries, infinite queries, infiniteQueryOptions, load-more, max pages, page param 설계                                           | 완료 (2026-04-04) |
| 7   | Render Optimization & Waterfalls         | `performance`         | render-optimizations, structural sharing, tracked props, select, request waterfalls, prefetch/hoisting 판단                                | 완료 (2026-04-04) |
| 8   | Prefetching, SSR & Suspense              | `ssr-hydration`       | prefetching, hydration APIs, SSR, advanced SSR, Server Components, Next.js app router, streaming, suspense hooks                           | 완료 (2026-04-04) |
| 9   | TypeScript API Design                    | `typescript`          | type inference, error/meta/key registration, queryOptions typing, reusable typed factories, narrowing 전략                                 | 완료 (2026-04-04) |
| 10  | Offline, Persistence & Multi-Environment | `offline-persistence` | online/always/offlineFirst, persistQueryClient, sync/async persister, broadcastQueryClient, React Native, focus/online/environment manager | 완료 (2026-04-04) |
| 11  | Core Internals & Extensibility           | `core-internals`      | QueryClient, QueryCache, MutationCache, Observer 계열, streamedQuery, notify/timeout manager, 내부 동작 모델                               | 완료 (2026-04-04) |
| 12  | Tooling, Testing                         | `tooling-testing`     | devtools, eslint-plugin-query, 테스트 격리/재시도 설정, 도입/비교 관점                                                                     | 완료 (2026-04-04) |

## 주제 선정 메모

- `quick-start`가 `Queries`, `Mutations`, `Query Invalidation`을 핵심 3축으로 제시하므로, 인덱스도 읽기/쓰기/무효화 흐름이 먼저 잡히도록 배치한다.
- `important-defaults`, `caching`, `render-optimizations`, `request-waterfalls`가 실제 디버깅 난이도를 좌우하므로 `기본값`, `캐시`, `성능` 축을 별도 주제로 분리한다.
- `ssr`, `advanced-ssr`, `prefetching`, `suspense`는 서로 강하게 연결되어 있어 서버 렌더링과 데이터 선적재를 하나의 실전 주제로 묶는다.
- `reference/`의 core API는 훅 사용법보다 한 단계 아래 레이어이므로, 실사용 패턴을 먼저 정리한 뒤 후반부에 internal model로 읽는다.
- `plugins`, `eslint`, `devtools`, `testing`은 운영 품질과 팀 규칙에 직접 연결되므로 마지막에 가로축으로 정리한다.

## 주제 선정 기준으로 읽은 문서

- `.ref/react-query/framework/react/overview.md`
- `.ref/react-query/framework/react/quick-start.md`
- `.ref/react-query/framework/react/guides/important-defaults.md`
- `.ref/react-query/framework/react/guides/query-options.md`
- `.ref/react-query/framework/react/guides/mutations.md`
- `.ref/react-query/framework/react/guides/render-optimizations.md`
- `.ref/react-query/framework/react/guides/network-mode.md`
- `.ref/react-query/framework/react/guides/prefetching.md`
- `.ref/react-query/framework/react/guides/ssr.md`
- `.ref/react-query/framework/react/guides/advanced-ssr.md`
- `.ref/react-query/framework/react/guides/testing.md`
- `.ref/react-query/framework/react/typescript.md`
- `.ref/react-query/framework/react/devtools.md`
- `.ref/react-query/framework/react/plugins/persistQueryClient.md`
- `.ref/react-query/framework/react/comparison.md`
- `.ref/react-query/framework/react/guides/does-this-replace-client-state.md`
- `.ref/react-query/eslint/eslint-plugin-query.md`
- `.ref/react-query/reference/QueryClient.md` 외 core reference 목차

## 원본 소스

- `.ref/react-query/framework/react/guides/` — 개념/패턴 가이드 38개
- `.ref/react-query/framework/react/reference/` — React 훅, provider, options, hydration reference 20개
- `.ref/react-query/reference/` — QueryClient, cache, observer, manager 등 core API 12개
- `.ref/react-query/framework/react/plugins/` — persistence/broadcast 계열 plugin 5개
- `.ref/react-query/eslint/` — 팀 규칙화용 ESLint 문서 9개
- `.ref/react-query/community-resources.md` — 보조 읽을거리 진입점
