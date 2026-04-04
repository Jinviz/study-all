# Concurrent Features — 핵심 분석

리서치 기준일: 2026-04-04

## 1. Concurrent Features의 핵심은 "긴급도 분리"다

- Concurrent Features는 모든 렌더를 동시에 실행한다는 뜻이 아니라, **긴급한 업데이트와 덜 긴급한 업데이트를 분리해 반응성을 유지하는 도구 묶음**에 가깝다.
- 대표적인 긴급 업데이트는 텍스트 입력, 클릭 응답, 즉시 보여야 하는 UI 반응이다.
- 덜 긴급한 업데이트는 무거운 목록 재렌더, 탭 전환, 페이지 전환, 검색 결과 갱신처럼 조금 늦어도 되는 UI다.
- 이 계열 API의 공통 성질은 다음과 같다.
  - background re-render가 가능하다
  - 중간에 더 중요한 업데이트가 오면 **interrupt**될 수 있다
  - 가능한 경우 이미 보이는 UI를 유지하면서 새 UI를 준비한다

실무 해석:
- "성능 최적화 API"라기보다 "UX를 깨지 않으면서 무거운 렌더를 늦추는 스케줄링 API"로 보는 편이 정확하다.

- 출처: `.ref/react/reference/react/useTransition.md`, `.ref/react/reference/react/startTransition.md`, `.ref/react/reference/react/useDeferredValue.md`

## 2. `useTransition`은 non-urgent state update + pending UI를 위한 API다

- `useTransition`은 `[isPending, startTransition]`을 반환한다.
- `startTransition`으로 감싼 업데이트는 **Transition**이 되며, React는 이를 non-blocking work로 취급한다.
- 장점은 두 가지다.
  - 긴급한 상호작용을 먼저 처리할 수 있다
  - `isPending`으로 진행 중 상태를 UI에 표시할 수 있다
- Transition은 interruptible하다. 예를 들어 느린 차트 렌더 중 입력 이벤트가 오면 차트 렌더는 다시 시작될 수 있다.
- 여러 Transition은 현재 React에서 함께 배치될 수 있다.

주의:
- controlled input state는 Transition으로 다루면 안 된다. 입력 반영은 항상 동기적이어야 한다.
- `startTransition` 내부 함수는 즉시 실행되며, **그 함수가 실행되는 동안 동기적으로 발생한 state update만** Transition으로 표시된다.
- `await` 뒤의 state update는 현재 다시 `startTransition`으로 한 번 더 감싸야 한다.

- 출처: `.ref/react/reference/react/useTransition.md`

## 3. `startTransition`은 component 밖에서도 쓰는 low-level API다

- standalone `startTransition`은 `useTransition`과 같은 종류의 non-urgent update를 만들지만 `isPending`은 제공하지 않는다.
- 따라서 component 안에서 pending visual state가 필요하면 `useTransition`, 그렇지 않거나 component 밖에서 호출해야 하면 `startTransition`이 맞다.
- 예를 들어 router, data library, 상태 관리 레이어처럼 Hook을 직접 쓸 수 없는 곳에서 유용하다.

판단 기준:
- "pending 뱃지/disabled UI가 필요하다" → `useTransition`
- "외부 계층에서 non-urgent update만 표시하면 된다" → `startTransition`

- 출처: `.ref/react/reference/react/startTransition.md`, `.ref/react/reference/react/useTransition.md`

## 4. `useDeferredValue`는 값을 늦춰서 stale UI를 유지하는 도구다

- `useDeferredValue(value)`는 최신 value를 즉시 쓰지 않고, **이전 value를 잠시 유지한 채 background re-render로 새 value를 따라가게** 한다.
- 특히 입력값은 즉시 바꾸고, 결과 리스트나 차트만 뒤늦게 따라오게 만들 때 적합하다.
- `useDeferredValue`의 핵심 UX는 "fallback으로 갈아끼우기"보다 **stale content 유지**다.
- 이 background re-render도 interruptible하다. 사용자가 계속 입력하면 React는 이전 background render를 버리고 최신 값으로 다시 시도한다.

중요한 caveat:
- update가 이미 Transition 안에서 일어나면 `useDeferredValue`는 새 값을 그대로 반환한다. 이미 deferred된 업데이트이기 때문이다.
- 값은 primitive이거나 render 밖에서 만든 안정적인 객체여야 한다. render 중 새 객체를 만들어 넘기면 매번 background render가 다시 생긴다.
- `useDeferredValue`는 네트워크 요청 자체를 줄여 주지 않는다.
- 느린 하위 트리 최적화에는 보통 `memo`와 같이 써야 효과가 난다.

debounce/throttle과의 차이:
- 고정 지연 시간이 없다
- 사용자 디바이스 속도에 맞게 적응한다
- interruptible하다
- 반면 렌더 밖에서 일어나는 네트워크 호출 수를 줄이는 문제는 debounce/throttle이 여전히 유효하다

- 출처: `.ref/react/reference/react/useDeferredValue.md`

## 5. `Suspense`는 loading boundary이자 reveal sequence 설계 도구다

- `<Suspense fallback={...}>`는 자식이 suspend되면 fallback을 보여 주고, 준비되면 실제 콘텐츠를 보여 준다.
- 하지만 Suspense의 실질적인 의미는 단순 spinner 표시가 아니라, **어떤 단위를 함께 드러내고 어떤 단위를 순차적으로 드러낼지 정하는 boundary**다.
- 하나의 boundary 아래에 여러 컴포넌트를 두면 함께 reveal된다.
- nested boundary를 두면 biography는 먼저, albums는 나중에 같은 식의 loading sequence를 설계할 수 있다.

중요한 caveat:
- Suspense는 아무 비동기 작업이나 감지하지 않는다.
- 현재 공식적으로 boundary를 활성화하는 대표 패턴은 다음이다.
  - Suspense 지원 framework data fetching
  - `lazy`
  - cached Promise를 `use`로 읽는 패턴
- Effect나 event handler 안에서 fetch하는 코드는 Suspense boundary를 직접 활성화하지 않는다.
- 첫 mount 전에 suspend된 트리는 state를 보존하지 않고, 로드 후 처음부터 다시 렌더된다.
- 이미 보이던 콘텐츠가 다시 suspend되면 fallback으로 되돌아갈 수 있는데, 이때 Transition 또는 `useDeferredValue`가 있으면 fallback 점프를 피할 수 있다.

운영 원칙:
- Suspense boundary는 컴포넌트 단위가 아니라 **사용자에게 보일 loading sequence 단위**로 둔다.
- "모든 컴포넌트에 Suspense 하나씩"은 보통 과하다.

- 출처: `.ref/react/reference/react/Suspense.md`

## 6. `Transition`과 `Suspense`는 같이 써야 UX가 좋아진다

- Suspense만 있으면 이미 보이던 레이아웃도 fallback으로 갑자기 사라질 수 있다.
- navigation 같은 update를 Transition으로 감싸면 React는 **이미 드러난 콘텐츠를 숨기지 않기 위해 충분히 기다린 뒤** 새 화면으로 넘어가려 한다.
- 이 패턴은 탭 전환, route navigation, detail panel 교체에 특히 중요하다.
- 다만 Transition은 모든 것을 기다리지는 않는다. 이미 보이는 상위 콘텐츠를 보호하는 쪽에 가깝고, 새로 등장하는 nested Suspense boundary는 즉시 fallback을 보여 줄 수 있다.

- 출처: `.ref/react/reference/react/Suspense.md`, `.ref/react/reference/react/useTransition.md`, `.ref/react/reference/react/startTransition.md`

## 7. `ViewTransition`은 애니메이션 계층이며 아직 canary/experimental 전용이다

- `<ViewTransition>`은 Transition, Suspense, `useDeferredValue`에 의해 발생한 update를 기준으로 subtree animation을 걸 수 있게 해 준다.
- 현재 상태는 **Canary/Experimental 전용**이고, DOM에서만 동작한다.
- 기본 `setState` 업데이트는 `<ViewTransition>`을 활성화하지 않는다. non-urgent update 문맥이 있어야 한다.
- React가 내부에서 `startViewTransition`을 직접 호출하므로 직접 브라우저 API를 다시 호출하면 안 된다.
- trigger 유형은 `enter`, `exit`, `update`, `share` 네 가지다.
- `name`은 shared element transition에만 제한적으로 쓰고, 일반 경우는 React의 자동 이름 부여를 따르는 편이 안전하다.

제약:
- enter/exit는 `<ViewTransition>`이 **DOM 노드보다 먼저 배치**되어야 제대로 활성화된다.
- `flushSync`가 중간에 끼면 Transition을 건너뛸 수 있다.
- animation은 사용자 접근성을 고려해 `prefers-reduced-motion`을 직접 반영해야 한다.

- 출처: `.ref/react/reference/react/ViewTransition.md`

## 8. API 선택 기준

| 상황 | 우선 선택 |
|---|---|
| 내가 가진 state setter를 non-urgent하게 갱신하고 pending UI도 보여야 함 | `useTransition` |
| component 밖에서 non-urgent state update를 시작해야 함 | `startTransition` |
| 입력은 즉시 반영하고 느린 결과 영역만 늦추고 싶음 | `useDeferredValue` |
| 로딩 fallback / reveal sequence를 설계해야 함 | `Suspense` |
| non-urgent update를 애니메이션으로 연결하고 싶고 canary를 쓸 수 있음 | `ViewTransition` |

실무 체크리스트:
- input state는 synchronous, 결과 영역만 deferred/transition으로 보낸다.
- Suspense boundary는 loading sequence 기준으로 배치한다.
- route/tab 전환은 가능하면 Transition으로 감싼다.
- `useDeferredValue`는 stale UI 유지, `Suspense`는 boundary 설계, `Transition`은 update 우선순위 조절로 역할을 구분한다.
- `ViewTransition`은 안정 채널 기능이 아니므로 프로덕션 기본값으로 가정하지 않는다.

- 출처: `.ref/react/reference/react/useTransition.md`, `.ref/react/reference/react/startTransition.md`, `.ref/react/reference/react/useDeferredValue.md`, `.ref/react/reference/react/Suspense.md`, `.ref/react/reference/react/ViewTransition.md`
