# Activity & Background UI — 핵심 분석

리서치 기준일: 2026-04-04

## 1. `<Activity>`는 "숨기되 버리지 않는" 경계다

- `<Activity>`의 목적은 children을 감추면서도 **UI와 내부 state를 나중에 복구할 수 있게 유지**하는 것이다.
- `mode="hidden"`이면 React는 children을 `display: none`으로 숨긴다.
- 이때 children의 Effect는 cleanup되고, 활성 subscription도 정리된다.
- 하지만 state와 DOM 자체는 보존된다. 다시 `visible`이 되면 이전 state를 복구하고 Effect를 다시 만든다.
- hidden 상태에서도 children은 새 props에 반응해 다시 렌더될 수 있지만, **visible content보다 낮은 우선순위**로 처리된다.

실무 해석:
- Activity는 단순한 show/hide CSS 토글이 아니다.
- "사용자가 곧 다시 볼 가능성이 높은 UI를 background 상태로 유지"하는 경계로 이해하는 편이 맞다.

- 출처: `.ref/react/reference/react/Activity.md`, `.ref/react/blog/2025/10/01/react-19-2.md`

## 2. Activity는 conditional rendering의 대체재이지, 완전한 동의어가 아니다

- `{isOpen && <Panel />}` 같은 conditional rendering은 컴포넌트를 unmount하므로 state와 DOM이 모두 사라진다.
- `<Activity mode={...}>`는 숨기더라도 state와 DOM을 남겨 둔다.
- 그래서 다음과 같은 경우 Activity가 더 적합하다.
  - 접었다 다시 펼치는 sidebar의 확장 상태를 보존해야 함
  - 탭을 바꿨다가 돌아왔을 때 draft 입력값이 남아 있어야 함
  - 다시 열 가능성이 높은 panel을 재초기화 없이 즉시 보여 주고 싶음
- 반대로, 메모리를 바로 해제하고 싶거나 상태를 매번 초기화하는 것이 맞는 UI라면 conditional rendering이 더 단순하고 정확하다.

판단 기준:
- "다시 열 때 이어서 써야 하나?" → Activity 검토
- "닫을 때 완전히 버리는 것이 맞나?" → unmount 유지

- 출처: `.ref/react/reference/react/Activity.md`

## 3. Activity는 component state뿐 아니라 DOM의 내부 상태도 보존한다

- Activity는 DOM을 없애지 않으므로 `<textarea>` 입력값, 스크롤 위치, media timecode 같은 **ephemeral DOM state**도 유지할 수 있다.
- 이 점이 component state 보존보다 더 실용적인 경우가 많다. 특히 low-level input DOM state는 컴포넌트 구현을 바꾸지 않고도 살릴 수 있다.
- 그래서 tabs, drawers, inspector panel, draft form처럼 "잠깐 가려졌다가 다시 돌아오는 UI"와 잘 맞는다.

실무 해석:
- Activity를 쓸 때는 "React state를 보존한다"보다 "DOM을 날리지 않는다"를 더 중요하게 봐야 하는 경우가 많다.

- 출처: `.ref/react/reference/react/Activity.md`

## 4. hidden Activity는 pre-rendering 경계로도 쓸 수 있다

- hidden Activity는 최초 렌더에서도 children을 보이지 않게 둘 수 있지만, **여전히 background에서 렌더**된다.
- 이때 children의 Effect는 mount되지 않지만, code/data 준비는 선행될 수 있다.
- 따라서 사용자가 다음에 볼 가능성이 높은 탭이나 패널을 hidden Activity로 미리 렌더해 두면, 나중에 visible로 바뀔 때 loading time을 줄일 수 있다.
- 다만 data fetching이 아무 방식으로나 미리 일어나는 것은 아니다.
  - Suspense-enabled framework data source
  - `lazy`
  - `use`로 읽는 cached Promise
  같은 **Suspense 기반 경로**만 pre-rendering 시점에 실제로 준비된다.
- Effect 안에서 하는 fetch는 Activity가 미리 당겨오지 못한다.

운영 원칙:
- "곧 볼 화면"의 prefetch/pre-render는 Activity + Suspense 기반 data source 조합으로 본다.
- fetch를 Effect에 몰아넣은 구조에서는 Activity의 선행 준비 이점이 크게 줄어든다.

- 출처: `.ref/react/reference/react/Activity.md`

## 5. Activity는 hydration 성능 경계로도 작동한다

- Suspense처럼 Activity도 트리를 독립 단위로 나누므로 **Selective Hydration**에 참여할 수 있다.
- 그래서 페이지 전체를 한 번에 hydrate하지 않고, 탭 버튼처럼 중요한 상호작용을 먼저 interactive하게 만들 수 있다.
- 중요한 차이는 Suspense와 달리 Activity는 initial UI를 placeholder/fallback으로 바꾸지 않고도 경계를 만들 수 있다는 점이다.
- 문서 예제처럼 always-visible Activity boundary를 추가해 hydration 성능 힌트로만 쓰는 것도 가능하다.

실무 해석:
- Activity는 "보였다/숨겼다"뿐 아니라 "이 부분은 hydration 우선순위를 분리해도 된다"는 힌트가 될 수 있다.
- fallback UI를 추가하고 싶지 않은데 hydration 병목을 나누고 싶을 때 Suspense보다 자연스러울 수 있다.

- 출처: `.ref/react/reference/react/Activity.md`

## 6. 숨겨진 Activity는 conceptually unmounted이지만, DOM side effect는 남을 수 있다

- Activity는 children Effect를 cleanup하므로 개념적으로는 unmounted처럼 다뤄야 한다.
- 하지만 실제 DOM은 남아 있으므로, DOM 자체가 만드는 side effect는 계속될 수 있다.
- 대표 사례:
  - `<video>`
  - `<audio>`
  - `<iframe>`
- 예를 들어 hidden Activity 안의 `<video>`는 DOM에 그대로 남아 있으므로 재생이 계속될 수 있다.
- 이런 경우는 cleanup이 자동으로 안 되므로, component에서 직접 정리해야 한다.

핵심 함정:
- "Effect가 cleanup됐으니 hidden content도 완전히 멈췄겠지"라고 가정하면 틀릴 수 있다.
- DOM이 살아 있으면 browser-level side effect는 이어질 수 있다.

- 출처: `.ref/react/reference/react/Activity.md`

## 7. Activity용 cleanup은 보통 `useLayoutEffect`가 더 맞다

- 문서의 video 예제는 Activity로 hidden 될 때 `pause()`를 cleanup하는 방식으로 해결한다.
- 여기서 `useLayoutEffect`를 쓰는 이유는 정리가 **시각적으로 숨겨지는 타이밍과 더 가깝게** 맞물려야 하기 때문이다.
- 일반 `useEffect`는 re-suspending Suspense boundary나 ViewTransition 같은 요인으로 cleanup 시점이 지연될 수 있다.

운영 원칙:
- hidden 시점에 즉시 멈춰야 하는 DOM side effect는 `useLayoutEffect` cleanup을 우선 검토한다.
- 단순 subscription 정리는 기존 Effect cleanup으로 충분한 경우가 많다.

- 출처: `.ref/react/reference/react/Activity.md`

## 8. Activity와 ViewTransition은 같이 쓸 수 있지만 조건이 있다

- Activity가 ViewTransition 안에 있고, `startTransition` 같은 non-urgent update로 visible이 되면 `enter` animation이 트리거된다.
- hidden으로 바뀌면 `exit` animation이 트리거된다.
- 반대로 일반 synchronous `setState`만으로는 ViewTransition 활성화 조건을 만족하지 못할 수 있다.
- Activity 주제의 핵심은 animation 자체보다, **background-prepared content를 transition으로 자연스럽게 드러낼 수 있다**는 점이다.

실무 해석:
- Activity는 "미리 준비", ViewTransition은 "드러나는 방식"을 맡는 조합으로 보면 정리가 쉽다.

- 출처: `.ref/react/reference/react/Activity.md`, `.ref/react/reference/react/ViewTransition.md`, `.ref/react/reference/react/startTransition.md`, `.ref/react/blog/2025/04/23/react-labs-view-transitions-activity-and-more.md`

## 9. hidden text-only subtree는 아예 DOM에 안 남을 수 있다

- hidden Activity가 텍스트만 반환하는 컴포넌트를 감싸면, `display: none`을 적용할 DOM node가 없어서 DOM 출력 자체가 없을 수 있다.
- 즉 "hidden이면 항상 기존 DOM이 보존된다"는 말은 **DOM node가 실제로 있을 때만** 성립한다.

- 출처: `.ref/react/reference/react/Activity.md`

## 10. SSR과 Activity의 추가 최적화는 문서보다 릴리스 맥락에서 더 강하게 언급된다

- 2025-04-23 React Labs 글에서는 SSR 환경에서 Activity가 추가 최적화를 가진다고 설명한다.
  - `mode="hidden"`인 부분은 SSR 응답에 포함하지 않고, hydration 중 visible content를 우선시하면서 client render를 예약
  - `mode="visible"`인 부분도 hydration 우선순위를 낮춰 visible-first 전략을 돕는다고 설명
- 이 설명은 stable Activity reference보다 **릴리스/연구 맥락**에 가깝다.
- 따라서 현재 실무에서는 "Activity는 hydration 우선순위와 selective hydration에 영향을 준다" 정도로 이해하고, 구체 동작은 framework/React minor 변화에 따라 다시 확인하는 편이 안전하다.

이 문단은 source에 근거한 해석이다:
- stable reference는 selective hydration 참여를 설명한다.
- labs post는 SSR 응답 포함 여부와 hydration priority를 더 직접적으로 설명한다.

- 출처: `.ref/react/reference/react/Activity.md`, `.ref/react/blog/2025/04/23/react-labs-view-transitions-activity-and-more.md`

## 11. 실무 체크리스트

- 다시 열 가능성이 높은 UI에는 unmount 대신 Activity를 검토한다.
- Activity를 넣을 때는 React state뿐 아니라 DOM state를 같이 보존할 가치가 있는지 본다.
- pre-rendering 이점을 원하면 Suspense 기반 data source 구조인지 먼저 확인한다.
- hidden 시에도 남는 DOM side effect(`<video>`, `<audio>`, `<iframe>`)를 점검한다.
- 이런 side effect cleanup은 `useLayoutEffect` cleanup을 우선 검토한다.
- hydration 병목을 fallback 없이 나누고 싶다면 Activity boundary를 고려한다.
- ViewTransition과 조합할 때는 non-urgent transition 문맥에서 visible/hidden 전환이 일어나는지 확인한다.
- StrictMode로 mount/unmount/cleanup 강건성을 먼저 검증한다.

## sources

- `.ref/react/reference/react/Activity.md`
- `.ref/react/blog/2025/10/01/react-19-2.md`
- `.ref/react/blog/2025/04/23/react-labs-view-transitions-activity-and-more.md`
- `.ref/react/reference/react/ViewTransition.md`
- `.ref/react/reference/react/startTransition.md`
