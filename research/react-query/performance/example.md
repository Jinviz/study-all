# Render Optimization & Waterfalls — 예제 모음

리서치 기준일: 2026-04-04

## 1. query result 전체보다 필요한 필드만 읽는다

```tsx
import { useQuery } from '@tanstack/react-query'

const todosQuery = useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
})

const { data: todos, isFetching } = todosQuery
```

- tracked props는 실제로 읽은 필드만 subscribe 대상으로 삼는다.
- `const { data, ...rest } = query` 같은 패턴은 나머지 필드를 전부 구독하게 만들어 최적화를 깬다.

- 출처: `.ref/react-query/framework/react/guides/render-optimizations.md`, `.ref/react-query/eslint/no-rest-destructuring.md`

## 2. `select`로 필요한 파생 값만 구독한다

```tsx
import { useQuery } from '@tanstack/react-query'

function useTodos(select?: (data: Todo[]) => unknown) {
  return useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
    select,
  })
}

const selectTodoCount = (data: Todo[]) => data.length

function TodoCount() {
  const query = useTodos(selectTodoCount)
  return <span>{query.data}</span>
}
```

- 전체 list 대신 `length`만 구독하면, 개수가 안 바뀌는 업데이트에는 덜 흔들릴 수 있다.
- dependency가 없는 selector는 stable function으로 빼는 편이 낫다.

- 출처: `.ref/react-query/framework/react/guides/render-optimizations.md`

## 3. dependent query는 쉽지만 request waterfall을 만든다

```tsx
import { useQuery } from '@tanstack/react-query'

const { data: user } = useQuery({
  queryKey: ['user', email],
  queryFn: () => getUserByEmail(email),
})

const userId = user?.id

const projectsQuery = useQuery({
  queryKey: ['projects', userId],
  queryFn: () => getProjectsByUser(userId!),
  enabled: !!userId,
})
```

- 두 번째 query는 첫 번째 결과가 와야 시작되므로 serial waterfall이다.
- 가능하면 API를 바꿔 한 번에 가져오거나, 서버 쪽으로 옮길 여지를 먼저 본다.

- 출처: `.ref/react-query/framework/react/guides/request-waterfalls.md`

## 4. nested query가 독립적이면 hoist해서 병렬로 시작한다

```tsx
import { useQuery } from '@tanstack/react-query'

function Article({ id }: { id: string }) {
  const articleQuery = useQuery({
    queryKey: ['article', id],
    queryFn: () => getArticleById(id),
  })

  const commentsQuery = useQuery({
    queryKey: ['article-comments', id],
    queryFn: () => getArticleCommentsById(id),
  })

  if (articleQuery.isPending) return <p>Loading article...</p>

  return (
    <>
      <ArticleBody article={articleQuery.data} />
      {commentsQuery.isPending ? (
        <p>Loading comments...</p>
      ) : (
        <Comments comments={commentsQuery.data} />
      )}
    </>
  )
}
```

- `comments`가 parent 결과에 의존하지 않는다면, child에서 늦게 시작할 이유가 없다.
- hoisting으로 두 query를 동시에 출발시킬 수 있다.

- 출처: `.ref/react-query/framework/react/guides/request-waterfalls.md`

## 5. 구조를 유지하고 싶으면 parent에서 prefetch만 먼저 건다

```tsx
import { useQuery } from '@tanstack/react-query'

function Article({ id }: { id: string }) {
  const articleQuery = useQuery({
    queryKey: ['article', id],
    queryFn: () => getArticleById(id),
  })

  useQuery({
    queryKey: ['article-comments', id],
    queryFn: () => getArticleCommentsById(id),
    notifyOnChangeProps: [],
  })

  if (articleQuery.isPending) return <p>Loading article...</p>

  return (
    <>
      <ArticleBody article={articleQuery.data} />
      <Comments id={id} />
    </>
  )
}
```

- 결과를 쓰지 않는 prefetch observer라면 `notifyOnChangeProps: []`로 parent re-render를 막을 수 있다.
- 이 패턴은 props drilling 없이 waterfall만 줄이고 싶을 때 유용하다.

- 출처: `.ref/react-query/framework/react/guides/prefetching.md`

## 6. suspense 앞에서는 `usePrefetchQuery`가 더 맞을 수 있다

```tsx
import { Suspense } from 'react'
import { usePrefetchQuery, useSuspenseQuery } from '@tanstack/react-query'

function ArticleLayout({ id }: { id: string }) {
  usePrefetchQuery({
    queryKey: ['article-comments', id],
    queryFn: () => getArticleCommentsById(id),
  })

  return (
    <Suspense fallback={<p>Loading article...</p>}>
      <Article id={id} />
    </Suspense>
  )
}

function Article({ id }: { id: string }) {
  const query = useSuspenseQuery({
    queryKey: ['article', id],
    queryFn: () => getArticleById(id),
  })

  return <ArticleBody article={query.data} />
}
```

- suspenseful query가 같은 component에서 먼저 suspend하면 일반 prefetch가 늦게 시작될 수 있다.
- boundary 앞에서 prefetch를 걸면 secondary query를 더 빨리 출발시킬 수 있다.

- 출처: `.ref/react-query/framework/react/guides/prefetching.md`, `.ref/react-query/framework/react/reference/usePrefetchQuery.md`

## 7. 사용자 상호작용 시점 prefetch는 bundle 변경 없이 체감 속도를 개선할 수 있다

```tsx
import { useQueryClient } from '@tanstack/react-query'

function ShowDetailsButton() {
  const queryClient = useQueryClient()

  const prefetch = () => {
    queryClient.prefetchQuery({
      queryKey: ['details'],
      queryFn: getDetailsData,
      staleTime: 60_000,
    })
  }

  return (
    <button onMouseEnter={prefetch} onFocus={prefetch}>
      Show details
    </button>
  )
}
```

- hover/focus 시점 prefetch는 navigation 전에 cache를 따뜻하게 만들 수 있다.
- prefetch용 `staleTime`은 prefetch 자체의 재실행 판단에만 쓰인다는 점을 기억해야 한다.

- 출처: `.ref/react-query/framework/react/guides/prefetching.md`

## 8. code split child query는 JS와 data가 연쇄적으로 늦어질 수 있다

```tsx
import * as React from 'react'
import { useQuery } from '@tanstack/react-query'

const GraphFeedItem = React.lazy(() => import('./GraphFeedItem'))

function Feed() {
  const feedQuery = useQuery({
    queryKey: ['feed'],
    queryFn: getFeed,
  })

  if (feedQuery.isPending) return <p>Loading feed...</p>

  return (
    <>
      {feedQuery.data.map((item) =>
        item.type === 'GRAPH' ? (
          <GraphFeedItem key={item.id} feedItem={item} />
        ) : (
          <StandardFeedItem key={item.id} feedItem={item} />
        ),
      )}
    </>
  )
}
```

- 이 구조는 `feed data -> graph chunk -> graph data` 순서의 waterfall을 만들 수 있다.
- child query를 hoist하거나 conditional prefetch를 넣으면 완화되지만, parent bundle이 커지는 tradeoff가 생긴다.

- 출처: `.ref/react-query/framework/react/guides/request-waterfalls.md`

## sources

- `.ref/react-query/framework/react/guides/render-optimizations.md`
- `.ref/react-query/framework/react/guides/request-waterfalls.md`
- `.ref/react-query/framework/react/guides/prefetching.md`
- `.ref/react-query/eslint/no-rest-destructuring.md`
- `.ref/react-query/framework/react/reference/usePrefetchQuery.md`
