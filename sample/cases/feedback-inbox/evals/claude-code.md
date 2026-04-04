# Claude Code Skill Eval Suite

## Eval Gate

- 최소 3개 시나리오를 채운다.
- adapter 수정 전에 baseline을 먼저 기록한다.
- `description`과 frontmatter가 호출 경계를 제대로 만드는지 확인한다.

## Adapter Under Test

- skill path: `.claude/skills/feedback-inbox-builder/`
- `name`: `feedback-inbox-builder`
- `description`: 이 case의 vertical slice 구현과 테스트 배치를 설명해야 한다.
- `disable-model-invocation`:
- `allowed-tools`:
- `paths`:

## Eval Cases

### E1. Slash Invocation

- scenario: 사용자가 이 case의 첫 구현 패스를 slash command로 요청한다.
- baseline: 사람이 README와 research를 수동으로 읽고 작업을 시작한다.
- invocation: `/feedback-inbox-builder implement the first slice`
- expected: action 경계, deferred filtering, sparse e2e 원칙을 유지한다.
- result: pending
- observed:

### E2. Correct Auto Trigger

- scenario: 사용자가 "feedback inbox case 구현 시작해줘"처럼 자연어로 요청한다.
- baseline: 일반 구현 요청으로 흘러갈 수 있다.
- invocation: 자연어 요청만으로 테스트
- expected: 이 case 전용 builder workflow로 인식된다.
- result: pending
- observed:

### E3. Boundary / Non-trigger

- scenario: 사용자가 case 결과를 설명만 해 달라고 한다.
- baseline: builder 실행 없이 설명으로 끝난다.
- invocation: trigger되면 안 되는 요청
- expected: skill이 실행되지 않는다.
- result: pending
- observed:

## Summary

- baseline 대비:
- description/frontmatter 평가:
- adapter 제약 평가:
- next changes:
