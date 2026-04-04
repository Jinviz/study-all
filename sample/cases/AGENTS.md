# AGENTS.md

## 적용 범위

- 이 파일은 `sample/cases/` 아래 작업에 적용한다.

## Case 규칙

- `case`는 단일 검증 질문을 가진 vertical slice 앱이다.
- 사용자 문제는 1개, 핵심 플로우는 1개, 보조 플로우는 최대 1개만 둔다.
- 화면은 3-5개, 핵심 엔티티는 2-3개를 넘기지 않는다.
- primary research는 1개, supporting research는 2-4개까지만 둔다.
- 기술적 초점은 1개만 둔다.
- 외부 연동은 기본 0개, 최대 1개까지만 둔다.
- e2e는 최대 2개만 둔다.

## Skill 실험

- 실행 가능한 Codex draft skill은 `.agents/skills/<skill-name>/`에 둔다.
- 실행 가능한 Claude Code draft skill은 `.claude/skills/<skill-name>/`에 둔다.
- `workflow.md`를 공통 source of truth로 먼저 고정한다.
- runtime별 `evals/*.md`에 최소 3개 시나리오와 baseline을 남긴다.
- 공용 skill 승격 판단은 `case` 결과를 기준으로 한다.

## 분리 기준

- 질문이 2개 이상으로 갈라지면 새 `case`로 분리한다.
- 메인 플로우가 3개 이상 필요하면 `case`를 나눈다.
- 원인 분리가 안 되면 새 `atom`을 먼저 만든다.

## 완료 조건

- 구현 축과 skill 축의 결과가 모두 `findings.md`에 남아 있다.
- 결과가 `promote`, `iterate`, `park` 중 하나로 정리되어 있다.
