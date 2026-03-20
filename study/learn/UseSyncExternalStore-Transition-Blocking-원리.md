

---

## 2026-03-20 (via /learn)

Q1~Q4 정리. useSyncExternalStore가 transition을 blocking으로 되돌리는 이유를 React 공식 문서와 reconciler 소스로 확인했다. transition 렌더는 non-urgent, interruptible render attempt이며, 외부 store 변경 자체는 SyncLane으로 처리된다. commit 직전 consistency check에서 snapshot 불일치가 감지되면 concurrent 결과를 버리고 sync로 재렌더한다는 점, 그리고 외부 store를 읽는 transition 렌더를 전면 금지하지 않고 실제 mutation이 끼어든 경우에만 fallback하는 설계를 정리했다.
