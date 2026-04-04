# feedback-inbox

## Question

React 19의 action 기반 mutation 흐름과 deferred filtering을 사용하면, 작은 inbox 앱에서 단순한 state 구조와 높은 테스트 ROI를 함께 유지할 수 있는가?

## Problem

작은 팀이나 개인이 받은 피드백을 빠르게 기록하고, 나중에 검색해 다시 확인하며, 상태 변화가 사용자에게 즉시 보이는 inbox형 UI가 필요하다.

## Sources

- primary: `research/react/actions-and-forms/analytics.md`
- supporting:
  - `research/react/state-design/analytics.md`
  - `research/react/concurrent-features/analytics.md`
- verification:
  - `research/test/frontend-boundaries/analytics.md`
  - `research/test/portfolio/analytics.md`

## Hypotheses

- H1: 피드백 등록은 `<form action>` + `useFormStatus` + `useActionState` 조합으로 모델링하는 편이 수동 submit/pending state 관리보다 단순하다.
- H2: 검색 입력은 urgent하게 두고 목록 필터링만 `useDeferredValue`로 늦추면 별도 debounce state 없이도 충분한 반응성을 얻는다.
- H3: 이 앱은 static + unit + integration 중심 포트폴리오와 1-2개의 sparse e2e만으로 충분한 confidence를 만들 수 있다.

## Scope

- 피드백 목록 보기
- 새 피드백 등록
- 피드백 상세 보기 또는 선택 상태 보기
- 검색/필터
- pending / error / empty / success 상태 표시

## Non-goals

- 인증
- 실서버/실DB
- 권한/멀티유저
- 실시간 동기화
- 파일 업로드
- 복잡한 라우팅과 배포 설정

## User Flows

- primary: 새 피드백을 작성해 제출하고 목록에 반영된 결과를 확인한다.
- secondary: 기존 피드백을 검색/필터링하고 하나를 선택해 세부 내용을 다시 본다.

## Tech Focus

하나의 action 경계 안에서 mutation UI를 설계하고, 검색 결과 영역만 deferred update로 분리하는 구조를 검증한다.

## Verification Plan

- static: 타입 체크, lint, dead-simple structure review
- unit: reducer 또는 filter/selector/helper 로직
- integration: providers를 올린 상위 트리에서 작성/목록/상세/검색 협업 검증
- e2e:
  - 피드백 작성 후 목록 반영
  - 검색 후 상세 재진입

## Skill Targets

- codex: research를 읽고 이 case의 계약서, 구현 체크리스트, 테스트 배치를 일관되게 제안할 수 있는지 본다.
- claude-code: 같은 workflow를 바탕으로 slash/auto trigger 모두에서 범위를 벗어나지 않고 case를 진행할 수 있는지 본다.

## Skill Adapter Paths

- codex: `.agents/skills/feedback-inbox-builder/`
- claude-code: `.claude/skills/feedback-inbox-builder/`
- eval suite:
  - explicit invocation
  - correct trigger
  - boundary or non-trigger

## Exit Criteria

- 핵심 플로우가 앱에서 동작한다.
- verification plan의 최소 검증이 실행된다.
- 각 hypothesis가 `supported`, `partially supported`, `disproved` 중 하나로 판정된다.
- Codex/Claude Code skill 평가 결과가 `findings.md`에 기록된다.

## Promotion Rule

아래가 충족되면 공용 skill 또는 research 보완 후보로 승격한다.

- action/deferred 구조가 실제 구현과 테스트에서 일관되게 유지된다.
- skill 평가에서 trigger 경계와 산출물 품질이 안정적이다.
- `research`에 추가할 durable rule이 명확히 드러난다.
