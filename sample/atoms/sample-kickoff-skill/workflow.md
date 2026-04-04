# Workflow

## Goal

선택한 `research/...` 문서를 바탕으로 새 `sample atom/case`의 계약서와 초기 실험 파일 세트를 일관되게 여는 workflow를 만든다.

## Trigger

- 사용자가 새 `sample`을 시작하고 싶다고 말할 때
- 특정 research 주제로 `atom` 또는 `case` 계약서를 열고 싶을 때
- `sample` 스캐폴드, kickoff, 계약서 초안이 필요할 때

## Inputs

- `sample` 종류: `atom` 또는 `case`
- sample 이름
- source research 경로
- 핵심 질문 1개
- scope / non-goals / verification 수준

## Outputs

- `<sample>/README.md`
- `<sample>/workflow.md`
- `<sample>/evals/*.md`
- `<sample>/findings.md`
- 필요 시 local skill adapter 초안

## Constraints

- 한 번에 하나의 질문만 다룬다.
- `sample` 규칙과 하드 제한을 먼저 따른다.
- instructions-first로 시작한다.
- `scripts/`와 `references/`는 필요가 입증될 때만 추가한다.
- 새 의존성은 추가하지 않는다.

## Steps

1. 입력 research를 읽고 핵심 질문, primary/supporting/verification source를 정한다.
2. `atom` 또는 `case`를 판단하고 `README.md` 계약서를 쓴다.
3. 같은 질문을 기준으로 `workflow.md`에 공통 작업 흐름을 정리한다.
4. runtime별 `evals/*.md`에 baseline과 최소 3개 시나리오를 먼저 적는다.
5. 그 다음 Codex/Claude Code adapter 초안을 만든다.
6. explicit invocation, correct trigger, boundary/non-trigger 관점으로 수정 포인트를 남긴다.

## Success Criteria

- 새 sample의 질문, sources, hypotheses, verification plan이 빠짐없이 적혔다.
- runtime별 eval이 baseline 포함 3개 시나리오를 가진다.
- local skill draft가 실제 발견 경로에 놓였다.
- findings에서 `promote`, `iterate`, `park` 판단으로 이어질 수 있다.

## Verification Loop

- `README.md` 작성 후: 질문이 1개인지, source 역할이 분리됐는지 확인한다.
- `evals/*.md` 작성 후: explicit, correct trigger, boundary가 모두 있는지 확인한다.
- adapter 작성 후: description/frontmatter/metadata가 workflow와 충돌하지 않는지 확인한다.
- 실패 시: adapter를 더 키우지 말고 `workflow.md` 또는 eval 설계로 되돌아간다.

## Failure Modes

- 질문이 두 개 이상 섞여 scope가 흔들린다.
- description이 넓어 과호출되거나 좁아 미호출된다.
- workflow보다 adapter 차이가 커져 runtime별로 별도 문서를 유지하게 된다.
- script를 너무 빨리 도입해 trigger 품질 문제를 가린다.

## Notes

- Codex adapter는 `description`, trigger phrase, `agents/openai.yaml` 정책을 본다.
- Claude Code adapter는 `description`, frontmatter, `/skill-name`과 auto trigger 경계를 본다.
