```md
sources:

- .ref/zustand/reference/apis/create-store.md
- .ref/zustand/reference/hooks/use-store.md
- .ref/zustand/reference/middlewares/subscribe-with-selector.md
- .ref/zustand/learn/guides/connect-to-state-with-url-hash.md

date: 2026.04.05
```

# Zustand Vanilla Stores & External Integration 예시 모음

이 문서는 vanilla store를 "React 밖에서 먼저 존재하는 상태"로 보고, 이를 React와 외부 시스템에 어떻게 연결하는지 예시 중심으로 정리한 것이다.

## 1. React 밖에서 store를 만들고, React 안에서 `useStore`로 읽기

가장 기본형은 module-level store instance를 만들고, 컴포넌트는 selector로만 소비하는 방식이다.

```tsx
import { createStore } from 'zustand/vanilla'
import { useStore } from 'zustand'

type PlayerState = {
  playing: boolean
  currentTime: number
}

type PlayerActions = {
  play: () => void
  pause: () => void
  seek: (time: number) => void
}

type PlayerStore = PlayerState & PlayerActions

const playerStore = createStore<PlayerStore>()((set) => ({
  playing: false,
  currentTime: 0,
  play: () => set({ playing: true }),
  pause: () => set({ playing: false }),
  seek: (time) => set({ currentTime: time }),
}))

function PlayerControls() {
  const playing = useStore(playerStore, (state) => state.playing)
  const play = useStore(playerStore, (state) => state.play)
  const pause = useStore(playerStore, (state) => state.pause)

  return playing ? (
    <button onClick={pause}>Pause</button>
  ) : (
    <button onClick={play}>Play</button>
  )
}
```

이 구조의 장점:

- React 밖 코드도 같은 `playerStore`를 바로 쓸 수 있다
- 컴포넌트는 store 생성 책임 없이 selector 소비만 한다

## 2. 외부 이벤트를 store에 연결하는 패턴

vanilla store는 DOM listener나 custom event handler에서 바로 사용할 수 있다.

```ts
window.addEventListener('keydown', (event) => {
  if (event.key === ' ') {
    const { playing, play, pause } = playerStore.getState()
    playing ? pause() : play()
  }
})

const media = document.querySelector('audio') as HTMLAudioElement

media.addEventListener('timeupdate', () => {
  playerStore.getState().seek(media.currentTime)
})
```

핵심:

- 외부 이벤트는 `getState()`로 action을 호출한다
- React 컴포넌트가 없어도 store는 계속 살아 있다

## 3. keyed vanilla store로 탭별 독립 상태 만들기

탭마다 다른 store instance를 써야 하면 factory + `Map` 캐시가 기본 패턴이다.

```tsx
import { useState } from 'react'
import { createStore } from 'zustand/vanilla'
import { useStore } from 'zustand'

type CounterStore = {
  count: number
  increment: () => void
}

const createCounterStore = () =>
  createStore<CounterStore>()((set) => ({
    count: 0,
    increment: () => set((state) => ({ count: state.count + 1 })),
  }))

const stores = new Map<string, ReturnType<typeof createCounterStore>>()

const getOrCreateCounterStore = (key: string) => {
  if (!stores.has(key)) {
    stores.set(key, createCounterStore())
  }
  return stores.get(key)!
}

function Tabs() {
  const [tabKey, setTabKey] = useState('tab-1')
  const counter = useStore(getOrCreateCounterStore(tabKey), (state) => state)

  return (
    <>
      <button onClick={() => setTabKey('tab-1')}>Tab 1</button>
      <button onClick={() => setTabKey('tab-2')}>Tab 2</button>
      <button onClick={() => setTabKey('tab-3')}>Tab 3</button>
      <button onClick={counter.increment}>{counter.count}</button>
    </>
  )
}
```

잘 맞는 경우:

- 탭, 패널, 문서, 다중 에디터처럼 key별로 상태가 분리돼야 할 때

## 4. scoped store로 widget 인스턴스를 격리하기

동일 컴포넌트를 여러 번 렌더하되 각 인스턴스가 독립 store를 가져야 하면 context provider 안에서 store를 만든다.

```tsx
import { createContext, useContext, useState, type ReactNode } from 'react'
import { createStore } from 'zustand/vanilla'
import { useStore } from 'zustand'

type CursorStore = {
  x: number
  y: number
  setPosition: (x: number, y: number) => void
}

const createCursorStore = () =>
  createStore<CursorStore>()((set) => ({
    x: 0,
    y: 0,
    setPosition: (x, y) => set({ x, y }),
  }))

const CursorStoreContext = createContext<ReturnType<
  typeof createCursorStore
> | null>(null)

function CursorStoreProvider({ children }: { children: ReactNode }) {
  const [store] = useState(() => createCursorStore())
  return (
    <CursorStoreContext.Provider value={store}>
      {children}
    </CursorStoreContext.Provider>
  )
}

function useCursorStore<T>(selector: (state: CursorStore) => T) {
  const store = useContext(CursorStoreContext)
  if (!store) throw new Error('Missing CursorStoreProvider')
  return useStore(store, selector)
}
```

이 패턴은 같은 widget을 여러 개 띄우되, 각 widget이 서로의 상태를 오염시키면 안 될 때 적합하다.

## 5. `subscribeWithSelector`로 외부 subscriber를 좁게 만들기

외부 subscriber가 일부 field만 필요하다면 selector 구독을 쓰는 편이 낫다.

```ts
import { createStore } from 'zustand/vanilla'
import { subscribeWithSelector } from 'zustand/middleware'

type SearchStore = {
  query: string
  page: number
  setQuery: (query: string) => void
  nextPage: () => void
}

const searchStore = createStore<SearchStore>()(
  subscribeWithSelector((set) => ({
    query: '',
    page: 1,
    setQuery: (query) => set({ query, page: 1 }),
    nextPage: () => set((state) => ({ page: state.page + 1 })),
  })),
)

searchStore.subscribe(
  (state) => state.query,
  (query) => {
    console.log('query changed', query)
  },
)

searchStore.subscribe(
  (state) => state.page,
  (page) => {
    console.log('page changed', page)
  },
)
```

이렇게 하면 analytics/logger/imperative adapter가 전체 state 변화에 매번 반응하지 않아도 된다.

## 6. URL hash를 storage처럼 붙이는 패턴

공식 가이드는 URL sync를 store 로직이 아니라 persist storage 교체로 푼다.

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

의미:

- URL을 또 하나의 persistence backend로 취급한다
- local storage, query parameter, hash를 같은 추상화 아래에서 바꿔 끼울 수 있다
