# TypeScript API Design — 코드 예제

## 1. 기본 타입 추론 — queryFn 반환 타입 자동 추론

```tsx
const { data } = useQuery({
  //    ^? const data: number | undefined
  queryKey: ['test'],
  queryFn: () => Promise.resolve(5),
})
```

- 출처: .ref/react-query/framework/react/typescript.md

## 2. select 옵션의 타입 추론

select 함수의 반환 타입이 data 타입이 됨.

```tsx
const { data } = useQuery({
  //    ^? const data: string | undefined
  queryKey: ['test'],
  queryFn: () => Promise.resolve(5),
  select: (data) => data.toString(),
})
```

- 출처: .ref/react-query/framework/react/typescript.md

## 3. queryFn을 별도 함수로 추출 — 명시적 반환 타입

```tsx
const fetchGroups = (): Promise<Group[]> =>
  axios.get('/groups').then((response) => response.data)

const { data } = useQuery({ queryKey: ['groups'], queryFn: fetchGroups })
//      ^? const data: Group[] | undefined
```

- 출처: .ref/react-query/framework/react/typescript.md

## 4. Type Narrowing — discriminated union

isSuccess 분기 안에서 data가 undefined에서 좁혀짐.

```tsx
const { data, isSuccess } = useQuery({
  queryKey: ['test'],
  queryFn: () => Promise.resolve(5),
})

if (isSuccess) {
  data
  //  ^? const data: number
}
```

- 출처: .ref/react-query/framework/react/typescript.md

## 5. 에러 타입 좁히기 — type guard

제네릭 대신 type guard로 에러 서브타입 좁히기.

```tsx
import axios from 'axios'

const { error } = useQuery({ queryKey: ['groups'], queryFn: fetchGroups })
//      ^? const error: Error | null

if (axios.isAxiosError(error)) {
  error
  // ^? const error: AxiosError
}
```

- 출처: .ref/react-query/framework/react/typescript.md

## 6. Register — 글로벌 Error 타입

```tsx
import '@tanstack/react-query'

declare module '@tanstack/react-query' {
  interface Register {
    defaultError: AxiosError
  }
}

// 이제 모든 useQuery에서 error가 AxiosError로 추론됨
const { error } = useQuery({ queryKey: ['groups'], queryFn: fetchGroups })
//      ^? const error: AxiosError | null
```

- 출처: .ref/react-query/framework/react/typescript.md

## 7. Register — unknown으로 설정하여 명시적 narrowing 강제

```tsx
declare module '@tanstack/react-query' {
  interface Register {
    defaultError: unknown
  }
}

const { error } = useQuery({ queryKey: ['groups'], queryFn: fetchGroups })
//      ^? const error: unknown | null
// 반드시 type guard로 좁혀야 사용 가능
```

- 출처: .ref/react-query/framework/react/typescript.md

## 8. Register — 글로벌 Meta 타입

```ts
import '@tanstack/react-query'

interface MyMeta extends Record<string, unknown> {
  // 커스텀 메타 필드 정의
}

declare module '@tanstack/react-query' {
  interface Register {
    queryMeta: MyMeta
    mutationMeta: MyMeta
  }
}
```

- 출처: .ref/react-query/framework/react/typescript.md

## 9. Register — 글로벌 Query/Mutation Key 타입

```ts
import '@tanstack/react-query'

type QueryKey = ['dashboard' | 'marketing', ...ReadonlyArray<unknown>]

declare module '@tanstack/react-query' {
  interface Register {
    queryKey: QueryKey
    mutationKey: QueryKey
  }
}

// 이제 queryKey가 ['dashboard', ...] 또는 ['marketing', ...] 형태만 허용됨
```

- 출처: .ref/react-query/framework/react/typescript.md

## 10. queryOptions — 타입 안전 옵션 팩토리

```ts
import { queryOptions } from '@tanstack/react-query'

function groupOptions() {
  return queryOptions({
    queryKey: ['groups'],
    queryFn: fetchGroups,
    staleTime: 5 * 1000,
  })
}

// useQuery, prefetchQuery 등에서 동일 객체 재사용
useQuery(groupOptions())
queryClient.prefetchQuery(groupOptions())
```

- 출처: .ref/react-query/framework/react/typescript.md

## 11. queryOptions — queryKey를 통한 getQueryData 타입 추론

```ts
function groupOptions() {
  return queryOptions({
    queryKey: ['groups'],
    queryFn: fetchGroups,
    staleTime: 5 * 1000,
  })
}

// queryOptions의 queryKey를 전달하면 data 타입이 자동 추론됨
const data = queryClient.getQueryData(groupOptions().queryKey)
//     ^? const data: Group[] | undefined

// queryOptions 없이는 제네릭 필요
const data = queryClient.getQueryData<Group[]>(['groups'])
```

- 출처: .ref/react-query/framework/react/typescript.md

## 12. queryOptions — getQueriesData 한계

getQueriesData는 이종 데이터 배열 → queryOptions로 추론 불가, 제네릭 필요.

```ts
const entries = queryClient.getQueriesData<Group[]>(groupOptions().queryKey)
//     ^? const entries: Array<[QueryKey, Group[] | undefined]>
```

- 출처: .ref/react-query/framework/react/typescript.md

## 13. mutationOptions — 타입 안전 mutation 옵션 팩토리

```ts
function groupMutationOptions() {
  return mutationOptions({
    mutationKey: ['addGroup'],
    mutationFn: addGroup,
  })
}

// 재사용 + onSuccess 등 콜백 덮어쓰기
useMutation({
  ...groupMutationOptions(),
  onSuccess: () => queryClient.invalidateQueries({ queryKey: ['groups'] }),
})

// useIsMutating, queryClient.isMutating에도 전달 가능
useIsMutating(groupMutationOptions())
queryClient.isMutating(groupMutationOptions())
```

- 출처: .ref/react-query/framework/react/typescript.md

## 14. skipToken — 타입 안전한 쿼리 비활성화

```tsx
import { skipToken, useQuery } from '@tanstack/react-query'

function Todos() {
  const [filter, setFilter] = React.useState<string | undefined>()

  const { data } = useQuery({
    queryKey: ['todos', filter],
    // filter가 truthy일 때만 queryFn 실행 — TypeScript가 filter를 string으로 좁혀줌
    queryFn: filter ? () => fetchTodos(filter) : skipToken,
  })

  return (
    <div>
      <FiltersForm onApply={setFilter} />
      {data && <TodosTable data={data} />}
    </div>
  )
}
```

- 출처: .ref/react-query/framework/react/guides/disabling-queries.md

## 15. enabled: false — lazy query (skipToken 대안)

refetch가 필요한 경우 enabled: false 사용.

```tsx
function Todos() {
  const [filter, setFilter] = React.useState('')

  const { data } = useQuery({
    queryKey: ['todos', filter],
    queryFn: () => fetchTodos(filter),
    enabled: !!filter, // filter가 비어있으면 비활성화
  })

  return (
    <div>
      <FiltersForm onApply={setFilter} />
      {data && <TodosTable data={data} />}
    </div>
  )
}
```

- 출처: .ref/react-query/framework/react/guides/disabling-queries.md

## 16. enabled: false — 수동 refetch

```tsx
function Todos() {
  const { data, refetch, isFetching } = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodoList,
    enabled: false,
  })

  return (
    <div>
      <button onClick={() => refetch()}>Fetch Todos</button>
      {/* data 렌더 */}
      {isFetching ? 'Fetching...' : null}
    </div>
  )
}
```

- 출처: .ref/react-query/framework/react/guides/disabling-queries.md

## 17. 제네릭 직접 전달 (비권장)

추론이 깨지므로 가능하면 피해야 함.

```tsx
// ❌ 나머지 제네릭의 추론이 모두 중단됨
const { error } = useQuery<Group[], string>(['groups'], fetchGroups)
//      ^? const error: string | null

// ✅ 대신 type guard 사용
const { error } = useQuery({ queryKey: ['groups'], queryFn: fetchGroups })
if (axios.isAxiosError(error)) { /* AxiosError로 좁혀짐 */ }
```

- 출처: .ref/react-query/framework/react/typescript.md
