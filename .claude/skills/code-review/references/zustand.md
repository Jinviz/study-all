# Zustand Review Checklist

research/zustand/ 11개 주제에서 추출한 리뷰 기준. Zustand v5 기준.
각 항목: severity + 탐지 패턴 + 위반 시 수정 방향.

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

---

## Store 생성 & API 선택

### CRITICAL

- **selector 반환값을 직접 mutate** — state가 갱신되지 않고 UI가 stale. -> 새 snapshot으로 교체. `set`/`setState`만 통과.
- **Next.js에서 module-level singleton store export** — request 간 state 공유/오염. -> `createStore` factory + Context provider로 per-request store 생성.

### WARNING

- **store identity가 동적/scoped인데 `create`만 사용** — widget/tab별 독립 인스턴스 불가. -> `createStore` + React Context + `useStore` 패턴.
- **state와 action이 분리된 위치에 흩어져 있음** — discoverability 저하. -> 기본값은 colocate. 외부 action이 필요하면 팀 기준 문서화.
- **`getInitialState()` 없이 reset 구현** — 임의 snapshot으로 reset하면 초기 계약과 불일치. -> `store.getInitialState()` 기준.

---

## State Updates & Immutability

### CRITICAL

- **state 객체 직접 mutate (`push`, `splice`, `sort`, `Map.set` 등)** — change detection 실패, rerender 누락. -> immutable 연산으로 새 인스턴스 생성.
- **`Map`/`Set` 업데이트 시 기존 인스턴스에 직접 수정** — 참조 유지로 rerender 미발생. -> `new Map(state.foo)` / `new Set(state.bar)`로 새 인스턴스 생성 후 수정. Map/Set은 object/array보다 update discipline이 더 엄격하다.

### WARNING

- **데이터 형태별 update 방식 혼동** — shallow merge는 object store의 flat field에만 적용. array/primitive root는 `replace: true` 필수, Map/Set은 새 인스턴스 생성 필수. -> 데이터 형태에 맞는 update 패턴 사용.
- **nested object에 shallow merge만 기대** — `set`의 merge는 one-level only. 깊은 필드 누락. -> 각 단계에서 spread 복사 또는 `immer` 사용.
- **object store에서 `replace: true`를 부분 갱신에 사용** — 기존 필드가 모두 사라짐. -> `replace: true`는 전체 교체 전용. 부분 갱신은 shallow merge.
- **primitive/array root state에서 `replace` 미지정** — merge 의미가 없는 root에서 의도치 않은 동작. -> `replace: true` 명시.
- **nested update가 반복되는데 state shape 재검토 없음** — 보일러플레이트 증가, 실수 위험. -> 평탄화 또는 slice 경계 분리 검토.

---

## Selectors & Render Optimization

### CRITICAL

- **selector에서 매번 새 object/array/function 생성 (v5)** — v4에서는 불필요한 rerender(비효율)였지만 v5에서는 infinite loop(버그). -> `useShallow` 사용 또는 selector 결과를 stable reference로 변경.
- **`state.action ?? () => {}` 같은 inline fallback function** — v5에서 매 render 새 참조 생성, infinite loop. -> 미리 선언된 fallback reference 반환.

### WARNING

- **selector 없이 전체 state 구독** — 어떤 필드가 바뀌어도 rerender. -> 필요한 slice만 selector로 추출.
- **`[state.value, state.action]` tuple을 `useShallow` 없이 반환** — 매번 새 배열 참조. -> `useShallow`로 감싸기.
- **custom equality를 `useShallow`로 해결 가능한데 `traditional` 계열 사용** — 불필요한 복잡도와 peer dependency 추가. -> 우선순위: selector shape 개선 -> `useShallow` -> `traditional`.
- **파생 가능한 값을 store에 별도 저장** — redundant state로 sync 비용 증가, 버그 위험. -> selector에서 계산. 이미 다른 state에서 계산할 수 있는 값은 저장하지 않는다.

---

## Store Composition & Slices

### WARNING

- **middleware를 개별 slice 안에 적용** — unexpected issues 발생 가능. slice는 상태 정의 단위이고 middleware stack은 store boundary 단위다. -> combined store에만 middleware 적용.
- **cross-slice action이 과다** — slice 경계가 잘못된 신호. 같은 coordination truth를 다루는 slice가 분리되어 있을 가능성. -> 경계 재검토, 같은 coordination truth면 하나의 slice로 병합.
- **파생 가능한 값을 store에 저장** — redundant state로 sync 비용 증가, 버그 위험. -> selector에서 계산.
- **feature-local state까지 전역 store에 끌어올림** — 불필요한 전역 계약. -> component state나 scoped store로 유지.

### INFO

- **단일 store 내 slice 없이 모든 state를 flat하게 나열** — 규모가 커지면 관리 어려움. -> feature/도메인 단위 slice creator 분리 검토.

---

## Middleware

### CRITICAL

- **`immer(devtools(...))` 순서로 middleware 조합** — devtools가 `setState`를 mutate하는데 그 정보가 유실. -> `devtools(immer(...))` -- devtools를 가장 바깥에.
- **Immer class object에 `[immerable] = true` 누락** — proxy가 아닌 원본 mutation. subscription 미호출. -> class에 `[immerable] = true` 추가.

### WARNING

- **`devtools` 사용 시 action 이름 미지정** — DevTools timeline에 `anonymous`로 표시. -> 세 번째 인자로 action type 명시.
- **middleware를 `create` 바로 안쪽이 아닌 중간 wrapper에서 조합** — contextual inference 실패. -> `create` 바로 안쪽에서 조합.
- **middleware를 개별 slice에 적용** — slice는 상태 정의 단위, middleware는 store boundary 단위. -> 최종 combined store에만 적용.
- **dynamic/scoped store에서 devtools cleanup 누락** — DevTools 연결 누적. -> `store.devtools.cleanup()` 호출.
- **외부 subscriber가 특정 slice만 필요한데 전체 state를 구독** — 불필요한 callback 호출. -> `subscribeWithSelector` middleware로 `store.subscribe(selector, listener)` 사용.
- **`combine` middleware의 type-safety tradeoff 무시** — `get`, `set`, `store` 파라미터 타입이 merged state보다 좁게 보일 수 있음. -> replace semantics, `Object.keys(get())` 같은 경계에서 실제 타입과 불일치 주의.

---

## Persistence & Hydration

### CRITICAL

- **async storage에서 persisted 값이 즉시 available하다고 가정** — 초기 render에서 default state로 잘못된 판단 (예: auth 상태). -> hydration 완료 전 fallback/loading 분리.
- **v5에서 store creation 시 초기 state 자동 저장 기대** — v5에서 제거됨. seed data 의존 코드 실패. -> 명시적으로 state 설정.

### WARNING

- **`partialize` 없이 전체 state를 persist** — action, derived state, 임시값까지 저장됨. -> `partialize`로 저장 범위 제한.
- **nested object partial persistence에 기본 shallow merge 사용** — 누락 필드 발생. -> custom deep merge 구현.
- **schema 변경 시 `version`/`migrate` 미사용** — 이전 persisted state와 현재 구조 불일치. -> `version` 올리고 `migrate` 작성.
- **SSR에서 automatic hydration 사용** — server/client render 불일치 시 hydration warning. -> `skipHydration: true` + manual `rehydrate()`.
- **hydration readiness 미관리** — flicker, mismatch. -> `hasHydrated`/`onFinishHydration`으로 명시적 관리.

### INFO

- **URL 연동을 store 로직으로 직접 구현** — persist의 storage adapter 패턴이 더 단순. -> custom `StateStorage` + `createJSONStorage` 사용.

---

## TypeScript

### CRITICAL

- **creator 초기화 구간에서 `get()` 동기 호출** — runtime `undefined`. 타입은 `get(): T`로 보이지만 store 미완성. -> `get()`은 action 내부에서만 사용.

### WARNING

- **`create<T>(...)` 대신 `create(...)` 사용 (타입 미지정)** — state 타입 추론 실패. -> `create<T>()(...)` curried form 사용.
- **`combine` + `replace: true`로 action 소실 위험** — `set({...}, true)`가 action까지 덮어씀. -> replace 사용 시 action 포함 여부 확인.
- **`combine` middleware의 type-safety tradeoff 무시** — `get`, `set`, `store` 파라미터 타입이 merged state보다 좁게 추론. `Object.keys(get())` 같은 경계에서 실제 타입과 불일치 가능. -> 경계 케이스에서 타입 확인.
- **slice + middleware에서 `StateCreator` mutator tuple 불일치** — 타입 에러. -> 실제 middleware stack에 맞게 mutator tuple 조정.
- **state 타입을 매번 재선언** — 중복. -> `typeof initialState` 또는 `ExtractState<typeof store>` 재사용.

---

## Testing & Reset

### CRITICAL

- **테스트 간 store singleton reset 누락** — 이전 테스트 state 오염으로 flake. -> `afterEach`에서 `store.setState(store.getInitialState(), true)` 필수.

### WARNING

- **scoped/context store 테스트에서 instance 미주입** — 전역 store와 충돌. -> 테스트마다 `Provider`에 테스트용 store instance 직접 주입.
- **store creator가 bound hook에 인라인** — context-scoped harness로 재사용 불가. -> store creator 분리.

### INFO

- **store 내부 구현만 직접 테스트** — 사용자 관점 누락. -> RTL + user event 기반 component 테스트 우선.

---

## SSR & Next.js

### CRITICAL

- **RSC에서 store 읽기/쓰기** — hook/context 사용 불가, 아키텍처 위반. -> store는 client boundary 아래로.
- **서버/클라이언트 초기값 불일치** — hydration error. -> 같은 초기 snapshot 재구성. 초기값에 시간/랜덤/브라우저 상태를 넣으려면 hydration 이후 effect로 옮기거나 서버에서 계산한 값을 props로 넘긴다.
- **per-request store 미사용** — Next.js 서버에서 module-level singleton store를 그대로 사용하면 request 간 state 공유/오염. -> `createStore` factory + Context provider로 request마다 새 store 생성.

### WARNING

- **App Router에서 store provider가 server component** — hook 사용 불가. -> `'use client'` 명시.
- **provider를 layout/page 중 잘못된 scope에 배치** — session shell을 page에 두면 navigation마다 초기화, route state를 layout에 두면 상태 유지. -> 상태 유지 범위에 맞게 배치.
- **`useState(() => createStore())` 패턴 미사용** — client rerender마다 새 store 생성. -> `useState`로 초기화하여 instance 유지.

### INFO

- **props 기반 초기화 미사용** — 서버 데이터를 store에 넣기 위해 useEffect 사용. -> `createStore(initProps)` + Context wrapper로 DI.
