# <atom-name>

## Question

검증하려는 질문 1개를 적는다.

## Mechanism

이번 atom에서 분리해 보는 메커니즘을 적는다.

## Sources

- primary:
- supporting:

## Hypotheses

- H1:
- H2:

## Scope

- 포함하는 범위

## Non-goals

- 이번 atom에서 일부러 제외하는 범위

## Verification Plan

- static:
- unit:
- integration:
- skill:

## Skill Experiment Plan

- workflow:
- codex adapter path: `.agents/skills/<skill-name>/`
- claude-code adapter path: `.claude/skills/<skill-name>/`
- eval suite:
  - explicit invocation
  - correct trigger
  - boundary or non-trigger

## Escalation Rule

어떤 조건이 되면 `case`로 올릴지 적는다.
