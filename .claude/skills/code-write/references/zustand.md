# Zustand Patterns Reference

research/zustand/ 11개 주제에서 추출한 코드 작성 패턴. Zustand v5 기준.

## Table of Contents

1. [Store 생성 & API 선택](#store-생성--api-선택)
2. [State Updates & Immutability](#state-updates--immutability)
3. [Selectors & Render Optimization](#selectors--render-optimization)
4. [Store Composition & Slices](#store-composition--slices)
5. [Middleware](#middleware)
6. [Persistence & Hydration](#persistence--hydration)
7. [TypeScript](#typescript)
8. [Testing & Reset](#testing--reset)
9. [SSR & Next.js](#ssr--nextjs)
10. [Vanilla Store & External Integration](#vanilla-store--external-integration)

---

## Store 생성 & API 선택

**DO:**
- React 전역 shared state를 바로 만들 때는 `create`를 사용한다.
- React 밖에서도 읽거나 subscribe해야 하면 `createStore` + `useStore(store, selector)`를 사용한다.
- state와 action을 같은 store 안에 colocate한다 (flux-inspired 기본값).
- store 초기 상태 복원이 필요하면 `store.getInitialState()`를 기준점으로 사용한다.

**DON'T:**
- Next.js/SSR 환경에서 module-level singleton store를 그대로 export하지 않는다. request 간 공유 위험.
- selector가 돌려준 값을 직접 mutate하지 않는다. 새 snapshot으로 교체해야 한다.
- store identity가 동적이거나 scoped인데 `create`만으로 해결하려 하지 않는다. vanilla store + context 패턴 사용.

---

## State Updates & Immutability

**DO:**
- flat field update는 `set`의 shallow merge를 활용한다 (`...state` 불필요).
- nested object 업데이트 시 각 단계에서 새 객체를 spread로 만든다.
- primitive/array root state는 `replace: true`를 명시한다.
- array 업데이트에 immutable 연산(`filter`, `map`, `toSpliced`, `toSorted`)을 사용한다.
- `Map`/`Set` 업데이트 시 반드시 `new Map()`/`new Set()`으로 새 인스턴스를 만든다.
- nested update가 길어지면 state shape 평탄화나 slice 경계 분리를 먼저 검토한다.

**DON'T:**
- state 객체를 직접 mutate하지 않는다 (`push`, `splice`, `sort`, `Map.set` 등).
- nested object에 shallow merge만 기대하지 않는다. `set`의 merge는 one-level only.
- object store에서 `replace: true`를 부분 갱신 용도로 사용하지 않는다. snapshot 전체 교체 의미.

---

## Selectors & Render Optimization

**DO:**
- primitive나 기존 참조를 그대로 반환하는 selector를 기본으로 사용한다.
- 여러 필드를 object/tuple로 묶어 읽을 때는 `useShallow(selector)`를 사용한다.
- equality 문제 해결 우선순위: selector shape 개선 -> `useShallow` -> custom equality (`traditional`).
- v5에서 selector가 stable reference를 반환하는지 확인한다 (unstable하면 infinite loop 위험).

**DON'T:**
- selector 없이 전체 state를 구독하지 않는다. 가장 넓은 구독면.
- selector 안에서 매번 새 object/array/function을 생성하지 않는다 (v5에서 infinite loop 가능).
- `[state.value, state.action]` 같은 tuple을 `useShallow` 없이 반환하지 않는다.
- `state.action ?? () => {}` 같은 inline fallback function을 selector 안에서 만들지 않는다.

---

## Store Composition & Slices

**DO:**
- 앱 전역 상태는 single bounded store 아래 slices로 모듈화한다.
- slice creator를 만들고 `create((...a) => ({ ...sliceA(...a), ...sliceB(...a) }))`로 합친다.
- 파생 가능한 값은 store에 저장하지 않고 selector에서 계산한다.
- store boundary는 "누가 coordination truth를 소유해야 하는가"로 결정한다.

**DON'T:**
- middleware를 개별 slice 안에 적용하지 않는다. combined store에만 적용한다.
- cross-slice action이 많으면 slice 경계를 재검토한다. 경계가 잘못된 신호일 수 있다.
- 파생 state를 별도 slice에 저장하지 않는다. cross-slice sync 비용이 커진다.

---

## Middleware

**DO:**
- middleware를 `create` 바로 안쪽에서 조합한다.
- `devtools`를 middleware stack의 가장 바깥에 둔다: `devtools(immer(...))`.
- `devtools` 사용 시 action 이름을 명시적으로 넘긴다 (세 번째 인자).
- nested update가 잦으면 `immer` middleware로 보일러플레이트를 줄인다.
- dynamic/scoped store에서 devtools를 사용하면 `store.devtools.cleanup()`으로 정리한다.

**DON'T:**
- `immer(devtools(...))` 순서로 조합하지 않는다. devtools는 항상 마지막(가장 바깥).
- middleware를 개별 slice에 적용하지 않는다. 최종 combined store에만.
- Immer `[immerable] = true` 없이 class object를 draft에 넣지 않는다.

---

## Persistence & Hydration

**DO:**
- `persist` 사용 시 `partialize`로 저장 범위를 제한한다.
- schema 변경 시 `version`을 올리고 `migrate`로 이전 구조를 변환한다.
- nested object partial persistence 시 custom deep merge를 구현한다 (기본 shallow merge 불충분).
- async storage 사용 시 hydration 완료 전 fallback/loading 상태를 분리한다.
- SSR에서는 `skipHydration: true` + manual `rehydrate()`를 사용한다.
- hydration readiness를 `hasHydrated`/`onFinishHydration`으로 명시적으로 관리한다.
- URL 연동은 store 로직이 아니라 persist의 custom `StateStorage`로 구현한다.

**DON'T:**
- action, 임시 derived state, request-scoped 값을 persist하지 않는다.
- v5에서 store creation 시 초기 state가 자동 저장된다고 가정하지 않는다 (v5에서 제거됨).
- async storage에서 persisted 값이 page load 시 즉시 available하다고 가정하지 않는다.

---

## TypeScript

**DO:**
- 기본 store 타입은 `create<T>()(...)` curried form을 사용한다 (T의 invariance 때문).
- `combine`/`redux` 같은 state-creating middleware는 curried form 없이도 타입 추론 가능.
- state 타입 재사용에 `typeof initialState` 또는 `ExtractState<typeof store>`를 사용한다.
- vanilla store가 많으면 bounded `useStore` hook helper를 공통화한다.
- dynamic `replace` flag는 `Parameters<typeof store.setState>`로 타입 안전하게 다룬다.

**DON'T:**
- creator 초기화 구간에서 `get()`을 동기 호출하지 않는다. runtime에서 `undefined` 가능.
- `combine` 사용 시 `set({ ..., replace: true })`로 action을 지워 버리지 않도록 주의한다.
- slice + middleware에서 `StateCreator` mutator tuple이 실제 stack과 맞지 않는 채로 두지 않는다.

---

## Testing & Reset

**DO:**
- module singleton store는 `afterEach`에서 `store.setState(store.getInitialState(), true)`로 reset한다.
- scoped/context store는 테스트마다 instance를 직접 주입한다.
- store creator를 분리하여 bound store와 context store에서 재사용한다.
- component 테스트는 RTL + user event 기준, store 테스트는 `getState()` assert 기준으로 분리한다.

**DON'T:**
- 테스트 간에 store singleton이 이전 state를 끌고 오게 두지 않는다.
- store 내부 구현만 두드리는 테스트로 끝내지 않는다. 사용자 관점 component 테스트 우선.

---

## SSR & Next.js

**DO:**
- Next.js에서는 `createStore` factory + React Context provider로 request마다 새 store를 만든다.
- provider 안에서 `useState(() => createStore())`로 client rerender 동안 instance를 유지한다.
- App Router에서 store provider를 client component(`'use client'`)로 둔다.
- 서버와 클라이언트가 같은 초기 snapshot을 재구성하도록 한다.
- provider를 layout scope / page scope 중 상태 유지 범위에 맞게 배치한다.
- props 기반 초기화: `createStore(initProps)` + Context wrapper로 서버 데이터를 주입한다.

**DON'T:**
- RSC(React Server Component)에서 store를 읽거나 쓰지 않는다. hook/context 사용 불가.
- Next.js에서 `export const useStore = create(...)` 패턴을 그대로 사용하지 않는다. request 간 오염.
- 서버/클라이언트 초기값이 다른 store를 두지 않는다. hydration error 발생.

---

## Vanilla Store & External Integration

**DO:**
- store identity를 값처럼 넘기거나 캐시해야 하면 `createStore`를 사용한다.
- 외부 subscriber가 특정 slice만 필요하면 `subscribeWithSelector` middleware를 사용한다.
- store identity 모델을 먼저 결정한다: global singleton / keyed global (Map) / scoped (context) / keyed scoped.

**DON'T:**
- 외부 이벤트 핸들러에서 state 객체를 직접 mutate하지 않는다. `set`/`setState`만 사용한다.
- React 18 미만에서 non-React callback의 action 호출 시 `unstable_batchedUpdates` 누락에 주의한다.
