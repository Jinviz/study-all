# useSyncExternalStore-transition-blocking-원리 — Transcript

> 일시: 2026-03-20

---

## Q1. 왜 `useSyncExternalStore`는 `transition`을 blocking으로 되돌릴 수 있나?

핵심은 `useSyncExternalStore`가 읽는 값이 React 스케줄러 바깥에서 바뀔 수 있기 때문입니다. `transition`은 중간에 멈추고 다시 이어도 되는 non-blocking 렌더인데, 외부 store 값은 그 사이에 바뀌어도 React가 그것을 같은 transition 맥락으로 관리할 수 없습니다.

그래서 React는 커밋 직전에 `getSnapshot()`을 다시 읽고, 처음 렌더 때 본 값과 다르면 그 transition 초안을 버린 뒤 동기식으로 다시 렌더합니다. 목적은 성능이 아니라 화면 일관성, 즉 tearing 방지입니다.

```text
1. transition render 시작
2. useSyncExternalStore가 render 중 getSnapshot() 호출
   -> snapshot A 기록
3. React가 "커밋 직전에 다시 확인" 체크를 등록
4. 렌더가 끝남
5. 커밋 직전 store consistency 검사
   -> getSnapshot() 다시 호출
   -> 여전히 A면 그대로 커밋
   -> B로 바뀌었으면 concurrent 결과 폐기
6. React가 sync(blocking)로 다시 렌더
7. 새 결과를 커밋
```

근거: `ref/react.dev/src/content/reference/react/useSyncExternalStore.md:60`, `ref/react/packages/react-reconciler/src/ReactFiberHooks.js:1674`, `ref/react/packages/react-reconciler/src/ReactFiberWorkLoop.js:1203`

## Q2. `1번째 렌더(transition 렌더 포함?) -> 커밋(여기서 스냅샷 재확인) -> 스냅샷 바뀌었으면 transition 렌더 폐기`인가?

거의 맞지만, 순서는 더 정확히 써야 합니다.

`렌더 -> 커밋 -> 바뀌었으면 폐기`가 아니라  
`렌더 -> 커밋 직전 consistency check -> 바뀌었으면 커밋하지 않고 폐기 -> sync로 다시 렌더 -> 그 결과를 커밋` 입니다.

즉 stale한 transition 결과를 일단 커밋해놓고 버리는 게 아니라, 커밋 전에 막습니다.

근거: `ref/react.dev/src/content/reference/react/useSyncExternalStore.md:60`, `ref/react/packages/react-reconciler/src/ReactFiberWorkLoop.js:1203`

## Q3. transition 렌더와 그냥 렌더의 차이는 뭔가요?

핵심은 "무엇을 계산하느냐"보다 "얼마나 급하게, 중간에 끊을 수 있게 처리하느냐"입니다. transition 렌더는 다른 종류의 렌더 함수가 아니라, 같은 렌더 작업을 다른 우선순위로 스케줄한 것입니다.

| 구분 | 일반 렌더 | transition 렌더 |
|---|---|---|
| 의미 | 기본값인 urgent 업데이트 렌더 | `startTransition`/`useTransition`으로 감싼 non-urgent 업데이트 렌더 |
| 우선순위 | 높음 | 낮음 |
| 중단 가능성 | 보통 중단 없이 빨리 끝내려 함 | 중간에 pause/restart/discard 가능 |
| 사용자 입력 반응 | 현재 업데이트를 우선 처리 | 더 급한 입력이 오면 양보 |
| Suspense UX | urgent면 fallback이 바로 보일 수 있음 | 이미 보이던 UI를 유지하려고 시도 |

근거: `ref/react.dev/src/content/blog/2022/03/29/react-v18.md:50`, `ref/react.dev/src/content/blog/2022/03/29/react-v18.md:116`, `ref/react.dev/src/content/reference/react/startTransition.md:44`, `ref/react.dev/src/content/reference/react/startTransition.md:60`

### 이해도 체크

질문: 지금까지 내용을 한 문장으로 정리하면, `transition 렌더`와 일반 렌더의 차이는 뭐라고 말할 수 있을까요?

사용자 답변: `우선순위`

보충: 한 단어로 줄이면 `우선순위`가 맞고, 더 정확히는 `우선순위 + 중단 가능성`입니다. transition 렌더는 낮은 우선순위로 백그라운드에서 준비되며, 더 급한 업데이트가 오면 중단·재시작될 수 있는 렌더입니다.

## Q4. 외부 store의 경우 transition 렌더를 애초에 허용 안 하면 해결되지 않나요?

반은 이미 그렇게 하고 있고, 반은 일부러 그렇게 안 합니다.

구분할 것은:

1. 외부 store의 "변경" 자체
2. 외부 store를 "읽는 렌더"

1번은 이미 거의 transition을 허용하지 않습니다. React 소스를 보면 store 변경 콜백이 오면 `SyncLane`으로 강제 리렌더를 겁니다. 즉 external store update 자체는 urgent/sync 취급입니다.

하지만 2번까지 전부 금지하지는 않습니다. "외부 store를 읽는 컴포넌트는 transition 렌더에 아예 참여 불가"로 만들면 너무 보수적이기 때문입니다. 어떤 transition은 외부 store를 읽더라도 렌더 도중 store가 안 바뀔 수 있고, 그 경우 concurrent/transition 이점을 그대로 얻어도 안전하기 때문입니다.

그래서 React 전략은 이렇습니다.

```text
외부 store를 읽는 transition 렌더는 일단 허용
-> commit 직전에 snapshot 재확인
-> 안 바뀌었으면 그대로 commit
-> 바뀌었으면 그때만 blocking으로 fallback
```

근거: `ref/react/packages/react-reconciler/src/ReactFiberHooks.js:1863`, `ref/react/packages/react-reconciler/src/ReactFiberHooks.js:1887`, `ref/react.dev/src/content/reference/react/useSyncExternalStore.md:60`
