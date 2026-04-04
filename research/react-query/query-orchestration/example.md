# Query Orchestration — 예제 모음

리서치 기준일: 2026-04-04

## 1. 고정 개수 query는 나란히 두면 병렬 실행된다

```tsx
import { useQuery } from '@tanstack/react-query'

function Dashboard() {
  const usersQuery = useQuery({
    queryKey: ['users'],
    queryFn: fetchUsers,
  })

  const teamsQuery = useQuery({
    queryKey: ['teams'],
    queryFn: fetchTeams,
  })

  const projectsQuery = useQuery({
    queryKey: ['projects'],
    queryFn: fetchProjects,
  })

  return <DashboardView users={usersQuery.data} teams={teamsQuery.data} projects={projectsQuery.data} />
}
```

- query 개수가 고정이면 별도 조합 도구 없이도 병렬로 돈다.
- Suspense를 한 컴포넌트에서 같이 쓸 때는 이 패턴이 그대로는 통하지 않는다는 점을 따로 기억해야 한다.

- 출처: `.ref/react-query/framework/react/guides/parallel-queries.md`

## 2. 동적 개수 query는 `useQueries`로 orchestration한다

```tsx
import { useQueries } from '@tanstack/react-query'

function UserMessages({ userIds }: { userIds: string[] }) {
  const messagesQueries = useQueries({
    queries: userIds.map((id) => ({
      queryKey: ['messages', id],
      queryFn: () => fetchMessagesByUser(id),
    })),
    combine: (results) => ({
      data: results.map((result) => result.data),
      pending: results.some((result) => result.isPending),
    }),
  })

  if (messagesQueries.pending) return <p>Loading...</p>

  return <MessagesList groups={messagesQueries.data} />
}
```

- query 개수가 렌더마다 달라지면 `useQueries`가 맞다.
- `combine`을 쓰면 화면이 필요한 값만 뽑아 하나의 결과로 합칠 수 있다.

- 출처: `.ref/react-query/framework/react/guides/parallel-queries.md`, `.ref/react-query/framework/react/reference/useQueries.md`

## 3. dependent query는 `enabled`로 선행 결과를 기다린다

```tsx
import { useQuery } from '@tanstack/react-query'

function ProjectsByEmail({ email }: { email: string }) {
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

  if (projectsQuery.fetchStatus === 'idle' && projectsQuery.isPending) {
    return <p>Waiting for user id...</p>
  }

  if (projectsQuery.isFetching) {
    return <p>Loading projects...</p>
  }

  return <ProjectsTable rows={projectsQuery.data ?? []} />
}
```

- 후행 query는 비활성일 때 `pending + idle`일 수 있다.
- 이것은 오류가 아니라 아직 실행 조건이 안 풀린 상태다.

- 출처: `.ref/react-query/framework/react/guides/dependent-queries.md`

## 4. lazy query는 `enabled`를 조건으로 두고, permanent disable은 별도로 본다

```tsx
import * as React from 'react'
import { useQuery } from '@tanstack/react-query'

function FilteredTodos() {
  const [filter, setFilter] = React.useState('')

  const query = useQuery({
    queryKey: ['todos', filter],
    queryFn: () => fetchTodos(filter),
    enabled: !!filter,
  })

  return (
    <>
      <FiltersForm onApply={setFilter} />
      {query.isLoading ? <p>Loading...</p> : null}
      {query.data ? <TodosTable rows={query.data} /> : null}
    </>
  )
}
```

- 이 패턴은 조건이 준비되면 다시 declarative 흐름으로 돌아온다.
- 반대로 `enabled: false`는 invalidation과 background refetch까지 함께 꺼 버린다.

- 출처: `.ref/react-query/framework/react/guides/disabling-queries.md`

## 5. TypeScript에서는 `skipToken`으로 disabled query를 표현할 수 있다

```tsx
import * as React from 'react'
import { skipToken, useQuery } from '@tanstack/react-query'

function SearchTodos() {
  const [filter, setFilter] = React.useState<string | undefined>()

  const query = useQuery({
    queryKey: ['todos', filter],
    queryFn: filter ? () => fetchTodos(filter) : skipToken,
  })

  return (
    <>
      <FiltersForm onApply={setFilter} />
      {query.data ? <TodosTable rows={query.data} /> : null}
    </>
  )
}
```

- `skipToken`은 타입 안전한 disabled query 패턴이다.
- 대신 이 경우 `refetch()`는 사용할 수 없다.

- 출처: `.ref/react-query/framework/react/guides/disabling-queries.md`, `.ref/react-query/framework/react/typescript.md`

## 6. polling은 상태에 따라 interval을 바꾸거나 멈출 수 있다

```tsx
import { useQuery } from '@tanstack/react-query'

function JobStatus({ jobId }: { jobId: string }) {
  const query = useQuery({
    queryKey: ['job', jobId],
    queryFn: () => fetchJobStatus(jobId),
    refetchInterval: (query) => {
      if (query.state.data?.status === 'complete') return false
      return 2_000
    },
    refetchIntervalInBackground: true,
  })

  return <JobStatusView job={query.data} />
}
```

- `refetchInterval`은 `staleTime`과 독립적으로 돈다.
- 상태 기반 함수로 두면 완료 시 polling을 자연스럽게 멈출 수 있다.

- 출처: `.ref/react-query/framework/react/guides/polling.md`

## 7. background fetching은 local indicator와 global indicator를 분리할 수 있다

```tsx
import { useIsFetching, useQuery } from '@tanstack/react-query'

function GlobalPostsSyncIndicator() {
  const postsFetching = useIsFetching({ queryKey: ['posts'] })
  return postsFetching ? <div>Posts are syncing...</div> : null
}

function PostsPanel() {
  const query = useQuery({
    queryKey: ['posts'],
    queryFn: fetchPosts,
  })

  if (query.status === 'pending') return <p>Loading...</p>
  if (query.status === 'error') return <p>Error: {query.error.message}</p>

  return (
    <>
      {query.isFetching ? <p>Refreshing...</p> : null}
      <PostsList rows={query.data} />
    </>
  )
}
```

- 초기 로딩은 `status`, background refresh는 `isFetching`, 앱 전역 상황은 `useIsFetching`로 나눠 본다.

- 출처: `.ref/react-query/framework/react/guides/background-fetching-indicators.md`, `.ref/react-query/framework/react/reference/useIsFetching.md`

## 8. offline 상황에서는 `fetchStatus: 'paused'`를 별도로 보여 줄 수 있다

```tsx
import { useQuery } from '@tanstack/react-query'

function ChainStatus() {
  const query = useQuery({
    queryKey: ['chain-status'],
    queryFn: fetchChainStatus,
    networkMode: 'online',
    refetchInterval: 10_000,
  })

  if (query.fetchStatus === 'paused') {
    return <p>Offline. Will continue when connection returns.</p>
  }

  if (query.status === 'pending') return <p>Loading...</p>
  if (query.status === 'error') return <p>Error: {query.error.message}</p>

  return <StatusBadge data={query.data} />
}
```

- `pending`과 `paused`를 구분하면 offline 상태를 더 정확히 표현할 수 있다.
- 네트워크가 없어도 fetch를 강행해야 하는 런타임이라면 `networkMode: 'always'`를 검토한다.

- 출처: `.ref/react-query/framework/react/guides/network-mode.md`, `.ref/react-query/framework/react/guides/polling.md`

## 9. 실제 취소 가능한 query를 만들려면 `signal`을 transport에 연결한다

```tsx
import { useQuery, useQueryClient } from '@tanstack/react-query'

function TodosWithCancel() {
  const queryClient = useQueryClient()

  const query = useQuery({
    queryKey: ['todos'],
    queryFn: async ({ signal }) => {
      const response = await fetch('/api/todos', { signal })

      if (!response.ok) {
        throw new Error('Failed to fetch todos')
      }

      return response.json()
    },
  })

  return (
    <>
      <button onClick={() => queryClient.cancelQueries({ queryKey: ['todos'] })}>
        Cancel
      </button>
      {query.isFetching ? <p>Fetching...</p> : null}
      {query.data ? <TodosTable rows={query.data} /> : null}
    </>
  )
}
```

- `cancelQueries`만 호출해도 되지만, transport layer가 `signal`을 소비하지 않으면 네트워크 자체는 계속 갈 수 있다.
- 진짜 abort를 원하면 `fetch`, `axios`, `graphql-request` 쪽에 signal을 전달해야 한다.

- 출처: `.ref/react-query/framework/react/guides/query-cancellation.md`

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
