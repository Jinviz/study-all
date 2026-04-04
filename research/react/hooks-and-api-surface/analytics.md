# Hooks & API 전체 분석 — 핵심 분석

리서치 기준일: 2026-04-04

## 1. 이 주제는 Hook 사용법 심화가 아니라 "React reference surface map"이다

- React reference는 크게 `react`, `react-dom`, `react-dom/client`, `react-dom/server`, `react-dom/static`으로 나뉜다.
- 이 문서의 역할은 "어떤 기능이 어느 package에 속하는가", "component-level API인가, app bootstrap API인가", "stable인가 canary/experimental인가"를 빠르게 판단하게 하는 것이다.
- 그래서 `#2 Hooks 심층`처럼 `useEffect`/`useMemo`의 세부 사용 판단을 길게 반복하지 않는다. 대신 전체 inventory와 경계만 정리한다.
- 실무에서 이 문서가 답하는 질문은 다음에 가깝다.
  - 이 기능은 `react`에서 import하나, `react-dom`에서 import하나?
  - Hook인가, built-in component인가, static API인가?
  - 컴포넌트 안에서 직접 쓰는가, 앱 진입점에서만 쓰는가?
  - 최신 stable 기본값인가, canary/experimental인가?

- 출처: `.ref/react/reference/react/index.md`, `.ref/react/versions.md`

## 2. `react`의 built-in Hooks는 "컴포넌트 내부 상태/동기화/우선순위"를 다루는 기본 surface다

| 분류 | Hook | 기본 역할 |
|---|---|---|
| State | `useState`, `useReducer` | 로컬 상태 보존, 갱신 로직 캡슐화 |
| Context | `useContext` | 상위 provider의 값 읽기 |
| Ref | `useRef`, `useImperativeHandle` | 렌더와 무관한 값 보존, imperative surface 노출 |
| Effect | `useEffect`, `useLayoutEffect`, `useInsertionEffect`, `useEffectEvent` | 외부 시스템 동기화, 레이아웃/스타일 타이밍 제어, Effect 내부 비반응 이벤트 분리 |
| Performance / Transition | `useMemo`, `useCallback`, `useTransition`, `useDeferredValue` | 계산/함수 캐시, non-blocking update, 지연된 값 |
| Other / Integration | `useId`, `useDebugValue`, `useSyncExternalStore`, `useActionState`, `useOptimistic` | 접근성 ID, DevTools 표시, 외부 store 구독, Action 상태/optimistic UI |

- React docs의 built-in Hooks 목록은 결국 "대부분의 컴포넌트가 직접 쓰는 surface"를 모아 둔 것이다.
- `useActionState`와 `useOptimistic`은 이름만 보면 niche처럼 보이지만, React 19 이후에는 Actions 흐름의 핵심 built-in Hook으로 취급하는 편이 정확하다.
- `useFormStatus`는 비슷한 흐름에 속하지만 `react-dom`에 있다. 이유는 이 Hook이 "부모 `<form>`의 DOM 기반 제출 상태"를 읽기 때문이다.

핵심 경계:
- Hook은 기본적으로 top-level 호출 규칙을 따른다.
- 예외처럼 보이는 render-time resource read는 `use`가 맡는데, 이건 docs에서도 Hook이 아니라 API로 분리한다.

- 출처: `.ref/react/reference/react/hooks.md`, `.ref/react/reference/react/useActionState.md`, `.ref/react/reference/react/useOptimistic.md`, `.ref/react/reference/react-dom/hooks/index.md`, `.ref/react/reference/react-dom/hooks/useFormStatus.md`

## 3. `use`는 Hook 묶음이 아니라 "resource read API"로 따로 봐야 한다

- `use(resource)`는 Promise나 context 같은 resource를 render 중에 읽는다.
- docs가 `use`를 Hooks가 아니라 APIs 아래에 둔 이유는 역할과 호출 규칙이 다르기 때문이다.
  - 로컬 상태를 "선언"하지 않는다.
  - conditional/loop 안에서도 호출할 수 있다.
  - Promise를 읽을 때는 `Suspense`/Error Boundary와 직접 결합된다.
- 같은 context read라도 기본값은 여전히 `useContext`다. 다만 conditional/loop 안에서 읽어야 하거나 Promise/context를 같은 문법으로 다루고 싶을 때 `use`가 더 적합하다.
- server 쪽 resource dedupe와 lifetime 관리는 `cache`, `cacheSignal`이 담당한다. 즉 `use`는 "읽기", `cache`는 "공유된 계산/패치 결과 보존", `cacheSignal`은 "그 lifetime이 끝나는 시점 알림"으로 역할이 갈린다.

실무 해석:
- `use`를 "특별한 Hook"으로 이해하면 경계가 흐려진다.
- `use`는 render-time resource API다. 그래서 `Suspense`, RSC, server cache 축과 같이 읽어야 한다.

- 출처: `.ref/react/reference/react/apis.md`, `.ref/react/reference/react/use.md`, `.ref/react/reference/react/cache.md`, `.ref/react/reference/react/cacheSignal.md`

## 4. `react` package의 surface는 Hook 외에도 built-in component, modern API, legacy API로 갈라진다

### 4-1. Built-in components

- stable 기본 묶음은 `<Fragment>`, `<Profiler>`, `<Suspense>`, `<StrictMode>`, `<Activity>`다.
- 이들은 JSX에서 직접 쓰는 semantic boundary다.
  - `<Suspense>`는 async reveal boundary
  - `<StrictMode>`는 dev-only safety checks
  - `<Profiler>`는 성능 측정
  - `<Activity>`는 hidden/visible 전환과 state 보존

### 4-2. Modern APIs

- docs overview 기준 modern React APIs의 기본 묶음은 `createContext`, `lazy`, `memo`, `startTransition`, `act`, `use`다.
- 여기에 React 19.x 실무 기준으로 같이 기억해야 할 server/resource 계열이 `cache`, `cacheSignal`이다.
- 각각의 역할은 다음처럼 읽는 편이 좋다.
  - `createContext`: context identity와 provider surface 정의
  - `lazy`: 코드 로딩 지연
  - `memo`: component-level render skip
  - `startTransition`: pending flag 없는 transition 시작
  - `act`: 테스트 환경 flush helper
  - `use`: render-time resource read
  - `cache`, `cacheSignal`: server render 내 resource dedupe/cancellation

### 4-3. Legacy APIs

- 새 코드의 기본값으로 두면 안 되는 surface는 `Children`, `cloneElement`, `Component`, `createElement`, `createRef`, `forwardRef`, `isValidElement`, `PureComponent`다.
- 특히 React 19에서는 `forwardRef`가 더 이상 필수가 아니다. `ref`를 prop으로 넘기는 경로가 기본값이며, `forwardRef`는 향후 deprecated 예정으로 문서화되어 있다.
- `createContext` provider도 React 19부터는 `<SomeContext.Provider>`보다 `<SomeContext value={...}>`가 기본 표기다.

실무 해석:
- `react` package를 열었을 때 먼저 찾는 것은 Hook과 modern API여야 한다.
- legacy 목록에 들어간 순간 "대체 가능한 더 직접적인 표현이 있는가"를 먼저 의심해야 한다.

- 출처: `.ref/react/reference/react/components.md`, `.ref/react/reference/react/Activity.md`, `.ref/react/reference/react/apis.md`, `.ref/react/reference/react/createContext.md`, `.ref/react/reference/react/lazy.md`, `.ref/react/reference/react/memo.md`, `.ref/react/reference/react/startTransition.md`, `.ref/react/reference/react/act.md`, `.ref/react/reference/react/legacy.md`, `.ref/react/reference/react/forwardRef.md`

## 5. `react-dom`은 "DOM 환경에 묶인 surface"만 담는다

| surface | 실제 사용 방식 | 언제 이 층을 보나 |
|---|---|---|
| `react-dom` package APIs | `import { createPortal, flushSync, useFormStatus } from 'react-dom'` | DOM tree 탈출, 동기 flush, form pending 상태가 필요할 때 |
| `react-dom` resource hint APIs | `import { preconnect, preload, preinit } from 'react-dom'` | 브라우저 resource loading을 앞당겨야 할 때 |
| `react-dom/components` reference | JSX의 `<input>`, `<form>`, `<link>`, `<meta>` 등 태그 규약 확인 | DOM 태그 props, controlled form, head/resource 동작을 확인할 때 |
| `react-dom/client` | `import { createRoot, hydrateRoot } from 'react-dom/client'` | 앱을 브라우저에 mount/hydrate할 때 |
| `react-dom/server` | `import { renderToPipeableStream } from 'react-dom/server'` 등 | 서버에서 HTML을 생성할 때 |
| `react-dom/static` | `import { prerender } from 'react-dom/static'` 등 | 정적 HTML 생성이나 partial pre-rendering을 다룰 때 |

- 이 구분의 핵심은 "컴포넌트 의미"와 "DOM/runtime 통합"을 분리하는 것이다.
- `react`는 renderer-agnostic한 core semantics이고, `react-dom`은 웹 브라우저 DOM에만 있는 능력을 붙인다.
- 그래서 대부분의 일반 컴포넌트 코드는 `react`만 import하면 된다.
- 반대로 `react-dom/client`/`server`/`static`은 보통 app entry, framework adapter, infra layer에서만 다룬다. 개별 leaf component가 직접 import할 일이 거의 없다.

운영 원칙:
- import를 고를 때 기본값은 `react`다.
- DOM 노드, 브라우저 resource hint, root bootstrapping, SSR/static generation이 얽히는 순간에만 `react-dom` 계열로 내려간다.

- 출처: `.ref/react/reference/react-dom/index.md`, `.ref/react/reference/react-dom/hooks/index.md`, `.ref/react/reference/react-dom/hooks/useFormStatus.md`, `.ref/react/reference/react-dom/components/index.md`, `.ref/react/reference/react-dom/client/index.md`, `.ref/react/reference/react-dom/server/index.md`, `.ref/react/reference/react-dom/static/index.md`

## 6. 최신 docs에는 stable surface와 canary/experimental surface가 함께 섞여 있으므로 채널 라벨을 같이 읽어야 한다

- `.ref/react/versions.md` 기준 최신 docs는 React 19.2다.
- 하지만 reference tree 안에는 stable 문서만 있는 것이 아니다.
- `<ViewTransition>`와 `addTransitionType`는 canary/experimental channel 전용이다.
- `experimental_taintObjectReference`, `experimental_taintUniqueValue`는 experimental이며 RSC 안에서만 쓸 수 있다.
- 반대로 `<Activity>`는 현재 stable docs surface에 포함되어 있다.

실무 해석:
- "reference에 파일이 있다"와 "지금 stable 기본값이다"는 같은 말이 아니다.
- 전체 API inventory를 만들 때는 최소한 세 층으로 나눠야 한다.
  - stable 기본값
  - canary/experimental 실험 기능
  - legacy / removed / migration 대상

- 출처: `.ref/react/versions.md`, `.ref/react/reference/react/ViewTransition.md`, `.ref/react/reference/react/addTransitionType.md`, `.ref/react/reference/react/experimental_taintObjectReference.md`, `.ref/react/reference/react/experimental_taintUniqueValue.md`, `.ref/react/reference/react/components.md`

## 7. 실무 선택 기준은 "import path"보다 "문제의 종류"로 먼저 나누면 덜 헷갈린다

| 문제 유형 | 기본 선택 |
|---|---|
| 로컬 상태를 기억해야 한다 | `useState`, `useReducer` |
| 상위 provider 값을 읽어야 한다 | `useContext` |
| 조건문/루프 안에서 context 또는 Promise를 읽어야 한다 | `use` |
| 렌더와 무관한 mutable 값이나 DOM ref가 필요하다 | `useRef` |
| imperative surface를 외부에 노출해야 한다 | `ref` prop + `useImperativeHandle` |
| 외부 시스템과 동기화해야 한다 | `useEffect` 계열 |
| 느린 update를 background로 보내고 싶다 | `startTransition` 또는 `useTransition` |
| pending 상태도 같이 보여야 한다 | `useTransition` |
| 현재 값은 즉시 두고 파생 결과만 늦추고 싶다 | `useDeferredValue` |
| Action 결과, optimistic UI, form pending을 다뤄야 한다 | `useActionState`, `useOptimistic`, `useFormStatus` |
| 서버 render 안에서 같은 fetch/계산을 공유하고 싶다 | `cache`, `cacheSignal` |
| DOM 바깥으로 렌더하거나 동기 DOM flush가 필요하다 | `createPortal`, `flushSync` |
| 앱 부트스트랩이나 hydration을 다룬다 | `react-dom/client` |
| 서버 HTML 생성이나 static prerender를 다룬다 | `react-dom/server`, `react-dom/static` |

보조 원칙:
- `memo`/`useMemo`/`useCallback`은 기본 설계 도구가 아니라 성능 도구다.
- `forwardRef`, `Children`, `cloneElement`는 새 코드 기본값이 아니다.
- package를 먼저 외우기보다 "지금 푸는 문제가 component semantics인지, DOM/runtime integration인지"를 먼저 분리하면 import가 자연스럽게 정해진다.

- 출처: `.ref/react/reference/react/hooks.md`, `.ref/react/reference/react/apis.md`, `.ref/react/reference/react/createContext.md`, `.ref/react/reference/react/startTransition.md`, `.ref/react/reference/react/use.md`, `.ref/react/reference/react/cache.md`, `.ref/react/reference/react/cacheSignal.md`, `.ref/react/reference/react-dom/index.md`, `.ref/react/reference/react-dom/hooks/useFormStatus.md`, `.ref/react/reference/react-dom/client/index.md`, `.ref/react/reference/react-dom/server/index.md`, `.ref/react/reference/react-dom/static/index.md`

## 8. 이 문서는 inventory 문서이고, 세부 판단은 주제별 문서로 내려가서 본다

- Hook 세부 해석은 `research/react/hooks-deep-dive/`
- Transition과 non-blocking UI는 `research/react/concurrent-features/`
- Action/form 흐름은 `research/react/actions-and-forms/`
- DOM root / hydration / SSR / static API는 `research/react/react-dom-ssr-and-hydration/`
- `<Activity>` 의미와 hidden/visible lifecycle은 `research/react/activity-and-background-ui/`

- 따라서 `#13`은 "React 전체 표면적을 빠르게 스캔하는 인덱스형 분석"으로 두고, 개별 API의 세부 gotcha는 다른 연구 문서로 위임하는 구성이 맞다.

## sources

- `.ref/react/versions.md`
- `.ref/react/reference/react/index.md`
- `.ref/react/reference/react/hooks.md`
- `.ref/react/reference/react/apis.md`
- `.ref/react/reference/react/components.md`
- `.ref/react/reference/react/use.md`
- `.ref/react/reference/react/useActionState.md`
- `.ref/react/reference/react/useOptimistic.md`
- `.ref/react/reference/react/cache.md`
- `.ref/react/reference/react/cacheSignal.md`
- `.ref/react/reference/react/createContext.md`
- `.ref/react/reference/react/lazy.md`
- `.ref/react/reference/react/memo.md`
- `.ref/react/reference/react/startTransition.md`
- `.ref/react/reference/react/act.md`
- `.ref/react/reference/react/Activity.md`
- `.ref/react/reference/react/legacy.md`
- `.ref/react/reference/react/forwardRef.md`
- `.ref/react/reference/react/ViewTransition.md`
- `.ref/react/reference/react/addTransitionType.md`
- `.ref/react/reference/react/experimental_taintObjectReference.md`
- `.ref/react/reference/react/experimental_taintUniqueValue.md`
- `.ref/react/reference/react-dom/index.md`
- `.ref/react/reference/react-dom/hooks/index.md`
- `.ref/react/reference/react-dom/hooks/useFormStatus.md`
- `.ref/react/reference/react-dom/components/index.md`
- `.ref/react/reference/react-dom/client/index.md`
- `.ref/react/reference/react-dom/server/index.md`
- `.ref/react/reference/react-dom/static/index.md`
