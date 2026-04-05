```md
sources:

- .ref/zustand/learn/getting-started/introduction.md
- .ref/zustand/learn/guides/flux-inspired-practice.md
- .ref/zustand/learn/guides/how-to-reset-state.md
- .ref/zustand/learn/guides/immutable-state-and-merging.md
- .ref/zustand/reference/apis/create.md
- .ref/zustand/reference/apis/create-store.md
- .ref/zustand/reference/hooks/use-store.md

date: 2026.04.05
```

# Zustand Store Creation & Core APIs 예시 모음

이 문서는 `Store Creation & Core APIs` 주제를 예시 중심으로 다시 풀어쓴 것이다. 핵심은 "어떤 생성 entrypoint를 고를지", "selector와 imperative API를 어떻게 함께 쓸지", "merge와 replace를 언제 구분할지"를 감으로 익히는 데 있다.

## 1. `create`로 bound store를 바로 만들 때의 기본형

React 안에서 바로 읽고 쓸 전역 shared state라면 `create`가 가장 짧다. selector로 상태와 action을 따로 읽고, 필요하면 hook에 붙은 imperative API도 함께 쓸 수 있다.

```tsx
import { create } from 'zustand'

type SearchState = {
  query: string
  page: number
}

type SearchActions = {
  setQuery: (query: string) => void
  nextPage: () => void
}

export const useSearchStore = create<SearchState & SearchActions>()(
  (set, get) => ({
    query: '',
    page: 1,
    setQuery: (query) => set({ query, page: 1 }),
    nextPage: () => set({ page: get().page + 1 }),
  }),
)

function SearchToolbar() {
  const query = useSearchStore((state) => state.query)
  const setQuery = useSearchStore((state) => state.setQuery)

  return (
    <input
      value={query}
      onChange={(event) => setQuery(event.target.value)}
    />
  )
}

function Pager() {
  const page = useSearchStore((state) => state.page)
  const nextPage = useSearchStore((state) => state.nextPage)

  return <button onClick={nextPage}>Page {page}</button>
}

// React 밖에서도 현재 store API에 접근할 수 있다.
window.addEventListener('keydown', (event) => {
  if (event.key === 'Escape') {
    useSearchStore.setState({ query: '', page: 1 })
  }
})
```

포인트:

- `create`는 hook과 store API를 한 번에 준다.
- component에서는 selector로 필요한 조각만 읽고, 외부 이벤트에서는 `useSearchStore.setState(...)` 같은 imperative API를 사용할 수 있다.

## 2. `createStore` + `useStore`는 store identity를 분리하고 싶을 때 쓴다

store를 instance로 먼저 만들면 같은 로직을 여러 개의 독립 store로 복제하거나, React 밖과 안에서 같은 store를 공유하기 쉬워진다.

```tsx
import { createStore } from 'zustand/vanilla'
import { useStore } from 'zustand'

type CounterState = { count: number }
type CounterActions = {
  increment: () => void
  reset: () => void
}

type CounterStore = CounterState & CounterActions

const createCounterStore = (initialCount: number) =>
  createStore<CounterStore>()((set, _get, store) => ({
    count: initialCount,
    increment: () => set((state) => ({ count: state.count + 1 })),
    reset: () => set(store.getInitialState(), true),
  }))

const leftCounterStore = createCounterStore(0)
const rightCounterStore = createCounterStore(10)

function CounterPanel({ store }: { store: ReturnType<typeof createCounterStore> }) {
  const count = useStore(store, (state) => state.count)
  const increment = useStore(store, (state) => state.increment)
  const reset = useStore(store, (state) => state.reset)

  return (
    <div>
      <strong>{count}</strong>
      <button onClick={increment}>+</button>
      <button onClick={reset}>reset</button>
    </div>
  )
}

export default function App() {
  return (
    <>
      <CounterPanel store={leftCounterStore} />
      <CounterPanel store={rightCounterStore} />
    </>
  )
}
```

이 패턴이 자연스러운 경우:

- widget마다 독립된 store instance가 필요할 때
- store를 test fixture처럼 직접 만들고 넘기고 싶을 때
- React 밖 코드와 React 컴포넌트가 같은 store instance를 공유해야 할 때

## 3. `getInitialState`는 reset baseline과 첫 snapshot seed로 쓸 수 있다

문서 예시는 `getInitialState()`를 첫 render seed와 reset 기준점 둘 다에 사용한다.

```ts
import { create } from 'zustand'

type DraftStore = {
  title: string
  body: string
  reset: () => void
}

export const useDraftStore = create<DraftStore>()((set, _get, store) => ({
  title: '',
  body: '',
  reset: () => set(store.getInitialState(), true),
}))
```

이 예시에서 `reset`은 초기 state snapshot 전체로 되돌린다. `replace = true`를 함께 주는 이유는 "초기 snapshot으로 완전히 되돌린다"는 의도를 명시하기 위해서다.

## 4. shallow merge와 replace를 섞어 쓰는 기준

top-level object field를 일부만 바꿀 때는 shallow merge가 편하다. primitive나 array처럼 값 전체가 state인 경우에는 replace가 더 맞다.

```ts
import { createStore } from 'zustand/vanilla'

type FiltersStore = {
  query: string
  sort: 'recent' | 'relevant'
}

const filtersStore = createStore<FiltersStore>()(() => ({
  query: '',
  sort: 'recent',
}))

filtersStore.setState({ query: 'zustand' })
// 결과: { query: 'zustand', sort: 'recent' }

const cursorStore = createStore<number>()(() => 0)
cursorStore.setState(120, true)
// primitive state는 merge 대상이 없으므로 replace가 더 명확하다
```

실무적으로는 이렇게 보면 된다:

- object store의 부분 갱신: `set({ ...patch })`
- nested object 갱신: 내부 spread를 직접 작성
- primitive/array 전체 교체: `setState(next, true)`
- 전체 reset: `set(store.getInitialState(), true)`

## 5. selector 결과를 직접 mutate하면 안 된다

troubleshooting 예시의 핵심은 "읽은 값을 바꾸는 것"이 아니라 "새 snapshot을 만들어 `set`으로 넘기는 것"이다.

```tsx
const person = usePersonStore((state) => state)
const setPerson = usePersonStore((state) => state.setPerson)

person.firstName = 'Ada'
// 잘못된 패턴: 이전 render에서 받은 snapshot을 직접 변경

setPerson({ ...person, firstName: 'Ada' })
// 올바른 패턴: 새 객체를 만들어 set으로 전달
```

Zustand의 core API는 작지만, 이 규칙 하나는 분명하다. 읽기는 selector와 snapshot, 쓰기는 `set`/`setState`다.
