```md
sources:

- .ref/zustand/learn/guides/beginner-typescript.md
- .ref/zustand/learn/guides/prevent-rerenders-with-use-shallow.md
- .ref/zustand/reference/apis/create-with-equality-fn.md
- .ref/zustand/reference/apis/shallow.md
- .ref/zustand/reference/hooks/use-shallow.md
- .ref/zustand/reference/hooks/use-store-with-equality-fn.md
- .ref/zustand/reference/index.md
- .ref/zustand/reference/migrations/migrating-to-v5.md

date: 2026.04.05
```

# Zustand Selectors, Equality & Render Optimization 예시 모음

이 문서는 `Selectors, Equality & Render Optimization` 주제를 예시 중심으로 다시 풀어쓴 것이다. 핵심은 "selector 결과를 얼마나 안정적으로 만들지", "shallow 비교를 어디까지 믿을지", "언제 `traditional` 계열로 넘어갈지"를 감으로 익히는 데 있다.

## 1. 여러 필드를 한 번에 읽을 때는 `useShallow`가 기본 패턴이다

object나 tuple을 selector에서 바로 만들면 호출마다 새 참조가 생긴다. shallow equal이면 같은 의미로 취급하고 싶을 때 `useShallow`를 감싼다.

```tsx
import { create } from 'zustand'
import { useShallow } from 'zustand/react/shallow'

type BearStore = {
  bears: number
  food: number
  feed: () => void
}

const useBearStore = create<BearStore>()((set) => ({
  bears: 2,
  food: 10,
  feed: () => set((state) => ({ food: state.food - 1 })),
}))

function BearSummary() {
  const { bears, food } = useBearStore(
    useShallow((state) => ({
      bears: state.bears,
      food: state.food,
    })),
  )

  return (
    <p>
      bears: {bears}, food: {food}
    </p>
  )
}
```

잘 맞는 경우:

- object/array로 여러 필드를 묶어 읽을 때
- selector 결과가 shallow equal이면 같은 화면 의미라고 볼 수 있을 때

## 2. v5에서는 tuple selector도 stable reference를 의식해야 한다

예전에는 흔했던 배열 selector가 v5에서는 loop 원인이 될 수 있다. `useShallow`가 가장 직접적인 보정 수단이다.

```tsx
import { create } from 'zustand'
import { useShallow } from 'zustand/react/shallow'

const useSearchStore = create<{
  searchValue: string
  setSearchValue: (value: string) => void
}>()((set) => ({
  searchValue: '',
  setSearchValue: (searchValue) => set({ searchValue }),
}))

function SearchBox() {
  const [searchValue, setSearchValue] = useSearchStore(
    useShallow((state) => [state.searchValue, state.setSearchValue]),
  )

  return (
    <input
      value={searchValue}
      onChange={(event) => setSearchValue(event.target.value)}
    />
  )
}
```

핵심은 배열 자체가 아니라 "새 배열 참조를 매번 반환한다"는 점이다.

## 3. fallback 함수도 selector 안에서 새로 만들면 불안정하다

문서의 두 번째 v5 예시는 function fallback이 문제라는 점을 보여 준다.

```ts
const FALLBACK_ACTION = () => {}

const action = useMainStore((state) => {
  return state.action ?? FALLBACK_ACTION
})
```

이렇게 하면 selector가 새 함수를 만들지 않으므로 참조가 안정적이다.

피해야 하는 패턴:

```ts
const action = useMainStore((state) => state.action ?? (() => {}))
```

## 4. `shallow`는 flat 결과에는 좋지만 nested 결과에는 deep compare가 아니다

```ts
import { shallow } from 'zustand/shallow'

shallow(
  { bears: 1, food: 2 },
  { bears: 1, food: 2 },
) // true

shallow(
  { bears: 1, meta: { food: 2 } },
  { bears: 1, meta: { food: 2 } },
) // false
```

이 차이 때문에 selector 결과를 설계할 때는 "flat summary를 뽑을지", "nested 구조 전체를 넘길지"가 바로 렌더링 전략이 된다.

## 5. vanilla store에 custom equality가 필요하면 `useStoreWithEqualityFn`

scoped/context 패턴이나 dynamic store map을 쓰면서 equality를 직접 지정해야 하면 `traditional` 계열 hook을 쓴다.

```tsx
import { createStore } from 'zustand/vanilla'
import { useStoreWithEqualityFn } from 'zustand/traditional'
import { shallow } from 'zustand/shallow'

type PositionStore = {
  position: { x: number; y: number }
  setPosition: (next: { x: number; y: number }) => void
}

const positionStore = createStore<PositionStore>()((set) => ({
  position: { x: 0, y: 0 },
  setPosition: (position) => set({ position }),
}))

function MovingDot() {
  const position = useStoreWithEqualityFn(
    positionStore,
    (state) => state.position,
    shallow,
  )

  return <div>{position.x}, {position.y}</div>
}
```

이 패턴이 필요한 경우:

- vanilla store를 React에 연결하는데 equality를 직접 바꾸고 싶을 때
- scoped store helper가 `useStore` 대신 equality-aware hook을 노출해야 할 때

## 6. bound store 전체에서 custom equality가 기본이면 `createWithEqualityFn`

`create`로는 v5에서 custom equality를 직접 붙일 수 없으므로, store 단위 기본 전략이 필요하면 `createWithEqualityFn`으로 간다.

```ts
import { createWithEqualityFn } from 'zustand/traditional'
import { shallow } from 'zustand/shallow'

const useBearStore = createWithEqualityFn<{
  bears: number
  food: number
}>()(
  () => ({
    bears: 0,
    food: 10,
  }),
  shallow,
)

const summary = useBearStore(
  (state) => ({ bears: state.bears, food: state.food }),
  shallow,
)
```

주의점:

- `zustand/traditional`을 쓰므로 `use-sync-external-store` peer dependency가 필요하다.
- 일반 shallow use case라면 `create`를 유지하고 `useShallow`를 쓰는 쪽이 더 단순하다.
