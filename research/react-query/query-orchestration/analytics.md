# Query Orchestration — 핵심 분석

리서치 기준일: 2026-04-04

## 1. Query orchestration은 "무엇을 fetch할까"보다 "언제, 몇 개를, 어떤 조건에서 돌릴까"를 설계하는 문제다

- `queryKey + queryFn`이 데이터 정의라면, orchestration은 그 정의를 어떤 순서와 조건으로 실행할지 정하는 층이다.
- 이 주제의 핵심 축은 다음 다섯 가지다.
  - 병렬 실행
  - 선행 결과에 의존한 직렬 실행
  - 초기 실행 지연 또는 비활성화
  - 주기적 재실행
  - 오프라인/취소 상황의 실행 제어

실무 해석:
- 같은 query definition이라도 orchestration을 어떻게 두느냐에 따라 waterfall, 네트워크 비용, 로딩 UX, 취소 semantics가 달라진다.

- 출처: `.ref/react-query/framework/react/guides/parallel-queries.md`, `.ref/react-query/framework/react/guides/dependent-queries.md`, `.ref/react-query/framework/react/guides/disabling-queries.md`, `.ref/react-query/framework/react/guides/polling.md`, `.ref/react-query/framework/react/guides/network-mode.md`, `.ref/react-query/framework/react/guides/query-cancellation.md`

## 2. 병렬 query는 기본값이지만, "고정 개수"와 "동적 개수"를 다르게 다뤄야 한다

- 고정 개수라면 `useQuery`를 나란히 호출하는 것만으로 병렬 실행된다.
- 개수가 렌더마다 달라지면 hooks 규칙 때문에 `useQueries`를 써야 한다.
- `useQueries`는 query option 배열을 받고 결과 배열을 같은 순서로 돌려준다.
- 같은 key를 `useQueries` 배열 안에 중복으로 넣으면 데이터가 공유될 수 있으니 dedupe를 먼저 고려해야 한다.
- `combine`으로 결과를 하나의 파생 객체로 합칠 수도 있다.

실무 해석:
- 정적인 화면은 그냥 여러 `useQuery`가 제일 단순하다.
- 리스트 길이만큼 상세 query를 붙이는 경우처럼 cardinality가 변하면 `useQueries`가 맞다.

- 출처: `.ref/react-query/framework/react/guides/parallel-queries.md`, `.ref/react-query/framework/react/reference/useQueries.md`

## 3. Dependent query는 쉽지만, 본질적으로 waterfall이므로 "필요한 직렬성인지"를 먼저 따져야 한다

- dependent query는 보통 `enabled`로 선행 query 결과가 준비될 때까지 후행 query를 막는 방식으로 구현한다.
- 비활성인 동안 후행 query는 `status: 'pending'`, `fetchStatus: 'idle'`에 머물 수 있다.
- 선행 데이터가 준비되면 그때 `fetchStatus: 'fetching'`으로 전환된다.
- 문서는 dependent query를 request waterfall의 한 형태로 보며, 가능하면 backend API를 재구성해 병렬로 평탄화하라고 권한다.

실무 해석:
- `enabled`는 의존성 표현에는 좋지만, 느린 선행 query가 있으면 전체 TTFB와 interaction latency를 그대로 늘린다.
- 직렬성이 domain requirement인지, API shape가 불편해서 생긴 우회인지 구분해야 한다.

- 출처: `.ref/react-query/framework/react/guides/dependent-queries.md`

## 4. `enabled: false`는 강한 opt-out이고, lazy query와 permanent disable을 구분해서 써야 한다

- `enabled: false`인 query는 mount 시 자동 fetch하지 않고, background refetch도 하지 않으며, `invalidateQueries`와 `refetchQueries`도 무시한다.
- 캐시가 있으면 성공 상태로 시작하고, 캐시가 없으면 `pending + idle`로 시작한다.
- `refetch()`는 가능하지만, 이 패턴은 declarative model보다 imperative model에 가깝다.
- 문서는 permanent disable을 idiomatic하지 않다고 말하고, 보통은 조건이 충족될 때만 켜지는 lazy query가 더 적절하다고 설명한다.
- TypeScript에서는 `skipToken`을 써서 타입 안전하게 disabled query를 표현할 수 있지만, 이 경우 `refetch()`는 동작하지 않는다.

실무 해석:
- 사용자가 필터를 고르기 전까지 기다리는 정도면 `enabled: !!filter`가 맞다.
- 버튼 클릭 때만 수동 fetch하고 invalidation도 무시하길 원한다면 그제야 `enabled: false`를 검토할 만하다.

- 출처: `.ref/react-query/framework/react/guides/disabling-queries.md`, `.ref/react-query/framework/react/typescript.md`

## 5. disabled/lazy query에서 로딩 판단은 `status`보다 `isLoading`이 더 정확할 수 있다

- lazy query는 아직 안 돌았더라도 데이터가 없으면 `status: 'pending'`일 수 있다.
- 하지만 이 상태만으로는 "지금 실제로 로딩 중"인지 알 수 없다.
- 문서는 disabled/lazy query에서는 `isLoading = isPending && isFetching`를 보라고 권한다.

실무 해석:
- 검색 조건이 아직 비어 있을 뿐인데 spinner가 떠 있다면, 대부분 `pending`만 보고 렌더링한 경우다.

- 출처: `.ref/react-query/framework/react/guides/disabling-queries.md`

## 6. Polling은 freshness와 별개인 "독립 타이머"이며, observer 단위로 동작한다

- `refetchInterval`은 `staleTime`과 무관하게 자기 시계로 돈다.
- 숫자를 주면 고정 간격 polling, 함수를 주면 query 상태에 따라 interval을 바꿀 수 있다.
- `false`를 반환하면 polling을 멈춘다.
- 기본적으로 탭이 비활성화되면 polling도 멈추며, 계속 돌리고 싶으면 `refetchIntervalInBackground: true`를 켜야 한다.
- 중요한 점은 timer는 observer 단위이고, dedupe는 query 단위라는 것이다.
  - 같은 key를 구독하는 두 컴포넌트가 각각 timer를 가진다.
  - 다만 두 timer가 동시에 발사되면 in-flight fetch는 하나로 dedupe된다.

실무 해석:
- polling은 캐시 freshness 정책을 대체하지 않는다.
- 대시보드처럼 항상 최신성이 필요할 때만 background polling을 켜고, 보통은 상태 기반 interval 함수로 멈출 조건을 같이 둬야 한다.

- 출처: `.ref/react-query/framework/react/guides/polling.md`

## 7. background fetching indicator는 "초기 로딩"과 "백그라운드 동기화"를 나눠서 보여 주는 장치다

- 문서는 초기 hard-loading은 `status === 'pending'`으로 충분하다고 본다.
- 대신 이미 데이터가 있는 상태에서 다시 동기화 중인 것은 `isFetching`으로 별도 표시할 수 있다.
- 앱 전역 수준에서는 `useIsFetching()`으로 현재 fetching 중인 query 수를 볼 수 있고, key prefix filter도 걸 수 있다.

실무 해석:
- 사용자 경험 관점에서 loading spinner 하나로 모든 fetching을 표현하면, 이미 볼 수 있는 데이터를 가리는 실수를 하기 쉽다.
- orchestration이 복잡할수록 local `isFetching`과 global `useIsFetching`를 분리해 쓰는 편이 낫다.

- 출처: `.ref/react-query/framework/react/guides/background-fetching-indicators.md`, `.ref/react-query/framework/react/reference/useIsFetching.md`

## 8. `networkMode`는 offline 상황에서 query를 "실패"시킬지 "멈춰 둘지"를 결정한다

- 기본 `online` 모드에서는 네트워크가 없으면 query/mutation이 실행되지 않고 `fetchStatus: 'paused'`가 될 수 있다.
- 이미 실행 중이던 fetch가 offline을 만나면 retry가 멈추고, reconnect 후 "refetch"가 아니라 "continue"된다.
- `always`는 온라인 여부를 무시하고 항상 실행한다. AsyncStorage나 네트워크 없는 런타임에 더 적합하다.
- `offlineFirst`는 한 번은 실행해 보고, cache miss 등으로 실패하면 이후 retry를 pause하는 절충안이다.

실무 해석:
- offline UI를 설계할 때 `pending`만 보면 부족하고 `fetchStatus: 'paused'`를 같이 봐야 한다.
- service worker나 HTTP cache를 활용하는 앱은 `offlineFirst`가 의미 있지만, 일반 API fetch 앱은 대부분 기본 `online`이면 충분하다.

- 출처: `.ref/react-query/framework/react/guides/network-mode.md`

## 9. Cancellation은 "항상 abort된다"가 아니라 "signal을 소비했을 때 실제 abort된다"는 점이 핵심이다

- 모든 queryFn에는 `AbortSignal`이 들어온다.
- 하지만 기본 동작은 unmount/inactive가 되어도 Promise를 취소하지 않고, 완료되면 캐시에 데이터를 남기는 쪽이다.
- queryFn이 `signal`을 실제 transport layer에 전달하면 그때는 abort가 발생하고 query state는 이전 상태로 revert된다.
- 수동으로는 `queryClient.cancelQueries({ queryKey })`를 호출할 수 있다.
- cancel options의 `silent`, `revert`로 오류 전파와 state 복원 방식을 제어할 수 있다.
- Suspense hooks에서는 cancellation이 동작하지 않는다는 제한이 있다.

실무 해석:
- "취소 가능한 query"를 만들려면 queryFn에서 `signal`을 사용해야 한다.
- signal을 무시한 fetch는 컴포넌트가 사라져도 네트워크는 계속 가고, 성공하면 캐시에 들어온다. 이것이 기본값이다.

- 출처: `.ref/react-query/framework/react/guides/query-cancellation.md`

## 10. 실무 체크리스트

- query 개수가 고정이면 여러 `useQuery`, 동적이면 `useQueries`를 쓴다.
- dependent query는 쉽지만 waterfall 비용을 먼저 계산한다.
- 조건부 초기 실행은 `enabled` 기반 lazy query를 우선 검토하고, permanent disable은 신중히 쓴다.
- lazy/disabled query UI에서는 `pending`만 보지 말고 `isLoading` 또는 `fetchStatus`를 같이 본다.
- polling은 `staleTime`과 별개이므로 목적이 분명할 때만 켠다.
- local refresh indicator는 `isFetching`, app-wide indicator는 `useIsFetching`로 나눈다.
- offline UX를 만들 때는 `status`와 `fetchStatus`를 분리해서 설계한다.
- 실제 abort를 원하면 queryFn에서 `signal`을 transport layer에 연결한다.

## sources

- `.ref/react-query/framework/react/guides/parallel-queries.md`
- `.ref/react-query/framework/react/guides/dependent-queries.md`
- `.ref/react-query/framework/react/guides/disabling-queries.md`
- `.ref/react-query/framework/react/guides/polling.md`
- `.ref/react-query/framework/react/guides/background-fetching-indicators.md`
- `.ref/react-query/framework/react/guides/network-mode.md`
- `.ref/react-query/framework/react/guides/query-cancellation.md`
- `.ref/react-query/framework/react/reference/useQueries.md`
- `.ref/react-query/framework/react/reference/useIsFetching.md`
- `.ref/react-query/framework/react/typescript.md`
