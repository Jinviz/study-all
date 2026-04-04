# Hooks 심층 — 핵심 분석

리서치 기준일: 2026-04-04

## 1. `useEffect`는 "외부 동기화" 전용이다

- `useEffect`의 역할은 렌더 결과를 보고 **외부 시스템과 동기화**하는 것이다. 네트워크 연결, 브라우저 이벤트, 타이머, 서드파티 위젯처럼 React가 직접 소유하지 않는 대상을 다룰 때만 쓴다.
- Effect는 컴포넌트 lifecycle의 mount/update/unmount 번역이 아니다. 개별 Effect는 오직 두 가지 동작만 가진다.
  - 동기화 시작(setup)
  - 동기화 중지(cleanup)
- 의존성이 바뀌면 React는 **이전 값으로 cleanup을 먼저 실행한 뒤, 새 값으로 setup을 다시 실행**한다.
- 개발 모드의 Strict Mode에서는 setup -> cleanup -> setup을 한 번 더 실행해 cleanup이 setup을 정확히 되돌리는지 검사한다.
- Effect는 클라이언트에서만 실행된다. 서버 렌더링 단계에서는 실행되지 않는다.

핵심 원칙:
- Effect 하나는 "독립적인 동기화 프로세스"로 읽는다.
- "언제 실행되는가"보다 "무엇과 동기화하는가"로 설명할 수 있어야 한다.
- cleanup이 setup의 정확한 역연산이 아니면 중복 구독, 중복 연결, 깜빡임 같은 문제가 생긴다.

- 출처: `.ref/react/reference/react/useEffect.md`, `.ref/react/learn/lifecycle-of-reactive-effects.md`

## 2. 의존성 배열은 선택이 아니라 코드의 결과다

- Effect, `useMemo`, `useCallback`의 의존성 배열은 개발자가 임의로 고르는 옵션이 아니라, **콜백 내부에서 읽는 reactive value의 목록**이다.
- reactive value에는 props, state, 컴포넌트 본문 안에서 선언한 변수/함수가 포함된다.
- 빠진 의존성은 stale closure를 만들고, Hook이 오래된 값으로 실행되는 원인이 된다.
- `exhaustive-deps` 경고를 억지로 숨기면 보통 구조가 잘못된 것이다. linter와 싸우기보다 코드를 다시 나눠야 한다.

의존성을 줄이는 올바른 방식:
- 반응할 필요가 없는 값을 컴포넌트 밖으로 이동해 non-reactive로 만든다.
- object/function을 매 렌더마다 새로 만들고 있다면 Effect 밖이 아니라 **Effect 내부** 또는 컴포넌트 외부로 옮긴다.
- "최신 값은 읽고 싶지만 재구독은 원하지 않는" 로직은 `useEffectEvent`로 분리한다.
- 정말 user action에만 반응해야 하는 코드는 Effect가 아니라 event handler로 이동한다.

안티패턴:
- `// eslint-disable-next-line react-hooks/exhaustive-deps`
- mount 1회 실행을 강제하려고 `[]`를 두고 실제 reactive value를 숨기는 패턴
- 함수 의존성 무한 루프를 `useCallback` 없이 Effect에 억지로 남기는 패턴

- 출처: `.ref/react/learn/removing-effect-dependencies.md`, `.ref/react/reference/eslint-plugin-react-hooks/lints/exhaustive-deps.md`, `.ref/react/reference/react/useEffectEvent.md`

## 3. Effect보다 먼저 의심할 대안이 있다

- props/state로부터 계산 가능한 값은 렌더 중 계산한다. derived state를 만들기 위해 Effect로 `setState`를 다시 호출하면 불필요한 추가 렌더가 생긴다.
- 특정 사용자 상호작용 때문에 실행되어야 하는 로직은 event handler에 둔다. 버튼 클릭으로만 보내야 하는 요청을 Effect로 옮기면 "왜 실행됐는지" 맥락을 잃는다.
- prop 변경 시 전체 state를 리셋해야 한다면 Effect보다 `key`로 컴포넌트 정체성을 분리하는 편이 낫다.
- prop 변경 시 일부 state를 조정해야 한다면 먼저 "아예 저장하지 않고 렌더에서 계산할 수 없는가"를 본다.
- 데이터 fetching은 외부 동기화이므로 Effect로 가능하지만, framework가 제공하는 loader/data API가 있다면 그쪽이 더 효율적이다.

실무 판단:
- 기본값은 "Effect를 쓰지 않는다"에 가깝다.
- 외부 시스템이 보이지 않는데 Effect가 있다면 설계 냄새일 가능성이 높다.

- 출처: `.ref/react/learn/you-might-not-need-an-effect.md`, `.ref/react/learn/separating-events-from-effects.md`, `.ref/react/reference/react/useEffect.md`

## 4. `useMemo`는 "정확성"이 아니라 "측정된 성능"을 위한 도구다

- `useMemo`는 계산 결과를 캐시하지만, **코드가 `useMemo` 없이도 올바르게 동작해야** 한다.
- 첫 렌더를 빠르게 만드는 도구가 아니다. 주로 업데이트 시 불필요한 재계산을 건너뛰는 용도다.
- 다음 조건일 때만 가치가 커진다.
  - 계산 자체가 눈에 띄게 느리다
  - 의존성은 자주 안 바뀐다
  - memoized child에게 넘길 값이거나, 다른 Hook의 의존성으로 쓰이는 값이다
- 측정은 dev mode보다 production build와 실제 사용자 환경에 가까운 기기에서 해야 한다. Strict Mode는 개발 중 렌더/계산을 더 실행할 수 있다.
- 하나의 "항상 새로운 값"만 있어도 memoization 이득이 깨질 수 있다.

React Compiler 관점:
- Compiler는 많은 경우 `useMemo`를 자동으로 대체하므로, "습관적 `useMemo`"의 필요성을 줄인다.
- 그래도 비싼 계산이 정말 병목인지 프로파일링으로 확인하는 습관은 그대로 필요하다.

- 출처: `.ref/react/reference/react/useMemo.md`, `.ref/react/learn/you-might-not-need-an-effect.md`, `.ref/react/learn/react-compiler/introduction.md`

## 5. `useCallback`은 함수 자체의 안정성이 필요할 때만 쓴다

- `useCallback`은 함수를 실행하지 않고 **함수 참조 자체를 캐시**한다.
- 가치가 큰 경우는 두 가지다.
  - `memo`로 감싼 자식에게 함수를 prop으로 넘겨 re-render를 줄이고 싶을 때
  - 다른 Hook의 의존성으로 쓰이는 함수 참조를 안정화하고 싶을 때
- `useCallback`은 함수 생성을 막지 않는다. 렌더마다 새 함수를 만들지만, React가 이전 캐시를 재사용할 뿐이다.
- 따라서 "모든 핸들러를 `useCallback`으로 감싼다"는 규칙은 대체로 과하다. 가독성 비용만 늘고 실제 성능 이득은 없을 수 있다.

React Compiler 관점:
- Compiler는 많은 수동 `useCallback`을 줄여 준다.
- 다만 compiler가 없을 때는, `useCallback`으로 감싼 핸들러를 다시 inline arrow로 감싸 자식에게 넘기면 manual memoization 이점이 쉽게 깨질 수 있다.

- 출처: `.ref/react/reference/react/useCallback.md`, `.ref/react/learn/react-compiler/introduction.md`

## 6. `useEffectEvent`는 "최신 값 읽기"와 "재동기화"를 분리한다

- Effect 안에서 최신 props/state를 읽고 싶지만, 그 값이 바뀔 때마다 구독/리스너/연결을 다시 만들고 싶지 않은 경우 `useEffectEvent`를 쓴다.
- Effect Event는 Effect 내부에서 호출되는 "비반응적 조각"이다. 최신 committed 값을 읽지만, 자신 때문에 Effect가 다시 실행되지는 않는다.
- 대표 사용처:
  - 연결 성공 후 현재 theme로 notification 표시
  - interval/listener는 유지하면서 최신 state 읽기
  - 외부 구독은 유지하되 callback 안의 최신 설정값 반영

주의:
- 의존성 배열을 회피하려고 쓰면 안 된다.
- 다른 컴포넌트에 넘기거나 일반 callback처럼 재사용하는 API가 아니다.
- identity가 안정적이지 않으므로 dependency 배열에 넣는 대상도 아니다.

- 출처: `.ref/react/reference/react/useEffectEvent.md`, `.ref/react/learn/separating-events-from-effects.md`

## 7. 실무용 선택 체크리스트

| 질문 | 기본 선택 |
|---|---|
| 외부 시스템과 동기화해야 하는가? | `useEffect` |
| 특정 클릭/submit/입력 같은 상호작용 때문인가? | event handler |
| 기존 props/state에서 계산 가능한가? | 렌더 중 계산 |
| 계산이 느리다고 측정되었는가? | `useMemo` 검토 |
| memoized child 또는 Hook dependency 때문에 함수 안정성이 필요한가? | `useCallback` 검토 |
| Effect는 유지하되 callback 안에서 최신 값만 읽고 싶은가? | `useEffectEvent` 검토 |

운영 원칙:
- Effect보다 event/render를 먼저 본다.
- `useMemo`/`useCallback`은 profiler 이후에 넣는다.
- linter 경고를 suppress하지 말고 구조를 바꾼다.
- "작동하게 만들기 위한 memoization"은 버그 신호로 본다.

- 출처: `.ref/react/learn/you-might-not-need-an-effect.md`, `.ref/react/reference/react/useMemo.md`, `.ref/react/reference/react/useCallback.md`, `.ref/react/reference/eslint-plugin-react-hooks/lints/exhaustive-deps.md`
