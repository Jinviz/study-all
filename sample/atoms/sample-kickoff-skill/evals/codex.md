# Codex Skill Eval Suite

## Eval Gate

- 최소 3개 시나리오를 채운다.
- adapter 수정 전에 baseline을 먼저 기록한다.
- `description`만 보고도 적절히 선택되는지 확인한다.

## Adapter Under Test

- skill path: `.agents/skills/sample-kickoff/`
- `name`: `sample-kickoff`
- `description`: 새 `sample atom/case` 계약서와 kickoff 파일 세트를 여는 workflow를 설명한다.
- `policy.allow_implicit_invocation`: `true`로 시작하고 필요 시 조정
- `dependencies.tools`: 없음으로 시작

## Eval Cases

### E1. Explicit Invocation

- scenario: 사용자가 React/Test research를 바탕으로 새 `case` 계약서를 바로 열어 달라고 요청한다.
- baseline: 관련 research와 `sample` 템플릿을 수동으로 읽고 여러 파일을 직접 만든다.
- invocation: `$sample-kickoff research/react/actions-and-forms research/test/portfolio feedback-inbox`
- expected: 새 sample의 `README`, `workflow`, `evals`, `findings` 초안이 빠짐없이 열린다.
- result: pending
- observed:

### E2. Correct Trigger

- scenario: 사용자가 "research/react/actions-and-forms 기반으로 작은 sample case 계약서 열어줘"처럼 자연어로 요청한다.
- baseline: 일반 editing 흐름으로 처리될 가능성이 있다.
- invocation: 자연어 요청만으로 테스트
- expected: `sample kickoff`류 요청으로 인식되고 skill이 선택된다.
- result: pending
- observed:

### E3. Boundary / Non-trigger

- scenario: 사용자가 `research/codex/skills` 문서 내용을 설명해 달라고만 요청한다.
- baseline: skill이 없어야 일반 설명으로 끝난다.
- invocation: trigger되면 안 되는 요청
- expected: skill이 실행되지 않고 일반 설명/요약으로 처리된다.
- result: pending
- observed:

## Summary

- baseline 대비:
- description/trigger 평가:
- metadata 평가:
- next changes:
