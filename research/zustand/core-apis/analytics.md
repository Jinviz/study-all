# Zustand Store Creation & Core APIs

리서치 기준일: 2026-04-05

## 1. `create`와 `createStore`는 같은 store contract를 서로 다른 entrypoint로 노출한다

- `create`는 React에서 바로 소비하는 bound store hook을 반환한다.
- 이 bound hook에는 `setState`, `getState`, `getInitialState`, `subscribe`가 그대로 붙는다.
- `createStore`는 같은 core API를 가진 vanilla `StoreApi`를 반환한다.
- `useStore(store, selector)`는 이 vanilla store를 React selector 구독으로 다시 연결하는 브리지다.
- 그래서 생성 단계의 첫 판단은 "React hook을 곧바로 노출할 것인가"와 "store instance를 먼저 분리할 것인가"다.

- 출처: .ref/zustand/reference/apis/create.md
- 출처: .ref/zustand/reference/apis/create-store.md
- 출처: .ref/zustand/reference/hooks/use-store.md

## 2. state creator contract는 `(set, get, store)`이고, 문서 기본값은 state와 action의 colocate다

- `create`와 `createStore`의 `stateCreatorFn`은 공통으로 `set`, `get`, `store`를 인자로 받는다.
- introduction은 "store 안에 primitives, objects, functions를 모두 넣을 수 있다"고 설명하며, 상태와 action을 한 계약에 두는 모델을 기본값으로 둔다.
- flux-inspired practice도 `set`/`setState`를 공식 업데이트 경로로 두고, action을 store 안에 함께 두는 패턴을 권장한다.
- `store` 인자는 creator 내부에서 core API를 다시 참조할 때 쓰인다. reset 가이드는 `store.getInitialState()`를 이용해 초기 상태 복원을 구현한다.

- 출처: .ref/zustand/learn/getting-started/introduction.md
- 출처: .ref/zustand/learn/guides/flux-inspired-practice.md
- 출처: .ref/zustand/reference/apis/create.md
- 출처: .ref/zustand/reference/apis/create-store.md
- 출처: .ref/zustand/learn/guides/how-to-reset-state.md

## 3. 읽기 계약의 중심은 selector이며, full-state 구독은 가장 넓은 구독면을 만든다

- `create`가 돌려주는 hook은 selector를 유일한 인자로 받는 형태로 설명된다.
- `useStore` 역시 `store`와 `selector`를 받아 현재 상태 기반의 값을 반환한다.
- introduction과 reference 예시는 상태 조각과 action을 각각 selector로 읽는 방식을 일관되게 사용한다.
- selector를 생략하면 전체 state를 읽을 수 있지만, 그만큼 가장 넓은 구독면을 갖게 된다.
- troubleshooting 예시는 이전 render에서 받은 객체를 직접 mutate하면 화면이 갱신되지 않는다고 설명한다. 즉 selector가 돌려준 값은 "직접 mutate할 live object"가 아니라, 새 snapshot으로 교체되어야 하는 읽기 결과로 다뤄야 한다.

- 출처: .ref/zustand/learn/getting-started/introduction.md
- 출처: .ref/zustand/reference/apis/create.md
- 출처: .ref/zustand/reference/hooks/use-store.md

## 4. 쓰기 계약의 중심은 `set`/`setState`이며, 기본 동작은 one-level shallow merge다

- `set`은 React `useState`처럼 immutable update를 전제로 하지만, top-level에서는 shallow merge를 해 주므로 매번 `...state`를 펼칠 필요가 없다.
- 이 merge는 한 단계까지만 적용되므로 nested object는 직접 spread해야 한다.
- primitive와 array처럼 값 전체를 교체해야 하는 경우에는 `replace = true`를 함께 넘기는 패턴이 문서 예시로 반복된다.
- 반대로 object store에서 `replace = true`는 patch가 아니라 snapshot 전체 교체를 뜻하므로, 부분 갱신 용도로 쓰면 안 된다.

- 출처: .ref/zustand/learn/guides/immutable-state-and-merging.md
- 출처: .ref/zustand/reference/apis/create.md
- 출처: .ref/zustand/reference/apis/create-store.md

## 5. imperative boundary는 `getState`, `getInitialState`, `subscribe`가 담당한다

- `getState`는 현재 snapshot과 action에 React 밖에서 접근할 때 쓰인다. vanilla 예시에서는 DOM event handler가 `getState().setAge()` 같은 형태로 action을 호출한다.
- `getInitialState`는 첫 render 전에 초기 snapshot을 읽는 용도로 반복 사용된다.
- reset 가이드는 `getInitialState()`를 초기값 복원 기준점으로 직접 사용한다.
- `subscribe`는 store가 바뀔 때마다 callback을 호출하고, 외부 DOM 렌더링이나 logger 같은 React 밖 side effect에 쓰인다.
- bound store와 vanilla store 모두 이 imperative API shape를 공유하므로, React 구독과 비-React 구독을 같은 store 위에 겹쳐 놓을 수 있다.

- 출처: .ref/zustand/reference/apis/create.md
- 출처: .ref/zustand/reference/apis/create-store.md
- 출처: .ref/zustand/learn/guides/how-to-reset-state.md

## 6. 문서가 보여 주는 선택 기준은 "React 전용 store냐, store identity가 독립적이냐"다

- React 전역 shared state를 바로 만들 때는 `create`가 가장 짧다.
- React 밖에서도 읽거나 subscribe해야 하면 `createStore`가 자연스럽다.
- `useStore` 문서는 global vanilla store, dynamic global store, scoped store, dynamic scoped store를 별도 섹션으로 나눠 보여 준다.
- 이 구조는 store identity가 동적이거나 scoped여야 할 때, vanilla store를 먼저 만들고 React에서 바인딩하는 패턴이 공식 경로라는 뜻에 가깝다.

- 출처: .ref/zustand/reference/hooks/use-store.md
- 출처: .ref/zustand/reference/apis/create.md
- 출처: .ref/zustand/reference/apis/create-store.md

## 7. 설계 체크리스트

- 이 상태는 React 안에서만 읽히는가, 아니면 DOM listener/test/storage 같은 비-React 경계도 필요한가?
- hook을 바로 export해도 되는 singleton 성격인가, 아니면 store instance identity를 분리해야 하는가?
- 이번 업데이트는 shallow merge patch인가, 전체 snapshot replace인가?
- selector가 돌려준 값을 직접 mutate하고 있지 않은가?
- 초기 상태 복원이나 첫 render seed가 필요하면 `getInitialState`를 어디서 사용할 것인가?
