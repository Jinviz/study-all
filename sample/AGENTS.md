# AGENTS.md

## 적용 범위

- 이 파일은 `sample/` 아래 작업에 적용한다.
- `sample/`은 `research/`를 구현 검증과 skill 실험으로 되돌려 검증하는 공간이다.

## 시작 전

- 가장 가까운 입력 문서를 먼저 읽는다. 기본 우선순위는 관련 `research/.../analytics.md`, `research/.../example.md`다.
- 새 샘플을 만들기 전 먼저 `atom`인지 `case`인지 결정한다.
- 샘플은 `projects/`와 `skills/` 같은 축으로 top-level 분리하지 않는다. 분류 기준은 `atoms/`, `cases/`다.
- 각 샘플은 핵심 검증 질문을 하나만 가진다. 질문이 둘로 갈라지면 샘플을 분리한다.
- 새 의존성 추가나 파괴적 변경 전에는 확인을 구한다.

## 공통 규칙

- 각 샘플은 `README.md`와 `findings.md`를 반드시 가진다.
- `README.md`는 실험 전 계약서다. 질문, source research, 범위, 검증 계획, 종료 조건을 적는다.
- `findings.md`는 실험 후 판정 문서다. 구현 결과, skill 결과, research 환류를 적는다.
- `workflow.md`는 tool별 skill보다 먼저 정의하는 공통 작업 흐름 문서다.
- Codex/Claude Code skill은 workflow의 adapter로 다룬다. 공통 본문을 먼저 만들고 tool별 형식으로 내려간다.
- 실행 가능한 Codex skill 초안은 샘플 내부의 `.agents/skills/<skill-name>/`에 둔다.
- 실행 가능한 Claude Code skill 초안은 샘플 내부의 `.claude/skills/<skill-name>/`에 둔다.
- Codex용 추가 metadata는 `.agents/skills/<skill-name>/agents/openai.yaml`에 둔다.
- research 문서를 길게 복사하지 않는다. 구현과 실험에서 확인된 차이만 남긴다.
- 검증 중 나온 durable rule만 가장 가까운 source of truth로 승격한다.

## Skill 실험 규칙

- skill adapter를 쓰기 전에 먼저 `evals/`에 평가 시나리오와 baseline을 적는다.
- skill 평가는 runtime별 최소 3개 시나리오를 만든다.
- 최소 세트는 `명시 호출`, `정상 트리거`, `비트리거나 경계 조건`을 포함한다.
- Codex skill은 `description`만 보고도 올바르게 선택되는지 확인한다.
- Claude Code skill은 `description`과 frontmatter가 자동/수동 호출 경계를 제대로 만드는지 확인한다.
- instructions-first로 시작하고, `scripts/`와 `references/`는 필요가 입증될 때만 추가한다.
- 공유가 필요해지기 전에는 local skill로만 운용하고, 안정화된 뒤 plugin 또는 루트 공용 skill로 승격한다.

## Atoms

- `atom`은 개별 메커니즘 검증용 샘플이다.
- 하나의 메커니즘, 하나의 질문, 하나의 primary research를 원칙으로 한다.
- supporting research는 최대 2개까지만 둔다.
- 외부 연동은 두지 않는 것을 기본으로 한다.
- e2e는 기본적으로 두지 않는다.
- 구현 축과 skill 축을 모두 둘 수 있지만, 첫 버전에서는 한 축만 먼저 검증해도 된다.
- 여러 주제의 상호작용이나 사용자 플로우 검증이 필요해지면 `case`로 올린다.

## Cases

- `case`는 단일 검증 질문을 가진 vertical slice 앱이다.
- 사용자 문제는 1개, 핵심 사용자 플로우는 1개, 보조 플로우는 최대 1개만 둔다.
- 화면은 3-5개, 핵심 엔티티는 2-3개를 넘기지 않는다.
- primary research는 1개, supporting research는 2-4개까지만 둔다.
- 기술적 초점은 1개만 둔다.
- 외부 연동은 기본적으로 0개, 꼭 필요해도 1개까지만 둔다.
- e2e는 최대 2개만 둔다.
- `case`는 완료 시점까지 구현 축과 skill 축을 모두 다루는 것을 원칙으로 한다.

## 분리 기준

- 핵심 질문이 2개 이상이면 새 샘플로 분리한다.
- 메인 플로우가 3개 이상 필요하면 `case`를 나눈다.
- 구현 범위가 커져 원인 분리가 어려워지면 먼저 `atom`을 새로 만든다.
- "이 기능이 없어도 검증 질문에 답할 수 있는가"에 `예`면 범위에서 뺀다.

## 완료 조건

- 질문에 대한 답이 `findings.md`에 판정으로 남아 있다.
- 최소 검증이 실행되었다.
- research와 실제 결과의 차이가 기록되었다.
- 결과가 `promote`, `iterate`, `park` 중 하나로 정리되었다.

## 참고 문서

- 개요: `sample/README.md`
- atom 형식: `sample/atoms/README.md`
- case 형식: `sample/cases/README.md`
- 템플릿: `sample/templates/`
