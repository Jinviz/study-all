```md
sources:

- .ref/zustand/learn/guides/advanced-typescript.md
- .ref/zustand/learn/guides/slices-pattern.md
- .ref/zustand/reference/integrations/immer-middleware.md
- .ref/zustand/reference/integrations/third-party-libraries.md
- .ref/zustand/reference/middlewares/devtools.md
- .ref/zustand/reference/middlewares/immer.md
- .ref/zustand/reference/middlewares/redux.md

date: 2026.04.05
```

# Zustand Middleware Stack 예시 모음

이 문서는 `Middleware Stack` 주제를 예시 중심으로 다시 풀어쓴 것이다. 핵심은 "무슨 기능을 더 붙이는지", "어떤 순서로 감쌀지", "어디까지 공식 middleware로 해결하고 어디서 ecosystem으로 넘어갈지"를 감으로 익히는 데 있다.

## 1. 가장 흔한 실전 스택: `devtools(immer(...))`

`immer`로 nested update를 줄이고, 그 바깥에서 `devtools`로 timeline을 붙이는 형태다. 문서 기준 권장 순서는 `devtools(immer(...))`다.

```ts
import { create } from 'zustand'
import { devtools } from 'zustand/middleware'
import { immer } from 'zustand/middleware/immer'

type EditorStore = {
  doc: {
    title: string
    meta: { saved: boolean }
  }
  rename: (title: string) => void
  markSaved: () => void
}

export const useEditorStore = create<EditorStore>()(
  devtools(
    immer((set) => ({
      doc: {
        title: 'Untitled',
        meta: { saved: false },
      },
      rename: (title) =>
        set(
          (state) => {
            state.doc.title = title
            state.doc.meta.saved = false
          },
          undefined,
          'editor/rename',
        ),
      markSaved: () =>
        set(
          (state) => {
            state.doc.meta.saved = true
          },
          undefined,
          'editor/markSaved',
        ),
    })),
    { name: 'EditorStore' },
  ),
)
```

포인트:

- `immer`는 update 코드를 줄이고
- `devtools`는 action 이름을 붙여 trace 품질을 높인다
- `set(..., undefined, 'action/type')`처럼 두 번째 인자를 `undefined`로 둬 기본 replace semantics를 유지한다

## 2. dynamic store를 만들면 `devtools.cleanup()`까지 책임져야 한다

store가 singleton이 아니라 생성·폐기되는 구조면 DevTools 연결도 같이 정리하는 편이 맞다.

```ts
import { create } from 'zustand'
import { devtools } from 'zustand/middleware'

const usePreviewStore = create(
  devtools((set) => ({
    open: false,
    toggle: () => set((state) => ({ open: !state.open }), undefined, 'preview/toggle'),
  })),
)

function disposePreviewStore() {
  usePreviewStore.devtools.cleanup()
}
```

이 패턴이 필요한 경우:

- context/provider 안에서 store를 인스턴스별로 만들 때
- 테스트나 widget lifecycle에 맞춰 store를 자주 만들고 버릴 때

## 3. slice 구조에서는 middleware를 개별 slice가 아니라 결합 지점에 붙인다

문서가 경고하는 안티패턴은 slice마다 middleware를 제각각 넣는 것이다. middleware는 최종 combined store에 적용한다.

```ts
import { create } from 'zustand'
import { devtools } from 'zustand/middleware'

const createBearSlice = (set) => ({
  bears: 0,
  addBear: () =>
    set((state) => ({ bears: state.bears + 1 }), undefined, 'bear/addBear'),
})

const createFishSlice = (set) => ({
  fishes: 0,
  addFish: () =>
    set((state) => ({ fishes: state.fishes + 1 }), undefined, 'fish/addFish'),
})

export const useJungleStore = create(
  devtools((...args) => ({
    ...createBearSlice(...args),
    ...createFishSlice(...args),
  })),
)
```

핵심은 "slice는 조각을 만들고, middleware는 최종 store boundary에서 붙인다"는 점이다.

## 4. reducer/dispatch 규율이 필요하면 `redux`

Zustand 기본값은 colocated actions지만, 팀이 reducer 중심 흐름을 원하면 `redux` middleware가 더 직접적이다.

```ts
import { create } from 'zustand'
import { redux } from 'zustand/middleware'

type CounterState = { count: number }
type CounterAction =
  | { type: 'counter/increment'; by?: number }
  | { type: 'counter/decrement'; by?: number }

const initialState: CounterState = { count: 0 }

const reducer = (state: CounterState, action: CounterAction): CounterState => {
  switch (action.type) {
    case 'counter/increment':
      return { count: state.count + (action.by ?? 1) }
    case 'counter/decrement':
      return { count: state.count - (action.by ?? 1) }
    default:
      return state
  }
}

export const useCounterStore = create(
  redux(reducer, initialState),
)
```

이 접근이 자연스러운 경우:

- action object를 테스트 단위로 삼고 싶을 때
- dispatch/reducer 규율을 팀 전체에서 유지하고 싶을 때

## 5. `immer` gotcha: class object는 `[immerable] = true`가 없으면 subscription이 건너뛰어질 수 있다

integration 문서의 핵심은 "Immer를 쓴다고 해서 아무 mutation이나 안전해지는 건 아니다"다.

```ts
import { immerable } from 'immer'

class TodoModel {
  [immerable] = true

  id: string
  done: boolean

  constructor(id: string, done = false) {
    this.id = id
    this.done = done
  }
}
```

class object를 store에 넣고 draft mutation을 할 계획이라면, 이 표시를 빠뜨리지 않는 쪽이 안전하다.

## 6. third-party는 "기능 카탈로그"로 보고, 도입은 별도 심사한다

공식 문서는 community 목록을 시작점으로만 준다. 실제 검토는 use case별 shortlist부터 잡는 편이 낫다.

| 필요 | 먼저 볼 범주 |
| --- | --- |
| 커스텀 devtools / inspection | devtools 계열 community packages |
| computed state / derived store | computed, derive 계열 |
| cross-tab/window sync | sync, broadcast, shared-state 계열 |
| multiplayer / collaboration | liveblocks, yjs, multiplayer 계열 |
| selector generation / boilerplate 절감 | auto selectors, store factory 계열 |

이 표의 의미는 "추천 목록"이 아니라 "탐색 시작점"이다. 공식 문서도 maintenance risk를 전제한다.
