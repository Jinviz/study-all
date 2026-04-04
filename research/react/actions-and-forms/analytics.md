# React Actions & Forms — 핵심 분석

리서치 기준일: 2026-04-04

## 1. Actions는 "비동기 mutation workflow"를 React에 붙이는 계층이다

- React에서 `startTransition` 안에서 호출되는 함수는 **Action**으로 취급된다.
- Action의 초점은 "데이터를 바꾸고, 그 과정의 pending/error/optimistic UI를 다루는 것"이다. 읽기 전용 데이터 fetching 일반론과는 다르다.
- `useActionState`, `<form action={fn}>`, `useOptimistic`, `useFormStatus`는 각각 다른 API처럼 보여도, 실제로는 같은 Action 모델 위에 올라간 도구들이다.
- 실무에서는 "서버로 mutation을 보내고 UI를 그 과정에 맞게 유지한다"는 워크플로를 묶어서 다룬다고 이해하는 편이 맞다.
- 따라서 이 축의 기본 질문은 "어떻게 fetch할까?"보다 "이 변경 작업을 어떤 Action 경계로 감쌀까?"에 가깝다.

- 출처: `.ref/react/reference/react/useTransition.md`, `.ref/react/reference/react/startTransition.md`, `.ref/react/blog/2024/12/05/react-19.md`

## 2. `<form action={fn}>`은 HTML form과 React Action을 직접 연결한다

- `<form action={fn}>`에 함수를 넘기면 React가 제출 시 `FormData`를 인자로 넘기고, 그 함수를 Action처럼 실행한다.
- 함수형 `action`은 URL 기반 HTML form과 달리 React state update, pending UI, optimistic UI와 자연스럽게 연결된다.
- 함수가 `action`이나 `formAction`으로 전달되면 HTTP method는 `method` prop 값과 무관하게 **POST**로 동작한다.
- Action이 성공적으로 끝나면 form 안의 **uncontrolled field**는 자동으로 reset된다. controlled input은 직접 state를 갱신해야 한다.
- 같은 form에서 여러 submit 경로가 필요하면 `<button formAction={...}>` 또는 `<input formAction={...}>`로 부모 `<form action>`을 덮어쓸 수 있다.

실무 해석:
- "submit 이벤트를 가로채서 `preventDefault()` 후 수동 처리"보다 `<form action={fn}>`을 기본값으로 두는 편이 React 19 모델에 더 가깝다.
- 단, controlled form이라면 자동 reset을 기대하면 안 된다.

- 출처: `.ref/react/reference/react-dom/components/form.md`, `.ref/react/reference/react-dom/components/input.md`, `.ref/react/blog/2024/12/05/react-19.md`

## 3. `useActionState`는 Action의 결과 상태를 reducer처럼 축적한다

- `useActionState(reducerAction, initialState, permalink?)`는 `[state, dispatchAction, isPending]`을 반환한다.
- `reducerAction`은 이전 상태를 첫 번째 인자로 받고, 다음 상태를 반환한다. `useReducer`와 비슷하지만 async와 side effect가 허용된다.
- 여러 `dispatchAction` 호출은 순차적으로 큐잉되므로, 각 호출은 바로 이전 호출의 결과를 `previousState`로 받는다.
- `dispatchAction`은 반드시 Action 문맥 안에서 호출해야 한다. 보통 `startTransition`으로 감싸거나 `<form action={dispatchAction}>`로 연결한다.
- 에러가 throw되면 React는 남은 큐를 취소하고 가장 가까운 Error Boundary로 넘긴다.
- RSC + progressive enhancement 환경에서는 `permalink`를 써서 hydration 전 제출 시 이동할 URL을 명시할 수 있다.

판단 기준:
- "마지막 요청 결과"를 form 자체와 같이 관리하고 싶다 → `useActionState`
- 단순 pending만 필요하다 → `useTransition` 또는 `useFormStatus`
- optimistic projection이 필요하다 → `useOptimistic`을 같이 조합

- 출처: `.ref/react/reference/react/useActionState.md`, `.ref/react/reference/react/useTransition.md`

## 4. `useFormStatus`는 form 내부 하위 컴포넌트용 상태 채널이다

- `useFormStatus()`는 부모 `<form>`의 최근 제출 상태를 읽는다.
- 반환값에는 `pending`, `data`, `method`, `action`이 들어 있다.
- 가장 중요한 용도는 디자인 시스템 버튼, 필드셋, status banner처럼 **form을 직접 소유하지 않는 하위 컴포넌트**에서 제출 상태를 읽는 것이다.
- 이 Hook은 "가장 가까운 부모 form"만 추적한다. 같은 컴포넌트 안에서 직접 렌더한 `<form>`의 상태는 읽지 못한다.

핵심 함정:
- `useFormStatus`를 호출한 컴포넌트가 `<form>`을 직접 반환하면 `pending`은 계속 `false`일 수 있다.
- 그래서 제출 버튼을 별도 자식 컴포넌트로 분리하는 패턴이 사실상 정석이다.

- 출처: `.ref/react/reference/react-dom/hooks/useFormStatus.md`

## 5. `useOptimistic`는 임시 UI를 보여 주지만 source of truth를 바꾸지는 않는다

- `useOptimistic(value, reducer?)`는 Action이 진행되는 동안만 임시 값을 보여 준다.
- optimistic state는 영구 state가 아니다. Action이 끝나면 다시 `value` 쪽으로 수렴한다.
- setter는 반드시 Action 안에서 호출해야 하며, 그렇지 않으면 개발 모드에서 경고가 뜨고 의도치 않은 깜빡임이 생길 수 있다.
- reducer를 주면 pending 중에도 최신 실제 값 위에 optimistic 변경을 다시 계산할 수 있다.
- 실패 시 optimistic 값이 "되돌아가는" 이유는 별도의 rollback API가 있어서가 아니라, 실제 source of truth가 성공 시에만 바뀌기 때문이다.

운영 원칙:
- optimistic state는 "서버 응답 전 임시 projection"으로만 둔다.
- 성공 후의 진짜 값은 부모 state, 서버 응답, 캐시 무효화 결과처럼 별도 source of truth가 결정해야 한다.

- 출처: `.ref/react/reference/react/useOptimistic.md`, `.ref/react/blog/2024/12/05/react-19.md`

## 6. Server Function을 form에 연결하면 progressive enhancement가 생긴다

- Server Function을 `<form action>`에 직접 넘기면 JavaScript가 아직 로드되지 않았거나 비활성화된 환경에서도 제출이 가능하다.
- 추가 인자가 필요하면 hidden input을 쓰거나 `bind`로 인자를 미리 고정할 수 있다.
- 이 경로의 인자와 반환값은 직렬화 가능해야 한다.
- 특히 Server Function의 입력은 클라이언트가 완전히 통제하므로, 인증/인가/검증을 반드시 서버에서 다시 해야 한다.
- `useActionState`의 `permalink`는 이 progressive enhancement 흐름에서 "제출 후 어느 URL로 이동할지"를 고정하는 장치다.

실무 해석:
- mutation form을 서버 경계에 두고 싶다면 `<form action={serverFn}>`이 기본값이다.
- 하지만 읽기 전용 data load까지 Server Function Action으로 몰아넣는 것은 문서 모델과 어긋난다.

- 출처: `.ref/react/reference/react-dom/components/form.md`, `.ref/react/reference/rsc/use-server.md`, `.ref/react/reference/rsc/server-functions.md`, `.ref/react/reference/react/useActionState.md`

## 7. 실무 체크리스트

| 상황 | 우선 선택 |
|---|---|
| 단순 submit + pending 버튼 | `<form action={fn}>` + `useFormStatus` |
| submit 결과를 form state로 남겨야 함 | `useActionState` |
| 요청 중 임시 목록/카운트/UI projection 필요 | `useOptimistic` |
| JS 없이도 제출되어야 함 | Server Function을 `<form action>`에 직접 연결 |
| 같은 form에서 submit 종류가 둘 이상 | `formAction` override |

주의사항:
- 함수형 `action`은 항상 POST로 취급된다.
- uncontrolled input만 자동 reset된다.
- `useFormStatus`는 같은 컴포넌트가 만든 form을 추적하지 않는다.
- `await` 뒤의 state update는 현재 한 번 더 `startTransition`으로 감싸는 편이 안전하다.
- Action은 mutation 흐름용이다. 읽기 전용 fetch 전략 전체를 대체하지 않는다.

- 출처: `.ref/react/reference/react-dom/components/form.md`, `.ref/react/reference/react-dom/hooks/useFormStatus.md`, `.ref/react/reference/react/useTransition.md`, `.ref/react/reference/react/startTransition.md`
