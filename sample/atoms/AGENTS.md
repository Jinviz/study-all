# AGENTS.md

## 적용 범위

- 이 파일은 `sample/atoms/` 아래 작업에 적용한다.

## Atom 규칙

- `atom`은 질문 1개, 메커니즘 1개, primary research 1개를 원칙으로 한다.
- supporting research는 최대 2개까지만 둔다.
- 외부 연동은 기본 0개다.
- e2e는 기본적으로 두지 않는다.
- 사용자 플로우 검증이 필요해지면 새 `case`로 올린다.

## Skill 실험

- 실행 가능한 Codex draft skill은 `.agents/skills/<skill-name>/`에 둔다.
- 실행 가능한 Claude Code draft skill은 `.claude/skills/<skill-name>/`에 둔다.
- `workflow.md`와 runtime별 `evals/*.md`를 먼저 만들고 adapter를 쓴다.
- runtime별 최소 3개 시나리오와 baseline이 없으면 승격 판단을 하지 않는다.

## 완료 조건

- `findings.md`에 질문 verdict가 남아 있다.
- 결과가 `promote-to-case`, `iterate`, `park` 중 하나로 정리되어 있다.
