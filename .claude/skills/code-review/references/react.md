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
11. [Resource Hints & Asset Loading](#resource-hints--asset-loading)

---

## Hooks 규칙

### CRITICAL

- **조건부/반복 내 Hook 호출** — if/for/중첩함수 안에서 use* 호출. Hook 호출 순서 불변 규칙 위반. → 최상위로 이동하거나 early return 이전으로 올린다. 단, `use` API는 조건문/반복문 안에서 허용 (전통 Hook과 다름).
- **컴포넌트 직접 호출** — `Component()` 형태의 함수 호출. state 격리 실패. → `<Component />` JSX로 변경.

### WARNING

- **forwardRef/Children/cloneElement 사용** — React 19+에서는 deprecated. → ref를 prop으로 직접 전달, composition 패턴으로 대체.
- **외부 store 구독에 useEffect + setState** — tearing 위험. → `useSyncExternalStore`로 교체.

---

## State 설계

### CRITICAL

- **모순 가능한 state 조합** — `isLoading`과 `error`를 별도 boolean으로 관리. 동시에 true일 수 있는 불가능한 상태 존재. → discriminated union으로 통합 (`type Status = 'idle' | 'loading' | 'error' | 'success'`).

### WARNING

- **props를 state에 복사** — `useState(props.value)`로 props를 복사. 동기화 버그 원인. → props를 직접 사용하거나, initializer 패턴이면 key prop으로 리셋. 단, `initialColor`처럼 `initial`/`default` 접두어로 "초기값만 사용, 이후 변경 무시" 의도가 명확한 경우는 예외. 접두어가 없으면 리뷰에서 의도 확인 필요.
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
- **Suspense가 잡지 못하는 fetch** — Effect/event handler 안 fetch는 Suspense를 활성화하지 않음. framework/`lazy`/`use()`만 Suspense 연동. → 렌더링 경로의 Suspense 통합 패턴 사용.

### WARNING

- **데이터 fetch에 raw useEffect** — race condition, 클린업 누락, 캐시 없음. → framework 또는 React Query 사용.
- **외부 시스템 동기화가 아닌 Effect** — 렌더 시점 계산이나 이벤트 핸들러로 충분한 로직을 Effect에 배치. → 컴포넌트 본문/useMemo/이벤트 핸들러로 이동.
- **Effect + useState 체인** — Effect에서 setState 후 다른 state를 갱신하는 패턴. 불필요한 렌더 사이클. → 하나의 이벤트 핸들러 또는 reducer로 통합.
- **프로파일링 없는 수동 useMemo/useCallback** — React Compiler가 자동 memoization 처리. 프로파일링 근거 없이 수동 적용은 대부분 불필요. → 측정 후 필요한 곳에만.
- **useEffectEvent 가용성** — `useEffectEvent`는 현재 canary 채널. 프로덕션 사용 시 채널 확인 필수. → stable 채널에서는 ref 패턴으로 대체.

### INFO

- **useEffectEvent 미사용** — Effect 내에서 최신 값을 읽기 위해 ref를 수동 관리. → `useEffectEvent`로 분리 가능 (canary).

---

## Concurrent Features

### CRITICAL

- **controlled input을 Transition으로 감싸기** — 입력 지연 발생. 동기 업데이트 필수인 state를 비동기화. → 입력 state는 Transition 밖에서 즉시 업데이트.
- **startTransition 안에서 await** — transition scope 이탈, 이후 업데이트가 transition에 포함 안 됨. → `await` 뒤의 update는 다시 `startTransition`으로 감싸거나, async 함수 자체를 전달 (React 19 async transition).

### WARNING

- **useDeferredValue를 memo 없이 사용** — 지연 값이 자식에 전달되지만 자식이 memo 안 됨. 성능 이점 없음. → `memo`와 함께 사용.
- **useDeferredValue에 render 중 새 객체 전달** — render마다 새 객체를 만들어 넘기면 매번 background render가 재시작. → primitive이거나 render 밖에서 만든 안정적 객체를 전달.
- **Suspense fallback으로 레이아웃 시프트** — fallback과 실제 콘텐츠의 크기 불일치. → skeleton/placeholder로 동일 레이아웃 유지.
- **탭/라우트 전환에 Transition 없이 Suspense만 사용** — 이미 보이는 콘텐츠가 fallback으로 갑자기 사라짐. → 탭/라우트 전환은 `useTransition`/`startTransition`으로 감싸서 fallback 점프 방지.
- **Suspense boundary를 컴포넌트 단위로 과도하게 배치** — "모든 컴포넌트에 Suspense 하나씩"은 과함. → loading sequence 단위로 배치.

### INFO

- **네트워크 요청 수 절감 목적으로 useDeferredValue 사용** — `useDeferredValue`는 렌더 최적화이지 네트워크 호출 수를 줄이지 않음. → debounce/throttle이 여전히 유효.
- **isPending이 필요한데 standalone startTransition 사용** — pending visual state가 필요하면 `useTransition`. → pending UI가 필요하면 `useTransition`, 불필요하면 `startTransition`.

---

## Server Components

### CRITICAL

- **Client Component에서 Server Component import** — `'use client'` 파일에서 서버 전용 코드를 직접 import. → children/props로 Server Component를 전달하는 composition 패턴.
- **Server Function에서 입력 미검증** — `'use server'` 함수가 클라이언트 입력을 검증 없이 사용. 입력은 신뢰하지 않는 값으로 취급. → 모든 인자를 서버에서 재검증.
- **Server Component에서 useState/useEffect** — 서버에서 실행 불가. → 클라이언트 필요 부분만 `'use client'`로 분리.
- **`cache(fn)` 컴포넌트 내부 호출** — 컴포넌트 안에서 `cache(fn)`을 호출하면 매 렌더마다 별도 인스턴스 생성. cache 공유 불가. → module-level에서 한 번만 호출.

### WARNING

- **불필요한 'use client'** — 상호작용/state/effect 없는 컴포넌트에 `'use client'` 지시어. 서버 렌더링 이점 상실. → 지시어 제거, 필요 시 하위 컴포넌트만 분리.
- **Server Function을 데이터 fetch에 사용** — `'use server'`는 mutation 전용. → 데이터 fetch는 서버 컴포넌트의 async/await 또는 loader 패턴.

### INFO

- **Preload 패턴 미적용** — 서버/부모에서 Promise를 시작하지 않고, 자식에서 직접 생성. waterfall 발생. → 부모에서 Promise 시작, 자식에서 `await`/`use(promise)` 소비. 서버에서 만든 Promise는 re-render 간 안정적이지만, client에서 직접 만든 Promise는 매 렌더마다 재생성 가능.
- **`cacheSignal` Client Component 호출** — `cacheSignal()`은 Client Component에서 현재 항상 `null` 반환. → 서버 렌더 경로에서만 의미 있음.
- **`cache` error 캐싱 미인지** — `cache(fn)`은 throw된 error도 cache한다. 같은 입력으로 재호출 시 error가 반복됨. → error가 transient한 경우 cache 전략 재고 필요.
- **`cacheSignal` abort 에러를 실패로 취급** — cancellation과 actual failure를 구분하지 않으면 noisy logging 발생. → abort된 경우는 정상 종료 경로로 분리.

---

## Actions & Forms

### WARNING

- **useFormStatus 위치 오류** — `useFormStatus`는 "가장 가까운 부모 form"을 추적. 같은 컴포넌트가 렌더한 `<form>`의 상태는 읽지 못함. 반드시 form의 자손 컴포넌트에서 호출. → submit 버튼을 별도 컴포넌트로 분리.
- **pending만 필요한데 useActionState 사용** — 불필요한 복잡도. → `useTransition`으로 충분.
- **useOptimistic setter를 Action 밖에서 호출** — optimistic state는 Action 문맥 안에서만 의미 있음. Action 밖에서 호출 시 개발 모드 경고 + 의도치 않은 깜빡임. → setter를 `startTransition` 콜백 또는 form action 안에서 호출.
- **useActionState의 순차 큐잉 미인지** — 여러 `dispatchAction` 호출은 순차적으로 큐잉. 각 호출은 바로 이전 결과를 `previousState`로 받음. 병렬 처리를 기대하면 안 됨. → 큐잉 순서를 의식한 설계.

### INFO

- **progressive enhancement 미고려** — Server Function 없이 클라이언트 전용 form. JS 비활성화 시 동작 불가. → `<form action={serverFn}>` 패턴 검토.
- **함수형 action의 HTTP method 미인지** — 함수형 `action`/`formAction`이 전달되면 `method` prop 값과 무관하게 항상 POST로 동작. GET이 필요하면 URL 기반 action 사용.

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

- **hidden Activity DOM side effect** — `<video>`, `<audio>`, `<iframe>`이 hidden 상태에서도 DOM이 남아 재생 지속. Effect cleanup과 무관하게 browser-level side effect 발생. → `useLayoutEffect` cleanup으로 직접 정지 (일반 `useEffect`는 cleanup 시점이 지연될 수 있음).
- **자주 돌아올 UI에 조건부 렌더** — `{bool && <C />}`로 탭/드래프트 UI 구현. state와 DOM state(입력값, 스크롤 위치) 소멸. → `<Activity mode="hidden">`으로 state/DOM 유지. 판단 기준: "다시 열 때 이어서 써야 하나?" -> Activity, "닫을 때 완전히 버리는 것이 맞나?" -> unmount.
- **hidden Activity의 pre-render 이점을 Effect fetch와 혼동** — Effect 안 fetch는 Activity가 미리 당겨오지 못함. Suspense 기반 data source(framework fetching, `lazy`, `use`)만 pre-rendering 시점에 준비됨. → pre-render 이점이 필요하면 Suspense 기반 구조 확인.

### INFO

- **hidden Activity가 텍스트만 감싸는 경우** — `display: none`을 적용할 DOM node가 없으면 DOM 출력 자체가 없을 수 있음. "hidden이면 항상 DOM이 보존된다"고 가정하면 안 됨.

---

## SSR & Hydration

### CRITICAL

- **서버 렌더 HTML에 createRoot 사용** — 전체 DOM 삭제 후 재렌더. 깜빡임 + 성능 손실. → `hydrateRoot` 사용.
- **hydration 불일치** — 서버와 클라이언트의 첫 렌더 출력이 다름. React 문서 기준 bug-level 문제. 경고가 아니라 반드시 수정. → 조건부 렌더링을 `useEffect` 내로 이동, `suppressHydrationWarning` 최소 범위.

### WARNING

- **renderToString 사용** — 레거시 API. streaming/Suspense 미지원. 반드시 streaming API 사용. → `renderToPipeableStream`(Node) 또는 `renderToReadableStream`(Edge).
- **suppressHydrationWarning 남용** — 넓은 범위에 적용. hydration 버그 은폐. → 타임스탬프 등 불가피한 곳만.

---

## React Compiler

### CRITICAL

- **memoization에 의존한 correctness** — "memoization이 있어야 정확하게 동작하는" 코드. manual memoization과 compiler의 memoization 경계가 다르면 effect 과다 실행, 무한 루프, 누락된 갱신 발생 가능. → memoization 없이도 먼저 올바르게 동작하는 코드를 작성.

### WARNING

- **프로파일링 없는 수동 useMemo/useCallback** — React Compiler가 자동 memoization 처리. 프로파일링 근거 없는 수동 적용은 대부분 불필요. → 새 코드는 compiler 우선, 기존 코드는 검증 후 정리. 급하게 지우지 않는다.
- **Babel 플러그인 순서** — React Compiler 플러그인이 첫 번째가 아님. 원본 소스 분석이 전제. → Babel 파이프라인에서 첫 번째로 배치.
- **React 17/18에서 runtime 미설치** — `react-compiler-runtime` 없이 target 17/18로 compiler 사용. 런타임 에러 발생. → `react-compiler-runtime` devDependency 추가 + `target: '17' | '18'` 명시.
- **compilationMode 'all' 사용** — React가 아닌 util 함수까지 compile. 실익보다 비용이 큼. → 대부분의 앱은 `infer`면 충분. 점진 도입은 `annotation`.

### INFO

- **"use no memo" 사용 시 이슈 번호 없음** — 임시 이스케이프 해치이나 제거 조건이 없음. → TODO/이슈 번호 주석 추가.
- **infer 모드에서 compile 안 되는 함수에 "use memo" 디렉티브** — 디렉티브보다 이름/구조를 React 관례(PascalCase, use* prefix)에 맞추는 것이 우선. → naming convention 확인 후 필요한 경우만 디렉티브 사용.
- **점진 도입 전략 미적용** — 큰 코드베이스에 전체 적용. → 디렉터리 단위 rollout(`overrides`), `annotation` + `"use memo"`, 또는 `gating` feature flag 중 택일.

---

## Resource Hints & Asset Loading

### WARNING

- **같은 origin에 prefetchDNS/preconnect 사용** — 현재 문서를 서빙한 같은 server에 대해서는 이점 없음. connection/DNS lookup이 이미 끝났기 때문. → 같은 origin 대상 호출 제거.
- **SSR/RSC에서 render 외부 hint 호출** — module scope, request handler 바깥에서 hint 호출 시 서버 환경에서 무시됨. → render path 또는 render에서 시작된 async context 안에서만 호출.
- **현재 페이지에 적용하면 안 되는 stylesheet에 preinit 사용** — `preinit`은 다운로드 완료 시 즉시 적용. navigation warming 등에서 부작용 발생 가능. → `preload`로 다운로드만 당기기.
- **classic script와 ESM을 같은 API로 처리** — classic resource에 `preloadModule`/`preinitModule` 사용 또는 그 반대. → classic은 `preload`/`preinit`, ESM은 `preloadModule`/`preinitModule` 사용.
- **프레임워크가 이미 처리하는 리소스에 수동 hint 중복** — framework가 route/module/css loading을 이미 최적화. → 프레임워크 동작 확인 후 필요한 좁은 지점에만 수동 호출.

### INFO

- **responsive image preload 동일성 오판** — `preload`에서 `as: "image"`일 때 `href`만이 아니라 `imageSrcSet`/`imageSizes`까지 같아야 같은 요청으로 취급. → responsive image는 세 값 모두 일치 확인.
- **host만 알면서 preload/preinit 사용** — 아직 어떤 파일을 요청할지 모르는 상황. → host만 알면 `prefetchDNS`/`preconnect`, URL까지 알면 `preload*`/`preinit*`.
- **speculative 대상이 많은데 preconnect 남발** — 연결을 너무 많이 미리 열면 overhead. → speculative 대상이 많을 때는 `prefetchDNS`가 더 적합.
