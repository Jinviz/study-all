# React Review Checklist

research/react/ 13개 주제에서 추출한 리뷰 기준.
각 항목: severity + 탐지 패턴 + 위반 시 수정 방향.

## Table of Contents

1. [Hooks 규칙](#hooks-규칙)
2. [State 설계](#state-설계)
3. [Effect 판단](#effect-판단)
4. [Concurrent Features](#concurrent-features)
5. [Server Components](#server-components)
6. [Actions & Forms](#actions--forms)
7. [Rendering Model](#rendering-model)
8. [Activity & Background UI](#activity--background-ui)
9. [SSR & Hydration](#ssr--hydration)
10. [React Compiler](#react-compiler)

---

## Hooks 규칙

### CRITICAL

- **조건부/반복 내 Hook 호출** — if/for/중첩함수 안에서 use* 호출. Hook 호출 순서 불변 규칙 위반. → 최상위로 이동하거나 early return 이전으로 올린다.
- **컴포넌트 직접 호출** — `Component()` 형태의 함수 호출. state 격리 실패. → `<Component />` JSX로 변경.

### WARNING

- **forwardRef/Children/cloneElement 사용** — React 19+에서는 deprecated. → ref를 prop으로 직접 전달, composition 패턴으로 대체.
- **외부 store 구독에 useEffect + setState** — tearing 위험. → `useSyncExternalStore`로 교체.

---

## State 설계

### CRITICAL

- **모순 가능한 state 조합** — `isLoading`과 `error`를 별도 boolean으로 관리. 동시에 true일 수 있는 불가능한 상태 존재. → discriminated union으로 통합 (`type Status = 'idle' | 'loading' | 'error' | 'success'`).

### WARNING

- **props를 state에 복사** — `useState(props.value)`로 props를 복사. 동기화 버그 원인. → props를 직접 사용하거나, initializer 패턴이면 key prop으로 리셋.
- **동시 업데이트되는 state가 분리됨** — 항상 함께 변경되는 2개 이상 state가 별도 `useState`. → 하나의 객체 state 또는 `useReducer`로 묶는다.
- **깊은 중첩 state** — 3단계 이상 중첩된 객체 state. 불변 업데이트 복잡. → flat 구조로 정규화.
- **컴포넌트 정의가 렌더 함수 안에 중첩** — 매 렌더마다 state 소멸. → 외부로 추출.

### INFO

- **복수 핸들러가 같은 state를 건드리는데 useState 사용** — `useReducer`가 더 적합할 수 있음. → 업데이트 로직 복잡도에 따라 판단.

---

## Effect 판단

### CRITICAL

- **Effect 체인** — Effect에서 setState → 다른 Effect 트리거 → 또 setState. 불필요한 렌더 사이클. → 이벤트 핸들러 또는 렌더 시점 계산으로 재구조화.
- **exhaustive-deps 경고 억제** — `// eslint-disable-next-line react-hooks/exhaustive-deps`. → 코드 재구조화로 의존성 정리.

### WARNING

- **데이터 fetch에 raw useEffect** — race condition, 클린업 누락, 캐시 없음. → framework 또는 React Query 사용.
- **외부 시스템 동기화가 아닌 Effect** — 렌더 시점 계산이나 이벤트 핸들러로 충분한 로직을 Effect에 배치. → 컴포넌트 본문/useMemo/이벤트 핸들러로 이동.
- **측정 없는 선제적 useMemo/useCallback** — 프로파일링 근거 없이 모든 곳에 메모이제이션. React Compiler가 처리. → 측정 후 필요한 곳에만.

### INFO

- **useEffectEvent 미사용** — Effect 내에서 최신 값을 읽기 위해 ref를 수동 관리. → `useEffectEvent`로 분리 가능 (canary).

---

## Concurrent Features

### CRITICAL

- **controlled input을 Transition으로 감싸기** — 입력 지연 발생. 동기 업데이트 필수인 state를 비동기화. → 입력 state는 Transition 밖에서 즉시 업데이트.
- **startTransition 안에서 await** — transition scope 이탈, 이후 업데이트가 transition에 포함 안 됨. → await 없이 비동기 함수 자체를 전달 (React 19 async transition).

### WARNING

- **useDeferredValue를 memo 없이 사용** — 지연 값이 자식에 전달되지만 자식이 memo 안 됨. 성능 이점 없음. → `memo`와 함께 사용.
- **Suspense fallback으로 레이아웃 시프트** — fallback과 실제 콘텐츠의 크기 불일치. → skeleton/placeholder로 동일 레이아웃 유지.

---

## Server Components

### CRITICAL

- **Client Component에서 Server Component import** — `'use client'` 파일에서 서버 전용 코드를 직접 import. → children/props로 Server Component를 전달하는 composition 패턴.
- **Server Function에서 입력 미검증** — `'use server'` 함수가 클라이언트 입력을 검증 없이 사용. 보안 위험. → 모든 인자를 재검증.
- **Server Component에서 useState/useEffect** — 서버에서 실행 불가. → 클라이언트 필요 부분만 `'use client'`로 분리.

### WARNING

- **불필요한 'use client'** — 상호작용/state/effect 없는 컴포넌트에 `'use client'` 지시어. 서버 렌더링 이점 상실. → 지시어 제거, 필요 시 하위 컴포넌트만 분리.
- **Server Function을 데이터 fetch에 사용** — `'use server'`는 mutation 전용. → 데이터 fetch는 서버 컴포넌트의 async/await 또는 loader 패턴.

### INFO

- **Preload 패턴 미적용** — 서버/부모에서 Promise를 시작하지 않고, 자식에서 직접 await. waterfall 발생. → 부모에서 Promise 시작, 자식에서 `use(promise)` 소비.

---

## Actions & Forms

### WARNING

- **useFormStatus를 form 컴포넌트 자체에서 사용** — form의 자손 컴포넌트에서만 동작. → submit 버튼을 별도 컴포넌트로 분리.
- **pending만 필요한데 useActionState 사용** — 불필요한 복잡도. → `useTransition`으로 충분.

### INFO

- **progressive enhancement 미고려** — Server Function 없이 클라이언트 전용 form. JS 비활성화 시 동작 불가. → `<form action={serverFn}>` 패턴 검토.

---

## Rendering Model

### CRITICAL

- **setState 직후 변경된 값 기대** — 스냅샷 모델 위반. `setState(x); console.log(state)` — 이전 값 출력. → 다음 렌더에서 반영됨을 인지.

### WARNING

- **key prop 없이 리스트 아이템 state 리셋 기대** — 같은 위치의 같은 타입 컴포넌트는 state 유지. → 명시적 `key`로 state 리셋.
- **변경 가능한 객체를 state에 직접 mutate** — 불변성 위반. 리렌더 안 됨. → 새 객체/배열 생성.

---

## Activity & Background UI

### WARNING

- **hidden Activity에서 미디어 미정리** — `<video>`, `<audio>`, `<iframe>`이 hidden 상태에서 계속 재생. → `useLayoutEffect` cleanup으로 정지.
- **자주 돌아올 UI에 조건부 렌더** — `{bool && <C />}`로 탭/드래프트 UI 구현. state 소멸. → `<Activity mode="hidden">`으로 state/DOM 유지.

---

## SSR & Hydration

### CRITICAL

- **서버 렌더 HTML에 createRoot 사용** — 전체 DOM 삭제 후 재렌더. 깜빡임 + 성능 손실. → `hydrateRoot` 사용.
- **hydration 불일치** — 서버와 클라이언트의 첫 렌더 출력이 다름. → 조건부 렌더링을 `useEffect` 내로 이동, `suppressHydrationWarning` 최소 범위.

### WARNING

- **renderToString 사용** — 레거시 API. streaming 불가. → `renderToPipeableStream`(Node) 또는 `renderToReadableStream`(Edge).
- **suppressHydrationWarning 남용** — 넓은 범위에 적용. hydration 버그 은폐. → 타임스탬프 등 불가피한 곳만.

---

## React Compiler

### INFO

- **"use no memo" 사용 시 이슈 번호 없음** — 임시 이스케이프 해치이나 제거 조건이 없음. → TODO/이슈 번호 주석 추가.
- **Babel 플러그인 순서** — React Compiler 플러그인이 첫 번째가 아님. → 첫 번째로 배치.
