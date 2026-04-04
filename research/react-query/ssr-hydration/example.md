# Prefetching, SSR & Suspense — 코드 예제

## 1. prefetchQuery 기본

```tsx
const prefetchTodos = async () => {
  await queryClient.prefetchQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  })
}
```

- 출처: .ref/react-query/framework/react/guides/prefetching.md

## 2. prefetchInfiniteQuery — 여러 페이지 prefetch

```tsx
await queryClient.prefetchInfiniteQuery({
  queryKey: ['projects'],
  queryFn: fetchProjects,
  initialPageParam: 0,
  getNextPageParam: (lastPage, pages) => lastPage.nextCursor,
  pages: 3, // 첫 3페이지 prefetch
})
```

- 출처: .ref/react-query/framework/react/guides/prefetching.md

## 3. 이벤트 핸들러에서 prefetch

```tsx
function ShowDetailsButton() {
  const queryClient = useQueryClient()

  const prefetch = () => {
    queryClient.prefetchQuery({
      queryKey: ['details'],
      queryFn: getDetailsData,
      staleTime: 60000, // hover마다 refetch 방지
    })
  }

  return (
    <button onMouseEnter={prefetch} onFocus={prefetch} onClick={...}>
      Show Details
    </button>
  )
}
```

- 출처: .ref/react-query/framework/react/guides/prefetching.md

## 4. 컴포넌트에서 prefetch — 워터폴 해소

useQuery로 결과를 무시하여 자식 쿼리를 미리 시작.

```tsx
function Article({ id }) {
  const { data: articleData, isPending } = useQuery({
    queryKey: ['article', id],
    queryFn: getArticleById,
  })

  // Prefetch — 결과 무시, 리렌더 방지
  useQuery({
    queryKey: ['article-comments', id],
    queryFn: getArticleCommentsById,
    notifyOnChangeProps: [],
  })

  if (isPending) return 'Loading article...'

  return (
    <>
      <ArticleHeader articleData={articleData} />
      <ArticleBody articleData={articleData} />
      <Comments id={id} />
    </>
  )
}
// 워터폴: getArticleById() + getArticleCommentsById() 병렬
```

- 출처: .ref/react-query/framework/react/guides/prefetching.md

## 5. usePrefetchQuery — Suspense 앞단 prefetch

```tsx
function ArticleLayout({ id }) {
  usePrefetchQuery({
    queryKey: ['article-comments', id],
    queryFn: getArticleCommentsById,
  })

  return (
    <Suspense fallback="Loading article">
      <Article id={id} />
    </Suspense>
  )
}

function Article({ id }) {
  const { data } = useSuspenseQuery({
    queryKey: ['article', id],
    queryFn: getArticleById,
  })
  // ...
}
```

- 출처: .ref/react-query/framework/react/guides/prefetching.md

## 6. queryFn 내부에서 조건부 prefetch

```tsx
function Feed() {
  const queryClient = useQueryClient()
  const { data } = useQuery({
    queryKey: ['feed'],
    queryFn: async (...args) => {
      const feed = await getFeed(...args)

      for (const feedItem of feed) {
        if (feedItem.type === 'GRAPH') {
          queryClient.prefetchQuery({
            queryKey: ['graph', feedItem.id],
            queryFn: getGraphDataById,
          })
        }
      }

      return feed
    },
  })
  // ...
}
// getFeed() → JS for <GraphFeedItem> + getGraphDataById() 병렬
```

- 출처: .ref/react-query/framework/react/guides/prefetching.md

## 7. 라우터 통합 prefetch (TanStack Router)

핵심 데이터는 await, 부가 데이터는 논블로킹.

```tsx
const articleRoute = new Route({
  getParentRoute: () => rootRoute,
  path: 'article',
  beforeLoad: () => ({
    articleQueryOptions: { queryKey: ['article'], queryFn: fetchArticle },
    commentsQueryOptions: { queryKey: ['comments'], queryFn: fetchComments },
  }),
  loader: async ({ context: { queryClient }, routeContext: { articleQueryOptions, commentsQueryOptions } }) => {
    // 논블로킹: 코멘트는 즉시 시작
    queryClient.prefetchQuery(commentsQueryOptions)
    // 블로킹: 글은 완료까지 대기
    await queryClient.prefetchQuery(articleQueryOptions)
  },
  component: ({ useRouteContext }) => {
    const { articleQueryOptions, commentsQueryOptions } = useRouteContext()
    const articleQuery = useQuery(articleQueryOptions)
    const commentsQuery = useQuery(commentsQueryOptions)
    return ...
  },
})
```

- 출처: .ref/react-query/framework/react/guides/prefetching.md

## 8. SSR — initialData 방식 (Next.js pages router)

```tsx
export async function getServerSideProps() {
  const posts = await getPosts()
  return { props: { posts } }
}

function Posts(props) {
  const { data } = useQuery({
    queryKey: ['posts'],
    queryFn: getPosts,
    initialData: props.posts,
  })
  // ...
}
```

- 출처: .ref/react-query/framework/react/guides/ssr.md

## 9. SSR — Hydration API (Next.js pages router, 권장)

### _app.tsx 설정

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'

export default function MyApp({ Component, pageProps }) {
  const [queryClient] = React.useState(
    () =>
      new QueryClient({
        defaultOptions: {
          queries: {
            staleTime: 60 * 1000, // SSR 후 즉시 refetch 방지
          },
        },
      }),
  )

  return (
    <QueryClientProvider client={queryClient}>
      <Component {...pageProps} />
    </QueryClientProvider>
  )
}
```

### 라우트 페이지

```tsx
import { dehydrate, HydrationBoundary, QueryClient, useQuery } from '@tanstack/react-query'

export async function getStaticProps() {
  const queryClient = new QueryClient()

  await queryClient.prefetchQuery({
    queryKey: ['posts'],
    queryFn: getPosts,
  })

  return {
    props: {
      dehydratedState: dehydrate(queryClient),
    },
  }
}

function Posts() {
  const { data } = useQuery({ queryKey: ['posts'], queryFn: getPosts })
  // 깊은 자식에서도 즉시 데이터 접근 가능
  // ...
}

export default function PostsRoute({ dehydratedState }) {
  return (
    <HydrationBoundary state={dehydratedState}>
      <Posts />
    </HydrationBoundary>
  )
}
```

- 출처: .ref/react-query/framework/react/guides/ssr.md

## 10. SSR — Hydration API (Remix)

```tsx
// app/routes/posts.tsx
import { json } from '@remix-run/node'
import { dehydrate, HydrationBoundary, QueryClient, useQuery } from '@tanstack/react-query'

export async function loader() {
  const queryClient = new QueryClient()
  await queryClient.prefetchQuery({ queryKey: ['posts'], queryFn: getPosts })
  return json({ dehydratedState: dehydrate(queryClient) })
}

export default function PostsRoute() {
  const { dehydratedState } = useLoaderData<typeof loader>()
  return (
    <HydrationBoundary state={dehydratedState}>
      <Posts />
    </HydrationBoundary>
  )
}
```

- 출처: .ref/react-query/framework/react/guides/ssr.md

## 11. SSR 보일러플레이트 제거 (Next.js)

```tsx
// _app.tsx — HydrationBoundary를 루트로 올림
export default function MyApp({ Component, pageProps }) {
  const [queryClient] = React.useState(() => new QueryClient())

  return (
    <QueryClientProvider client={queryClient}>
      <HydrationBoundary state={pageProps.dehydratedState}>
        <Component {...pageProps} />
      </HydrationBoundary>
    </QueryClientProvider>
  )
}

// pages/posts.tsx — 래퍼 없이 직접 export
export default function Posts() { ... }
```

- 출처: .ref/react-query/framework/react/guides/ssr.md

## 12. SSR 의존적 쿼리 prefetch

```tsx
export async function getServerSideProps() {
  const queryClient = new QueryClient()

  const user = await queryClient.fetchQuery({
    queryKey: ['user', email],
    queryFn: getUserByEmail,
  })

  if (user?.userId) {
    await queryClient.prefetchQuery({
      queryKey: ['projects', userId],
      queryFn: getProjectsByUser,
    })
  }

  return { props: { dehydratedState: dehydrate(queryClient) } }
}
```

- 출처: .ref/react-query/framework/react/guides/ssr.md

## 13. SSR 에러 처리 — 실패 쿼리 dehydrate 포함

```tsx
dehydrate(queryClient, {
  shouldDehydrateQuery: (query) => true, // 실패 쿼리도 포함
})
```

- 출처: .ref/react-query/framework/react/guides/ssr.md

## 14. Next.js App Router — Server Component에서 prefetch

```tsx
// app/posts/page.tsx (Server Component)
import { dehydrate, HydrationBoundary, QueryClient } from '@tanstack/react-query'
import Posts from './posts'

export default async function PostsPage() {
  const queryClient = new QueryClient()

  await queryClient.prefetchQuery({
    queryKey: ['posts'],
    queryFn: getPosts,
  })

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <Posts />
    </HydrationBoundary>
  )
}
```

```tsx
// app/posts/posts.tsx (Client Component)
'use client'

export default function Posts() {
  const { data } = useQuery({
    queryKey: ['posts'],
    queryFn: () => getPosts(),
  })
  // ...
}
```

- 출처: .ref/react-query/framework/react/guides/advanced-ssr.md

## 15. App Router — queryClient 생성 패턴

```tsx
// app/providers.tsx
'use client'

import { isServer, QueryClient, QueryClientProvider } from '@tanstack/react-query'

function makeQueryClient() {
  return new QueryClient({
    defaultOptions: { queries: { staleTime: 60 * 1000 } },
  })
}

let browserQueryClient: QueryClient | undefined = undefined

function getQueryClient() {
  if (isServer) {
    return makeQueryClient() // 서버: 항상 새로
  } else {
    if (!browserQueryClient) browserQueryClient = makeQueryClient()
    return browserQueryClient // 브라우저: 싱글톤
  }
}

export default function Providers({ children }: { children: React.ReactNode }) {
  const queryClient = getQueryClient()
  return (
    <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
  )
}
```

- 출처: .ref/react-query/framework/react/guides/advanced-ssr.md

## 16. 중첩 Server Component prefetch

```tsx
// app/posts/page.tsx
export default async function PostsPage() {
  const queryClient = new QueryClient()
  await queryClient.prefetchQuery({ queryKey: ['posts'], queryFn: getPosts })

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <Posts />
      <CommentsServerComponent />
    </HydrationBoundary>
  )
}

// app/posts/comments-server.tsx
export default async function CommentsServerComponent() {
  const queryClient = new QueryClient()
  await queryClient.prefetchQuery({ queryKey: ['posts-comments'], queryFn: getComments })

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <Comments />
    </HydrationBoundary>
  )
}
```

- 출처: .ref/react-query/framework/react/guides/advanced-ssr.md

## 17. react.cache로 단일 queryClient 공유

```tsx
// app/getQueryClient.tsx
import { QueryClient } from '@tanstack/react-query'
import { cache } from 'react'

const getQueryClient = cache(() => new QueryClient())
export default getQueryClient
```

- 출처: .ref/react-query/framework/react/guides/advanced-ssr.md

## 18. Pending Query 스트리밍 — await 없는 prefetch

### queryClient 설정 (pending query dehydrate 활성화)

```tsx
import { defaultShouldDehydrateQuery } from '@tanstack/react-query'

function makeQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: { staleTime: 60 * 1000 },
      dehydrate: {
        shouldDehydrateQuery: (query) =>
          defaultShouldDehydrateQuery(query) ||
          query.state.status === 'pending',
      },
    },
  })
}
```

### 서버 — await 없이 prefetch

```tsx
// app/posts/page.tsx
export default function PostsPage() {
  const queryClient = getQueryClient()

  // await 없음 — pending 상태로 dehydrate
  queryClient.prefetchQuery({
    queryKey: ['posts'],
    queryFn: getPosts,
  })

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <Posts />
    </HydrationBoundary>
  )
}
```

### 클라이언트 — useSuspenseQuery로 Promise "use"

```tsx
// app/posts/posts.tsx
'use client'

export default function Posts() {
  const { data } = useSuspenseQuery({ queryKey: ['posts'], queryFn: getPosts })
  // 서버에서 시작된 Promise를 받아 suspend → resolve 시 렌더
}
```

- 출처: .ref/react-query/framework/react/guides/advanced-ssr.md

## 19. 커스텀 직렬화/역직렬화

```tsx
// queryClient 설정
function makeQueryClient() {
  return new QueryClient({
    defaultOptions: {
      hydrate: { deserializeData: deserialize },
      dehydrate: { serializeData: serialize },
    },
  })
}

// 서버 — queryFn에서 serialize
queryClient.prefetchQuery({
  queryKey: ['posts'],
  queryFn: () => getPosts().then(serialize),
})
```

- 출처: .ref/react-query/framework/react/guides/advanced-ssr.md

## 20. ReactQueryStreamedHydration (실험적)

prefetch 없이 Client Component의 useSuspenseQuery만으로 SSR 스트리밍.

```tsx
// app/providers.tsx
'use client'

import { ReactQueryStreamedHydration } from '@tanstack/react-query-next-experimental'

export function Providers({ children }: { children: React.ReactNode }) {
  const queryClient = getQueryClient()

  return (
    <QueryClientProvider client={queryClient}>
      <ReactQueryStreamedHydration>
        {children}
      </ReactQueryStreamedHydration>
    </QueryClientProvider>
  )
}
```

- 출처: .ref/react-query/framework/react/guides/advanced-ssr.md

## 21. Persist Adapter와 스트리밍 — pending query 제외

```tsx
<PersistQueryClientProvider
  client={queryClient}
  persistOptions={{
    persister,
    dehydrateOptions: { shouldDehydrateQuery: defaultShouldDehydrateQuery },
  }}
>
  {children}
</PersistQueryClientProvider>
```

- 출처: .ref/react-query/framework/react/guides/advanced-ssr.md

## 22. useSuspenseQuery 기본

```tsx
import { useSuspenseQuery } from '@tanstack/react-query'

const { data } = useSuspenseQuery({ queryKey, queryFn })
// data는 반드시 defined — TypeScript에서 undefined 체크 불필요
```

- 출처: .ref/react-query/framework/react/guides/suspense.md

## 23. ErrorBoundary 리셋 — QueryErrorResetBoundary

```tsx
import { QueryErrorResetBoundary } from '@tanstack/react-query'
import { ErrorBoundary } from 'react-error-boundary'

const App = () => (
  <QueryErrorResetBoundary>
    {({ reset }) => (
      <ErrorBoundary
        onReset={reset}
        fallbackRender={({ resetErrorBoundary }) => (
          <div>
            There was an error!
            <Button onClick={() => resetErrorBoundary()}>Try again</Button>
          </div>
        )}
      >
        <Page />
      </ErrorBoundary>
    )}
  </QueryErrorResetBoundary>
)
```

- 출처: .ref/react-query/framework/react/guides/suspense.md

## 24. useQuery().promise + React.use() (실험적)

```tsx
const queryClient = new QueryClient({
  defaultOptions: {
    queries: { experimental_prefetchInRender: true },
  },
})

function TodoList({ query }: { query: UseQueryResult<Todo[]> }) {
  const data = React.use(query.promise)
  return (
    <ul>
      {data.map((todo) => (
        <li key={todo.id}>{todo.title}</li>
      ))}
    </ul>
  )
}

export function App() {
  const query = useQuery({ queryKey: ['todos'], queryFn: fetchTodos })
  return (
    <>
      <h1>Todos</h1>
      <React.Suspense fallback={<div>Loading...</div>}>
        <TodoList query={query} />
      </React.Suspense>
    </>
  )
}
```

- 출처: .ref/react-query/framework/react/guides/suspense.md
