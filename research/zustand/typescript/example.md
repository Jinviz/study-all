```md
sources:

- .ref/zustand/learn/guides/advanced-typescript.md
- .ref/zustand/learn/guides/auto-generating-selectors.md
- .ref/zustand/learn/guides/beginner-typescript.md

date: 2026.04.05
```

# Zustand TypeScript Patterns 예시 모음

이 문서는 `TypeScript Patterns` 주제를 예시 중심으로 다시 풀어쓴 것이다. 핵심은 "어떤 타입을 어디에 적을지", "어떤 helper로 반복을 줄일지", "middleware가 타입을 어떻게 바꾸는지"를 감으로 익히는 데 있다.

## 1. 가장 기본적인 typed store와 `initialState` 재사용

`typeof initialState`를 쓰면 reset 대상 shape를 따로 다시 적지 않아도 된다.

```ts
import { create } from 'zustand'

const initialState = {
  bears: 0,
  food: 'honey',
}

type BearState = typeof initialState & {
  increase: (by: number) => void
  reset: () => void
}

export const useBearStore = create<BearState>()((set) => ({
  ...initialState,
  increase: (by) => set((state) => ({ bears: state.bears + by })),
  reset: () => set(initialState),
}))
```

잘 맞는 경우:

- state 초기값과 reset 기준점이 같은 경우
- state field 타입을 한 군데에서만 관리하고 싶은 경우

## 2. `combine`과 `ExtractState`로 inference와 재사용을 함께 가져가기

`combine`은 state/action을 분리해 쓰기 편하고, `ExtractState`는 밖에서 그 타입을 다시 쓰기 좋다.

```ts
import { create, type ExtractState } from 'zustand'
import { combine } from 'zustand/middleware'

export const useBearStore = create(
  combine({ bears: 0, food: 'honey' }, (set) => ({
    increase: (by: number) =>
      set((state) => ({ bears: state.bears + by })),
    feed: (food: string) => set({ food }),
  })),
)

export type BearStoreState = ExtractState<typeof useBearStore>

function logBearState(state: BearStoreState) {
  console.log(state.bears, state.food)
}
```

주의점:

- `combine`은 편하지만 replace나 `Object.keys(get())` 같은 경계에서 타입이 다소 낙관적일 수 있다.

## 3. vanilla store가 많으면 bounded hook helper를 공통화할 수 있다

scoped store나 factory store가 많아지면 vanilla store마다 `useStore(store, selector)`를 반복하기보다 helper를 하나 두는 편이 낫다.

```ts
import { useStore, type StoreApi } from 'zustand'
import { createStore } from 'zustand/vanilla'

type ExtractState<S> = S extends { getState: () => infer X } ? X : never

const createBoundedUseStore = ((store) => (selector) =>
  useStore(store, selector)) as <S extends StoreApi<unknown>>(
  store: S,
) => {
  (): ExtractState<S>
  <T>(selector: (state: ExtractState<S>) => T): T
}

const bearStore = createStore<{
  bears: number
  increase: (by: number) => void
}>()((set) => ({
  bears: 0,
  increase: (by) => set((state) => ({ bears: state.bears + by })),
}))

export const useBearStore = createBoundedUseStore(bearStore)
```

이 패턴이 자연스러운 경우:

- vanilla store를 React에 반복 연결할 때
- store instance만 바꿔가며 같은 hook surface를 유지하고 싶을 때

## 4. selector 반복이 너무 많으면 `createSelectors` helper를 얹을 수 있다

공식 가이드는 selector를 버리는 대신, selector를 자동 생성하는 helper를 보여 준다.

```ts
import type { StoreApi, UseBoundStore } from 'zustand'

type WithSelectors<S> = S extends { getState: () => infer T }
  ? S & { use: { [K in keyof T]: () => T[K] } }
  : never

const createSelectors = <S extends UseBoundStore<StoreApi<object>>>(
  baseStore: S,
) => {
  const store = baseStore as WithSelectors<typeof baseStore>
  store.use = {}

  for (const key of Object.keys(store.getState())) {
    ;(store.use as any)[key] = () =>
      store((state) => state[key as keyof typeof state])
  }

  return store
}
```

사용 예시:

```ts
import { create } from 'zustand'

const useBearStoreBase = create<{
  bears: number
  increment: () => void
}>()((set) => ({
  bears: 0,
  increment: () => set((state) => ({ bears: state.bears + 1 })),
}))

const useBearStore = createSelectors(useBearStoreBase)

const bears = useBearStore.use.bears()
const increment = useBearStore.use.increment()
```

## 5. slice + middleware가 섞이면 `StateCreator` mutator tuple을 맞춰야 한다

slice가 단순할 때는 `StateCreator<MyState, [], [], MySlice>`지만, middleware가 들어오면 mutator 슬롯도 같이 바뀐다.

```ts
import { create, type StateCreator } from 'zustand'
import { devtools } from 'zustand/middleware'

interface BearSlice {
  bears: number
  addBear: () => void
}

interface FishSlice {
  fishes: number
  addFish: () => void
}

type JungleStore = BearSlice & FishSlice

const createBearSlice: StateCreator<
  JungleStore,
  [['zustand/devtools', never]],
  [],
  BearSlice
> = (set) => ({
  bears: 0,
  addBear: () =>
    set((state) => ({ bears: state.bears + 1 }), undefined, 'bear/addBear'),
})

const createFishSlice: StateCreator<
  JungleStore,
  [['zustand/devtools', never]],
  [],
  FishSlice
> = (set) => ({
  fishes: 0,
  addFish: () =>
    set((state) => ({ fishes: state.fishes + 1 }), undefined, 'fish/addFish'),
})

export const useJungleStore = create<JungleStore>()(
  devtools((...args) => ({
    ...createBearSlice(...args),
    ...createFishSlice(...args),
  })),
)
```

핵심은 "middleware를 붙였으면 slice 타입도 그 stack을 알아야 한다"는 점이다.

## 6. dynamic `replace` flag는 `setState` 시그니처에서 그대로 빌려오는 편이 안전하다

```ts
const replaceFlag = Math.random() > 0.5

const args = [{ bears: 5 }, replaceFlag] as Parameters<
  typeof useBearStore.setState
>

useBearStore.setState(...args)
```

직접 튜플 타입을 다시 적기보다, store가 이미 가진 `setState` 시그니처를 재사용하는 방식이다.
