# Query Design — 핵심 분석

리서치 기준일: 2026-04-04

## 1. Query 설계의 기본 단위는 `useQuery` 호출이 아니라 `queryKey + queryFn` 쌍이다

- 문서는 query를 "고유 key에 연결된 선언형 비동기 의존성"으로 정의한다.
- `useQuery`는 그 쌍을 구독하는 React hook일 뿐이고, 실제 캐시 공유와 refetch 판단은 `queryKey` 기준으로 일어난다.
- 따라서 같은 데이터를 여러 곳에서 읽거나 prefetch, cache read, invalidation으로 다룰 생각이면 훅 호출마다 따로 적기보다 하나의 query definition처럼 다루는 편이 맞다.

실무 해석:
- query 설계는 컴포넌트 API가 아니라 데이터 계약 설계에 가깝다.
- 어떤 데이터를 읽는지, 그 데이터를 구분하는 입력이 무엇인지, 그 입력을 fetch 함수가 어떻게 소비하는지를 한 덩어리로 봐야 한다.

- 출처: `.ref/react-query/framework/react/guides/queries.md`, `.ref/react-query/framework/react/reference/useQuery.md`

## 2. 좋은 `queryKey`는 "직렬화 가능하고, 데이터에 대해 유일하며, 변수 변화에 반응하는" key다

- key는 top-level array여야 한다.
- 상수 하나만 둔 단순 key도 가능하고, 문자열·숫자·객체를 섞은 계층형 key도 가능하다.
- 객체 내부 프로퍼티 순서는 deterministic hashing 때문에 중요하지 않지만, array item 순서는 중요하다.
- key는 `JSON.stringify` 가능한 값이어야 하고, 무엇보다 "이 key가 어떤 데이터를 대표하는지"가 명확해야 한다.

운영 원칙:
- list/index 리소스는 `['todos']`, 상세는 `['todo', id]`, 파라미터가 붙는 list는 `['todos', { status, page }]`처럼 단계가 드러나게 설계하는 편이 안전하다.
- array 순서가 의미를 바꾸므로 위치 기반 key는 팀에서 일관된 규칙이 없으면 쉽게 깨진다.

- 출처: `.ref/react-query/framework/react/guides/query-keys.md`

## 3. `queryFn`이 의존하는 변화 가능한 변수는 모두 `queryKey`에 들어가야 한다

- 문서는 query key를 query function의 dependency array처럼 보라고 설명한다.
- `queryFn` 안에서 쓰는 값이 바뀌는데 key에 반영되지 않으면, React Query는 여전히 같은 데이터라고 판단한다.
- 그러면 잘못된 캐시 재사용, refetch 누락, key 충돌이 생길 수 있다.
- ESLint의 `@tanstack/query/exhaustive-deps` 규칙도 이 계약을 강제한다.

실무 해석:
- "파라미터를 클로저로만 캡처하고 key에는 안 넣는 패턴"은 React Query에서 가장 흔한 설계 오류 중 하나다.
- fetch 입력이 둘 이상이면 key에도 둘 이상 들어가야 한다.

- 출처: `.ref/react-query/framework/react/guides/query-keys.md`, `.ref/react-query/eslint/exhaustive-deps.md`

## 4. `queryFn`의 계약은 단순하지만 엄격하다: Promise를 반환하고, 실패는 반드시 throw해야 한다

- `queryFn`은 Promise를 반환해야 한다.
- 성공 시 데이터를 resolve해야 하고, 실패 시 error를 throw하거나 rejected Promise를 반환해야 한다.
- `useQuery` reference는 query data가 `undefined`일 수 없다고 명시한다.
- `fetch`처럼 HTTP 오류를 자동 throw하지 않는 클라이언트는 `response.ok`를 직접 검사해야 한다.

운영 원칙:
- transport 계층에서 에러를 throw하지 않으면 React Query는 실패를 인식하지 못한다.
- `queryFn`은 성공/실패 규약이 분명한 작은 adapter 함수로 두는 편이 안전하다.

- 출처: `.ref/react-query/framework/react/guides/query-functions.md`, `.ref/react-query/framework/react/reference/useQuery.md`

## 5. 재사용 가능한 `queryFn`이 필요할 때는 클로저보다 `QueryFunctionContext`를 우선 검토한다

- `queryFn`은 `queryKey`, `client`, `signal`, `meta`가 들어 있는 `QueryFunctionContext`를 받는다.
- 문서는 key에서 변수를 꺼내 query function을 추출하는 패턴을 예제로 제시한다.
- 이 방식은 "key가 데이터의 정체성"이라는 모델과 잘 맞고, fetch 함수를 외부에서 재사용하기 쉽다.
- 특히 `signal`은 이후 cancellation 설계와 연결되고, `meta`는 추가 맥락을 실어 보내는 escape hatch다.

실무 해석:
- component 내부 인라인 closure는 간단할 때는 괜찮지만, 앱 전반에서 재사용할 query는 `queryKey -> queryFn` 매핑이 코드에 드러나는 편이 유지보수에 유리하다.

- 출처: `.ref/react-query/framework/react/guides/query-functions.md`

## 6. `queryOptions`는 단순 helper가 아니라 query definition을 고정하는 co-location boundary다

- 문서는 `queryKey`와 `queryFn`을 함께 두고 여러 곳에서 재사용하는 가장 좋은 방법으로 `queryOptions`를 제시한다.
- 런타임에서는 전달한 객체를 그대로 돌려주지만, 설계상 가치는 크다.
  - key와 function을 분리하다가 서로 다른 `queryFn`에 같은 key를 실수로 재사용하는 일을 줄인다.
  - `useQuery`, `useSuspenseQuery`, `useQueries`, `prefetchQuery`, `getQueryData` 등 여러 surface에서 같은 definition을 쓸 수 있다.
  - TypeScript에서는 extracted options에서도 타입 추론을 유지한다.
- component 레벨에서는 spread 후 `select` 같은 observer-specific 옵션만 얹는 구조가 권장된다.

실무 해석:
- query는 "컴포넌트 안 옵션 객체"가 아니라 "export 가능한 definition function"으로 보는 편이 장기적으로 안전하다.

- 출처: `.ref/react-query/framework/react/guides/query-options.md`, `.ref/react-query/framework/react/reference/queryOptions.md`, `.ref/react-query/framework/react/typescript.md`, `.ref/react-query/eslint/prefer-query-options.md`

## 7. `queryOptions().queryKey`를 재사용하면 cache API와 hook API가 같은 계약을 본다

- TypeScript 문서는 `queryOptions`에서 나온 `queryKey`가 연결된 `queryFn` 타입 정보를 함께 들고 있다고 설명한다.
- 그래서 `queryClient.getQueryData(options.queryKey)` 같은 호출도 더 정확한 타입을 얻는다.
- ESLint의 `prefer-query-options` 규칙은 QueryClient 메서드나 filters에서 key를 다시 손으로 쓰지 말고, 이미 정의한 options의 key를 재사용하라고 강제한다.

운영 원칙:
- `useQuery`에서는 한 key를 쓰고 `getQueryData`나 `invalidateQueries`에서는 비슷하지만 미묘하게 다른 key를 다시 쓰는 순간 drift가 시작된다.
- definition에서 key를 한 번만 만들고 끝까지 재사용하는 편이 안전하다.

- 출처: `.ref/react-query/framework/react/typescript.md`, `.ref/react-query/eslint/prefer-query-options.md`

## 8. 전역 default query function은 강력하지만, key schema를 앱 전체 fetch grammar로 만들어 버린다

- 문서는 app-wide default query function을 두고, 개별 query에서는 key만 넘기는 패턴도 가능하다고 설명한다.
- 이 방식은 REST path 기반처럼 규칙이 매우 균일한 앱에서는 boilerplate를 크게 줄일 수 있다.

이 문단은 source에 근거한 해석이다:
- default query function은 "queryKey가 곧 fetch 주소 체계"가 되는 구조를 강하게 요구한다.
- 그래서 팀 전체가 key grammar를 엄격히 공유할 수 있을 때는 편하지만, endpoint별 인증/파싱/오류 처리 차이가 크면 명시적 per-query function보다 읽기 어려워질 수 있다.
- 즉, default query function은 범용 기본값이라기보다 균일한 API 계층이 있을 때 쓰는 선택지에 가깝다.

- 출처: `.ref/react-query/framework/react/guides/default-query-function.md`, `.ref/react-query/framework/react/reference/useQuery.md`

## 9. 팀 규칙으로 보면 `exhaustive-deps`와 `prefer-query-options`가 Query Design의 핵심 guardrail이다

- `exhaustive-deps`는 queryFn이 참조하는 변수가 key에 모두 포함되도록 강제한다.
- `prefer-query-options`는 key와 function을 한곳에 묶고, cache API에서도 그 정의를 재사용하게 만든다.
- 둘 다 없으면 로컬에서는 우연히 맞아 보이지만, 확장될수록 key drift와 queryFn drift가 쌓이기 쉽다.

실무 해석:
- React Hooks에서 dependency array lint가 필요한 것처럼, React Query에서는 query key lint가 필요하다.
- 설계 원칙을 문서로만 두지 말고 lint로 밀어 넣는 편이 유지된다.

- 출처: `.ref/react-query/eslint/exhaustive-deps.md`, `.ref/react-query/eslint/prefer-query-options.md`

## 10. 실무 체크리스트

- query를 설계할 때는 먼저 "이 데이터를 구분하는 입력"을 key로 적는다.
- 그 다음 `queryFn`이 실제로 쓰는 변화 가능한 값이 key에 모두 들어갔는지 확인한다.
- fetch 계층은 실패를 반드시 throw하도록 만든다.
- 재사용 가능성이 있으면 인라인 옵션보다 `queryOptions` factory를 우선 검토한다.
- component마다 다른 것은 `select`, `enabled`, `placeholderData` 같은 observer 옵션으로 분리한다.
- default query function은 API grammar가 충분히 균일할 때만 쓴다.
- 팀에서는 `exhaustive-deps`, `prefer-query-options`를 함께 켜 두는 편이 안전하다.

## sources

- `.ref/react-query/framework/react/guides/queries.md`
- `.ref/react-query/framework/react/guides/query-keys.md`
- `.ref/react-query/framework/react/guides/query-functions.md`
- `.ref/react-query/framework/react/guides/query-options.md`
- `.ref/react-query/framework/react/guides/default-query-function.md`
- `.ref/react-query/framework/react/reference/useQuery.md`
- `.ref/react-query/framework/react/reference/queryOptions.md`
- `.ref/react-query/framework/react/typescript.md`
- `.ref/react-query/eslint/exhaustive-deps.md`
- `.ref/react-query/eslint/prefer-query-options.md`
