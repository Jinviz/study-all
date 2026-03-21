# 프론트엔드 면접 보강 학습 주제 (2026-03-21)

## 맥락
- 원래 요청: `$suggest /Users/kimyounghoon/Downloads/@work/some/interview/6 를 확인 후 서제스트 해주세요`
- 좁히기 결과: 면접 대비와 실무 적용을 함께 겨냥하되, 상태 경계 모델링부터 async UI reliability, mutation reliability, analytics SDK 설계, 프로젝트 서사/trade-off까지 전부를 "제 언어로 말해도 듣는 사람이 이해되는 수준"까지 이해하고 싶음

## 선택한 주제

| # | 주제 | 유형 | 실행 명령어 |
|---|------|------|------------|
| 1 | React 상태 경계 모델링: `state` / `ref` / `context` / external store를 언제 끊는가 | routine | `$routine React 상태 경계 모델링: state ref context external store` |
| 2 | Async UI reliability: infinite scroll의 `prefetch` / `abort` / `skeleton` / `retry`를 측정 루프로 설명하기 | routine | `$routine Async UI reliability: infinite scroll prefetch abort skeleton retry` |
| 3 | Mutation reliability와 서버 계약: optimistic update, `409 conflict`, duplicate submit, `Idempotency-Key` | routine | `$routine Mutation reliability: optimistic update 409 conflict idempotency` |
| 4 | Analytics SDK를 운영 시스템으로 설계하기: queue, batching, flush, retry cutoff, versioning, DX guardrail | routine | `$routine Analytics SDK 설계: queue batching flush retry versioning` |
| 5 | 프로젝트 서사와 trade-off를 내 언어로 말하기: 문제 발견 → 선택 근거 → 검증 → 팀 설득 | routine | `$routine 프로젝트 서사와 trade-off 답변 구조` |
| 6 | context는 언제 쓰고, 언제 selector/store로 끊어야 하는가 | learn | `$learn context는 언제 쓰고 언제 selector 기반 store로 끊어야 하는가?` |
| 7 | 요청 수는 줄었는데 더 느리게 느껴질 때 무엇을 측정하고 어디를 먼저 조정해야 하는가 | learn | `$learn 요청 수는 줄었는데 체감 속도는 느릴 때 waterfall long task cache hit ratio skeleton 비용을 어떻게 해석해야 하는가?` |
| 8 | optimistic update는 언제 금지해야 하고, 왜 `409 conflict`와 `Idempotency-Key`를 함께 설명해야 하는가 | learn | `$learn optimistic update는 언제 금지해야 하고 왜 409 conflict와 Idempotency-Key를 함께 설명해야 하는가?` |
