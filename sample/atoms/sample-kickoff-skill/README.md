# sample-kickoff-skill

## Question

선택한 `research/...` 문서를 입력으로 받아 새 `sample`의 계약서와 초기 workflow/evals/findings를 Codex와 Claude Code 양쪽에서 일관되게 시작할 수 있는가?

## Mechanism

공통 `workflow.md`를 source of truth로 두고, 이를 runtime별 local skill adapter와 평가 세트로 내려보내는 authoring loop를 검증한다.

## Sources

- primary: `research/codex/skills/analytics.md`
- supporting: `research/claude-code/skills/analytics.md`
- supporting: `research/codex/agents-md/analytics.md`

## Hypotheses

- H1: 하나의 공통 workflow를 두고도 Codex용 `.agents/skills/`와 Claude Code용 `.claude/skills/` adapter를 큰 구조 변경 없이 만들 수 있다.
- H2: `description`/trigger/frontmatter 차이는 문서 본문보다 adapter metadata에서 대부분 해결된다.
- H3: 최소 3개 eval 시나리오를 먼저 만들면 `scripts/` 없이도 첫 버전 trigger 경계를 안정화할 수 있다.

## Scope

- 새 `sample atom/case`를 시작하기 위한 공통 workflow 정의
- Codex local skill draft 1개
- Claude Code local skill draft 1개
- runtime별 eval suite 초안
- findings 형식과 승격 기준 연결

## Non-goals

- plugin 패키징
- automation/App Server 연동
- MCP 의존성 추가
- 실제 앱 구현까지 자동화하는 범용 생성기

## Verification Plan

- static: sample 문서와 adapter 파일이 모두 존재하고, 경로가 `.agents/skills/`와 `.claude/skills/` 규칙을 따른다.
- unit: 없음. 이 atom의 핵심은 문서형 workflow와 trigger 경계다.
- integration: 새 sample 요구를 넣었을 때 `README/workflow/evals/findings` 세트를 빠짐없이 여는지 수동 점검한다.
- skill:
  - Codex: explicit invocation, correct trigger, boundary/non-trigger
  - Claude Code: slash invocation, correct auto trigger, boundary/non-trigger

## Skill Experiment Plan

- workflow: `workflow.md`
- codex adapter path: `.agents/skills/sample-kickoff/`
- claude-code adapter path: `.claude/skills/sample-kickoff/`
- eval suite:
  - explicit invocation
  - correct trigger
  - boundary or non-trigger

## Escalation Rule

아래 중 하나가 생기면 새 `case` 또는 별도 `atom`으로 분리한다.

- sample 시작 이후 실제 앱 구현까지 한 번에 책임지려 한다.
- runtime별 adapter 차이가 metadata 수준을 넘어 workflow 본문까지 갈라진다.
- research 입력 형태가 서로 달라 하나의 kickoff workflow로 묶기 어렵다.
