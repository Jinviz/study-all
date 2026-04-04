# cases

`case`는 단일 검증 질문을 가진 vertical slice 앱이다.

## 언제 case를 고르나

- 여러 research 주제가 실제 앱에서 어떻게 섞이는지 보고 싶다.
- 구현 축과 skill 축을 함께 평가해야 한다.
- 공용 skill 승격 판단을 내리고 싶다.
- 단일 메커니즘이 아니라 사용자 플로우까지 검증해야 한다.

## 하드 제한

- 검증 질문 1개
- 사용자 문제 1개
- 핵심 플로우 1개
- 보조 플로우 최대 1개
- 화면 3-5개
- 핵심 엔티티 2-3개
- primary research 1개
- supporting research 2-4개
- 기술적 초점 1개
- 외부 연동 기본 0개, 최대 1개
- e2e 최대 2개

## 권장 구조

```text
sample/cases/<case-name>/
  README.md
  app/
  workflow.md
  evals/
    project.md
    codex.md
    claude-code.md
  findings.md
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

## README 필수 필드

- `Question`
- `Problem`
- `Sources`
- `Hypotheses`
- `Scope`
- `Non-goals`
- `User Flows`
- `Tech Focus`
- `Verification Plan`
- `Skill Targets`
- `Exit Criteria`
- `Promotion Rule`

## findings 필수 섹션

- `Summary`
- `Hypothesis Verdicts`
- `Implementation Findings`
- `Skill Findings`
- `Research Feedback`
- `Decision`
- `Next Action`

## skill 체크리스트

- `workflow.md`를 공통 source of truth로 먼저 고정한다.
- runtime별 `evals/*.md`에 최소 3개 시나리오와 baseline을 남긴다.
- Codex는 명시 호출, 정상 암시 트리거, 비트리거 케이스를 모두 검증한다.
- Claude Code는 slash 호출, 정상 자동 트리거, 비트리거 케이스를 모두 검증한다.
- 공용 skill 승격 판단은 `case` 결과를 기준으로 한다.

## 분리 기준

아래 중 하나가 생기면 새 `case`나 `atom`으로 분리한다.

- 질문이 2개 이상으로 갈라진다.
- 메인 플로우가 3개 이상 필요하다.
- 화면이 6개 이상 필요하다.
- 엔티티가 4개 이상 필요하다.
- 외부 연동이 2개 이상 필요하다.
- 원인 분리가 안 되어 메커니즘 단위 검증이 먼저 필요하다.
