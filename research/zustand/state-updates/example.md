```md
sources:

- .ref/zustand/learn/guides/updating-state.md
- .ref/zustand/learn/guides/immutable-state-and-merging.md
- .ref/zustand/learn/guides/maps-and-sets-usage.md
- .ref/zustand/learn/guides/practice-with-no-store-actions.md
- .ref/zustand/reference/apis/create.md
- .ref/zustand/reference/apis/create-store.md

date: 2026.04.05
```

# Zustand State Updates 예시 모음

이 문서는 Zustand의 update 규칙을 "어떤 state shape에서 어떤 문법이 자연스러운가" 중심으로 예시화한 것이다.

## 1. flat object는 shallow merge를 그대로 활용하면 된다

top-level field만 바꿀 때는 `...state`를 다시 펼칠 필요가 없다.

```ts
import { create } from 'zustand'

type ProfileState = {
  firstName: string
  lastName: string
  age: number
}

type ProfileActions = {
  updateFirstName: (firstName: string) => void
  incrementAge: () => void
}

export const useProfileStore = create<ProfileState & ProfileActions>()(
  (set) => ({
    firstName: '',
    lastName: '',
    age: 0,
    updateFirstName: (firstName) => set({ firstName }),
    incrementAge: () => set((state) => ({ age: state.age + 1 })),
  }),
)
```

핵심:

- `set({ firstName })`는 top-level partial patch다
- 다른 field는 shallow merge로 유지된다

## 2. nested object는 단계별로 새 객체를 만들어야 한다

`set`이 deep merge를 해 주지 않으므로, 중간 객체를 직접 복사해야 한다.

```ts
import { create } from 'zustand'

type CounterState = {
  deep: {
    nested: {
      obj: { count: number }
    }
  }
}

type CounterActions = {
  increment: () => void
}

export const useCounterStore = create<CounterState & CounterActions>()(
  (set) => ({
    deep: {
      nested: {
        obj: { count: 0 },
      },
    },
    increment: () =>
      set((state) => ({
        deep: {
          ...state.deep,
          nested: {
            ...state.deep.nested,
            obj: {
              ...state.deep.nested.obj,
              count: state.deep.nested.obj.count + 1,
            },
          },
        },
      })),
  }),
)
```

nested update가 너무 길어지면 helper를 검토할 수 있지만, 기준 semantics는 여전히 immutable update다.

## 3. root가 primitive나 array면 `replace: true`를 명시하는 편이 안전하다

primitive root store:

```ts
import { create } from 'zustand'

const useCursorXStore = create<number>()(() => 0)

export const setCursorX = (nextX: number) => {
  useCursorXStore.setState(nextX, true)
}
```

array root store:

```ts
import { create } from 'zustand'

const usePositionStore = create<[number, number]>()(() => [0, 0])

export const setPosition = (x: number, y: number) => {
  usePositionStore.setState([x, y], true)
}
```

배경:

- object partial merge가 아니라 "루트 state 전체를 교체"하는 상황이다
- array는 `push`, `splice`, `sort` 대신 새 배열을 만드는 연산을 써야 한다

## 4. `Map`과 `Set`은 항상 새 인스턴스로 갱신한다

```ts
import { create } from 'zustand'

type User = { id: string; name: string }

type DirectoryState = {
  users: Map<string, User>
  selectedIds: Set<string>
}

type DirectoryActions = {
  upsertUser: (user: User) => void
  toggleSelected: (id: string) => void
}

export const useDirectoryStore = create<DirectoryState & DirectoryActions>()(
  (set) => ({
    users: new Map([] as [string, User][]),
    selectedIds: new Set([] as string[]),
    upsertUser: (user) =>
      set((state) => ({
        users: new Map(state.users).set(user.id, user),
      })),
    toggleSelected: (id) =>
      set((state) => {
        const next = new Set(state.selectedIds)
        next.has(id) ? next.delete(id) : next.add(id)
        return { selectedIds: next }
      }),
  }),
)
```

피해야 하는 패턴:

```ts
set((state) => {
  state.users.set(user.id, user)
  return { users: state.users }
})
```

이 방식은 참조가 그대로라서 update 감지가 깨질 수 있다.

## 5. action을 store 밖으로 빼는 패턴도 가능하다

공식 기본값은 colocated actions지만, module-level action도 허용된다.

```ts
import { create } from 'zustand'

export const useToastStore = create<{
  messages: string[]
}>()(() => ({
  messages: [],
}))

export const pushToast = (message: string) =>
  useToastStore.setState((state) => ({
    messages: [...state.messages, message],
  }))

export const clearToasts = () =>
  useToastStore.setState({
    messages: [],
  })
```

잘 맞는 경우:

- React hook 없이 imperative하게 action을 호출해야 할 때
- code splitting 때문에 action 모듈을 분리하고 싶을 때
