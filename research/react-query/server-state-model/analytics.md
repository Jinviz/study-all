# Server State Model & Defaults — 핵심 분석

리서치 기준일: 2026-04-04

## 1. TanStack Query는 "비동기 서버 상태" 전용 도구이고, 이 점을 먼저 분리해서 봐야 한다

- TanStack Query가 다루는 대상은 원격에 있고, 비동기로 읽고 쓰며, 다른 주체가 바꿀 수 있고, 애플리케이션 쪽에서 쉽게 stale 될 수 있는 데이터다.
- 그래서 문서는 이를 일반 상태 관리가 아니라 `server state` 문제로 정의한다.
- `quick-start`는 이 라이브러리의 핵심을 `Queries`, `Mutations`, `Query Invalidation` 3축으로 요약한다.
- 반대로 theme, sidebar open state 같은 동기적 UI 상태는 여전히 client state의 영역이다.

실무 해석:
- React Query를 "전역 상태 저장소"로 이해하면 설계가 꼬인다.
- 이 도구의 중심은 "서버와의 비동기 동기화"이며, local UI state를 대체하는 것이 아니다.

- 출처: `.ref/react-query/framework/react/overview.md`, `.ref/react-query/framework/react/quick-start.md`, `.ref/react-query/framework/react/guides/does-this-replace-client-state.md`

## 2. Query는 "고유 key에 연결된 선언형 비동기 의존성"이다

- query를 쓰려면 최소한 `queryKey`와 Promise를 반환하는 `queryFn`이 필요하다.
- 동일한 key는 캐시 공유, 상태 공유, refetch 대상 식별의 기준이 된다.
- query는 결과를 imperative하게 "저장"하는 API보다 "이 key의 데이터가 지금 필요하다"는 선언형 구독에 가깝다.
- 상태는 둘로 나뉜다.
  - `status`: 데이터가 있는가
  - `fetchStatus`: 지금 네트워크 작업이 도는가

실무 해석:
- `pending`은 "데이터가 아직 없음"이지 항상 "지금 fetch 중"을 뜻하지 않는다.
- stale-while-revalidate 모델 때문에 `success + fetching` 조합이 자연스럽다.

- 출처: `.ref/react-query/framework/react/guides/queries.md`

## 3. 기본값은 "공격적이지만 합리적"하며, 가장 먼저 알아야 할 값은 `staleTime: 0`이다

- 기본적으로 query 결과는 캐시에 들어가자마자 stale로 간주된다.
- stale query는 다음 시점에 background refetch될 수 있다.
  - 새 observer mount
  - window focus
  - network reconnect
- `staleTime`을 늘리면 이 자동 refetch 빈도를 줄일 수 있다.
- `Infinity`는 staleness 기반 재요청을 막지만, 수동 invalidation은 여전히 동작한다.
- `'static'`은 더 강하다. manual invalidation이나 `"always"` refetch 옵션도 막는다.

운영 원칙:
- React Query를 처음 붙였는데 "왜 자꾸 다시 불러오지?"라는 질문이 나오면, 대부분은 버그가 아니라 기본 stale 정책을 아직 모델링하지 않은 상태다.
- 실제 변경 빈도가 낮은 데이터는 `staleTime`을 먼저 설계해야 한다.

- 출처: `.ref/react-query/framework/react/guides/important-defaults.md`

## 4. 캐시는 key-value 캐시이며, 동일 key 기준으로 공유되고, inactive 후 `gcTime`이 지나면 제거된다

- 문서는 캐시 모델을 schema-normalized cache가 아니라 hierarchical key -> value cache로 설명한다.
- 동일 key의 두 query instance는 같은 캐시 엔트리를 본다.
- 첫 mount는 hard loading 후 데이터를 캐시에 넣고, 두 번째 mount는 캐시를 즉시 읽은 뒤 background refetch를 건다.
- 모든 observer가 사라지면 query는 inactive가 되고, 기본 `gcTime` 5분 후 garbage collect된다.
- 같은 key를 쓰면 queryFn이 완전히 같지 않아도 같은 query 상태를 공유하므로, key 설계가 곧 캐시 경계다.

실무 해석:
- React Query는 Apollo 같은 normalized cache를 자동으로 제공하지 않는다.
- 데이터 정합성은 entity graph 자동 병합보다 key 설계와 invalidation 전략에 더 많이 의존한다.

- 출처: `.ref/react-query/framework/react/guides/caching.md`, `.ref/react-query/framework/react/comparison.md`

## 5. retry, focus refetch, reconnect refetch는 "보이지 않는 기본 동작"이라 디버깅과 테스트에 직접 영향을 준다

- 실패한 query는 기본적으로 3번 재시도하고 exponential backoff를 적용한다.
- 다만 서버에서는 렌더 속도를 위해 retry 기본값이 0이다.
- stale query는 사용자가 탭을 떠났다가 돌아오면 background refetch된다.
- 이 동작은 global default나 per-query 옵션으로 꺼 둘 수 있다.
- 커스텀 focus 이벤트가 필요하면 `focusManager`로 교체할 수 있고, React Native에서는 `AppState` 기반으로 focus 상태를 연결한다.

실무 해석:
- 브라우저 devtools에서 요청이 한 번 더 보이는 이유가 코드 중복인지 기본 refetch인지 먼저 분리해야 한다.
- 테스트 환경에서는 retry를 끄지 않으면 실패 케이스가 느려지고 원인 파악이 어려워진다.

- 출처: `.ref/react-query/framework/react/guides/important-defaults.md`, `.ref/react-query/framework/react/guides/window-focus-refetching.md`, `.ref/react-query/framework/react/guides/query-retries.md`

## 6. 기본 성능 모델은 "불필요한 재렌더를 줄이되, 캐시는 적극적으로 재검증"하는 쪽이다

- 기본값으로 structural sharing이 켜져 있어 JSON-compatible 데이터에서 바뀌지 않은 참조를 최대한 유지한다.
- 이 때문에 같은 데이터를 재검증해도 실제 변경이 없으면 `data` 참조가 유지될 수 있다.
- 반면 캐시 freshness는 보수적으로 잡아서 stale 데이터를 자주 재검증한다.

이 문단은 source에 근거한 해석이다:
- React Query의 기본 철학은 "오래 믿지 말고 자주 다시 확인하되, 렌더 비용은 구조 공유로 줄인다"에 가깝다.
- 즉, 네트워크 freshness 정책과 렌더 안정화 정책이 서로 반대 방향이 아니라 함께 설계돼 있다.

- 출처: `.ref/react-query/framework/react/guides/important-defaults.md`, `.ref/react-query/framework/react/comparison.md`

## 7. React Query의 갱신 모델은 schema inference가 아니라 "명시적 invalidation + refetch"에 가깝다

- 비교 문서는 automatic normalized caching이 없다고 명시한다.
- mutation 이후 자동 refetch도 GraphQL schema 기반 도구처럼 완전 자동은 아니다.
- 대신 deterministic key serialization과 partial query matching을 이용해 관련 key 묶음을 invalidate/refetch하는 방향으로 설계된다.
- quick-start 역시 mutation 성공 후 `invalidateQueries({ queryKey: ['todos'] })`를 기본 예제로 둔다.

실무 해석:
- "데이터를 바꾸면 알아서 연결된 화면이 다 갱신될 것"을 기대하기보다, 어떤 key를 새로 읽게 만들지 명시하는 습관이 필요하다.
- React Query의 기본 단위는 entity가 아니라 query key다.

- 출처: `.ref/react-query/framework/react/quick-start.md`, `.ref/react-query/framework/react/comparison.md`

## 8. 실무 체크리스트

- 이 데이터가 remote/async/shared/stale 가능성이 있다면 server state로 분류한다.
- query UI는 `status`와 `fetchStatus`를 분리해 본다. 첫 로딩과 background refetch를 같은 spinner로 처리하지 않는다.
- `staleTime: 0`, `gcTime: 5m`, `retry: 3`, `refetchOnWindowFocus: true`를 기본 가정으로 디버깅을 시작한다.
- 재호출이 시끄러운 화면은 우선 `staleTime`, `refetchOnWindowFocus`, `refetchOnReconnect`를 검토한다.
- schema-normalized cache를 기대하지 말고 key 경계와 invalidation 경로를 먼저 설계한다.
- 테스트에서는 retry를 꺼서 실패 신호를 짧게 만든다.

## sources

- `.ref/react-query/framework/react/overview.md`
- `.ref/react-query/framework/react/quick-start.md`
- `.ref/react-query/framework/react/guides/queries.md`
- `.ref/react-query/framework/react/guides/important-defaults.md`
- `.ref/react-query/framework/react/guides/caching.md`
- `.ref/react-query/framework/react/guides/window-focus-refetching.md`
- `.ref/react-query/framework/react/guides/query-retries.md`
- `.ref/react-query/framework/react/guides/does-this-replace-client-state.md`
- `.ref/react-query/framework/react/comparison.md`
