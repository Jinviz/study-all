# React 상태 관리 심화 학습 주제 (2026-03-20)

## 맥락
- 원래 요청: react 상태 관리 -> 이미 학습한 부분이있지만, 더 심화와 실무 패턴 추가 학습 필요성 느낌
- 좁히기 결과: external store 선택 기준, 서버 상태와 캐시 경계, concurrent rendering 안전성, 도메인 상태 패턴을 실무 적용과 면접 대비 관점에서 함께 심화하고 싶음

## 선택한 주제

| # | 주제 | 유형 | 실행 명령어 |
|---|------|------|------------|
| 1 | React 상태 관리 심화: Context-reducer 이후 external store 선택 기준과 아키텍처 | routine | `$routine React 상태 관리 심화: Context-reducer 이후 external store 선택 기준과 아키텍처` |
| 2 | React 서버 상태 mutation 설계: optimistic update rollback invalidation idempotency | routine | `$routine React 서버 상태 mutation 설계: optimistic update rollback invalidation idempotency` |
| 3 | Concurrent React와 외부 store 안전성: tearing useSyncExternalStore transition | routine | `$routine Concurrent React와 외부 store 안전성: tearing useSyncExternalStore transition` |
| 4 | 도메인 상태 모델링 실무: reducer state machine undo redo feature flag config | routine | `$routine 도메인 상태 모델링 실무: reducer state machine undo redo feature flag config` |
| 5 | 왜 useSyncExternalStore는 transition을 blocking으로 되돌릴 수 있나? | learn | `$learn 왜 useSyncExternalStore는 transition을 blocking으로 되돌릴 수 있나?` |
| 6 | useOptimistic와 TanStack Query onMutate는 언제 각각 쓰나? | learn | `$learn useOptimistic와 TanStack Query onMutate는 언제 각각 쓰나?` |
| 7 | Context + reducer에서 Zustand나 Redux로 넘어가야 하는 신호는 무엇인가? | learn | `$learn Context + reducer에서 Zustand나 Redux로 넘어가야 하는 신호는 무엇인가?` |
| 8 | 복잡한 폼이나 멀티스텝 UI를 왜 값 모음이 아니라 상태 기계로 모델링해야 하나? | learn | `$learn 복잡한 폼이나 멀티스텝 UI를 왜 값 모음이 아니라 상태 기계로 모델링해야 하나?` |
