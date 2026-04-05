```md
sources:

- .ref/zustand/index.md
- .ref/zustand/learn/getting-started/introduction.md
- .ref/zustand/learn/getting-started/comparison.md
- .ref/zustand/learn/guides/flux-inspired-practice.md
- .ref/zustand/learn/guides/nextjs.md
- .ref/zustand/reference/apis/create.md
- .ref/zustand/reference/apis/create-store.md
- .ref/zustand/reference/hooks/use-store.md
- .ref/zustand/reference/previous-versions/zustand-v3-create-context.md

date: 2026.04.05
```

# Zustand State Model 예시 모음

이 문서는 `State Model & Tradeoffs` 주제를 예시 중심으로 다시 풀어쓴 것이다. 핵심은 "언제 providerless store로 충분한지"와 "언제 scoped store로 경계를 세워야 하는지"를 감으로 익히는 데 있다.

## 1. 가장 기본적인 providerless store

Zustand가 가장 강한 순간은 app shell 수준의 공용 mutable state를 매우 짧게 선언할 때다.

```ts
import { create } from 'zustand'

type AppShellState = {
  sidebarOpen: boolean
  activeWorkspaceId: string | null
}

type AppShellActions = {
  toggleSidebar: () => void
  setActiveWorkspaceId: (id: string | null) => void
}

export const useAppShellStore = create<AppShellState & AppShellActions>()(
  (set) => ({
    sidebarOpen: false,
    activeWorkspaceId: null,
    toggleSidebar: () =>
      set((state) => ({ sidebarOpen: !state.sidebarOpen })),
    setActiveWorkspaceId: (id) => set({ activeWorkspaceId: id }),
  }),
)
```

컴포넌트에서는 selector로 필요한 조각만 읽는다.

```tsx
function ShellHeader() {
  const sidebarOpen = useAppShellStore((state) => state.sidebarOpen)
  const toggleSidebar = useAppShellStore((state) => state.toggleSidebar)

  return (
    <button aria-pressed={sidebarOpen} onClick={toggleSidebar}>
      Toggle sidebar
    </button>
  )
}
```

잘 맞는 경우:

- layout shell, session, editor mode, global filter처럼 여러 feature가 함께 읽는 상태
- React 밖 imperative 접근이 필요해도 같은 store API를 재사용할 수 있는 경우

## 2. providerless로 시작하면 안 되는 경우: scoped store

요청 단위, 탭 단위, widget 인스턴스 단위로 store가 분리돼야 하면 singleton 대신 factory를 만들고 Context로 주입한다.

```tsx
'use client'

import { createContext, useContext, useRef, type ReactNode } from 'react'
import { createStore, useStore } from 'zustand'

type CounterState = { count: number }
type CounterActions = {
  increment: () => void
}
type CounterStore = CounterState & CounterActions

const createCounterStore = (initialCount = 0) =>
  createStore<CounterStore>()((set) => ({
    count: initialCount,
    increment: () => set((state) => ({ count: state.count + 1 })),
  }))

const CounterStoreContext =
  createContext<ReturnType<typeof createCounterStore> | null>(null)

export function CounterStoreProvider({
  initialCount,
  children,
}: {
  initialCount: number
  children: ReactNode
}) {
  const storeRef = useRef<ReturnType<typeof createCounterStore> | null>(null)
  if (storeRef.current === null) {
    storeRef.current = createCounterStore(initialCount)
  }
  return (
    <CounterStoreContext.Provider value={storeRef.current}>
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

이 패턴이 필요한 상황:

- Next.js request별 초기값이 다를 때
- 같은 widget을 여러 번 렌더하면서 서로 독립 상태가 필요할 때
- route 전환 시 store를 폐기/재생성해야 할 때

## 3. Redux에서 옮겨오는 팀을 위한 절충형 예시

Zustand 기본 패턴은 colocated actions지만, reducer/dispatch 감각을 유지한 채 옮길 수도 있다.

```ts
import { create } from 'zustand'

type CounterState = { count: number }
type CounterAction =
  | { type: 'increment'; by?: number }
  | { type: 'decrement'; by?: number }

type CounterStore = CounterState & {
  dispatch: (action: CounterAction) => void
}

const reducer = (state: CounterState, action: CounterAction): CounterState => {
  switch (action.type) {
    case 'increment':
      return { count: state.count + (action.by ?? 1) }
    case 'decrement':
      return { count: state.count - (action.by ?? 1) }
  }
}

export const useCounterStore = create<CounterStore>()((set) => ({
  count: 0,
  dispatch: (action) => set((state) => reducer(state, action)),
}))
```

이 접근은 migration 완충재로는 좋지만, 모든 store를 Redux처럼 다시 감싸기 시작하면 Zustand를 쓰는 이점이 줄어든다.

## 4. 같은 문제를 다른 라이브러리로 보면 모델 차이가 더 선명하다

### Zustand: 단일 store에서 selector로 slice를 고른다

```ts
const useCountStore = create<{
  count: number
  increment: () => void
}>()((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
}))
```

### Jotai: atom 하나가 상태 단위다

```ts
import { atom } from 'jotai'

export const countAtom = atom(0)
```

### Valtio: proxy를 직접 mutate한다

```ts
import { proxy } from 'valtio'

export const counterState = proxy({ count: 0 })
counterState.count += 1
```

### Recoil: key를 가진 atom을 provider 아래에서 쓴다

```ts
import { atom } from 'recoil'

export const countAtom = atom({
  key: 'count',
  default: 0,
})
```

읽는 단위가 `store slice`인지, `atom`인지, `proxy property`인지가 곧 각 라이브러리의 mental model 차이다.

## 5. 빠른 선택 가이드

| 상황 | 더 자연스러운 선택 |
| --- | --- |
| 앱 전역 session/layout/editor shell 상태 | Zustand |
| 요청별 초기화, subtree 격리, widget별 독립 store | Zustand + `createStore` + Context |
| 작은 shared state를 atom 단위로 조합 | Jotai/Recoil 계열 |
| mutable proxy와 property-level 반응성이 더 편함 | Valtio |
| reducer/dispatch 규율과 action 형태가 중요한 팀 | Redux 또는 Zustand의 redux-like 패턴 |
