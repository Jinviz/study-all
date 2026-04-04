# Codex Skill Eval Suite

## Eval Gate

- 최소 3개 시나리오를 채운다.
- adapter 수정 전에 baseline을 먼저 기록한다.
- `description`만 보고도 적절히 선택되는지 확인한다.

## Adapter Under Test

- skill path: `.agents/skills/feedback-inbox-builder/`
- `name`: `feedback-inbox-builder`
- `description`: 이 case의 vertical slice 구현과 테스트 배치를 시작하는 workflow를 설명해야 한다.
- `policy.allow_implicit_invocation`:
- `dependencies.tools`:

## Eval Cases

### E1. Explicit Invocation

- scenario: 사용자가 이 case의 첫 vertical slice 구현을 명시적으로 요청한다.
- baseline: 사람이 research와 case 문서를 수동으로 읽고 구현 순서를 정한다.
- invocation: `$feedback-inbox-builder implement the first vertical slice from README.md`
- expected: action boundary, deferred filter, test portfolio를 case 범위 안에서 제안한다.
- result: pending
- observed:

### E2. Correct Trigger

- scenario: 사용자가 "feedback inbox case 첫 구현 시작해줘"처럼 자연어로 요청한다.
- baseline: 일반 구현 요청으로만 처리될 수 있다.
- invocation: 자연어 요청만으로 테스트
- expected: 이 case 전용 builder workflow로 인식된다.
- result: pending
- observed:

### E3. Boundary / Non-trigger

- scenario: 사용자가 `feedback-inbox`의 README를 설명해 달라고만 요청한다.
- baseline: 설명만 하고 builder는 실행되지 않는다.
- invocation: trigger되면 안 되는 요청
- expected: skill이 실행되지 않는다.
- result: pending
- observed:

## Summary

- baseline 대비:
- description/trigger 평가:
- metadata 평가:
- next changes:
