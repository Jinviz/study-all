```md
sources:

- .ref/zustand/learn/guides/testing.md
- .ref/zustand/learn/guides/how-to-reset-state.md
- .ref/zustand/learn/guides/event-handler-in-pre-react-18.md

date: 2026.04.05
```

# Zustand Testing & Operational Practices 예시 모음

이 문서는 Zustand store를 테스트하고 운영 시점에 reset/격리하는 패턴을 예시 중심으로 다시 묶은 것이다.

## 1. 테스트용 reset registry 패턴

module singleton store를 쓰는 앱이라면 테스트 종료마다 모든 store를 초기화하는 인프라가 먼저 필요하다.

```ts
// __mocks__/zustand.ts
import { act } from '@testing-library/react'
import type * as ZustandTypes from 'zustand'
export * from 'zustand'

const { create: actualCreate, createStore: actualCreateStore } =
  jest.requireActual<typeof ZustandTypes>('zustand')

export const storeResetFns = new Set<() => void>()

const createUncurried = <T,>(stateCreator: ZustandTypes.StateCreator<T>) => {
  const store = actualCreate(stateCreator)
  const initialState = store.getInitialState()

  storeResetFns.add(() => {
    store.setState(initialState, true)
  })

  return store
}

export const create = ((stateCreator: ZustandTypes.StateCreator<unknown>) => {
  return typeof stateCreator === 'function'
    ? createUncurried(stateCreator)
    : createUncurried
}) as typeof ZustandTypes.create

afterEach(() => {
  act(() => {
    storeResetFns.forEach((resetFn) => resetFn())
  })
})
```

핵심:

- store 생성 시 initial state를 캡처한다
- `afterEach`에서 모든 store를 `replace = true`로 초기화한다

## 2. store 내부 `reset` action 패턴

개별 store도 운영 시점에 스스로 초기화할 수 있으면 편하다.

```ts
import { create } from 'zustand'

type DraftStore = {
  title: string
  body: string
  setTitle: (title: string) => void
  setBody: (body: string) => void
  reset: () => void
}

export const useDraftStore = create<DraftStore>()((set, _get, store) => ({
  title: '',
  body: '',
  setTitle: (title) => set({ title }),
  setBody: (body) => set({ body }),
  reset: () => set(store.getInitialState(), true),
}))
```

이 패턴은 테스트뿐 아니라 logout, route teardown, editor reset에도 그대로 쓸 수 있다.

## 3. component 테스트는 사용자 상호작용 기준으로 쓴다

```tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'

import { Counter } from './counter'

test('button click increments counter', async () => {
  const user = userEvent.setup()

  render(<Counter />)

  expect(await screen.findByText(/^1$/)).toBeInTheDocument()

  await user.click(await screen.findByRole('button', { name: /one up/i }))

  expect(await screen.findByText(/^2$/)).toBeInTheDocument()
})
```

포인트:

- UI는 RTL로 렌더한다
- user event로 상호작용을 발생시킨다
- 구현 세부보다 화면 결과를 본다

## 4. store 테스트는 state 자체를 직접 assert할 수 있다

같은 흐름을 store 관점으로 검증할 수도 있다.

```tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'

import { Counter } from './counter'
import { useCounterStore } from '../../stores/use-counter-store'

test('click updates bound store state', async () => {
  const user = userEvent.setup()

  render(<Counter />)

  expect(useCounterStore.getState().count).toBe(1)

  await user.click(await screen.findByRole('button', { name: /one up/i }))

  expect(useCounterStore.getState().count).toBe(2)
})
```

잘 맞는 경우:

- action이 실제 store state를 어떻게 바꾸는지 명시적으로 보고 싶을 때
- UI assert와 store assert를 함께 두고 싶을 때

## 5. context-scoped store는 wrapper에서 instance를 주입한다

scoped store는 테스트마다 독립 instance를 직접 넣는 편이 자연스럽다.

```tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'

import { CounterWithContext } from './counter-with-context'
import {
  CounterStoreContext,
  createCounterStore,
} from '../../contexts/use-counter-store-context'

const renderWithStore = (store: ReturnType<typeof createCounterStore>) => {
  return render(<CounterWithContext />, {
    wrapper: ({ children }) => (
      <CounterStoreContext.Provider value={store}>
        {children}
      </CounterStoreContext.Provider>
    ),
  })
}

test('context store increments independently', async () => {
  const user = userEvent.setup()
  const store = createCounterStore()

  renderWithStore(store)

  expect(store.getState().count).toBe(1)

  await user.click(await screen.findByRole('button', { name: /one up/i }))

  expect(store.getState().count).toBe(2)
})
```

의미:

- 테스트가 store identity를 직접 소유한다
- singleton leak 없이 케이스별 seed state를 줄 수 있다

## 6. pre-React 18 외부 callback에서는 batching을 의식한다

React event handler 밖에서 action을 호출하는 코드가 있다면, pre-React 18 환경에서는 batching 처리까지 같이 봐야 한다.

```tsx
import { unstable_batchedUpdates } from 'react-dom'
import { create } from 'zustand'

const useFishStore = create((set) => ({
  fishes: 0,
  increaseFishes: () => set((state) => ({ fishes: state.fishes + 1 })),
}))

const nonReactCallback = () => {
  unstable_batchedUpdates(() => {
    useFishStore.getState().increaseFishes()
  })
}
```

잘 맞는 경우:

- DOM listener, websocket callback, timer, third-party SDK callback에서 action을 호출할 때
- 아직 React 18 미만 환경을 지원할 때
