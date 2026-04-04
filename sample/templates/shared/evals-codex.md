# Codex Skill Eval Suite

## Eval Gate

- 최소 3개 시나리오를 채운다.
- adapter 수정 전에 baseline을 먼저 기록한다.
- `description`만 보고도 적절히 선택되는지 확인한다.

## Adapter Under Test

- skill path:
- `name`:
- `description`:
- `policy.allow_implicit_invocation`:
- `dependencies.tools`:

## Eval Cases

### E1. Explicit Invocation

- scenario:
- baseline:
- invocation: `$skill-name ...`
- expected:
- result: pass | fail
- observed:

### E2. Correct Trigger

- scenario:
- baseline:
- invocation: 자연어 요청만으로 테스트
- expected:
- result: pass | fail
- observed:

### E3. Boundary / Non-trigger

- scenario:
- baseline:
- invocation: trigger되면 안 되는 요청
- expected:
- result: pass | fail
- observed:

## Summary

- baseline 대비:
- description/trigger 평가:
- metadata 평가:
- next changes:
