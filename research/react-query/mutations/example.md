# Mutation Workflow & Cache Updates — 예제 모음

리서치 기준일: 2026-04-04

## 1. 기본 mutation은 상태와 결과를 독립적으로 가진다

```tsx
import { useMutation } from '@tanstack/react-query'

function CreateTodoButton() {
  const mutation = useMutation({
    mutationFn: (newTodo: { title: string }) => postTodo(newTodo),
  })

  return (
    <>
      <button onClick={() => mutation.mutate({ title: 'Write docs' })}>
        Create
      </button>
      {mutation.isPending ? <p>Saving...</p> : null}
      {mutation.isError ? <p>Error: {mutation.error.message}</p> : null}
      {mutation.isSuccess ? <p>Created: {mutation.data.title}</p> : null}
    </>
  )
}
```

- query와 달리 mutation은 구독형 read model이 아니라 트리거형 write model이다.
- `isPending`, `isError`, `isSuccess`, `data`, `error`, `variables`가 쓰기 상태를 표현한다.

- 출처: `.ref/react-query/framework/react/guides/mutations.md`, `.ref/react-query/framework/react/reference/useMutation.md`

## 2. 성공 후 관련 query를 invalidate하는 것이 가장 보수적인 기본 패턴이다

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query'

function AddTodoButton() {
  const queryClient = useQueryClient()

  const mutation = useMutation({
    mutationFn: addTodo,
    onSuccess: async () => {
      await Promise.all([
        queryClient.invalidateQueries({ queryKey: ['todos'] }),
        queryClient.invalidateQueries({ queryKey: ['reminders'] }),
      ])
    },
  })

  return (
    <button onClick={() => mutation.mutate({ title: 'Buy milk' })}>
      Add Todo
    </button>
  )
}
```

- `onSuccess`에서 Promise를 반환하면 invalidation이 끝날 때까지 mutation이 완료되지 않는다.
- 여러 읽기 모델을 함께 갱신해야 할 때 가장 안전한 기본안이다.

- 출처: `.ref/react-query/framework/react/guides/invalidations-from-mutations.md`

## 3. mutation response가 최신 객체라면 `setQueryData`로 직접 반영할 수 있다

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query'

function useEditTodo() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: editTodo,
    onSuccess: (data, variables) => {
      queryClient.setQueryData(['todo', { id: variables.id }], data)
    },
  })
}
```

- detail query처럼 영향받는 key가 명확하면 refetch를 생략하고 바로 cache를 갱신할 수 있다.
- 이 방식은 network roundtrip을 줄이지만, 영향 범위를 직접 책임져야 한다.

- 출처: `.ref/react-query/framework/react/guides/updates-from-mutation-responses.md`

## 4. cache write는 반드시 immutable하게 한다

```tsx
queryClient.setQueryData(['todo', { id }], (oldData) =>
  oldData
    ? {
        ...oldData,
        title: 'new title',
      }
    : oldData,
)
```

- cache에서 꺼낸 객체를 제자리 수정하면 subtle bug가 생길 수 있다.
- `setQueryData` updater는 새 객체를 만들어 돌려주는 방식으로 쓴다.

- 출처: `.ref/react-query/framework/react/guides/updates-from-mutation-responses.md`

## 5. 한 화면에서만 보여 주면 UI-only optimistic update가 가장 단순하다

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query'

function TodosPanel({ items }: { items: Array<{ id: string; text: string }> }) {
  const queryClient = useQueryClient()

  const addTodoMutation = useMutation({
    mutationFn: (text: string) => addTodo({ text }),
    onSettled: () => queryClient.invalidateQueries({ queryKey: ['todos'] }),
  })

  return (
    <ul>
      {items.map((todo) => (
        <li key={todo.id}>{todo.text}</li>
      ))}
      {addTodoMutation.isPending ? (
        <li style={{ opacity: 0.5 }}>{addTodoMutation.variables}</li>
      ) : null}
      {addTodoMutation.isError ? (
        <li style={{ color: 'red' }}>
          {addTodoMutation.variables}
          <button onClick={() => addTodoMutation.mutate(addTodoMutation.variables!)}>
            Retry
          </button>
        </li>
      ) : null}
    </ul>
  )
}
```

- cache를 직접 건드리지 않고도 `variables`와 `isPending`만으로 임시 행을 보여 줄 수 있다.
- rollback 로직이 단순하고 reasoning cost가 낮다.

- 출처: `.ref/react-query/framework/react/guides/optimistic-updates.md`

## 6. 여러 화면이 동시에 알아야 하면 cache 기반 optimistic update가 맞다

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query'

function useAddTodoOptimistically() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: addTodo,
    onMutate: async (newTodo) => {
      await queryClient.cancelQueries({ queryKey: ['todos'] })

      const previousTodos =
        queryClient.getQueryData<Array<{ id: string; title: string }>>(['todos']) ?? []

      queryClient.setQueryData<Array<{ id: string; title: string }>>(
        ['todos'],
        (old = []) => [...old, { id: `temp-${Date.now()}`, title: newTodo.title }],
      )

      return { previousTodos }
    },
    onError: (_error, _variables, context) => {
      queryClient.setQueryData(['todos'], context?.previousTodos)
    },
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: ['todos'] })
    },
  })
}
```

- `cancelQueries`로 뒤늦은 refetch가 optimistic state를 덮어쓰지 않게 막는다.
- 이전 값을 snapshot으로 보관했다가 실패 시 rollback한다.
- 마지막에는 invalidate해서 서버 진실과 다시 맞춘다.

- 출처: `.ref/react-query/framework/react/guides/optimistic-updates.md`

## 7. 다른 component에서도 pending mutation을 보려면 `mutationKey`와 `useMutationState`를 쓴다

```tsx
import { useMutation, useMutationState } from '@tanstack/react-query'

const mutationKey = ['addTodo']

function AddTodoForm() {
  const mutation = useMutation({
    mutationKey,
    mutationFn: (text: string) => addTodo({ text }),
  })

  return <button onClick={() => mutation.mutate('Write tests')}>Add</button>
}

function PendingTodos() {
  const pendingTexts = useMutationState<string>({
    filters: { mutationKey, status: 'pending' },
    select: (mutation) => mutation.state.variables,
  })

  return (
    <ul>
      {pendingTexts.map((text, index) => (
        <li key={`${text}-${index}`} style={{ opacity: 0.5 }}>
          {text}
        </li>
      ))}
    </ul>
  )
}
```

- mutation과 query가 같은 component에 없더라도 optimistic UI를 구성할 수 있다.
- 동시 실행 중인 mutation이 여러 개일 수 있어 결과는 배열이다.

- 출처: `.ref/react-query/framework/react/guides/optimistic-updates.md`, `.ref/react-query/framework/react/reference/useMutationState.md`

## 8. 공통 side effect는 `useMutation` 옵션에, 호출별 부가 효과는 `mutate` 옵션에 둔다

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query'

function ProfileForm() {
  const queryClient = useQueryClient()

  const mutation = useMutation({
    mutationFn: saveProfile,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['profile'] })
    },
  })

  return (
    <button
      onClick={() =>
        mutation.mutate(formValues, {
          onSuccess: () => {
            closeModal()
          },
        })
      }
    >
      Save
    </button>
  )
}
```

- cache invalidation은 모든 호출에 공통이므로 hook 옵션에 둔다.
- modal close 같은 화면별 행동은 `mutate` call-site 옵션이 맞다.
- 연속 호출에서는 call-site callback이 마지막 호출 기준으로만 실행될 수 있다는 점을 기억해야 한다.

- 출처: `.ref/react-query/framework/react/guides/mutations.md`, `.ref/react-query/framework/react/reference/useMutation.md`

## 9. 순서가 중요한 write는 같은 `scope.id`로 직렬화할 수 있다

```tsx
import { useMutation } from '@tanstack/react-query'

const mutation = useMutation({
  mutationFn: updateDocument,
  scope: { id: 'document:42' },
})
```

- mutations는 기본적으로 병렬이지만, 같은 scope id를 주면 직렬 실행된다.
- 같은 리소스에 대해 순서가 중요한 저장 작업에서 사용할 수 있다.

- 출처: `.ref/react-query/framework/react/reference/useMutation.md`

## sources

- `.ref/react-query/framework/react/guides/mutations.md`
- `.ref/react-query/framework/react/guides/invalidations-from-mutations.md`
- `.ref/react-query/framework/react/guides/updates-from-mutation-responses.md`
- `.ref/react-query/framework/react/guides/optimistic-updates.md`
- `.ref/react-query/framework/react/reference/useMutation.md`
- `.ref/react-query/framework/react/reference/useMutationState.md`
- `.ref/react-query/reference/MutationCache.md`
