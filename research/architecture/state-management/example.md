```md
sources:

- https://react.dev/learn/choosing-the-state-structure
- https://react.dev/learn/extracting-state-logic-into-a-reducer
- https://react.dev/learn/scaling-up-with-reducer-and-context
- https://tanstack.com/query/latest/docs/framework/react/overview
- https://tanstack.com/query/latest/docs/framework/react/guides/does-this-replace-client-state
- https://redux.js.org/faq/organizing-state
- https://redux-toolkit.js.org/introduction/why-rtk-is-redux-today
- https://redux.js.org/usage/nextjs
- https://jotai.org/docs/core/atom
- https://jotai.org/docs/core/use-atom
- https://zustand.docs.pmnd.rs/learn/getting-started/introduction
- https://zustand.docs.pmnd.rs/learn/guides/flux-inspired-practice
- https://zustand.docs.pmnd.rs/learn/guides/slices-pattern
- https://stately.ai/docs/machines
- https://stately.ai/docs/context
- https://stately.ai/docs/actors
- https://preactjs.com/guide/v10/signals/

date: 2026.04.05
```

# State Management 설계 예시 모음

이 문서는 state를 어디에 두고, 어떤 모델을 조합할지 예시 중심으로 재구성한 synthesis다.

## 1. 전체 ownership 맵 예시

보수적으로 시작하면 구조는 아래처럼 나누는 편이 안정적이다.

```text
server-state/
  query cache
  mutation cache
  invalidation / refetch

client-state/
  local ui state
  shared ui state
  app-global mutable state
  workflow state
  fine-grained reactive state
```

구체적으로는 이렇게 배치할 수 있다.

```text
상품 상세 페이지
- 상품 데이터, 리뷰 목록, 재고: query cache
- 탭 열림 여부, 이미지 인덱스: local state
- 여러 컴포넌트가 공유하는 필터/정렬: atom or store
- 구매 플로우 단계: state machine
- 고빈도 미리보기 계산: signal or computed state
```

## 2. Query 결과와 draft를 분리하는 예시

핵심은 query 결과를 바로 전역 store에 복제하지 않고, 편집 시점에만 draft를 만든다는 점이다.

```tsx
function ProfileEditor({ userId }: { userId: string }) {
  const { data: profile } = useQuery({
    queryKey: ['profile', userId],
    queryFn: () => fetchProfile(userId),
  });
  const queryClient = useQueryClient();

  const [draft, setDraft] = useState<ProfileDraft | null>(null);

  useEffect(() => {
    if (profile && draft === null) {
      setDraft(toProfileDraft(profile));
    }
  }, [profile, draft]);

  const save = useMutation({
    mutationFn: (nextDraft: ProfileDraft) => updateProfile(userId, nextDraft),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ['profile', userId] }),
  });

  if (!draft) return <Spinner />;

  return (
    <ProfileForm
      value={draft}
      onChange={setDraft}
      onSave={() => save.mutate(draft)}
    />
  );
}
```

핵심:

- `profile`의 source of truth는 query cache
- `draft`는 저장 전 임시 작업 상태
- 저장 후에는 invalidate로 원본을 다시 동기화

## 3. Atomic 모델 예시

작고 독립적인 shared UI state는 atom으로 잘게 나누는 편이 읽기 쉽다.

```ts
import { atom } from 'jotai';

export const categoryAtom = atom<'all' | 'frontend' | 'backend'>('all');
export const sortAtom = atom<'latest' | 'popular'>('latest');
export const keywordAtom = atom('');

export const filtersAtom = atom((get) => ({
  category: get(categoryAtom),
  sort: get(sortAtom),
  keyword: get(keywordAtom).trim(),
}));

export const isFilteringAtom = atom((get) => {
  const { category, sort, keyword } = get(filtersAtom);
  return category !== 'all' || sort !== 'latest' || keyword.length > 0;
});
```

잘 맞는 경우:

- toolbar, filter bar, side panel처럼 조각 상태가 분리 가능한 화면
- 같은 값을 여러 컴포넌트가 읽지만 중앙 reducer까지는 과한 경우

## 4. Zustand식 store 예시

app shell 수준의 mutable client state는 단일 bounded store + slices 구조가 관리하기 쉽다.

```ts
import { create } from 'zustand';

type UiSlice = {
  sidebarOpen: boolean;
  toggleSidebar: () => void;
};

type SessionSlice = {
  activeWorkspaceId: string | null;
  setActiveWorkspaceId: (id: string) => void;
};

const createUiSlice = (set: any): UiSlice => ({
  sidebarOpen: false,
  toggleSidebar: () => set((state: UiSlice) => ({ sidebarOpen: !state.sidebarOpen })),
});

const createSessionSlice = (set: any): SessionSlice => ({
  activeWorkspaceId: null,
  setActiveWorkspaceId: (id) => set({ activeWorkspaceId: id }),
});

export const useAppStore = create<UiSlice & SessionSlice>()((...args) => ({
  ...createUiSlice(...args),
  ...createSessionSlice(...args),
}));
```

컴포넌트에서는 selector로 필요한 조각만 읽는다.

```tsx
const sidebarOpen = useAppStore((state) => state.sidebarOpen);
const toggleSidebar = useAppStore((state) => state.toggleSidebar);
```

핵심:

- 전역 mutable state를 한 store contract 아래 둔다
- 커질수록 slice로 쪼개되 최종 store는 하나로 합친다
- selector를 통해 구독 범위를 줄인다

## 5. Redux Toolkit식 store 예시

action trace, normalized state, devtools, serializability가 중요하면 RTK 구조가 더 잘 맞는다.

```ts
import { configureStore, createSlice, createSelector } from '@reduxjs/toolkit';

const documentsSlice = createSlice({
  name: 'documents',
  initialState: {
    byId: {} as Record<string, { id: string; title: string; starred: boolean }>,
    allIds: [] as string[],
  },
  reducers: {
    documentUpserted(state, action) {
      const doc = action.payload;
      state.byId[doc.id] = doc;
      if (!state.allIds.includes(doc.id)) {
        state.allIds.push(doc.id);
      }
    },
    documentStarToggled(state, action) {
      const doc = state.byId[action.payload];
      if (doc) doc.starred = !doc.starred;
    },
  },
});

export const store = configureStore({
  reducer: {
    documents: documentsSlice.reducer,
  },
});

type RootState = ReturnType<typeof store.getState>;

export const selectDocuments = (state: RootState) => state.documents;
export const selectStarredDocuments = createSelector(
  [selectDocuments],
  (documents) => documents.allIds
    .map((id) => documents.byId[id])
    .filter((doc) => doc.starred),
);
```

잘 맞는 경우:

- action history가 중요한 복잡한 앱
- feature별 slice와 selector를 공식 계약으로 두고 싶은 경우
- DevTools, middleware, serializable state 제약을 적극 활용하는 팀

## 6. Machine 모델 예시

단계와 전이가 중요한 workflow는 machine으로 모델링하는 편이 안전하다.

```ts
import { assign, createMachine } from 'xstate';

export const checkoutMachine = createMachine({
  id: 'checkout',
  initial: 'editing',
  context: {
    cartId: '',
    paymentError: null as string | null,
  },
  states: {
    editing: {
      on: {
        'checkout.submit': { target: 'submitting' },
      },
    },
    submitting: {
      invoke: {
        src: 'submitOrder',
        onDone: { target: 'success' },
        onError: {
          target: 'failure',
          actions: assign({
            paymentError: ({ event }) => String(event.error),
          }),
        },
      },
    },
    failure: {
      on: {
        'checkout.retry': { target: 'submitting' },
        'checkout.edit': { target: 'editing' },
      },
    },
    success: {
      type: 'final',
    },
  },
});
```

효과:

- `editing`과 `success`가 동시에 true일 수 없다
- retry/cancel 경로가 전이 표에 드러난다
- async submit을 workflow 안에서 직접 다룬다

## 7. Signal 모델 예시

고빈도 계산과 파생 값이 많은 화면은 signal model이 단순하다.

```ts
import { computed, signal } from '@preact/signals';

export function createSearchModel() {
  const keyword = signal('');
  const selectedTags = signal<string[]>([]);
  const total = signal(0);

  const hasFilters = computed(() => {
    return keyword.value.trim().length > 0 || selectedTags.value.length > 0;
  });

  const summary = computed(() => {
    return `${total.value} results`;
  });

  return {
    keyword,
    selectedTags,
    total,
    hasFilters,
    summary,
  };
}
```

UI에서는 signal value만 읽는다.

```tsx
function SearchHeader({ model }: { model: ReturnType<typeof createSearchModel> }) {
  return (
    <header>
      <input
        value={model.keyword.value}
        onInput={(e) => {
          model.keyword.value = e.currentTarget.value;
        }}
      />
      <strong>{model.summary}</strong>
    </header>
  );
}
```

핵심:

- signal은 참조를 유지하고 값만 바뀐다
- computed로 duplicated state를 줄일 수 있다
- model factory로 묶어두면 테스트와 scope 제어가 쉬워진다

## 8. Local reducer + context 예시

전역 도구까지는 필요 없지만 한 화면 안에서 상태 전이 로직이 복잡하면 reducer + context가 충분하다.

```tsx
type ComposerState = {
  title: string;
  body: string;
  status: 'idle' | 'saving' | 'saved' | 'error';
};

function composerReducer(state: ComposerState, action: any): ComposerState {
  switch (action.type) {
    case 'title.changed':
      return { ...state, title: action.value };
    case 'body.changed':
      return { ...state, body: action.value };
    case 'save.started':
      return { ...state, status: 'saving' };
    case 'save.succeeded':
      return { ...state, status: 'saved' };
    case 'save.failed':
      return { ...state, status: 'error' };
    default:
      return state;
  }
}
```

잘 맞는 경우:

- 한 route 내부에서만 의미 있는 복잡한 편집 상태
- prop drilling은 피하고 싶지만 전역 store는 과한 경우

## 9. 종합 구조 예시

여러 모델을 함께 쓸 때는 책임을 아래처럼 나누는 편이 가장 자연스럽다.

```text
src/
  app/
    providers/
      QueryProvider.tsx
      StoreProvider.tsx
  features/
    catalog/
      api/
        queries.ts
      atoms/
        catalogFilters.ts
      machine/
        compareFlowMachine.ts
      ui/
        CatalogPage.tsx
  shared/
    state/
      appStore.ts
    models/
      createSearchModel.ts
```

ownership 예시:

- `api/queries.ts`: server-state contract
- `atoms/`: feature shared UI state
- `machine/`: 중요한 workflow 상태
- `shared/state/appStore.ts`: app shell/global mutable state
- `models/`: signal 기반 fine-grained model

## 10. 기본 선택 순서 예시

새 상태가 생기면 아래 순서로 결정하면 된다.

1. query cache가 owner여야 하는 데이터인가?
2. 렌더 중 계산 가능한가?
3. local state로 끝낼 수 있는가?
4. 같은 화면 subtree에서만 공유되는가?
5. atom처럼 잘게 쪼개는 편이 자연스러운가?
6. store처럼 공용 계약이 필요한가?
7. machine처럼 전이 규칙이 핵심인가?
8. signal처럼 fine-grained 반응성이 핵심인가?

정답은 하나가 아니라, 상태별 owner를 다르게 두는 조합에 가깝다.
