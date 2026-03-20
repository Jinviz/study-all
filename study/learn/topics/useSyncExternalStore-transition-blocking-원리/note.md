# useSyncExternalStore-transition-blocking-원리

> 최초 질문: 왜 useSyncExternalStore는 transition을 blocking으로 되돌릴 수 있나?
> 일시: 2026-03-20
> Q&A: 4개

---

## 핵심 명제

1. transition 렌더는 별도 렌더 함수가 아니라, non-urgent 우선순위로 스케줄된 interruptible render attempt이다 (왜냐하면 `startTransition`/`useTransition`은 업데이트를 non-urgent로 표시하고, React는 이런 렌더를 pause/restart/discard할 수 있기 때문이다).  
   근거: `ref/react.dev/src/content/blog/2022/03/29/react-v18.md:116`, `ref/react.dev/src/content/blog/2022/03/29/react-v18.md:142`, `ref/react.dev/src/content/reference/react/startTransition.md:44`, `ref/react.dev/src/content/reference/react/startTransition.md:60`

2. `useSyncExternalStore`가 transition을 blocking으로 되돌리는 시점은 커밋 후가 아니라 커밋 직전 consistency check이다 (왜냐하면 React는 DOM 적용 직전에 `getSnapshot()`을 다시 읽고, 값이 달라지면 concurrent 결과를 버린 뒤 sync로 다시 렌더하기 때문이다).  
   근거: `ref/react.dev/src/content/reference/react/useSyncExternalStore.md:60`, `ref/react/packages/react-reconciler/src/ReactFiberHooks.js:1674`, `ref/react/packages/react-reconciler/src/ReactFiberWorkLoop.js:1203`

3. 외부 store 변경 자체는 transition으로 처리되지 않고 SyncLane으로 강제된다 (왜냐하면 `subscribe` 콜백이 snapshot 변화를 감지하면 `forceStoreRerender`가 `SyncLane`으로 재렌더를 예약하기 때문이다).  
   근거: `ref/react/packages/react-reconciler/src/ReactFiberHooks.js:1863`, `ref/react/packages/react-reconciler/src/ReactFiberHooks.js:1887`, `ref/react.dev/src/content/blog/2022/03/08/react-18-upgrade-guide.md:228`

4. React는 외부 store를 읽는 non-blocking transition 렌더를 전면 금지하지 않고, consistency check를 예약한 뒤 실제 mutation이 끼어든 경우에만 blocking으로 fallback한다 (왜냐하면 렌더 도중 store가 바뀌지 않으면 transition의 background rendering 이점을 유지할 수 있기 때문이다).  
   근거: `ref/react.dev/src/content/reference/react/useSyncExternalStore.md:60`, `ref/react/packages/react-reconciler/src/ReactFiberHooks.js:1690`, `ref/react/packages/react-reconciler/src/ReactFiberWorkLoop.js:1203`

## 오해 -> 정정

- 오해: `transition render -> commit -> snapshot 재확인 -> 다르면 폐기`
- 정정: `transition render -> commit 직전 snapshot 재확인 -> 다르면 commit 없이 concurrent 결과 폐기 -> sync로 다시 렌더`

## 활용 프레임워크

- external store를 읽는 컴포넌트가 transition 안에 있어도, "읽기 자체"보다 "렌더 도중 store mutation이 끼어들 수 있는가"를 먼저 확인/적용한다.
- 외부 store가 mutable이면 `getSnapshot()`이 같은 상태에서 같은 참조를 반환하도록 캐시하고, 변경 시에만 새 immutable snapshot을 만든다.
- 입력 반응처럼 urgent한 업데이트와 결과 화면 전환처럼 non-urgent한 업데이트를 분리할 때, React state 쪽만 transition으로 감싸고 external store mutation은 sync fallback 가능성을 전제로 UX를 점검한다.
- 예시: 검색 input 값 갱신은 urgent로 두고, 결과 리스트 렌더는 transition으로 분리한다.
- 예시: 라우팅 transition 중 store-backed selection이 바뀌면 concurrent 초안이 버려질 수 있으므로, 이미 보이던 화면 유지와 pending 표시를 함께 설계한다.

## 연결

| 대상 토픽 | 관계 | 근거 |
|-----------|------|------|
| `study/learn/topics/React-외부-store-필요조건/note.md` | 동일 개념 심화 | external store, immutable snapshot, commit 직전 재확인까지 이번 세션의 전제가 이 토픽에 정리돼 있다. |
| `study/learn/topics/React-리렌더링-트리거/note.md` | 인과 관계 | 외부 store 변경이 `forceStoreRerender -> scheduleUpdateOnFiber(SyncLane)`로 이어진다는 점이 이번 세션의 "외부 store update 자체는 sync" 설명과 직접 연결된다. |
| `study/learn/topics/useRef-렌더링-참조규칙/note.md` | 문제-해결 관계 | tearing 위험 때문에 `useSyncExternalStore`가 consistency check와 sync fallback을 두는 이유를 이해할 수 있다. |
