# atoms

`atom`은 개별 메커니즘을 빠르게 검증하는 샘플이다.

## 언제 atom을 고르나

- 아직 개념 자체가 맞는지 모르겠다.
- 여러 주제가 섞이면 원인 분리가 어려워진다.
- skill 초안을 빠르게 검증하고 싶다.
- `case`로 올리기 전에 메커니즘을 분리해 보고 싶다.

## 하드 제한

- 질문 1개
- 메커니즘 1개
- primary research 1개
- supporting research 최대 2개
- 외부 연동 기본 0개
- e2e 기본 0개
- 화면은 있어도 1-2개 수준

## 권장 구조

```text
sample/atoms/<atom-name>/
  README.md
  probe/
  findings.md
  workflow.md                  # skill 축을 다룰 때
  evals/
    project.md                # 구현 축을 다룰 때
    codex.md                  # Codex skill을 다룰 때
    claude-code.md            # Claude Code skill을 다룰 때
  .agents/
    skills/
      <skill-name>/
        SKILL.md
        agents/
          openai.yaml
  .claude/
    skills/
      <skill-name>/
        SKILL.md
```

`atom`은 첫 버전에서 모든 파일을 다 만들 필요는 없다. 다루는 축에 맞는 최소 파일만 둔다.

## README 필수 필드

- `Question`
- `Mechanism`
- `Sources`
- `Hypotheses`
- `Scope`
- `Non-goals`
- `Verification Plan`
- `Escalation Rule`

## findings 필수 섹션

- `Summary`
- `Hypothesis Verdicts`
- `Mechanism Findings`
- `Skill Notes` 선택
- `Research Feedback`
- `Decision`
- `Next Action`

## skill 체크리스트

- `workflow.md`를 먼저 만든다.
- runtime별 `evals/*.md`에 최소 3개 시나리오와 baseline을 남긴다.
- Codex는 `description`, `trigger`, `allow_implicit_invocation` 여부를 확인한다.
- Claude Code는 `description`, frontmatter, `/skill-name` 호출, 자동 트리거 경계를 확인한다.
- `SKILL.md`는 짧게 유지하고 세부 내용은 `references/` 또는 `scripts/`로 늦게 분리한다.

## case로 올릴 때

아래 중 하나가 생기면 `case`를 만든다.

- 사용자 플로우 검증이 필요해졌다.
- 메커니즘 2개 이상이 서로 영향을 준다.
- skill 평가를 실제 앱 흐름에서 봐야 한다.
- 화면/상태/테스트 경계가 atom 범위를 넘는다.
