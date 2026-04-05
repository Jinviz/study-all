# Zustand State Model & Tradeoffs

리서치 기준일: 2026-04-05

## 1. Zustand의 기본 모델은 "providerless module state + selector subscription"이다

- `create`는 React Hook을 반환하고, 여기에 `setState`, `getState`, `getInitialState`, `subscribe` 같은 store API가 붙는다.
- store 안에는 primitive, object, function을 함께 둘 수 있다. 즉 "상태 + action"을 같은 계약 안에 colocate하는 모델이 기본이다.
- 업데이트는 `set`/`setState`로 수행하고, 기본 동작은 shallow merge다. primitive나 array처럼 전체 교체가 필요한 경우에는 `replace`를 명시해야 한다.
- React 밖에서는 `createStore`로 vanilla store를 만들고, React 안에서는 `useStore(store, selector)`로 다시 연결할 수 있다.
- 그래서 Zustand의 핵심은 "React 전용 context container"라기보다 "module state를 기본으로 두고, 필요할 때 React에 바인딩하는 store"에 가깝다.

- 출처: .ref/zustand/learn/getting-started/introduction.md
- 출처: .ref/zustand/reference/apis/create.md
- 출처: .ref/zustand/reference/apis/create-store.md
- 출처: .ref/zustand/reference/hooks/use-store.md

## 2. 문서가 반복해서 미는 가치는 "작은 API로 빠르게 공유 상태를 만든다"는 점이다

- 랜딩 페이지는 Zustand를 "tiny, predictable store"와 hooks-first ergonomics로 설명한다.
- introduction은 provider 없이 어디서나 hook을 사용할 수 있다는 점을 첫 사용 경험의 핵심으로 둔다.
- reference 구조도 `create`와 `createStore`를 나란히 두어, React 내부 구독과 React 밖 imperative API를 같은 모델로 보게 만든다.
- 실무적으로는 "전역 mutable client state를 빠르게 만들고, selector로 필요한 조각만 읽는다"가 Zustand의 가장 기본적인 사용 방식이다.

실무 해석:

- providerless라는 말의 실질적 의미는 보일러플레이트 감소다. 작은 앱이나 feature shell 수준에서는 store 선언과 소비가 매우 짧다.
- 동시에 imperative API가 그대로 노출되므로, 이벤트 브리지, DOM listener, storage sync, 테스트 fixture 같은 비-React 경계와 연결하기 쉽다.

- 출처: .ref/zustand/index.md
- 출처: .ref/zustand/learn/getting-started/introduction.md
- 출처: .ref/zustand/reference/index.md

## 3. 다만 providerless는 "항상 전역 singleton으로 써도 된다"는 뜻이 아니다

- Next.js 가이드는 Zustand store를 global variable, 즉 module state라고 직접 설명한다.
- 이 특성 때문에 SSR 환경에서는 request 간 store 공유가 일어나지 않도록 per-request store factory가 필요하다.
- 또한 server/client 초기값이 다르면 hydration error가 날 수 있으므로, 서버와 클라이언트에서 같은 초기 상태를 재구성해야 한다.
- SPA 라우팅 단위로 store를 재초기화하거나 subtree별 독립 인스턴스가 필요할 때는 component level Context가 권장된다.
- v3의 `zustand/context` `createContext`는 v4에서 deprecated, v5에서 제거되었고, 현재 문서는 vanilla store + React `createContext` + `useStore` 조합을 새 표준으로 안내한다.

실무 해석:

- Zustand의 기본값은 "global module store"지만, 격리가 필요해지는 순간에는 context가 escape hatch가 아니라 필수 boundary가 된다.
- 반복 렌더되는 widget 인스턴스, 탭별 독립 상태, Next.js request scope 같은 문제를 무시하고 singleton으로 밀어붙이면 오염과 초기화 버그가 생긴다.

- 출처: .ref/zustand/learn/guides/nextjs.md
- 출처: .ref/zustand/reference/previous-versions/zustand-v3-create-context.md
- 출처: .ref/zustand/reference/hooks/use-store.md

## 4. Redux 대비: 같은 immutable 계열이지만 ceremony를 줄인 store 모델이다

- comparison 문서는 Zustand와 Redux를 개념적으로 비슷한 immutable state model로 본다.
- 차이는 Redux는 context provider 래핑이 필요하고, Zustand는 그렇지 않다는 점이다.
- 렌더 최적화도 둘 다 selector 중심으로 수동 적용하는 방향이 기본이다.
- Flux-inspired practice는 Zustand 기본 패턴을 single store, `set`/`setState`, colocated actions로 설명한다.
- reducer/dispatch가 꼭 필요하면 root-level `dispatch`를 직접 두거나 `redux` middleware를 붙일 수 있다.

실무 해석:

- Redux에서 넘어올 때 가장 큰 변화는 "action/reducer를 강제하지 않는다"는 점이다. 상태와 action을 한 store 안에 바로 두는 쪽이 기본값이다.
- 반대로 action trace, reducer discipline, 팀 차원의 엄격한 convention이 중요하면 Redux-like 패턴을 일부러 다시 얹어야 한다.

- 출처: .ref/zustand/learn/getting-started/comparison.md
- 출처: .ref/zustand/learn/guides/flux-inspired-practice.md

## 5. Jotai/Recoil/Valtio 대비: Zustand는 "단일 store + 명시적 selector"에 더 가깝다

### vs Valtio

- Zustand는 immutable state model, Valtio는 mutable state model이다.
- Valtio는 property access를 통해 렌더 최적화를 얻지만, Zustand는 selector를 통해 구독 범위를 명시해야 한다.
- 즉 Valtio가 "proxy를 직접 만지며 읽은 속성에 반응"하는 쪽이라면, Zustand는 "snapshot에서 어떤 slice를 읽을지 selector로 선언"하는 쪽이다.

### vs Jotai

- Zustand는 single store, Jotai는 조합 가능한 primitive atom 집합이다.
- Jotai는 atom dependency로 렌더 최적화를 얻고, Zustand는 selector 기반 수동 최적화를 택한다.
- 작은 shared state가 많이 흩어져 있고 파생 관계를 atom 조합으로 표현하고 싶으면 Jotai 쪽 사고가 더 자연스럽다.

### vs Recoil

- Recoil도 atom 기반 모델이며, Zustand와 달리 provider 래핑이 필요하다.
- comparison 문서는 Recoil이 atom string key를 사용한다고 설명한다.
- 렌더 최적화 역시 atom dependency 기반이라, selector를 직접 고르는 Zustand와 mental model이 다르다.

실무 해석:

- Zustand는 여러 조각 상태의 dependency graph를 자동 추적해 주지 않는다. 대신 "앱 전역 계약을 한 store에서 다룬다"는 명확성을 준다.
- 그래서 cross-feature mutable state, session/layout/editor shell 같은 공용 계약에는 잘 맞고, atom 단위 조합이 중심인 화면에는 덜 자연스러울 수 있다.

- 출처: .ref/zustand/learn/getting-started/comparison.md

## 6. 언제 잘 맞고, 언제 경계를 세워야 하는가

잘 맞는 경우:

- 앱 전역에서 읽고 쓰는 mutable client state가 있고, provider boilerplate를 줄이고 싶을 때
- React 밖에서도 같은 store를 읽거나 subscribe해야 할 때
- Redux보다 가볍게 시작하되, 필요하면 reducer/dispatch 스타일을 부분 채택하고 싶을 때
- 하나의 bounded store 아래에 slice를 모아 공용 상태 계약을 만들고 싶을 때

주의가 필요한 경우:

- Next.js SSR/App Router처럼 request scope와 hydration 일관성이 중요한 환경
- 동일 UI를 여러 인스턴스로 띄워 각각 독립 store가 필요할 때
- 상태 조각 수가 많고, 렌더 최적화를 selector보다 dependency graph에 맡기고 싶을 때
- global singleton이 편하다는 이유로 feature-local state까지 모두 store로 끌어올리고 있을 때

- 출처: .ref/zustand/learn/getting-started/comparison.md
- 출처: .ref/zustand/learn/guides/flux-inspired-practice.md
- 출처: .ref/zustand/learn/guides/nextjs.md
- 출처: .ref/zustand/learn/guides/slices-pattern.md

## 7. 설계 체크리스트

- 이 상태는 정말 app-global mutable state인가, 아니면 subtree/request/instance scope인가?
- providerless singleton으로 시작해도 request 간 오염이나 widget 간 공유가 생기지 않는가?
- selector를 직접 설계해도 팀이 rerender 경계를 관리할 수 있는가?
- atom/proxy 기반 모델보다 single store contract가 더 중요한 문제인가?
- Redux처럼 reducer discipline이 필요한가, 아니면 colocated actions가 더 단순한가?
