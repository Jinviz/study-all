# Render Optimization & Waterfalls — 핵심 분석

리서치 기준일: 2026-04-04

## 1. React Query 성능은 "데이터를 덜 가져오는 것"보다 "같은 데이터를 덜 다시 그리게 하는 것"과 "요청을 늦게 시작하지 않는 것" 두 축으로 봐야 한다

- 문서상 React Query가 직접 다루는 성능 문제는 크게 두 갈래다.
  - cache 결과가 바뀌어도 불필요한 re-render를 줄이는 것
  - query를 component 안에 두면서 생기는 request waterfall을 줄이는 것
- 전자는 hook 결과 구독 방식과 selector 설계가 핵심이고, 후자는 query 시작 시점과 컴포넌트 구조가 핵심이다.

실무 해석:
- "React Query가 느리다"는 증상은 대개 렌더 최적화 실패거나 waterfall이다.
- 둘은 원인이 다르므로 같이 묶어 디버깅하면 안 된다.

- 출처: `.ref/react-query/framework/react/guides/render-optimizations.md`, `.ref/react-query/framework/react/guides/request-waterfalls.md`

## 2. 기본 render 최적화의 첫 축은 structural sharing이다

- 네트워크 응답은 보통 새 객체 reference를 만들지만, React Query는 바뀌지 않은 부분의 reference를 최대한 유지한다.
- 전체가 같으면 기존 reference를 유지하고, 일부만 달라졌으면 바뀐 부분만 교체한다.
- 이 최적화는 JSON-compatible data에서만 자동으로 잘 동작한다.
- 필요하면 `structuralSharing: false`로 끄거나 custom function으로 직접 계산할 수 있다.

실무 해석:
- 같은 query를 refetch해도 실제 데이터 변화가 없으면 `data` reference가 유지될 수 있다.
- 큰 응답에서 reference churn이 심하지 않은 이유가 여기에 있다.

- 출처: `.ref/react-query/framework/react/guides/render-optimizations.md`

## 3. 두 번째 축은 tracked props다: React Query는 "읽은 필드만" re-render 원인으로 본다

- query result는 Proxy 기반으로 추적된다.
- component가 실제로 읽은 필드만 subscribe 대상으로 삼아, `isFetching`, `isStale` 같은 자주 바뀌는 필드가 안 읽혔다면 re-render를 유발하지 않는다.
- `notifyOnChangeProps`를 수동 지정하면 이 동작을 직접 제어할 수 있고, `'all'`이면 smart tracking을 끈다.

핵심 함정:
- object rest destructuring은 사실상 모든 필드를 읽는 것이어서 tracked props 최적화를 깨뜨린다.
- 그래서 `@tanstack/query/no-rest-destructuring` lint가 따로 존재한다.

- 출처: `.ref/react-query/framework/react/guides/render-optimizations.md`, `.ref/react-query/eslint/no-rest-destructuring.md`

## 4. top-level result object는 불안정하고, 상대적으로 믿을 수 있는 것은 `data` 쪽 reference다

- 문서는 `useQuery`, `useInfiniteQuery`, `useMutation`이 반환하는 top-level object는 referentially stable하지 않다고 명시한다.
- 반면 `data` 속성은 structural sharing 덕분에 가능한 한 안정적으로 유지된다.

실무 해석:
- 전체 query object를 memo dependency로 보는 것보다, 실제 필요한 파생 값이나 `data`를 기준으로 판단하는 편이 낫다.
- custom hook에서 query result 전체를 그대로 퍼뜨리는 패턴은 생각보다 noise가 크다.

- 출처: `.ref/react-query/framework/react/guides/render-optimizations.md`

## 5. `select`는 "cache를 바꾸지 않고 subscription 범위를 줄이는" 가장 직접적인 도구다

- `select`는 cache에 저장된 원본 data는 그대로 두고, 현재 observer가 구독할 하위 값만 고른다.
- 예를 들어 todo list 전체 대신 `data.length`만 구독하면, 개수가 안 바뀌는 한 item 내용 변경으로 re-render되지 않을 수 있다.
- 다만 `select`는 에러를 던지는 자리가 아니다. 여기서 오류를 반환해도 query 자체는 성공 상태로 남는다.
- `select`는 `data`가 바뀌거나, `select` 함수 reference가 바뀔 때 다시 실행된다.

운영 원칙:
- selector가 비싸거나, 매 render마다 inline function이 새로 생기면 최적화 이득이 줄어든다.
- dependency가 없으면 stable function으로 빼고, 있으면 `useCallback`을 고려한다.

- 출처: `.ref/react-query/framework/react/guides/render-optimizations.md`

## 6. Request waterfall은 React Query에서 가장 큰 성능 footgun으로 취급된다

- 문서는 query를 component 안에서 시작할 수 있는 모든 데이터 라이브러리의 대표적인 성능 함정으로 request waterfall을 든다.
- 기본 CSR에서도 이미 `Markup -> JS -> Query`라는 double waterfall이 있다.
- 여기에 dependent query, nested query, code splitting이 겹치면 roundtrip 수가 빠르게 늘어난다.
- latency가 높을수록 비용이 기하급수적으로 커진다.

실무 해석:
- waterfall은 서버 시간이 아니라 "다음 요청을 너무 늦게 시작하는 구조"의 문제다.
- Network 탭에서 요청 시작 시점을 보는 습관이 중요하다.

- 출처: `.ref/react-query/framework/react/guides/request-waterfalls.md`

## 7. 대표적인 waterfall 패턴은 세 가지다: serial query, nested query, code split query

- single component serial query
  - dependent query처럼 첫 query 결과가 와야 둘째 query를 시작하는 경우
- nested component waterfall
  - 부모가 로딩 끝나기 전에는 자식을 렌더하지 않아, 자식 query가 늦게 시작되는 경우
- code split waterfall
  - 데이터를 읽는 컴포넌트 자체가 lazy-loaded라서 `데이터를 아는 순간 -> JS chunk 로드 -> query 시작` 순서가 되는 경우

실무 해석:
- 동일한 "느림"이라도 해결책은 다르다.
- dependent query는 API 재구성이 우선이고, nested query는 hoist나 prefetch가 쉽고, code split은 bundle size와 waterfall 사이 tradeoff가 있다.

- 출처: `.ref/react-query/framework/react/guides/request-waterfalls.md`

## 8. waterfall을 줄이는 첫 번째 해법은 hoisting이고, 두 번째는 prefetch다

- 자식 query가 부모 query와 독립적이라면 부모로 hoist해서 병렬로 시작하는 것이 가장 직관적이다.
- hoisting이 어렵거나 컴포넌트 결합을 늘리고 싶지 않으면 prefetch로 시작 시점만 앞당길 수 있다.
- 문서는 다음 prefetch 패턴을 제시한다.
  - event handler에서 `queryClient.prefetchQuery`
  - 부모 component에서 `useQuery` 결과를 무시하며 prefetch
  - suspense 경계 앞에서 `usePrefetchQuery`
  - query function 내부에서 연쇄 prefetch
  - effect에서 prefetch

실무 해석:
- hoisting은 가장 단순하지만 props drilling이나 결합도 증가가 생길 수 있다.
- prefetch는 구조는 유지하면서 시작 시점만 당길 수 있어 waterfall 완화용으로 좋다.

- 출처: `.ref/react-query/framework/react/guides/request-waterfalls.md`, `.ref/react-query/framework/react/guides/prefetching.md`, `.ref/react-query/framework/react/reference/usePrefetchQuery.md`

## 9. prefetch 자체도 렌더 비용을 만들 수 있으므로 "보이지 않는 observer"로 돌릴 때는 재구독을 막아야 한다

- 문서의 component-level prefetch 예제는 `useQuery`를 호출하되 결과는 무시하고, `notifyOnChangeProps: []`로 re-render를 막는다.
- suspense 환경에서는 `useQuery` prefetch가 타이밍상 늦을 수 있어, suspense boundary 앞에서 `usePrefetchQuery`를 쓰는 방식이 더 적절하다.

실무 해석:
- "미리 받아 오기만" 할 query가 prefetch 때문에 parent를 계속 흔들면 성능 이득이 줄어든다.
- prefetch용 observer와 화면용 observer의 역할을 분리해야 한다.

- 출처: `.ref/react-query/framework/react/guides/prefetching.md`, `.ref/react-query/framework/react/reference/usePrefetchQuery.md`

## 10. code splitting이 섞이면 "번들 최적화 vs waterfall 완화"의 tradeoff가 생긴다

- lazy-loaded child가 자체 query를 가지면 `부모 query -> child JS -> child query` 순서의 이중 waterfall이 생긴다.
- 이를 줄이려고 parent에서 child query를 hoist하거나 prefetch하면, 대신 parent bundle에 child data-fetching code가 들어간다.
- 문서는 이 tradeoff 자체가 좋지 않으며, Server Components가 이를 피하려는 동기 중 하나라고 설명한다.

이 문단은 source에 근거한 해석이다:
- 따라서 code splitting 환경에서는 "항상 hoist가 답"도 아니고 "항상 lazy 유지가 답"도 아니다.
- 사용 빈도, JS chunk 크기, 사용자 latency, 하위 query 중요도를 함께 봐야 한다.

- 출처: `.ref/react-query/framework/react/guides/request-waterfalls.md`

## 11. 실무 체크리스트

- render 최적화는 `data` reference 안정화와 subscription 축소로 본다.
- query result를 object rest destructuring 하지 않는다.
- selector가 비싸면 stable reference로 관리한다.
- Network 탭에서 요청 시작 시점을 보고 waterfall을 확인한다.
- 독립 query가 늦게 시작되면 먼저 hoisting 가능성을 본다.
- 구조를 유지하고 싶으면 prefetch로 시작 시점만 앞당긴다.
- suspense에서는 여러 query를 한 컴포넌트에 나열하지 말고 `useSuspenseQueries`나 prefetch를 검토한다.
- code split query는 bundle 절감과 waterfall 비용을 같이 계산한다.

## sources

- `.ref/react-query/framework/react/guides/render-optimizations.md`
- `.ref/react-query/framework/react/guides/request-waterfalls.md`
- `.ref/react-query/framework/react/guides/prefetching.md`
- `.ref/react-query/eslint/no-rest-destructuring.md`
- `.ref/react-query/framework/react/reference/usePrefetchQuery.md`
