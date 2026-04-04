# Claude Code Skill Eval Suite

## Eval Gate

- 최소 3개 시나리오를 채운다.
- adapter 수정 전에 baseline을 먼저 기록한다.
- `description`과 frontmatter가 호출 경계를 제대로 만드는지 확인한다.

## Adapter Under Test

- skill path:
- `name`:
- `description`:
- `disable-model-invocation`:
- `allowed-tools`:
- `paths`:

## Eval Cases

### E1. Slash Invocation

- scenario:
- baseline:
- invocation: `/skill-name ...`
- expected:
- result: pass | fail
- observed:

### E2. Correct Auto Trigger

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
- description/frontmatter 평가:
- adapter 제약 평가:
- next changes:
