# Zustand Vanilla Stores & External Integration

리서치 기준일: 2026-04-05

## 1. vanilla store는 "React 밖에서도 살아 있는 store instance"가 필요할 때 쓴다

- `createStore`는 hook이 아니라 `StoreApi`를 반환한다.
- 이 API에는 `setState`, `getState`, `getInitialState`, `subscribe`가 붙어 있어, React 없이도 state를 읽고 쓰고 구독할 수 있다.
- 문서 예시는 DOM event listener가 `store.getState().setPosition(...)`을 호출하고, 별도 `render` 함수가 `subscribe`로 상태를 받아 DOM을 갱신하는 구조를 반복해서 보여 준다.
- 그래서 vanilla store의 핵심 가치는 "state를 React component lifecycle 밖의 값"으로 먼저 두는 데 있다.

실무 해석:

- store identity 자체를 인자로 넘기거나 캐시해야 하면 `create`보다 `createStore`가 자연스럽다.
- DOM bridge, 테스트 fixture, route/tab/widget별 독립 인스턴스, 외부 이벤트 소스 연결이 대표적인 진입점이다.

- 출처: .ref/zustand/reference/apis/create-store.md
- 출처: .ref/zustand/reference/hooks/use-store.md

## 2. `useStore(store, selector)`는 vanilla store를 React 구독으로 되돌리는 브리지다

- `useStore`는 vanilla store instance와 selector를 받아 현재 state 기반 값을 반환한다.
- 즉 vanilla store를 만든 뒤에도 React 안에서는 bound store와 비슷하게 selector 중심으로 소비할 수 있다.
- 문서는 이 패턴을 네 가지로 나눠 보여 준다: global vanilla store, dynamic global store, scoped store, dynamic scoped store.
- 이 분류는 결국 "store identity를 어디서 만들고, 누가 소유하며, 얼마나 동적으로 바뀌는가"를 기준으로 한다.

실무 해석:

- React consumer가 많아도 store identity가 고정 singleton이면 module-level vanilla store + `useStore`로 충분하다.
- 반대로 store가 tab key, widget key, request scope에 따라 달라지면 `createStore` factory와 context가 공식 패턴에 더 가깝다.

- 출처: .ref/zustand/reference/hooks/use-store.md
- 출처: .ref/zustand/reference/apis/create-store.md

## 3. 공식 문서가 보여 주는 store identity 패턴은 네 가지다

### global vanilla store

- module scope에서 store 하나를 만들고, 여러 컴포넌트가 `useStore(positionStore, selector)`로 같은 인스턴스를 읽는다.
- React 밖 imperative code와 React 컴포넌트가 동일 store를 공유하기 가장 쉬운 형태다.

### dynamic global store

- key별 store를 `Map`에 캐시하고, 현재 key에 맞는 store를 골라 `useStore(...)`로 읽는다.
- 탭별 state처럼 "전역 접근은 가능하지만, 인스턴스는 여러 개"인 경우를 겨냥한다.

### scoped store

- `createContext`로 store instance를 subtree에 주입하고, custom hook 내부에서 `useStore`를 호출한다.
- 같은 컴포넌트를 여러 번 렌더해도 provider마다 독립 store를 가질 수 있다.

### dynamic scoped store

- context 안에 "store들의 컬렉션"을 두고, 현재 key에 맞는 store를 꺼내 `useStore`로 읽는다.
- scoped boundary와 key-based multi-instance를 동시에 가져가야 할 때 쓰는 패턴이다.

실무 해석:

- Zustand 문서는 providerless를 강조하지만, vanilla store 섹션에서는 오히려 context를 적극적으로 쓰며 scope를 제어한다.
- 즉 "providerless"는 context를 금지하는 철학이 아니라, 필요 없을 때 생략할 수 있다는 뜻에 가깝다.

- 출처: .ref/zustand/reference/hooks/use-store.md

## 4. 외부 연동의 기본은 `getState`와 `subscribe`다

- `getState`는 현재 snapshot과 action에 imperative하게 접근하는 진입점이다.
- `subscribe`는 state가 바뀔 때마다 callback을 실행하므로, React 밖 렌더링이나 logger, 외부 시스템 동기화에 사용된다.
- `createStore` 문서의 예시는 DOM `mouseenter`, `pointermove`, `input` 같은 브라우저 이벤트에서 store를 갱신하고, `render` 함수는 `subscribe`로 다시 DOM에 반영한다.
- 이 구조는 React가 state owner가 아니라 store consumer 중 하나일 수 있음을 보여 준다.

실무 해석:

- canvas, vanilla DOM overlay, embedded widget, custom event bus 같은 곳에서는 store를 중심에 두고 React는 보조 consumer로 둘 수 있다.
- 다만 문서의 troubleshooting이 보여 주듯, 외부 이벤트 핸들러에서 state 객체를 직접 mutate하면 렌더가 갱신되지 않는다. 외부 환경에서도 update 규칙은 여전히 immutable해야 한다.

- 출처: .ref/zustand/reference/apis/create-store.md

## 5. `subscribeWithSelector`는 외부 side effect의 구독면을 줄이는 도구다

- 기본 `subscribe`는 전체 state update마다 callback을 받는다.
- `subscribeWithSelector` middleware를 쓰면 `store.subscribe(selector, listener)` 형태로 partial state만 구독할 수 있다.
- 공식 예시는 `state.position`만 렌더링에 연결하고, `state.position.x`만 별도로 로깅한다.
- 문서 표현대로, 이것은 external state management에 granular subscription을 붙이는 방법이다.

실무 해석:

- 외부 시스템이 특정 slice만 필요할 때 full-state subscription보다 `subscribeWithSelector`가 더 명확하다.
- DOM effect, analytics, URL sync, imperative adapter가 일부 필드만 신경 쓴다면 selector를 먼저 명시하는 쪽이 유지보수에 유리하다.

- 출처: .ref/zustand/reference/middlewares/subscribe-with-selector.md

## 6. URL 연동은 store를 직접 URL에 묶기보다 storage 계층을 교체하는 방식으로 붙인다

- URL hash 가이드는 custom `StateStorage`를 만들고, `persist`의 `storage` 옵션에 `createJSONStorage(() => hashStorage)`를 넘긴다.
- query parameter 예시도 같은 구조를 쓴다. URL이 비어 있지 않으면 URL에서 먼저 읽고, 아니면 `localStorage`에서 읽는 이중 storage를 만든다.
- 즉 공식 패턴은 "store가 URL을 직접 다루는 것"보다 "persist storage 구현을 URL-aware하게 교체하는 것"이다.
- shareable URL 예시는 store state 일부와 `version` 필드를 직렬화해 다시 URL을 생성한다.

실무 해석:

- URL은 store의 또 다른 view이자 persistence backend로 취급하는 편이 Zustand 문서 흐름과 맞다.
- 이 방식은 외부 저장소를 바꿔 끼우는 구조라서 localStorage, hash, query parameter를 같은 persist 인터페이스 아래에서 조합하기 쉽다.

- 출처: .ref/zustand/learn/guides/connect-to-state-with-url-hash.md

## 7. 설계 체크리스트

- 이 상태는 React hook export보다 store instance 자체를 값처럼 다뤄야 하는가?
- singleton/global, keyed global, scoped, keyed scoped 중 어느 identity 모델이 맞는가?
- 외부 subscriber가 전체 state를 봐야 하는가, 아니면 `subscribeWithSelector`로 slice를 좁혀야 하는가?
- DOM/URL/storage/event bus 연동 코드가 state를 직접 mutate하지 않고 `set`/`setState`만 통과하는가?
- URL sync가 필요하다면 store 로직이 아니라 storage 계층에 붙이는 편이 더 단순한가?
