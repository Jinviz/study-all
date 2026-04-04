# <case-name>

## Question

이 case가 답하려는 질문 1개를 적는다.

## Problem

어떤 사용자 문제를 흉내 내는지 적는다.

## Sources

- primary:
- supporting:
- verification:

## Hypotheses

- H1:
- H2:
- H3:

## Scope

- 포함하는 기능

## Non-goals

- 일부러 제외하는 기능

## User Flows

- primary:
- secondary:

## Tech Focus

이번 case의 기술적 초점 1개를 적는다.

## Verification Plan

- static:
- unit:
- integration:
- e2e:

## Skill Targets

- codex:
- claude-code:

## Skill Adapter Paths

- codex: `.agents/skills/<skill-name>/`
- claude-code: `.claude/skills/<skill-name>/`
- eval suite:
  - explicit invocation
  - correct trigger
  - boundary or non-trigger

## Exit Criteria

- 핵심 플로우가 동작한다.
- 최소 검증이 실행된다.
- 가설 판정이 `findings.md`에 기록된다.
- skill 평가 결과가 남는다.

## Promotion Rule

무엇이 되면 공용 skill 승격 또는 research 보완으로 연결할지 적는다.
