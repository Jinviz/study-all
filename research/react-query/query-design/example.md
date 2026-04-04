# Query Design — 예제 모음

리서치 기준일: 2026-04-04

## 1. list/detail/filter 구조가 드러나는 `queryKey`를 쓴다

```tsx
useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
})

useQuery({
  queryKey: ['todo', todoId],
  queryFn: () => fetchTodo(todoId),
})

useQuery({
  queryKey: ['todos', { status, page }],
  queryFn: () => fetchTodos({ status, page }),
})
```

- list, detail, filtered list가 key 레벨에서 구분된다.
- 객체 내부 필드 순서는 중요하지 않지만, array item 순서는 중요하다.

- 출처: `.ref/react-query/framework/react/guides/query-keys.md`

## 2. `queryFn`이 쓰는 변수는 모두 key에 넣는다

```tsx
function TodoDetail({ todoId, preview }: Props) {
  return useQuery({
    queryKey: ['todo', todoId, { preview }],
    queryFn: () => fetchTodo({ id: todoId, preview }),
  })
}
```

- `todoId`, `preview`가 fetch 결과를 바꾸므로 key에도 둘 다 들어간다.
- 둘 중 하나라도 key에서 빠지면 잘못된 캐시 재사용 가능성이 생긴다.

- 출처: `.ref/react-query/framework/react/guides/query-keys.md`, `.ref/react-query/eslint/exhaustive-deps.md`

## 3. `fetch`를 쓰면 실패를 직접 throw해야 한다

```tsx
async function fetchTodoById(id: string) {
  const response = await fetch(`/api/todos/${id}`)

  if (!response.ok) {
    throw new Error(`Failed to fetch todo ${id}`)
  }

  return response.json()
}

useQuery({
  queryKey: ['todo', id],
  queryFn: () => fetchTodoById(id),
})
```

- `fetch`는 HTTP 4xx/5xx를 자동 throw하지 않으므로, adapter 함수에서 실패를 명시해야 한다.

- 출처: `.ref/react-query/framework/react/guides/query-functions.md`

## 4. 추출 가능한 query는 `QueryFunctionContext`를 쓰면 key와 함수가 더 잘 맞는다

```tsx
import type { QueryFunctionContext } from '@tanstack/react-query'

type TodoListKey = ['todos', { status: string; page: number }]

async function fetchTodoList({ queryKey, signal }: QueryFunctionContext<TodoListKey>) {
  const [_scope, { status, page }] = queryKey

  const response = await fetch(`/api/todos?status=${status}&page=${page}`, {
    signal,
  })

  if (!response.ok) {
    throw new Error('Failed to fetch todos')
  }

  return response.json()
}

useQuery({
  queryKey: ['todos', { status, page }],
  queryFn: fetchTodoList,
})
```

- key에서 fetch 입력을 읽으므로 query definition이 더 일관된다.
- `signal`도 같이 받아 cancellation 경로를 열어 둘 수 있다.

- 출처: `.ref/react-query/framework/react/guides/query-functions.md`

## 5. `queryOptions` factory로 key와 function을 한 곳에 묶는다

```tsx
import { queryOptions, useQuery, useSuspenseQuery } from '@tanstack/react-query'

function todoOptions(id: string) {
  return queryOptions({
    queryKey: ['todo', id],
    queryFn: () => fetchTodoById(id),
    staleTime: 30 * 1000,
  })
}

function TodoPanel({ id }: { id: string }) {
  const query = useQuery(todoOptions(id))
  return <TodoView todo={query.data} />
}

function TodoSuspensePanel({ id }: { id: string }) {
  const query = useSuspenseQuery(todoOptions(id))
  return <TodoView todo={query.data} />
}
```

- 같은 definition을 여러 hook surface에서 공유할 수 있다.
- key와 function이 분리되지 않아 drift를 줄인다.

- 출처: `.ref/react-query/framework/react/guides/query-options.md`, `.ref/react-query/eslint/prefer-query-options.md`

## 6. observer별 차이는 spread 후 `select`로 오버라이드한다

```tsx
import { queryOptions, useQuery } from '@tanstack/react-query'

function todoOptions(id: string) {
  return queryOptions({
    queryKey: ['todo', id],
    queryFn: () => fetchTodoById(id),
  })
}

function TodoTitle({ id }: { id: string }) {
  const query = useQuery({
    ...todoOptions(id),
    select: (todo) => todo.title,
  })

  return <h1>{query.data}</h1>
}
```

- cache definition은 공유하고, 화면별 projection만 `select`로 다르게 둘 수 있다.

- 출처: `.ref/react-query/framework/react/guides/query-options.md`

## 7. `queryOptions().queryKey`를 QueryClient API에서도 재사용한다

```tsx
import { queryOptions, type QueryClient } from '@tanstack/react-query'

function todoOptions(id: string) {
  return queryOptions({
    queryKey: ['todo', id],
    queryFn: () => fetchTodoById(id),
  })
}

async function warmTodo(queryClient: QueryClient, id: string) {
  await queryClient.prefetchQuery(todoOptions(id))
}

function readCachedTodo(queryClient: QueryClient, id: string) {
  return queryClient.getQueryData(todoOptions(id).queryKey)
}
```

- hook에서 쓰는 key와 cache API에서 쓰는 key가 완전히 같아진다.
- TypeScript에서는 `getQueryData` 결과 타입도 더 정확해진다.

- 출처: `.ref/react-query/framework/react/guides/query-options.md`, `.ref/react-query/framework/react/typescript.md`, `.ref/react-query/eslint/prefer-query-options.md`

## 8. 전역 default query function은 key-only query를 가능하게 한다

```tsx
import { QueryClient, useQuery } from '@tanstack/react-query'

const defaultQueryFn = async ({ queryKey }) => {
  const response = await fetch(`https://api.example.com${queryKey[0]}`)

  if (!response.ok) {
    throw new Error('Network error')
  }

  return response.json()
}

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      queryFn: defaultQueryFn,
    },
  },
})

useQuery({ queryKey: ['/posts'] })
useQuery({ queryKey: [`/posts/${postId}`], enabled: !!postId })
```

- key만으로 fetch 대상을 계산하는 앱에서는 boilerplate를 줄일 수 있다.
- 대신 key grammar가 곧 fetch grammar가 되므로, 도입 전 팀 규칙이 선행돼야 한다.

- 출처: `.ref/react-query/framework/react/guides/default-query-function.md`

## sources

- `.ref/react-query/framework/react/guides/query-keys.md`
- `.ref/react-query/framework/react/guides/query-functions.md`
- `.ref/react-query/framework/react/guides/query-options.md`
- `.ref/react-query/framework/react/guides/default-query-function.md`
- `.ref/react-query/framework/react/typescript.md`
- `.ref/react-query/eslint/exhaustive-deps.md`
- `.ref/react-query/eslint/prefer-query-options.md`
