---
title: "context-vs-selector-store"
---
# context-vs-selector-store

> 최초 질문: `context`는 언제 쓰고 언제 selector 기반 store로 끊어야 하는가?
> 일시: 2026-03-21
> Q&A: 6개

---

## 핵심 명제

1. `Context`는 상태 관리 도구라기보다 하위 subtree에 값을 전달하는 broadcast 메커니즘이다 (왜냐하면 `useContext`는 가장 가까운 provider의 `value`를 읽고, 그 `value`가 바뀌면 그 context를 읽는 컴포넌트를 다시 렌더하기 때문이다).  
   근거: `ref/react.dev/src/content/reference/react/useContext.md:41`, `ref/react.dev/src/content/reference/react/useContext.md:46`, `ref/react.dev/src/content/learn/passing-data-deeply-with-context.md:856`

2. selector 기반 store는 같은 상태 원본에서 consumer마다 다른 결과를 선택해 구독하는 구조다 (왜냐하면 external store 연결은 `subscribe`/`getSnapshot`으로 동작하고, React Redux의 `useSelector`도 selector 결과가 달라질 때만 다시 렌더를 강제하기 때문이다).  
   근거: `ref/react.dev/src/content/reference/react/useSyncExternalStore.md:44`, `ref/react.dev/src/content/reference/react/useSyncExternalStore.md:46`, `https://react-redux.js.org/api/hooks` (확인일: 2026-03-21)

3. `useMemo`/`useCallback`은 Context의 불필요한 value churn을 줄이지만, 부분 구독 문제를 해결하지 못한다 (왜냐하면 부모 리렌더로 인한 새 객체/새 함수 생성은 막을 수 있어도, `value` 묶음 내부의 일부 필드가 바뀌면 memoized object 자체는 다시 만들어지고 같은 context consumer가 함께 영향권에 들어가기 때문이다).  
   근거: `ref/react.dev/src/content/reference/react/useContext.md:1312`, `ref/react.dev/src/content/reference/react/useContext.md:1314`, `ref/react.dev/src/content/reference/react/useContext.md:1340`

4. 오해: "Context와 selector store의 차이는 값 vs 상태다" → 정정: "본질은 broadcast 전달 vs selective subscription이다" (왜냐하면 Context도 state를 담을 수 있고, selector store도 결국 값을 읽지만, 리렌더 경계는 `provider value` 단위와 `selector 결과` 단위로 다르게 잡히기 때문이다).  
   근거: `ref/react.dev/src/content/reference/react/useContext.md:46`, `ref/react.dev/src/content/reference/react/useSyncExternalStore.md:46`, `https://react-redux.js.org/api/hooks` (확인일: 2026-03-21)

5. 소비자마다 slice가 다르고 동적 entity/row 단위 구독이 많은 화면에서는 selector store가 더 자연스럽다 (왜냐하면 Context는 provider/channel 분할로 broadcast 범위를 줄이는 방식이고, selector store는 같은 상태 원본에서 `rows[rowId]`, `todos[id]` 같은 선택 결과를 consumer별로 분리할 수 있기 때문이다).  
   근거: `ref/react.dev/src/content/learn/passing-data-deeply-with-context.md:863`, `ref/react.dev/src/content/reference/react/useSyncExternalStore.md:86`, `https://react-redux.js.org/using-react-redux/accessing-store` (확인일: 2026-03-21)

## 활용 프레임워크

- `theme`, `locale`, 현재 사용자, 권한 API, `dispatch`, store reference처럼 subtree 전체에 거의 같은 의미로 전달되는 값이면 `Context`를 먼저 고려한다.
- 같은 원본에서 consumer마다 `id`, `field`, `metric` 등 서로 다른 조각만 읽어야 하면 selector 기반 store를 고려한다.
- `Context value`가 object/function이면 `useMemo`/`useCallback`으로 불필요한 참조 변경을 먼저 줄인다.
- `Context`를 성능 때문에 여러 개로 잘게 나누기 시작했고, `row[id]`나 `entity[id]`처럼 동적 slice 요구가 많아지면 selector store 전환 신호로 본다.
- 예시 1: 인증 정보와 `login/logout` 액션 전달은 `Context`가 자연스럽다.
- 예시 2: 200개 row grid에서 각 row가 `rows[rowId]`만 읽고 자주 갱신되면 selector store가 자연스럽다.

## 이해도

| 검증 항목 | 유형 | 결과 | 비고 |
|-----------|------|------|------|
| "provider 아래 전체 subtree가 무조건 다시 렌더된다" 오개념 판별 | 개념 | pass | 영향을 받는 대상이 "그 context를 읽는 consumer"임을 정확히 구분했다. |
| 100개 row 테이블에서 `rows[rowId]`를 자주 읽는 상황의 도구 선택 | 적용 | pass | "특정 값만 읽고 자주 변경"된다는 이유로 selector store를 정확히 선택했다. |
| `useMemo`가 해결하는 것과 못 하는 것 구분 | 개념/코드 | pass | 참조 안정화와 부분 구독 문제를 분리해서 설명했다. |

**종합**: 확실

## 연결

| 대상 토픽 | 관계 | 근거 |
|-----------|------|------|
| `study/learn/topics/React-context-전달과-상태경계/note.md` | 역할 분리 | `Context`를 "전달자"로 보는 관점이 이번 세션의 출발점이었다. |
| `study/learn/topics/React-외부-store-필요조건/note.md` | 상위 판단 기준 | external store가 언제 필요한지, `Context`와 store의 역할 분리가 언제 설계 기준이 되는지 직접 이어진다. |
| `study/learn/topics/React-리렌더링-트리거/note.md` | 렌더 영향 경계 | Context 변경과 external store subscription이 어떤 식으로 리렌더 경계를 만든다는 점이 이번 세션의 핵심 판단 근거였다. |
