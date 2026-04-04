# Pagination & Infinite Data — 코드 예제

## 1. 기본 페이지네이션 (깜빡임 발생)

queryKey에 page를 포함하면 페이지마다 새 쿼리로 취급되어 UI가 깜빡임.

```tsx
const [page, setPage] = React.useState(0)

const { data } = useQuery({
  queryKey: ['projects', page],
  queryFn: () => fetchProjects(page),
})
// page 변경 시 pending → success 반복 → UI 깜빡임
```

- 출처: .ref/react-query/framework/react/guides/paginated-queries.md

## 2. keepPreviousData로 부드러운 페이지 전환

placeholderData에 keepPreviousData를 사용하여 이전 데이터를 유지.

```tsx
import { keepPreviousData, useQuery } from '@tanstack/react-query'

function Todos() {
  const [page, setPage] = React.useState(0)

  const { data, isFetching, isPlaceholderData } = useQuery({
    queryKey: ['projects', page],
    queryFn: () => fetchProjects(page),
    placeholderData: keepPreviousData,
  })

  return (
    <div>
      {data.projects.map((project) => (
        <p key={project.id}>{project.name}</p>
      ))}

      <button
        onClick={() => setPage((old) => Math.max(old - 1, 0))}
        disabled={page === 0}
      >
        Previous Page
      </button>
      <button
        onClick={() => {
          if (!isPlaceholderData && data.hasMore) {
            setPage((old) => old + 1)
          }
        }}
        disabled={isPlaceholderData || !data?.hasMore}
      >
        Next Page
      </button>

      {isFetching ? <span> Loading...</span> : null}
    </div>
  )
}
```

- 출처: .ref/react-query/framework/react/guides/paginated-queries.md

## 3. Infinite Query — 기본 Load More

커서 기반 API에서 무한 스크롤 구현.

```tsx
import { useInfiniteQuery } from '@tanstack/react-query'

function Projects() {
  const {
    data,
    error,
    fetchNextPage,
    hasNextPage,
    isFetching,
    isFetchingNextPage,
    status,
  } = useInfiniteQuery({
    queryKey: ['projects'],
    queryFn: ({ pageParam }) => fetch('/api/projects?cursor=' + pageParam).then(r => r.json()),
    initialPageParam: 0,
    getNextPageParam: (lastPage, pages) => lastPage.nextCursor,
  })

  return (
    <>
      {data.pages.map((group, i) => (
        <React.Fragment key={i}>
          {group.data.map((project) => (
            <p key={project.id}>{project.name}</p>
          ))}
        </React.Fragment>
      ))}
      <button
        onClick={() => fetchNextPage()}
        disabled={!hasNextPage || isFetching}
      >
        {isFetchingNextPage
          ? 'Loading more...'
          : hasNextPage
            ? 'Load More'
            : 'Nothing more to load'}
      </button>
    </>
  )
}
```

- 출처: .ref/react-query/framework/react/guides/infinite-queries.md

## 4. 안전한 fetchNextPage 호출 (리스트 onEndReached)

동시 fetch 충돌을 방지하는 패턴.

```jsx
<List onEndReached={() => hasNextPage && !isFetching && fetchNextPage()} />
```

- 출처: .ref/react-query/framework/react/guides/infinite-queries.md

## 5. 양방향 Infinite Query

getPreviousPageParam을 추가하여 위/아래 양방향 로딩.

```tsx
useInfiniteQuery({
  queryKey: ['projects'],
  queryFn: fetchProjects,
  initialPageParam: 0,
  getNextPageParam: (lastPage, pages) => lastPage.nextCursor,
  getPreviousPageParam: (firstPage, pages) => firstPage.prevCursor,
})
```

- 출처: .ref/react-query/framework/react/guides/infinite-queries.md

## 6. 페이지 역순 표시 (select)

캐시는 정순 유지, 렌더링만 역순으로 변환.

```tsx
useInfiniteQuery({
  queryKey: ['projects'],
  queryFn: fetchProjects,
  select: (data) => ({
    pages: [...data.pages].reverse(),
    pageParams: [...data.pageParams].reverse(),
  }),
})
```

- 출처: .ref/react-query/framework/react/guides/infinite-queries.md

## 7. maxPages — 페이지 수 제한

메모리·네트워크 최적화를 위해 캐시에 최대 3페이지만 유지.

```tsx
useInfiniteQuery({
  queryKey: ['projects'],
  queryFn: fetchProjects,
  initialPageParam: 0,
  getNextPageParam: (lastPage, pages) => lastPage.nextCursor,
  getPreviousPageParam: (firstPage, pages) => firstPage.prevCursor, // maxPages 사용 시 필수
  maxPages: 3,
})
```

- 출처: .ref/react-query/framework/react/guides/infinite-queries.md

## 8. 커서 없는 API — 오프셋/인덱스 기반

pageParam을 직접 증감하여 페이지 계산.

```tsx
useInfiniteQuery({
  queryKey: ['projects'],
  queryFn: fetchProjects,
  initialPageParam: 0,
  getNextPageParam: (lastPage, allPages, lastPageParam) => {
    if (lastPage.length === 0) {
      return undefined // 더 이상 데이터 없음
    }
    return lastPageParam + 1
  },
  getPreviousPageParam: (firstPage, allPages, firstPageParam) => {
    if (firstPageParam <= 1) {
      return undefined
    }
    return firstPageParam - 1
  },
})
```

- 출처: .ref/react-query/framework/react/guides/infinite-queries.md

## 9. 캐시 수동 조작 — 첫 페이지 제거

```tsx
queryClient.setQueryData(['projects'], (data) => ({
  pages: data.pages.slice(1),
  pageParams: data.pageParams.slice(1),
}))
```

- 출처: .ref/react-query/framework/react/guides/infinite-queries.md

## 10. 캐시 수동 조작 — 특정 항목 필터링

```tsx
queryClient.setQueryData(['projects'], (data) => ({
  pages: data.pages.map((page) =>
    page.filter((val) => val.id !== deletedId),
  ),
  pageParams: data.pageParams,
}))
```

- 출처: .ref/react-query/framework/react/guides/infinite-queries.md

## 11. 캐시 수동 조작 — 첫 페이지만 유지

refetch 비용을 줄이기 위해 첫 페이지만 남기고 나머지 제거.

```tsx
queryClient.setQueryData(['projects'], (data) => ({
  pages: data.pages.slice(0, 1),
  pageParams: data.pageParams.slice(0, 1),
}))
```

- 출처: .ref/react-query/framework/react/guides/infinite-queries.md

## 12. infiniteQueryOptions — 타입 안전 옵션 팩토리

```tsx
import { infiniteQueryOptions } from '@tanstack/react-query'

const projectsInfiniteOpts = infiniteQueryOptions({
  queryKey: ['projects'],
  queryFn: fetchProjects,
  initialPageParam: 0,
  getNextPageParam: (lastPage) => lastPage.nextCursor,
})

// useInfiniteQuery에 전달
const { data } = useInfiniteQuery(projectsInfiniteOpts)

// prefetch에 전달
await queryClient.prefetchInfiniteQuery(projectsInfiniteOpts)
```

- 출처: .ref/react-query/framework/react/reference/infiniteQueryOptions.md

## 13. usePrefetchInfiniteQuery — Suspense 앞단 prefetch

```tsx
// Suspense 경계 바깥에서 호출
function App() {
  usePrefetchInfiniteQuery({
    queryKey: ['projects'],
    queryFn: fetchProjects,
    initialPageParam: 0,
    getNextPageParam: (lastPage) => lastPage.nextCursor,
  })

  return (
    <Suspense fallback={<Loading />}>
      <Projects /> {/* useSuspenseInfiniteQuery 사용 */}
    </Suspense>
  )
}
```

- 출처: .ref/react-query/framework/react/reference/usePrefetchInfiniteQuery.md

## 14. InfiniteQueryObserver — 프레임워크 무관 구독

```tsx
const observer = new InfiniteQueryObserver(queryClient, {
  queryKey: ['posts'],
  queryFn: fetchPosts,
  getNextPageParam: (lastPage) => lastPage.nextCursor,
  getPreviousPageParam: (firstPage) => firstPage.prevCursor,
})

const unsubscribe = observer.subscribe((result) => {
  console.log(result)
  unsubscribe()
})
```

- 출처: .ref/react-query/reference/InfiniteQueryObserver.md
