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
- `use` API는 조건문/반복문 안에서 호출 가능 (전통 Hook과 다름, React 19+).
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
- props를 state에 복사하지 않는다. 단, `initialColor`처럼 "초기값만 사용하고 이후 prop 변경은 무시"하는 의도가 명확하면 예외. 이 경우 prop 이름에 `initial` 또는 `default` 접두어를 붙여 의도를 드러낸다.
- 깊은 중첩 state를 만들지 않는다. flat하게 유지.
- controlled/uncontrolled을 한 컴포넌트에서 혼합하지 않는다.

---

## Effect 판단

**판단 기준**: 외부 시스템과의 동기화가 목적인가?

**DO:**
- Effect는 외부 시스템 동기화 전용이라는 원칙을 기본으로 둔다 (best-effort default).
- 이벤트 핸들러로 충분하면 Effect를 쓰지 않는다.
- 렌더 시점 계산은 컴포넌트 본문이나 `useMemo`에서 한다.
- `useEffectEvent`로 Effect 안에서 최신 값을 읽되 의존성 재트리거를 분리한다.
- exhaustive-deps 경고를 억제하지 않는다. 코드를 재구조화한다.

**DON'T:**
- 데이터 fetch에 raw `useEffect`를 쓰지 않는다. framework 또는 React Query를 쓴다.
- Effect + `useState` 체인으로 다른 Effect를 트리거하지 않는다. 불필요한 렌더 사이클의 원인.
- `useMemo`/`useCallback`을 프로파일링 없이 선제적으로 쓰지 않는다 (React Compiler가 자동 memoization 처리).
- `[]` deps를 "mount 1회 실행" 패턴으로 남용하지 않는다. reactive value를 숨기면 stale closure 발생.

---

## Concurrent Features

**DO:**
- `useTransition`: pending UI(`isPending`) + 중단 가능한 비긴급 업데이트. 탭/라우트 전환, 무거운 목록 재렌더에 사용.
- `startTransition`: component 밖(router, 상태 관리 라이브러리)에서 non-urgent update를 시작할 때. `isPending`이 필요 없는 경우.
- `useDeferredValue`: 입력은 즉시 반영, 결과 시각화(리스트, 차트)는 지연. stale content를 유지하며 background re-render.
- `useDeferredValue` + `memo`를 함께 써야 실제 성능 이점. `memo` 없이 자식에 전달하면 re-render 절감 효과 없음.
- `useDeferredValue`의 값은 primitive이거나 render 밖에서 만든 안정적 객체여야 한다. render 중 새 객체를 만들어 넘기면 매번 background render 재시작.
- Suspense + Transition 조합: 이미 보이는 콘텐츠가 다시 suspend될 때 fallback 점프 방지. 탭/라우트 전환에 필수.
- Suspense boundary는 컴포넌트 단위가 아니라 사용자에게 보일 loading sequence 단위로 배치.
- Suspense는 framework data fetching, `lazy`, `use()`만 활성화. Effect/event handler fetch는 Suspense를 트리거하지 않는다.

**DON'T:**
- controlled input의 state를 Transition으로 감싸지 않는다 (동기 업데이트 필수).
- `startTransition` 안에서 `await` 후 state update 시 transition scope를 이탈한다. `await` 뒤의 update는 다시 `startTransition`으로 감싸거나, async 함수 자체를 전달한다 (React 19 async transition).
- `useDeferredValue`의 레이아웃 시프트 가능성 무시하지 않는다.
- 네트워크 요청 수 절감 목적으로 `useDeferredValue`를 쓰지 않는다. 네트워크 호출 수 제어는 debounce/throttle이 여전히 유효.

---

## Server Components

**DO:**
- 기본은 Server Component (`'use client'` 없으면 서버).
- 서버에서 `async/await` 직접 사용. 클라이언트에서는 `use(promise)`.
- `'use client'` 경계는 모듈 임포트 트리 기준. 렌더 트리가 아님.
- Client Component의 children으로 Server Component를 전달하는 구성 패턴.
- Server Function(`'use server'`): mutation 전용, 데이터 fetch 아님. 입력 항상 재검증.
- `'use server'`는 모듈 레벨(파일 내 모든 export가 Server Function)과 함수 레벨(인라인 개별 함수만)의 두 가지 문법이 존재.
- Server Function은 포괄 개념, Server Action은 action prop이나 action 내에서 호출되는 mutation-focused 하위 개념으로 구분.
- Preload 패턴: 서버/부모에서 Promise를 시작하고, 자식에서 `await`(서버) 또는 `use`(클라이언트)로 소비. 서버에서 만든 Promise는 re-render 간 안정적이지만, client에서 직접 만든 Promise는 매 렌더마다 다시 만들어질 수 있다.

### Server Cache & Async Resources

- `cache(fn)`: request-scoped 중복 제거. **module-level**에서 한 번만 호출해야 같은 memoized function을 여러 컴포넌트에서 공유 가능. cross-request 캐시가 아님.
- `cache`가 async function을 감싸면 결과값보다 먼저 **Promise 자체를 공유**한다. 두 번째 호출은 같은 in-flight Promise에 합류하므로, 부모에서 먼저 호출해 cache에 올리고 자식에서 `await`/`use`로 소비하는 preload 패턴이 가능.
- `cache`는 throw된 error도 cache한다.
- `use(resource)`: Promise 또는 context를 render 중 읽는다. pending 동안 suspend, reject 시 Error Boundary로 전달. 서버에서는 `async`/`await`가 기본이고, `use`는 client resume 쪽이 더 중요.
- `cacheSignal()`: render-scoped `AbortSignal`을 반환. `cache(fetch)` + `signal: cacheSignal()` 조합으로 장시간 query에 abort를 연결. abort 에러와 실제 failure를 구분해 취소는 정상 종료 경로로 분리.

**DON'T:**
- Client Component에서 Server Component를 import하지 않는다.
- `'use server'` 함수에서 사용자 입력을 검증 없이 쓰지 않는다.
- Server Component에서 `useState`/`useEffect` 사용 불가.
- Promise를 자식에서 새로 시작하지 않는다 (부모/서버에서 시작해야 waterfall 방지).
- `cache(fn)`을 컴포넌트 내부에서 호출하지 않는다 (매 렌더마다 별도 cache 인스턴스 생성).
- `cacheSignal()`을 Client Component에서 호출하지 않는다 (현재 항상 `null` 반환).

---

## Actions & Forms

**DO:**
- `<form action={fn}>`: React 19 기본 form 바인딩. `preventDefault()` 수동 처리 대신 이것을 primary로. 함수형 `action`은 항상 POST로 동작.
- `useActionState(reducerAction, initialState, permalink?)`: action 결과를 form state로 축적. 이전 상태를 첫 인자로 받는 reducer 패턴. 여러 `dispatchAction` 호출은 순차 큐잉되어 각 호출이 바로 이전 결과를 `previousState`로 받는다.
- `useFormStatus`: "가장 가까운 부모 form"을 추적. 반드시 form의 **자손 컴포넌트**에서 호출 (컴포넌트가 직접 렌더한 form은 추적 불가). submit 버튼을 별도 컴포넌트로 분리하는 것이 정석.
- `useOptimistic(value, reducer?)`: Action 중 임시 UI를 보여 주되 source of truth를 바꾸지 않는다. Action이 끝나면 실제 `value` 쪽으로 수렴. setter는 반드시 Action 안에서 호출.
- progressive enhancement: JS 없이도 form 동작하도록 Server Function 활용. `useActionState`의 `permalink`로 hydration 전 제출 시 이동 URL을 명시.
- 같은 form에서 submit 종류가 둘 이상이면 `<button formAction={...}>`으로 부모 action을 override.

**DON'T:**
- `useFormStatus`를 form 컴포넌트 자체에서 쓰지 않는다 (자손에서만).
- pending 상태만 필요하면 `useActionState` 대신 `useTransition`으로 충분.
- `useOptimistic` setter를 Action 밖에서 호출하지 않는다 (개발 모드 경고 + 의도치 않은 깜빡임).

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
- `<Activity mode="hidden">`: state와 DOM을 `display: none` CSS-hiding으로 보존하며 자주 돌아올 UI(탭, 드래프트, sidebar)에 사용. hidden 시 Effect는 cleanup되고 subscription도 정리되지만, state와 DOM 자체는 보존.
- 조건부 렌더(`{bool && <C />}`): 완전 폐기할 UI(메모리 즉시 해제, 매번 state 초기화가 맞는 경우)에 사용.
- 판단 기준: "다시 열 때 이어서 써야 하는가?" -> Activity, "닫을 때 완전히 버리는 것이 맞는가?" -> unmount.
- Activity는 React state뿐 아니라 `<textarea>` 입력값, 스크롤 위치, media timecode 같은 **ephemeral DOM state**도 보존한다.
- hidden Activity에서 `<video>`/`<audio>`/`<iframe>` DOM side effect를 수동 정리 (`useLayoutEffect` cleanup). 일반 `useEffect`는 cleanup 시점이 지연될 수 있다.
- Activity를 selective hydration boundary로 활용하여 fallback 없이 hydration 우선순위를 분리.
- pre-rendering 이점을 원하면 Suspense 기반 data source(framework data fetching, `lazy`, `use`) 구조인지 먼저 확인.

**DON'T:**
- hidden Activity의 DOM side effect (video/audio/iframe 재생 지속)를 무시하지 않는다. Effect cleanup이 됐어도 DOM은 살아 있다.
- Effect fetch는 pre-render 되지 않음. Suspense 기반 데이터만 pre-load.
- hidden Activity가 텍스트만 반환하는 컴포넌트를 감싸면 DOM node가 없어 보존할 것이 없을 수 있다. "hidden이면 항상 DOM이 보존된다"고 가정하지 않는다.

---

## SSR & Hydration

**DO:**
- 서버 HTML이 있으면 `hydrateRoot`, 빈 DOM이면 `createRoot`.
- 첫 렌더가 서버 출력과 정확히 일치해야 함 (hydration contract).
- streaming SSR: `renderToPipeableStream` (Node.js) / `renderToReadableStream` (Edge).
- Streaming SSR shell 설계: Suspense 경계 전 최소하지만 완전한 레이아웃을 구성한다.
- Partial pre-rendering: `prerender`로 prelude+postponed 분리, `resume`/`resumeAndPrerender`로 이어 그린다.

**DON'T:**
- 서버 렌더 HTML에 `createRoot`를 쓰지 않는다 (전체 삭제 후 재렌더).
- `suppressHydrationWarning`을 남용하지 않는다 (타임스탬프 등 좁은 범위만).
- `renderToString`은 레거시. streaming API를 사용한다.

---

## React Compiler

**DO:**
- React Compiler는 build-time 자동 memoization 도구. 수동 `useMemo`/`useCallback`/`React.memo` 필요성을 줄인다.
- 컴파일러 없이도 정확한 코드를 먼저 작성 (컴파일러는 최적화 레이어). memoization 없이도 올바르게 동작하는 코드가 전제.
- Babel 파이프라인에서 컴파일러 플러그인을 **첫 번째**로 배치. 원본 소스 형태를 보고 분석해야 하기 때문.
- `target`: React 메이저 버전에 맞춤. React 17/18은 `react-compiler-runtime` devDependency + `target: '17' | '18'` 명시 필요.
- `compilationMode` 선택:
  - `infer`(기본): PascalCase 컴포넌트, `use*` Hook을 heuristic으로 추론. 대부분의 앱에 적합.
  - `annotation`: `"use memo"` 디렉티브가 붙은 함수만 compile. 점진 도입, 보수적 rollout에 적합.
  - `syntax`: Flow component/hook syntax 전용.
  - `all`: 모든 top-level 함수를 compile. 비권장 (React 아닌 util까지 건드림).
- 점진 도입 전략: (1) Babel `overrides`로 디렉터리 단위 rollout, (2) `annotation` + `"use memo"` opt-in, (3) `gating`으로 feature flag A/B 테스트.
- 디렉티브는 escape hatch이지 기본 전략이 아님. `infer`에서 안 잡히면 이름/구조를 React 관례에 맞추는 것이 우선.
- `"use memo"`: `annotation` 모드에서는 opt-in 수단. `infer` 모드에서는 heuristic override 용도로만 제한적으로 사용.
- 검증: React DevTools의 `Memo` badge 확인 + build output에 compiler runtime import 존재 확인.
- production은 `panicThreshold: 'none'` 유지 (문제 함수는 건너뛰고 나머지 빌드 계속).

**DON'T:**
- `"use no memo"`는 임시 이스케이프 해치. 제거 조건/이슈 번호를 반드시 남긴다.
- 컴파일러에 의존해서 부정확한 코드를 방치하지 않는다. Rules of React 위반 코드는 runtime issue 발생 가능.
- manual memoization을 급하게 지우지 않는다. 새 코드는 compiler 우선, 기존 코드는 검증 후 정리.

---

## Resource Hints

**DO:**
- 호스트만 알면 `prefetchDNS`/`preconnect`. speculative 대상이 많을 때는 `preconnect`보다 `prefetchDNS`가 더 적합 (연결 overhead 방지).
- URL까지 알면 `preload`(classic resource) / `preloadModule`(ESM). 다운로드만 당기고 적용은 나중에.
- 즉시 적용/실행 필요하면 `preinit`(classic script/stylesheet) / `preinitModule`(ESM). stylesheet는 `precedence` 필수.
- classic script와 ESM module을 같은 API로 다루지 않는다. ESM은 반드시 module 전용 API 사용.
- `<link rel="stylesheet" precedence>`: 스타일시트 순서 제어. Suspense와 통합되어 stylesheet loading 동안 suspend.
- 중복 호출은 대부분 안전 (같은 href면 한 번으로 취급). hover/focus 시점 warming + 렌더 시 재호출 패턴 허용.
- 정확한 자원을 이미 안다면 host-level 힌트보다 더 구체적인 API(`preload`/`preinit`)를 바로 선택.

**DON'T:**
- SSR/RSC에서 render 외부(모듈 스코프, 요청 핸들러)에서 hint 호출해도 효과 없음. render path 또는 render에서 시작된 async context 안에서만 호출.
- 같은 origin에 대해 `prefetchDNS`/`preconnect`를 쓰지 않는다 (connection/DNS lookup이 이미 끝남).
- responsive image preload에서 `href`만 같다고 같은 요청으로 합쳐질 거라 가정하지 않는다. `imageSrcSet`/`imageSizes`까지 포함해 동일성 관리.
- 프레임워크가 이미 처리하는 리소스에 수동 hint를 중복 추가하지 않는다.
- 아직 현재 페이지에 적용되면 안 되는 stylesheet에 `preinit`를 쓰지 않는다. `preload`가 더 안전.
