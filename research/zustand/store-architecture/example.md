```md
sources:

- .ref/zustand/learn/guides/flux-inspired-practice.md
- .ref/zustand/learn/guides/slices-pattern.md
- .ref/zustand/learn/guides/tutorial-tic-tac-toe.md
- .ref/zustand/reference/middlewares/combine.md

date: 2026.04.05
```

# Zustand Store Composition & Boundaries 예시 모음

이 문서는 store를 어떻게 나누고 합칠지, 그리고 어떤 상태를 어디까지 끌어올릴지 예시 중심으로 재구성한 것이다.

## 1. feature slice를 합쳐 하나의 bounded store 만들기

Zustand 문서의 기본형은 feature별 slice creator를 만들고, 최종적으로 하나의 store hook으로 합치는 방식이다.

```ts
import { create } from 'zustand'

type SessionSlice = {
  currentUserId: string | null
  setCurrentUserId: (id: string | null) => void
}

type LayoutSlice = {
  sidebarOpen: boolean
  toggleSidebar: () => void
}

type WorkspaceSlice = {
  activeWorkspaceId: string | null
  setActiveWorkspaceId: (id: string | null) => void
}

const createSessionSlice = (set: any): SessionSlice => ({
  currentUserId: null,
  setCurrentUserId: (id) => set({ currentUserId: id }),
})

const createLayoutSlice = (set: any): LayoutSlice => ({
  sidebarOpen: false,
  toggleSidebar: () =>
    set((state: LayoutSlice) => ({ sidebarOpen: !state.sidebarOpen })),
})

const createWorkspaceSlice = (set: any): WorkspaceSlice => ({
  activeWorkspaceId: null,
  setActiveWorkspaceId: (id) => set({ activeWorkspaceId: id }),
})

export const useAppStore = create<
  SessionSlice & LayoutSlice & WorkspaceSlice
>()((...args) => ({
  ...createSessionSlice(...args),
  ...createLayoutSlice(...args),
  ...createWorkspaceSlice(...args),
}))
```

포인트:

- 소비는 `useAppStore` 하나로 한다
- 구현은 feature slice 파일로 나눌 수 있다
- "store 여러 개"가 아니라 "하나의 store를 조립"하는 구조다

## 2. cross-slice coordination은 composite action으로 모은다

slice가 분리돼 있어도, 실제 사용자 행위가 두 slice를 함께 건드린다면 루트 store 차원의 action으로 묶는 편이 읽기 쉽다.

```ts
type WorkspaceEffectsSlice = {
  openWorkspace: (workspaceId: string) => void
}

const createWorkspaceEffectsSlice = (set: any, get: any): WorkspaceEffectsSlice => ({
  openWorkspace: (workspaceId) => {
    get().setActiveWorkspaceId(workspaceId)
    get().toggleSidebar()
  },
})

export const useAppStore = create<
  SessionSlice & LayoutSlice & WorkspaceSlice & WorkspaceEffectsSlice
>()((...args) => ({
  ...createSessionSlice(...args),
  ...createLayoutSlice(...args),
  ...createWorkspaceSlice(...args),
  ...createWorkspaceEffectsSlice(...args),
}))
```

이런 action이 너무 많아지면 slice 경계가 실제 사용자 흐름과 어긋난 것일 수 있다.

## 3. middleware는 root combined store에서만 감싼다

공식 문서 기준으로 middleware는 slice 내부가 아니라 최종 store 조립 지점에서 적용한다.

```ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

export const useAppStore = create(
  persist(
    (...args) => ({
      ...createSessionSlice(...args),
      ...createLayoutSlice(...args),
      ...createWorkspaceSlice(...args),
    }),
    { name: 'app-store' },
  ),
)
```

의미:

- persist/devtools/immer는 특정 slice가 아니라 최종 store contract에 속한다
- mutator 적용 위치를 한 곳으로 고정해야 예측 가능성이 높다

## 4. `combine`은 작은 cohesive store에 잘 맞는다

feature가 작고 initial state + actions만 빠르게 합치고 싶으면 `combine`이 간단하다.

```ts
import { create } from 'zustand'
import { combine } from 'zustand/middleware'

export const useSearchStore = create(
  combine(
    {
      query: '',
      sort: 'recent' as 'recent' | 'popular',
      page: 1,
    },
    (set) => ({
      setQuery: (query: string) => set({ query, page: 1 }),
      setSort: (sort: 'recent' | 'popular') => set({ sort }),
      nextPage: () => set((state) => ({ page: state.page + 1 })),
    }),
  ),
)
```

잘 맞는 경우:

- 작은 feature store
- 튜토리얼/샘플 코드
- 명시적 타입 선언보다 자동 추론 이점이 큰 경우

## 5. tic-tac-toe식 boundary 설계: shared state는 공통 owner로 올린다

여러 child가 같은 상태를 보고 판단해야 하면, leaf마다 나누지 말고 더 높은 owner가 상태를 가진다.

```ts
import { create } from 'zustand'
import { combine } from 'zustand/middleware'

export const useGameStore = create(
  combine(
    {
      history: [Array(9).fill(null) as Array<'X' | 'O' | null>],
      currentMove: 0,
    },
    (set) => ({
      setHistory: (
        nextHistory:
          | Array<Array<'X' | 'O' | null>>
          | ((
              current: Array<Array<'X' | 'O' | null>>,
            ) => Array<Array<'X' | 'O' | null>>),
      ) =>
        set((state) => ({
          history:
            typeof nextHistory === 'function'
              ? nextHistory(state.history)
              : nextHistory,
        })),
      setCurrentMove: (currentMove: number) => set({ currentMove }),
    }),
  ),
)
```

컴포넌트에서는 파생값을 계산한다.

```tsx
function Game() {
  const history = useGameStore((state) => state.history)
  const setHistory = useGameStore((state) => state.setHistory)
  const currentMove = useGameStore((state) => state.currentMove)
  const setCurrentMove = useGameStore((state) => state.setCurrentMove)

  const currentSquares = history[currentMove]
  const xIsNext = currentMove % 2 === 0

  function handlePlay(nextSquares: Array<'X' | 'O' | null>) {
    const nextHistory = history.slice(0, currentMove + 1).concat([nextSquares])
    setHistory(nextHistory)
    setCurrentMove(nextHistory.length - 1)
  }

  // ...
}
```

핵심:

- 저장하는 원본은 `history`, `currentMove`
- 계산 가능한 값인 `currentSquares`, `xIsNext`는 별도 store state로 두지 않는다
- boundary는 "누가 coordination truth를 소유하는가"로 정한다
