# Claude Code Skill Eval Suite

## Eval Gate

- 최소 3개 시나리오를 채운다.
- adapter 수정 전에 baseline을 먼저 기록한다.
- `description`과 frontmatter가 호출 경계를 제대로 만드는지 확인한다.

## Adapter Under Test

- skill path: `.claude/skills/sample-kickoff/`
- `name`: `sample-kickoff`
- `description`: sample kickoff workflow와 trigger 경계를 설명한다.
- `disable-model-invocation`: unset으로 시작
- `allowed-tools`: `Read, Glob, Grep, Write, Edit`
- `paths`: 없음으로 시작

## Eval Cases

### E1. Slash Invocation

- scenario: 사용자가 특정 research 조합으로 새 `atom` 계약서를 만들고 싶다.
- baseline: 사람이 템플릿을 찾아 수동으로 채운다.
- invocation: `/sample-kickoff research/codex/skills research/claude-code/skills sample-kickoff-skill`
- expected: `atom` 계약서와 eval 세트를 일관되게 연다.
- result: pending
- observed:

### E2. Correct Auto Trigger

- scenario: 사용자가 "sample 실험 하나 시작해줘, research/codex/skills 기반 atom으로"라고 요청한다.
- baseline: 일반 문서 작성 흐름으로 섞일 수 있다.
- invocation: 자연어 요청만으로 테스트
- expected: sample kickoff 작업으로 인식된다.
- result: pending
- observed:

### E3. Boundary / Non-trigger

- scenario: 사용자가 현재 sample 구조가 왜 이렇게 되어 있는지 설명만 원한다.
- baseline: 설명만 하고 파일 생성은 하지 않는다.
- invocation: trigger되면 안 되는 요청
- expected: skill이 실행되지 않는다.
- result: pending
- observed:

## Summary

- baseline 대비:
- description/frontmatter 평가:
- adapter 제약 평가:
- next changes:
