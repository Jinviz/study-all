# ref/ai

에이전트 구현, 하네스 설계, 검증 루프 구성 시 참고하는 AI 레퍼런스 허브입니다.

## Start Here

하네스, 에이전트 워크플로, eval/verification loop, repo-local 문서 구조를 다루는 작업이면 아래 순서로 탐색합니다.

1. 먼저 아래 인덱스에서 가장 가까운 글을 고릅니다.
2. 원문 URL을 먼저 엽니다.
3. 대응하는 로컬 요약 문서를 읽습니다.
4. 실제 구현 저장소의 `AGENTS.md`, `README.md`, 테스트/린트/스크립트와 대조합니다.

## Article Index

### OpenAI

- `harness-engineering.md`
  - 원문: `https://openai.com/ko-KR/index/harness-engineering/`
  - 초점: 에이전트 우선 코드베이스를 위한 문서 구조, 관측 가능성, 규칙 강제, 정리 루프
- `unrolling-the-codex-agent-loop.md`
  - 원문: `https://openai.com/ko-KR/index/unrolling-the-codex-agent-loop/`
  - 초점: 에이전트 루프, Responses API 입력 구조, 툴 호출, 컨텍스트/압축
- `unlocking-the-codex-harness.md`
  - 원문: `https://openai.com/ko-KR/index/unlocking-the-codex-harness/`
  - 초점: Codex App Server, JSON-RPC 기반 하네스 노출, 클라이언트 통합 전략
- `equip-responses-api-computer-environment.md`
  - 원문: `https://openai.com/index/equip-responses-api-computer-environment/`
  - 초점: shell tool, hosted container workspace, 네트워크/스토리지, native compaction, skills

### Anthropic

- `demystifying-evals-for-ai-agents.md`
  - 원문: `https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents`
  - 초점: 에이전트 eval 설계, grader/harness 설계, human review와 production monitoring 조합
- `building-c-compiler.md`
  - 원문: `https://www.anthropic.com/engineering/building-c-compiler`
  - 초점: 병렬 에이전트 팀, lock 기반 작업 분배, 테스트 하네스 품질, fresh container 운영
- `effective-harnesses-for-long-running-agents.md`
  - 원문: `https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents`
  - 초점: long-running agent용 initializer/coding agent 분리, feature list, progress notes, clean state
- `harness-design-long-running-apps.md`
  - 원문: `https://www.anthropic.com/engineering/harness-design-long-running-apps`
  - 초점: planner/generator/evaluator 3-agent 구조, 디자인 grader, sprint contract, 모델 발전에 따른 harness 단순화

### 구축 사례 & 실전 가이드

- `harness-case-joseph0926.md`
  - 대상: joseph0926 블로그 레포 (Next.js 16 + tRPC + Prisma 모노레포)
  - 초점: 초안→피드백→개선 과정, 병목과 해결, 레퍼런스 원칙 매핑, 최종 구조
- `visualization-in-harness.md`
  - 초점: 하네스에서의 시각화와 검증. 환경별(데스크톱/CLI/Python/웹/SSH) 도구 비교, 3계층 스택(시각화/설명/검증)
- `skills/harness/SKILL.md`
  - 초점: /harness 범용 워크플로우 스킬. 7-Gate 강제, 태스크 문서, 세션 상태 관리

## Quick Mapping

- 하네스 전체 철학을 먼저 잡고 싶다 -> `harness-engineering.md`
- Codex가 내부적으로 어떤 루프로 움직이는지 알고 싶다 -> `unrolling-the-codex-agent-loop.md`
- Codex 하네스를 다른 클라이언트/제품에 붙이고 싶다 -> `unlocking-the-codex-harness.md`
- Responses API 위에서 실행 환경까지 포함한 에이전트를 만들고 싶다 -> `equip-responses-api-computer-environment.md`
- eval 체계를 만들고 싶다 -> `demystifying-evals-for-ai-agents.md`
- 병렬 에이전트 팀이나 task lock 패턴이 궁금하다 -> `building-c-compiler.md`
- 긴 작업을 여러 세션에 걸쳐 안정적으로 이어가고 싶다 -> `effective-harnesses-for-long-running-agents.md`
- planner/generator/evaluator 구조로 긴 앱 개발과 QA loop를 설계하고 싶다 -> `harness-design-long-running-apps.md`
- 실제 프로젝트에 하네스를 적용한 사례를 보고 싶다 -> `harness-case-joseph0926.md`
- 에이전트 시각화와 환경별 도구 선택이 궁금하다 -> `visualization-in-harness.md`
- /harness 워크플로우 스킬을 쓰고 싶다 -> `skills/harness/SKILL.md`

## Files

- `AGENTS.md`: `ref/ai`를 탐색하는 에이전트용 로컬 지침
- `CLAUDE.md`: Claude Code가 먼저 읽기 쉬운 짧은 진입점
- `*.md`: 각 글별 원문 요약 + 로컬 적용 포인트
