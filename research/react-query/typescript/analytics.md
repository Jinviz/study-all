# TypeScript API Design — 핵심 포인트

## 1. TypeScript 지원 정책

- React Query는 TypeScript로 작성됨
- 지원 범위: DefinitelyTyped 기준 최근 2년 이내 TS 버전 (현재 5.4+)
- **타입 변경은 non-breaking** — 보통 patch 릴리스로 출시
- 권장: 패키지 버전을 특정 patch에 고정하고, 타입 변경 가능성을 인지하며 업그레이드
- 출처: .ref/react-query/framework/react/typescript.md

## 2. Type Inference (타입 추론)

### 2.1 기본 추론 흐름

- `queryFn`의 반환 타입이 `data`의 타입으로 자동 추론
- 제네릭을 명시적으로 전달할 필요가 거의 없음
- `select` 옵션 사용 시 select 함수의 반환 타입이 `data` 타입이 됨
- 출처: .ref/react-query/framework/react/typescript.md

### 2.2 queryFn 타입 정의 권장

- 대부분의 data fetching 라이브러리(axios 등)는 기본적으로 `any` 반환
- queryFn을 **명시적 반환 타입을 가진 별도 함수**로 추출해야 정확한 추론 가능
- 예: `const fetchGroups = (): Promise<Group[]> => axios.get('/groups').then(r => r.data)`
- 출처: .ref/react-query/framework/react/typescript.md

### 2.3 추론이 깨지는 경우

- `useQuery<Group[], string>(...)` 처럼 제네릭을 직접 전달하면 **나머지 모든 제네릭의 추론이 중단**됨
- 가능하면 제네릭 전달 대신 queryFn의 반환 타입과 type narrowing으로 해결
- 출처: .ref/react-query/framework/react/typescript.md

## 3. Type Narrowing (타입 좁히기)

### 3.1 Discriminated Union

- useQuery 결과는 `status` 필드와 파생 boolean 플래그(`isSuccess`, `isError`, `isPending`)로 구별되는 **discriminated union 타입**
- `if (isSuccess)` 분기 안에서 `data`는 `TData`로 좁혀짐 (undefined 제거)
- 출처: .ref/react-query/framework/react/typescript.md

### 3.2 에러 타입 좁히기

- `error`의 기본 타입은 `Error`
- AxiosError 등 서브클래스 사용 시 `axios.isAxiosError(error)` 같은 type guard로 좁히기
- 제네릭으로 에러 타입을 지정하면 다른 추론이 깨지므로 비권장
- 출처: .ref/react-query/framework/react/typescript.md

## 4. Register 인터페이스 (글로벌 타입 등록)

### 4.1 Global Error 타입

- `declare module '@tanstack/react-query' { interface Register { defaultError: AxiosError } }`
- 모든 useQuery/useMutation에서 error 타입이 자동으로 지정됨
- 추론은 유지되면서 호출 사이트마다 제네릭 전달 불필요
- `unknown`으로 설정하면 호출 사이트에서 명시적 narrowing 강제 가능
- 출처: .ref/react-query/framework/react/typescript.md

### 4.2 Global Meta 타입

- `interface Register { queryMeta: MyMeta; mutationMeta: MyMeta }`
- 등록 타입은 `Record<string, unknown>`을 extend해야 함 (meta는 항상 객체)
- query와 mutation의 meta를 별도로 지정 가능
- 출처: .ref/react-query/framework/react/typescript.md

### 4.3 Global Query/Mutation Key 타입

- `interface Register { queryKey: ['dashboard' | 'marketing', ...ReadonlyArray<unknown>] }`
- 등록 타입은 `Array`를 extend해야 함
- 앱의 도메인 계층 구조를 key 타입에 반영하여 라이브러리 전체에서 일관된 타입 안전성 확보
- 출처: .ref/react-query/framework/react/typescript.md

## 5. queryOptions 헬퍼

### 5.1 목적

- 인라인 옵션은 자동 추론되지만, **별도 함수로 추출**하면 추론이 끊김
- `queryOptions()`로 감싸면 추출해도 타입 추론 유지
- 출처: .ref/react-query/framework/react/typescript.md

### 5.2 queryKey ↔ queryFn 타입 연결

- `queryOptions()`가 반환하는 `queryKey`는 연결된 `queryFn`의 반환 타입 정보를 가짐
- `queryClient.getQueryData(groupOptions().queryKey)` → `Group[] | undefined`로 추론
- `queryOptions` 없이는 `unknown`이 되어 `getQueryData<Group[]>(['groups'])` 처럼 제네릭 필요
- 출처: .ref/react-query/framework/react/typescript.md

### 5.3 한계

- `getQueriesData`는 이종 데이터 배열을 반환하므로 queryOptions를 통한 추론이 작동하지 않음 → 제네릭 명시 필요
- 출처: .ref/react-query/framework/react/typescript.md

### 5.4 사용 가능 위치

- `useQuery(opts)`, `useSuspenseQuery(opts)`, `queryClient.prefetchQuery(opts)`, `queryClient.fetchQuery(opts)`, `queryClient.ensureQueryData(opts)` 등에 전달 가능
- 일부 옵션(enabled, select 등)은 특정 함수에서 무시되지만 TypeScript는 excess property로 허용
- `experimental_prefetchInRender` 옵션으로 `useQuery().promise` 기능 활성화 가능
- 출처: .ref/react-query/framework/react/reference/queryOptions.md

## 6. mutationOptions 헬퍼

- `queryOptions`와 동일한 패턴 — mutation 옵션을 타입 안전하게 추출
- `useMutation`, `useIsMutating`, `queryClient.isMutating` 등에 전달 가능
- `onSuccess` 등 콜백은 spread 후 덮어쓰기 가능: `{ ...groupMutationOptions(), onSuccess: ... }`
- 출처: .ref/react-query/framework/react/typescript.md, .ref/react-query/framework/react/reference/mutationOptions.md

## 7. infiniteQueryOptions 헬퍼

- `queryOptions`의 infinite 버전
- `useInfiniteQuery`, `queryClient.prefetchInfiniteQuery` 등에 전달 가능
- 출처: .ref/react-query/framework/react/reference/infiniteQueryOptions.md

## 8. skipToken — 타입 안전한 쿼리 비활성화

### 8.1 enabled: false의 문제

- `enabled: false`는 타입 시스템에서 queryFn이 여전히 필수 — 타입 불안전할 수 있음
- `enabled: !!filter`와 조건부 queryFn의 타입이 일치하지 않는 상황 발생 가능
- 출처: .ref/react-query/framework/react/guides/disabling-queries.md

### 8.2 skipToken 사용법

- `queryFn: filter ? () => fetchTodos(filter) : skipToken`
- filter가 falsy이면 queryFn 자체가 skipToken → 쿼리 비활성화
- TypeScript가 filter의 존재를 queryFn 내부에서 좁혀주므로 타입 안전
- 출처: .ref/react-query/framework/react/guides/disabling-queries.md

### 8.3 skipToken vs enabled: false

| 기준 | skipToken | enabled: false |
|---|---|---|
| 타입 안전성 | O (조건부 narrowing) | 약함 |
| refetch() 동작 | X (Missing queryFn 에러) | O |
| 그 외 동작 | 동일 | 동일 |

- refetch가 필요하면 `enabled: false` 사용, 타입 안전성이 중요하면 `skipToken` 사용
- 출처: .ref/react-query/framework/react/guides/disabling-queries.md

## 9. Reusable Typed Factory 패턴

### 9.1 패턴

- 도메인별로 `queryOptions` 반환 함수를 만들어 쿼리 정의를 한 곳에서 관리
- 예: `const groupOptions = () => queryOptions({ queryKey: ['groups'], queryFn: fetchGroups, staleTime: 5000 })`
- useQuery, prefetchQuery, getQueryData 등에서 동일한 옵션 객체 재사용
- 출처: .ref/react-query/framework/react/typescript.md

### 9.2 장점

- queryKey와 queryFn의 co-location (한 곳에서 관리)
- 타입 추론 체인 유지 (queryKey → queryFn → data → getQueryData)
- staleTime 등 기본값도 함께 공유
- 출처: .ref/react-query/framework/react/typescript.md

## 10. useQuery 주요 타입 시그니처

### 10.1 옵션 타입

| 옵션 | 타입 | 비고 |
|---|---|---|
| `queryKey` | `unknown[]` | 필수 |
| `queryFn` | `(context: QueryFunctionContext) => Promise<TData>` | 반환값이 `undefined` 불가 |
| `enabled` | `boolean \| (query: Query) => boolean` | 콜백 형태도 가능 |
| `staleTime` | `number \| 'static' \| ((query: Query) => number \| 'static')` | 함수 형태도 가능 |
| `select` | `(data: TData) => unknown` | data 변환, 참조 안정성 위해 useCallback 권장 |
| `throwOnError` | `undefined \| boolean \| (error: TError, query: Query) => boolean` | |
| `meta` | `Record<string, unknown>` | QueryFunctionContext에서도 접근 가능 |

- 출처: .ref/react-query/framework/react/reference/useQuery.md

### 10.2 반환값 타입

- `status: 'pending' | 'error' | 'success'` — discriminated union의 판별자
- `data: TData | undefined` — pending/error 상태에서는 undefined 가능
- `error: TError | null` — 기본 `Error`, Register로 변경 가능
- `fetchStatus: 'fetching' | 'paused' | 'idle'` — status와 독립적인 2차원 상태
- `promise: Promise<TData>` — experimental_prefetchInRender 필요
- 출처: .ref/react-query/framework/react/reference/useQuery.md
