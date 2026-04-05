```md
sources:

- .ref/zustand/reference/middlewares/persist.md
- .ref/zustand/reference/integrations/persisting-store-data.md
- .ref/zustand/learn/guides/connect-to-state-with-url-hash.md
- .ref/zustand/learn/guides/nextjs.md
- .ref/zustand/reference/migrations/migrating-to-v5.md

date: 2026.04.05
```

# Zustand Persistence, Rehydration & Storage 예시 모음

이 문서는 persist를 "저장소 adapter + hydration timing 제어" 관점에서 예시 중심으로 다시 묶은 것이다.

## 1. 가장 기본적인 persist store

가장 단순한 형태는 localStorage에 전체 state를 저장하는 store다.

```ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

type PreferencesStore = {
  theme: 'light' | 'dark'
  sidebarOpen: boolean
  setTheme: (theme: 'light' | 'dark') => void
  toggleSidebar: () => void
}

export const usePreferencesStore = create<PreferencesStore>()(
  persist(
    (set) => ({
      theme: 'light',
      sidebarOpen: true,
      setTheme: (theme) => set({ theme }),
      toggleSidebar: () =>
        set((state) => ({ sidebarOpen: !state.sidebarOpen })),
    }),
    {
      name: 'preferences-storage',
    },
  ),
)
```

포인트:

- `name`은 필수다
- 특별한 설정이 없으면 localStorage + shallow merge + 자동 hydration이다

## 2. `partialize`로 저장 경계를 줄이기

전체 store를 다 저장하지 말고, session을 넘겨도 유지해야 하는 값만 고른다.

```ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

type SearchStore = {
  query: string
  sort: 'recent' | 'popular'
  isPanelOpen: boolean
  setQuery: (query: string) => void
  setSort: (sort: 'recent' | 'popular') => void
  togglePanel: () => void
}

export const useSearchStore = create<SearchStore>()(
  persist(
    (set) => ({
      query: '',
      sort: 'recent',
      isPanelOpen: false,
      setQuery: (query) => set({ query }),
      setSort: (sort) => set({ sort }),
      togglePanel: () => set((state) => ({ isPanelOpen: !state.isPanelOpen })),
    }),
    {
      name: 'search-storage',
      partialize: (state) => ({
        query: state.query,
        sort: state.sort,
      }),
    },
  ),
)
```

이렇게 하면 UI chrome 성격의 `isPanelOpen`은 재로드 후 복원하지 않고, 검색 조건만 유지할 수 있다.

## 3. version + migrate로 schema 바꾸기

persisted shape가 바뀌면 version을 올리고 migrate로 이전 구조를 현재 구조로 바꾼다.

```ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

type PositionStore = {
  position: { x: number; y: number }
  setPosition: (position: { x: number; y: number }) => void
}

export const usePositionStore = create<PositionStore>()(
  persist(
    (set) => ({
      position: { x: 0, y: 0 },
      setPosition: (position) => set({ position }),
    }),
    {
      name: 'position-storage',
      version: 1,
      migrate: (persisted: any, version) => {
        if (version === 0) {
          persisted.position = { x: persisted.x, y: persisted.y }
          delete persisted.x
          delete persisted.y
        }
        return persisted
      },
    },
  ),
)
```

핵심:

- rename이나 nested shape 변경은 `migrate`의 책임이다
- version mismatch를 "그냥 버린다" 대신 "살려서 올린다"는 선택지를 준다

## 4. nested object partial persistence에는 custom merge가 필요할 수 있다

nested object 일부만 저장하면 default shallow merge로 필드가 사라질 수 있다.

```ts
import { createStore } from 'zustand/vanilla'
import { persist } from 'zustand/middleware'
import createDeepMerge from '@fastify/deepmerge'

const deepMerge = createDeepMerge({ all: true })

type PositionStore = {
  position: { x: number; y: number }
  setPosition: (position: { x: number; y: number }) => void
}

export const positionStore = createStore<PositionStore>()(
  persist(
    (set) => ({
      position: { x: 0, y: 0 },
      setPosition: (position) => set({ position }),
    }),
    {
      name: 'position-storage',
      merge: (persisted, current) => deepMerge(current, persisted) as never,
    },
  ),
)
```

잘 맞는 경우:

- nested object 일부만 저장하는 경우
- shallow merge로 default field가 사라질 수 있는 경우

## 5. custom storage로 URL이나 다른 저장소에 붙이기

persist는 localStorage 전용이 아니라 storage adapter 패턴이다.

```ts
import { create } from 'zustand'
import { persist, createJSONStorage, type StateStorage } from 'zustand/middleware'

const hashStorage: StateStorage = {
  getItem: (key) => {
    const params = new URLSearchParams(location.hash.slice(1))
    const value = params.get(key) ?? ''
    return JSON.parse(value)
  },
  setItem: (key, newValue) => {
    const params = new URLSearchParams(location.hash.slice(1))
    params.set(key, JSON.stringify(newValue))
    location.hash = params.toString()
  },
  removeItem: (key) => {
    const params = new URLSearchParams(location.hash.slice(1))
    params.delete(key)
    location.hash = params.toString()
  },
}

export const useShareStore = create()(
  persist(
    (set, get) => ({
      fishes: 0,
      addFish: () => set({ fishes: get().fishes + 1 }),
    }),
    {
      name: 'share-store',
      storage: createJSONStorage(() => hashStorage),
    },
  ),
)
```

이 패턴을 쓰면 URL hash/query, sessionStorage, IndexedDB, AsyncStorage를 같은 persist 설정 모델로 바꿔 끼울 수 있다.

## 6. SSR이나 async storage에서는 hydration readiness를 분리해서 다룬다

persisted state가 initial render에 꼭 필요하면 hydration 완료 전에는 loading/fallback을 두는 편이 안전하다.

```tsx
import { useEffect, useState, type ReactNode } from 'react'
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

type AuthStore = {
  token: string | null
  setToken: (token: string | null) => void
}

export const useAuthStore = create<AuthStore>()(
  persist(
    (set) => ({
      token: null,
      setToken: (token) => set({ token }),
    }),
    {
      name: 'auth-storage',
      skipHydration: true,
    },
  ),
)

export function useHydration() {
  const [hydrated, setHydrated] = useState(false)

  useEffect(() => {
    const unsubHydrate = useAuthStore.persist.onHydrate(() => setHydrated(false))
    const unsubFinish = useAuthStore.persist.onFinishHydration(() =>
      setHydrated(true),
    )

    useAuthStore.persist.rehydrate()
    setHydrated(useAuthStore.persist.hasHydrated())

    return () => {
      unsubHydrate()
      unsubFinish()
    }
  }, [])

  return hydrated
}

export function AuthGate({ children }: { children: ReactNode }) {
  const hydrated = useHydration()
  const token = useAuthStore((state) => state.token)

  if (!hydrated) return <p>Loading...</p>
  if (!token) return <p>Login required</p>
  return <>{children}</>
}
```

핵심:

- `skipHydration: true`로 자동 hydration 타이밍을 막는다
- `persist.rehydrate()`를 client 시점에 호출한다
- `hasHydrated`/listener로 UI gating을 분리한다

## 7. v5에서는 초기 state가 store 생성만으로 storage에 저장되지 않는다

운영상 주의점은 이것이다.

```ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

export const useCountStore = create(
  persist(
    () => ({
      count: 0,
    }),
    {
      name: 'count',
    },
  ),
)
```

v5 기준으로는 위 store를 "만들었다"는 사실만으로 storage에 초기 state가 자동 기록되지는 않는다. 저장을 기대한다면 실제 state transition이나 명시적 state 설정 시점을 기준으로 생각하는 편이 안전하다.
