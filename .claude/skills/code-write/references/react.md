# React Patterns Reference

research/react/ 13개 주제에서 추출한 코드 작성 패턴.

## Table of Contents

1. [Hooks 규칙](#hooks-규칙)
2. [State 설계](#state-설계)
3. [Effect 판단](#effect-판단)
4. [Concurrent Features](#concurrent-features)
5. [Server Components (RSC)](#server-components)
6. [Actions & Forms](#actions--forms)
7. [Rendering Model](#rendering-model)
8. [Activity & Background UI](#activity--background-ui)
9. [SSR & Hydration](#ssr--hydration)
10. [React Compiler](#react-compiler)
11. [Resource Hints](#resource-hints)

---

## Hooks 규칙

**DO:**
- Hook은 컴포넌트/커스텀훅의 최상위에서만 호출. 조건문/반복문/중첩 함수 안에서 호출 금지.
- `useContext` 대신 조건부/반복 내에서는 `use` API 사용 (React 19+).
- 외부 store 구독은 반드시 `useSyncExternalStore` 사용.
- `useActionState` + `useOptimistic`을 form/mutation 워크플로우의 기본으로.
- `ref`는 prop으로 직접 전달 (React 19+). `forwardRef` 불필요.

**DON'T:**
- `forwardRef`, `Children`, `cloneElement`을 새 코드에 사용하지 않는다.
- 컴포넌트를 직접 호출하지 않는다 (`Component()` → `<Component />`).
- Hook 호출 순서를 변경하는 조건부 패턴 금지.

---

## State 설계

**DO:**
- 관련 state를 하나의 객체로 묶는다 (동시에 업데이트되는 것들).
- 모순 가능한 state를 discriminated union으로 만든다.
- ID만 저장하고, 전체 객체는 derive한다.
- `useReducer` 사용 조건: 복수 핸들러가 같은 state를 건드릴 때, 복잡한 업데이트 시퀀스.
- `useReducer` + Context 분리 패턴: state Context / dispatch Context 분리로 불필요한 리렌더 방지.

**DON'T:**
- props를 state에 복사하지 않는다 (initializer 패턴 제외).
- 깊은 중첩 state를 만들지 않는다. flat하게 유지.
- controlled/uncontrolled을 한 컴포넌트에서 혼합하지 않는다.

---

## Effect 판단

**판단 기준**: 외부 시스템과의 동기화가 목적인가?

**DO:**
- 이벤트 핸들러로 충분하면 Effect를 쓰지 않는다.
- 렌더 시점 계산은 컴포넌트 본문이나 `useMemo`에서 한다.
- `useEffectEvent`로 Effect 안에서 최신 값을 읽되, 의존성에서 제외.
- exhaustive-deps 경고를 억제하지 않는다. 코드를 재구조화한다.

**DON'T:**
- 데이터 fetch에 raw `useEffect`를 쓰지 않는다. framework 또는 React Query를 쓴다.
- Effect 안에서 state를 설정해 다른 Effect를 트리거하는 체인을 만들지 않는다.
- `useMemo`/`useCallback`을 프로파일링 없이 선제적으로 쓰지 않는다 (compiler가 처리).

---

## Concurrent Features

**DO:**
- `useTransition`: pending UI + 중단 가능한 비긴급 업데이트.
- `useDeferredValue`: 입력은 즉시 반영, 결과 시각화는 지연.
- `useDeferredValue` + `memo`를 함께 써야 실제 성능 이점.
- Suspense + Transition: 이미 보이는 콘텐츠의 fallback 점프 방지.

**DON'T:**
- controlled input의 state를 Transition으로 감싸지 않는다 (동기 업데이트 필수).
- `startTransition` 안에서 `await` 사용 금지 (transition scope 이탈).
- `useDeferredValue`의 레이아웃 시프트 가능성 무시하지 않는다.

---

## Server Components

**DO:**
- 기본은 Server Component (`'use client'` 없으면 서버).
- 서버에서 `async/await` 직접 사용. 클라이언트에서는 `use(promise)`.
- `'use client'` 경계는 모듈 임포트 트리 기준. 렌더 트리가 아님.
- Client Component의 children으로 Server Component를 전달하는 구성 패턴.
- Server Function(`'use server'`): mutation 전용, 데이터 fetch 아님. 입력 항상 재검증.

**DON'T:**
- Client Component에서 Server Component를 import하지 않는다.
- `'use server'` 함수에서 사용자 입력을 검증 없이 쓰지 않는다.
- Server Component에서 `useState`/`useEffect` 사용 불가.

**Preload 패턴:**
- 서버/부모에서 Promise를 시작, 자식에서 `await`(서버) 또는 `use`(클라이언트)로 소비.

---

## Actions & Forms

**DO:**
- `<form action={fn}>`: React 19 기본 form 바인딩.
- `useActionState`: action 결과를 form과 함께 유지할 때.
- `useFormStatus`: form 자손 컴포넌트에서만 동작 → submit 버튼을 별도 컴포넌트로 분리.
- `useOptimistic`: 액션 중 임시 UI, 실패 시 자동 롤백.
- progressive enhancement: JS 없이도 form 동작하도록 Server Function 활용.

**DON'T:**
- `useFormStatus`를 form 컴포넌트 자체에서 쓰지 않는다 (자손에서만).
- pending 상태만 필요하면 `useActionState` 대신 `useTransition`으로 충분.

---

## Rendering Model

**DO:**
- state 업데이트는 다음 렌더의 스냅샷을 예약하는 것. 현재 렌더 값은 변하지 않음.
- 명시적 `key` prop으로 state 리셋.
- 렌더 트리(JSX 위치) 기준으로 state가 유지됨을 인지.

**DON'T:**
- 컴포넌트 정의를 다른 컴포넌트 렌더 함수 안에 중첩하지 않는다 (매 렌더마다 state 소멸).
- `setState` 직후 변경된 값을 기대하지 않는다 (스냅샷 모델).

---

## Activity & Background UI

**DO:**
- `<Activity mode="hidden">`: 자주 돌아올 UI(탭, 드래프트)에 state/DOM 유지.
- 조건부 렌더(`{bool && <C />}`): 완전 폐기할 UI에 사용.
- hidden Activity에서 `<video>`/`<audio>`/`<iframe>` 수동 정리 필요.

**DON'T:**
- Activity hidden 상태에서 미디어가 계속 재생될 수 있음을 무시하지 않는다.
- Effect fetch는 pre-render 되지 않음. Suspense 기반 데이터만 pre-load.

---

## SSR & Hydration

**DO:**
- 서버 HTML이 있으면 `hydrateRoot`, 빈 DOM이면 `createRoot`.
- 첫 렌더가 서버 출력과 정확히 일치해야 함 (hydration contract).
- streaming SSR: `renderToPipeableStream` (Node.js) / `renderToReadableStream` (Edge).
- Shell 설계: Suspense 경계 전 최소한의 완전한 레이아웃.

**DON'T:**
- 서버 렌더 HTML에 `createRoot`를 쓰지 않는다 (전체 삭제 후 재렌더).
- `suppressHydrationWarning`을 남용하지 않는다 (타임스탬프 등 좁은 범위만).
- `renderToString`은 레거시. streaming 대안 사용.

---

## React Compiler

**DO:**
- 컴파일러 없이도 정확한 코드를 먼저 작성 (컴파일러는 최적화 레이어).
- Babel 파이프라인에서 컴파일러 플러그인을 첫 번째로 배치.
- `target`: React 메이저 버전에 맞춤.

**DON'T:**
- `"use no memo"`는 임시 이스케이프 해치. 제거 조건/이슈 번호를 반드시 남긴다.
- 컴파일러에 의존해서 부정확한 코드를 방치하지 않는다.

---

## Resource Hints

**DO:**
- 호스트만 알면 `prefetchDNS`/`preconnect`.
- URL까지 알면 `preload`/`preloadModule`.
- 즉시 적용 필요하면 `preinit`/`preinitModule`.
- `<link rel="stylesheet" precedence>`: 스타일시트 순서 제어.

**DON'T:**
- SSR/RSC에서 render 외부(모듈 스코프, 요청 핸들러)에서 hint 호출해도 효과 없음.
- 프레임워크가 이미 처리하는 리소스에 수동 hint를 중복 추가하지 않는다.
