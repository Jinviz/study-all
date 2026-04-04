# Workflow

## Goal

작은 feedback inbox 앱을 통해 React 19 action 기반 mutation과 deferred filtering을 한 vertical slice 안에서 검증한다.

## Trigger

- React 19 form/action 패턴을 실제 앱 흐름으로 내려 보고 싶을 때
- 작은 app slice에서 구현 축과 skill 축을 함께 검증하고 싶을 때
- 테스트 포트폴리오를 static + integration 중심으로 배치해 보고 싶을 때

## Inputs

- source research 문서
- app 이름과 핵심 질문
- 선택한 UI 범위와 non-goals
- 사용할 최소 toolchain

## Outputs

- case 계약서
- app 스캐폴드
- 최소 테스트 포트폴리오
- runtime별 skill eval 결과
- findings verdict

## Constraints

- 질문은 1개로 유지한다.
- 화면은 3-5개, 핵심 엔티티는 2-3개를 넘기지 않는다.
- 외부 연동은 두지 않는 것을 기본으로 한다.
- 검색 입력은 urgent, 결과 영역만 deferred로 유지한다.
- mutation은 action 경계 안에서 pending/error/optimistic 상태를 설계한다.

## Steps

1. visual states와 triggers를 먼저 정리해 state 구조를 단순화한다.
2. 피드백 등록 흐름을 `<form action>` 기반 mutation으로 설계한다.
3. 목록/선택/상세 흐름을 최소 엔티티와 ID 기반 상태로 정리한다.
4. 검색 입력은 즉시 반영하고 결과 목록만 deferred path로 보낸다.
5. unit으로 내릴 수 있는 로직과 integration에서 볼 계약을 분리한다.
6. sparse e2e는 핵심 사용자 여정 1-2개만 남긴다.
7. skill 평가에서 범위 드리프트 없이 이 흐름을 재현할 수 있는지 본다.

## Success Criteria

- 등록, 목록 반영, 검색, 상세 재확인이 하나의 slice로 동작한다.
- state 구조가 중복/모순 없이 유지된다.
- testing portfolio가 과도한 e2e 없이 confidence를 만든다.
- skill이 이 case를 열고 진행할 때 scope를 넘지 않는다.

## Verification Loop

- state 구조 설계 후: visual states와 triggers가 불필요한 state를 만들지 않는지 확인한다.
- mutation 구현 후: pending, error, optimistic, reset 동작을 확인한다.
- 검색 구현 후: 입력 반응과 결과 영역 지연이 분리되는지 확인한다.
- 테스트 추가 후: 더 낮은 레이어로 내릴 수 있는 검증을 e2e에 남기지 않았는지 확인한다.

## Failure Modes

- custom submit/pending 로직이 action 모델을 잠식한다.
- 검색용 state가 중복돼 state 구조가 복잡해진다.
- integration으로 충분한 리스크를 e2e로 과도하게 끌어올린다.
- skill이 앱 구현과 sample 관리 작업을 한 번에 뒤섞어 scope가 흐려진다.

## Notes

- mutation은 읽기 전용 fetch 일반론과 분리해서 본다.
- `useFormStatus`는 form 하위 컴포넌트에서만 읽는 구조를 유지한다.
- 상세 화면은 별도 route가 아니라 선택 상태 기반 detail panel로 시작해도 된다.
