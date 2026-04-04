# Offline, Persistence & Multi-Environment — 예제 모음

리서치 기준일: 2026-04-04

## 1. `networkMode`로 offline semantics를 query마다 다르게 둘 수 있다

```tsx
import { useQuery } from '@tanstack/react-query'

useQuery({
  queryKey: ['feed'],
  queryFn: fetchFeed,
  networkMode: 'online',
})

useQuery({
  queryKey: ['settings-cache'],
  queryFn: readSettingsFromAsyncStorage,
  networkMode: 'always',
})

useQuery({
  queryKey: ['articles'],
  queryFn: fetchArticles,
  networkMode: 'offlineFirst',
})
```

- 일반 API fetch는 기본 `online`이 맞다.
- 네트워크가 필요 없는 local read는 `always`, service worker/HTTP cache를 기대하면 `offlineFirst`를 검토할 수 있다.

- 출처: `.ref/react-query/framework/react/guides/network-mode.md`

## 2. offline UI는 `fetchStatus: 'paused'`를 별도로 표현한다

```tsx
import { useQuery } from '@tanstack/react-query'

function FeedScreen() {
  const query = useQuery({
    queryKey: ['feed'],
    queryFn: fetchFeed,
    networkMode: 'online',
  })

  if (query.fetchStatus === 'paused') {
    return <p>Offline. Waiting to continue...</p>
  }

  if (query.status === 'pending') return <p>Loading...</p>
  if (query.status === 'error') return <p>Error: {query.error.message}</p>

  return <FeedList items={query.data} />
}
```

- `pending`과 `paused`를 나눠 봐야 "로딩 중"과 "오프라인 대기 중"을 구분할 수 있다.

- 출처: `.ref/react-query/framework/react/guides/network-mode.md`

## 3. 권장 persistence 기본형은 `PersistQueryClientProvider` + async persister다

```tsx
import { QueryClient } from '@tanstack/react-query'
import { PersistQueryClientProvider } from '@tanstack/react-query-persist-client'
import { createAsyncStoragePersister } from '@tanstack/query-async-storage-persister'

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      gcTime: 1000 * 60 * 60 * 24,
    },
  },
})

const persister = createAsyncStoragePersister({
  storage: window.localStorage,
})

export function AppProviders() {
  return (
    <PersistQueryClientProvider
      client={queryClient}
      persistOptions={{
        persister,
        maxAge: 1000 * 60 * 60 * 24,
        buster: 'app-v2026-04-04',
      }}
    >
      <App />
    </PersistQueryClientProvider>
  )
}
```

- restore가 async라서 provider 경로가 race condition을 줄인다.
- `gcTime`과 `maxAge`를 같은 수준으로 맞추는 편이 안전하다.

- 출처: `.ref/react-query/framework/react/plugins/persistQueryClient.md`, `.ref/react-query/framework/react/plugins/createAsyncStoragePersister.md`

## 4. sync storage persister는 가능하지만 deprecated다

```tsx
import { QueryClient } from '@tanstack/react-query'
import { persistQueryClient, removeOldestQuery } from '@tanstack/react-query-persist-client'
import { createSyncStoragePersister } from '@tanstack/query-sync-storage-persister'

const queryClient = new QueryClient()

const persister = createSyncStoragePersister({
  storage: window.sessionStorage,
  retry: removeOldestQuery,
})

persistQueryClient({
  queryClient,
  persister,
})
```

- 동기 storage를 바로 쓸 수 있지만, 이 persister는 deprecated다.
- 새 코드는 가능하면 async persister 쪽으로 가는 편이 낫다.

- 출처: `.ref/react-query/framework/react/plugins/createSyncStoragePersister.md`

## 5. persisted mutation을 재개하려면 restore 후 `resumePausedMutations`를 연결한다

```tsx
import { QueryClient } from '@tanstack/react-query'
import { PersistQueryClientProvider } from '@tanstack/react-query-persist-client'
import { createAsyncStoragePersister } from '@tanstack/query-async-storage-persister'

const queryClient = new QueryClient()
const persister = createAsyncStoragePersister({
  storage: window.localStorage,
})

queryClient.setMutationDefaults(['addTodo'], {
  mutationFn: addTodo,
})

function Root() {
  return (
    <PersistQueryClientProvider
      client={queryClient}
      persistOptions={{ persister }}
      onSuccess={() => queryClient.resumePausedMutations()}
    >
      <App />
    </PersistQueryClientProvider>
  )
}
```

- query cache만 복원해도 read는 되지만, paused mutation 재개까지 하려면 이 연결이 필요하다.

- 출처: `.ref/react-query/framework/react/plugins/persistQueryClient.md`, `.ref/react-query/reference/QueryClient.md`

## 6. React Native에서는 online 상태를 NetInfo나 Expo Network에 연결한다

```tsx
import NetInfo from '@react-native-community/netinfo'
import { onlineManager } from '@tanstack/react-query'

onlineManager.setEventListener((setOnline) => {
  return NetInfo.addEventListener((state) => {
    setOnline(!!state.isConnected)
  })
})
```

- 모바일에서는 브라우저의 `online`/`offline` 이벤트가 없으므로 직접 연결해야 reconnect semantics가 맞는다.

- 출처: `.ref/react-query/framework/react/react-native.md`, `.ref/react-query/reference/onlineManager.md`

## 7. React Native app focus는 `focusManager`에 연결한다

```tsx
import { useEffect } from 'react'
import { AppState, Platform } from 'react-native'
import type { AppStateStatus } from 'react-native'
import { focusManager } from '@tanstack/react-query'

function onAppStateChange(status: AppStateStatus) {
  if (Platform.OS !== 'web') {
    focusManager.setFocused(status === 'active')
  }
}

export function UseReactQueryFocusBridge() {
  useEffect(() => {
    const subscription = AppState.addEventListener('change', onAppStateChange)
    return () => subscription.remove()
  }, [])

  return null
}
```

- 웹의 visibilitychange 대신 AppState를 연결해 refetch-on-focus semantics를 복원한다.

- 출처: `.ref/react-query/framework/react/react-native.md`, `.ref/react-query/reference/focusManager.md`

## 8. screen focus가 아닐 때는 `subscribed`를 끄는 것도 가능하다

```tsx
import { useIsFocused } from '@react-navigation/native'
import { useQuery } from '@tanstack/react-query'

function PostsScreen() {
  const isFocused = useIsFocused()

  const query = useQuery({
    queryKey: ['posts'],
    queryFn: fetchPosts,
    subscribed: isFocused,
  })

  return <PostsList items={query.data ?? []} />
}
```

- 화면이 out-of-focus일 때 live subscription을 끊어 두면 모바일에서 불필요한 업데이트를 줄일 수 있다.

- 출처: `.ref/react-query/framework/react/react-native.md`

## 9. 여러 탭 실시간 동기화가 필요하면 `broadcastQueryClient`를 별도로 붙인다

```tsx
import { QueryClient } from '@tanstack/react-query'
import { broadcastQueryClient } from '@tanstack/query-broadcast-client-experimental'

const queryClient = new QueryClient()

broadcastQueryClient({
  queryClient,
  broadcastChannel: 'my-app',
})
```

- 이 기능은 persistence가 아니라 same-origin 탭 간 state broadcast다.
- experimental이므로 patch 버전 고정 전제가 필요하다.

- 출처: `.ref/react-query/framework/react/plugins/broadcastQueryClient.md`

## 10. 비표준 런타임이면 `environmentManager`로 server detection을 바꿀 수 있다

```tsx
import { environmentManager } from '@tanstack/react-query'

environmentManager.setIsServer(() => {
  return typeof window === 'undefined' && !('chrome' in globalThis)
})
```

- extension worker나 특수 런타임처럼 기본 `isServer` 판정이 안 맞는 경우에만 쓴다.

- 출처: `.ref/react-query/reference/environmentManager.md`

## sources

- `.ref/react-query/framework/react/guides/network-mode.md`
- `.ref/react-query/framework/react/plugins/persistQueryClient.md`
- `.ref/react-query/framework/react/plugins/createAsyncStoragePersister.md`
- `.ref/react-query/framework/react/plugins/createSyncStoragePersister.md`
- `.ref/react-query/framework/react/plugins/broadcastQueryClient.md`
- `.ref/react-query/framework/react/react-native.md`
- `.ref/react-query/reference/focusManager.md`
- `.ref/react-query/reference/onlineManager.md`
- `.ref/react-query/reference/environmentManager.md`
- `.ref/react-query/reference/QueryClient.md`
