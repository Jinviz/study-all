```md
sources:

- .ref/zustand/learn/guides/initialize-state-with-props.md
- .ref/zustand/learn/guides/nextjs.md
- .ref/zustand/learn/guides/ssr-and-hydration.md
- .ref/zustand/reference/hooks/use-store.md

date: 2026.04.05
```

# Zustand SSR, Next.js & Initialization 예시 모음

이 문서는 `SSR, Next.js & Initialization` 주제를 예시 중심으로 다시 풀어쓴 것이다. 핵심은 "store를 어디서 만들고", "어디까지 유지하고", "서버 데이터와 어떻게 같은 초기값으로 맞출지"를 감으로 익히는 데 있다.

## 1. App Router 기본형: `createStore` factory + client provider

Next.js 공식 예시는 React-bound singleton 대신 vanilla store factory를 만들고, client provider 안에서 한 번만 생성한다.

```ts
// src/stores/counter-store.ts
import { createStore } from 'zustand/vanilla'

export type CounterState = {
  count: number
}

export type CounterActions = {
  incrementCount: () => void
  decrementCount: () => void
}

export type CounterStore = CounterState & CounterActions

export const defaultInitState: CounterState = {
  count: 0,
}

export const createCounterStore = (
  initState: CounterState = defaultInitState,
) =>
  createStore<CounterStore>()((set) => ({
    ...initState,
    incrementCount: () => set((state) => ({ count: state.count + 1 })),
    decrementCount: () => set((state) => ({ count: state.count - 1 })),
  }))
```

```tsx
// src/providers/counter-store-provider.tsx
'use client'

import { createContext, useContext, useState, type ReactNode } from 'react'
import { useStore } from 'zustand'

import { createCounterStore, type CounterStore } from '@/stores/counter-store'

type CounterStoreApi = ReturnType<typeof createCounterStore>

const CounterStoreContext = createContext<CounterStoreApi | undefined>(
  undefined,
)

export function CounterStoreProvider({ children }: { children: ReactNode }) {
  const [store] = useState(() => createCounterStore())

  return (
    <CounterStoreContext.Provider value={store}>
      {children}
    </CounterStoreContext.Provider>
  )
}

export function useCounterStore<T>(selector: (state: CounterStore) => T) {
  const store = useContext(CounterStoreContext)
  if (!store) throw new Error('Missing CounterStoreProvider')
  return useStore(store, selector)
}
```

포인트:

- provider는 client component여야 한다
- `useState(() => createCounterStore())`로 client rerender 중 재생성을 막는다
- consumer는 `useStore(store, selector)`로 읽는다

## 2. 서버에서 계산한 초기값을 store에 넣고 싶다면 props 주입으로 맞춘다

hydration mismatch를 피하려면 서버와 클라이언트가 같은 초기 snapshot을 써야 한다. 그럴 때 props 기반 초기화가 가장 직접적이다.

```tsx
// src/providers/counter-store-provider.tsx
'use client'

import { createContext, useContext, useState, type ReactNode } from 'react'
import { useStore } from 'zustand'

import {
  createCounterStore,
  type CounterState,
  type CounterStore,
} from '@/stores/counter-store'

type CounterStoreApi = ReturnType<typeof createCounterStore>

const CounterStoreContext = createContext<CounterStoreApi | undefined>(
  undefined,
)

export function CounterStoreProvider({
  children,
  initialState,
}: {
  children: ReactNode
  initialState: CounterState
}) {
  const [store] = useState(() => createCounterStore(initialState))

  return (
    <CounterStoreContext.Provider value={store}>
      {children}
    </CounterStoreContext.Provider>
  )
}

export function useCounterStore<T>(selector: (state: CounterStore) => T) {
  const store = useContext(CounterStoreContext)
  if (!store) throw new Error('Missing CounterStoreProvider')
  return useStore(store, selector)
}
```

```tsx
// src/app/page.tsx
import { CounterStoreProvider } from '@/providers/counter-store-provider'
import { CounterPage } from '@/components/counter-page'

export default async function Page() {
  const initialCount = 42

  return (
    <CounterStoreProvider initialState={{ count: initialCount }}>
      <CounterPage />
    </CounterStoreProvider>
  )
}
```

핵심은 "서버에서 구한 값"을 provider props로 넘겨, client가 같은 값으로 store를 다시 만들게 하는 데 있다.

## 3. layout scope냐 page scope냐가 reset 정책을 결정한다

store 유지 범위는 provider를 어디에 두는지로 결정된다.

앱 전체에서 유지하고 싶을 때:

```tsx
// src/app/layout.tsx
import { CounterStoreProvider } from '@/providers/counter-store-provider'

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body>
        <CounterStoreProvider>{children}</CounterStoreProvider>
      </body>
    </html>
  )
}
```

route마다 새로 만들고 싶을 때:

```tsx
// src/app/dashboard/page.tsx
import { CounterStoreProvider } from '@/providers/counter-store-provider'
import { DashboardPage } from '@/components/dashboard-page'

export default function DashboardRoute() {
  return (
    <CounterStoreProvider>
      <DashboardPage />
    </CounterStoreProvider>
  )
}
```

layout scope는 navigation 간 상태 유지에, page scope는 route 진입 시 초기화에 더 잘 맞는다.

## 4. RSC에서 직접 store를 읽거나 쓰지 않는 쪽이 안전하다

피해야 하는 패턴:

```tsx
// src/stores/counter-store.ts
export const counterStore = createCounterStore()
```

```tsx
// server component
import { counterStore } from '@/stores/counter-store'

export default function Page() {
  const count = counterStore.getState().count
  return <div>{count}</div>
}
```

이 방식은 request 간 공유와 RSC/client boundary 혼선을 만들 수 있다.

대신:

- server component는 데이터를 계산하거나 fetch한다
- client provider에 props로 넘긴다
- 실제 store read/write는 client component에서만 수행한다

## 5. hydration mismatch를 부르는 초기화 예시

나쁜 예시:

```ts
const createClockStore = () =>
  createStore<{ now: number }>()(() => ({
    now: Date.now(),
  }))
```

이렇게 하면 서버 렌더 시점과 클라이언트 hydration 시점의 `Date.now()`가 달라질 수 있다.

더 안전한 방향:

```tsx
// server component
const serverNow = Date.now()
return <ClockProvider initialState={{ now: serverNow }} />
```

또는:

- hydration 이후 effect에서 client-only 값을 넣는다
- render 단계에서 `window`, `matchMedia`, random 값을 직접 읽지 않는다
