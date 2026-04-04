```md
sources:
  - https://openai.com/index/unlocking-the-codex-harness/
  - https://openai.com/index/harness-engineering/
  - https://cdn.openai.com/pdf/6a2631dc-783e-479b-b1a4-af0cfbd38630/how-openai-uses-codex.pdf
  - https://openai.com/index/introducing-codex/
  - https://developers.openai.com/codex/guides/agents-md/
  - https://developers.openai.com/codex/learn/best-practices/
  - https://developers.openai.com/codex/concepts/customization/
  - https://developers.openai.com/codex/agent-approvals-security/
  - https://developers.openai.com/codex/cloud/environments/
  - https://developers.openai.com/codex/cloud/internet-access/
  - https://developers.openai.com/codex/config-reference/#configtoml
  - https://developers.openai.com/codex/skills/
  - https://developers.openai.com/codex/app/automations/#managing-tasks
date: 2026-04-04
note: 아래 정리는 OpenAI 공식 문서와 engineering 글을 바탕으로 Codex harness를 운영 관점에서 재구성한 것이다.
```

# Codex Harness 핵심 포인트

## 1. Harness는 "모델 + 프롬프트"보다 넓은 운영 계층이다

- Codex harness의 중심은 core agent loop이지만, 실제 제품 수준에서는 그 위에 thread lifecycle/persistence, config/auth, tool execution, skills/MCP 연동까지 포함됩니다.
  - 링크: https://openai.com/index/unlocking-the-codex-harness/

- 따라서 harness를 이해할 때는 "모델이 얼마나 똑똑한가"보다 "어떤 상태를 유지하고, 어떤 도구를 어떤 정책 아래 실행하며, 결과를 어떤 이벤트로 노출하는가"를 봐야 합니다.
  - 링크: https://openai.com/index/unlocking-the-codex-harness/

- Codex가 web, CLI, IDE, desktop app 같은 서로 다른 surface에서 비슷한 경험을 유지할 수 있는 이유도 같은 harness를 공유하기 때문입니다.
  - 링크: https://openai.com/index/unlocking-the-codex-harness/
  - 링크: https://openai.com/index/introducing-codex/

## 2. App Server는 Codex harness를 외부로 노출하는 안정 계층이다

- OpenAI는 App Server를 통해 Codex harness를 bidirectional JSON-RPC event stream으로 노출합니다. 핵심 primitive는 `thread`, `turn`, `item`입니다.
  - 링크: https://openai.com/index/unlocking-the-codex-harness/

- `item`은 사용자 메시지, 에이전트 메시지, tool execution, approval request, diff 같은 원자 단위이고, `turn`은 한 번의 사용자 입력에 대한 작업 단위, `thread`는 지속되는 세션 컨테이너입니다.
  - 링크: https://openai.com/index/unlocking-the-codex-harness/

- 이 구조의 실전 의미는 "한 요청 = 한 응답"이 아니라, 하나의 요청이 승인 요청, tool 실행, 스트리밍 메시지, diff 생성으로 이어지는 다단계 이벤트라는 점입니다. 즉, Codex용 harness는 request/response API보다 session protocol에 가깝습니다.
  - 링크: https://openai.com/index/unlocking-the-codex-harness/

## 3. 좋은 harness는 repo를 에이전트가 읽기 쉬운 구조로 바꾼다

- OpenAI의 harness engineering 글은 인간이 직접 코드를 쓰지 않는 환경에서 병목이 모델이 아니라 "환경이 충분히 명시되지 않은 것"이었다고 설명합니다. 부족한 능력이 보이면 프롬프트를 늘리기보다 도구, 문서, 구조를 보강해야 한다는 뜻입니다.
  - 링크: https://openai.com/index/harness-engineering/

- 핵심 목표는 agent legibility입니다. 에이전트가 작업 중 in-context로 볼 수 없는 정보는 사실상 없는 정보처럼 취급됩니다.
  - 링크: https://openai.com/index/harness-engineering/

- 그래서 Slack, 사람 머릿속, 흩어진 문서에 있는 지식을 repo 안의 markdown, schema, executable plan, generated docs 같은 버전 관리되는 artifact로 밀어 넣는 것이 harness 설계의 핵심이 됩니다.
  - 링크: https://openai.com/index/harness-engineering/

## 4. `AGENTS.md`는 백과사전이 아니라 짧은 지도여야 한다

- Codex는 작업 시작 전에 `AGENTS.md`를 읽고, 전역 `~/.codex` 지침과 프로젝트 지침을 합쳐 instruction chain을 구성합니다. 더 현재 디렉터리에 가까운 파일이 우선합니다.
  - 링크: https://developers.openai.com/codex/guides/agents-md/

- 공식 문서는 좋은 `AGENTS.md`가 repo layout, 실행 명령, 빌드/테스트/린트, 엔지니어링 관례, 금지 규칙, done 조건을 담아야 한다고 설명합니다.
  - 링크: https://developers.openai.com/codex/learn/best-practices/#make-guidance-reusable-with-agentsmd

- 하지만 OpenAI의 실전 사례는 큰 repo에서 거대한 규칙집 하나로 버티는 방식이 실패한다고 말합니다. 짧은 `AGENTS.md`는 table of contents 역할만 하고, deeper source of truth는 `docs/` 같은 구조화된 knowledge base로 보내는 편이 낫습니다.
  - 링크: https://openai.com/index/harness-engineering/
  - 링크: https://developers.openai.com/codex/concepts/customization/#agents-guidance

- 요약하면 `AGENTS.md`는 "모든 것을 설명하는 파일"이 아니라 "무엇을 먼저 읽고 무엇을 어떻게 검증할지 알려주는 entrypoint"여야 합니다.
  - 링크: https://developers.openai.com/codex/guides/agents-md/
  - 링크: https://openai.com/index/harness-engineering/

## 5. Harness의 제어면은 config, sandbox, approval, network를 분리한다

- Codex의 보안 제어는 sandbox mode와 approval policy 두 축으로 나뉩니다. sandbox는 기술적으로 무엇이 가능한지를, approval은 언제 사용자 승인이 필요한지를 제어합니다.
  - 링크: https://developers.openai.com/codex/agent-approvals-security/#sandbox-and-approvals

- 로컬 Codex app/CLI/IDE는 기본적으로 network access가 꺼져 있고, write 권한도 active workspace로 제한됩니다. cloud는 setup phase와 agent phase를 분리하고, agent phase 인터넷은 기본 off입니다.
  - 링크: https://developers.openai.com/codex/agent-approvals-security/
  - 링크: https://developers.openai.com/codex/cloud/environments/#how-codex-cloud-tasks-run

- internet access가 꼭 필요할 때도 전면 개방보다 domain allowlist와 allowed HTTP methods로 좁히는 것이 권장됩니다. 위험 모델은 prompt injection, code/secret exfiltration, 악성 패키지, 라이선스 문제입니다.
  - 링크: https://developers.openai.com/codex/cloud/internet-access/

- web search도 일반 network access와 별개입니다. cached search를 유지하면서 shell/network는 닫아 두는 식의 보수적 운영이 가능합니다.
  - 링크: https://developers.openai.com/codex/agent-approvals-security/
  - 링크: https://developers.openai.com/codex/config-reference/#configtoml

## 6. Harness 품질은 환경 설정과 검증 루프에서 크게 갈린다

- OpenAI 내부 사례는 startup script, environment variables, internet access 설정을 다듬는 것이 error rate를 크게 줄인다고 설명합니다. 많은 품질 문제는 모델 문제보다 environment setup 문제입니다.
  - 링크: https://cdn.openai.com/pdf/6a2631dc-783e-479b-b1a4-af0cfbd38630/how-openai-uses-codex.pdf
  - 링크: https://developers.openai.com/codex/learn/best-practices/#configure-codex-for-consistency

- 큰 변경은 Ask mode로 계획을 먼저 만들고, 그 결과를 Code mode 입력으로 넘기는 2-step flow가 안정적입니다. Codex는 한 시간 안팎, 혹은 수백 줄 수준의 well-scoped task에서 가장 안정적으로 동작한다고 설명됩니다.
  - 링크: https://cdn.openai.com/pdf/6a2631dc-783e-479b-b1a4-af0cfbd38630/how-openai-uses-codex.pdf

- 프롬프트도 자연어 잡담보다 GitHub issue처럼 구조화하는 편이 좋습니다. 파일 경로, 컴포넌트명, 유사 구현 위치, 관련 문서 조각을 포함하면 결과가 좋아집니다.
  - 링크: https://cdn.openai.com/pdf/6a2631dc-783e-479b-b1a4-af0cfbd38630/how-openai-uses-codex.pdf

- 검증은 하네스의 일부입니다. Codex는 코드 생성만이 아니라 tests, lint, formatting, type checks, diff review까지 수행하도록 지시되어야 하며, 사용자는 최종 diff와 결과를 검토해야 합니다.
  - 링크: https://developers.openai.com/codex/learn/best-practices/#improve-reliability-with-testing-and-review
  - 링크: https://openai.com/index/introducing-codex/

## 7. Skills, MCP, subagents, automations는 하네스의 확장 레이어다

- 공식 customization 문서는 Codex customization을 `AGENTS.md`, skills, MCP, subagents의 보완적 조합으로 설명합니다. 경쟁 관계가 아니라 계층 분담입니다.
  - 링크: https://developers.openai.com/codex/concepts/customization/

- 권장 순서는 대체로 `AGENTS.md`로 repo 규칙 고정 -> 반복 작업을 skill로 캡슐화 -> 외부 시스템이 필요하면 MCP 연결 -> noisy/specialized work를 subagent에 위임하는 흐름입니다.
  - 링크: https://developers.openai.com/codex/concepts/customization/#next-step

- skill은 progressive disclosure로 동작합니다. metadata로 discovery하고, 실제 `SKILL.md`와 references/scripts는 선택된 뒤에만 읽습니다. 그래서 반복 워크플로를 prompt에 매번 붙여넣는 대신 skill로 승격하는 것이 harness 품질을 높입니다.
  - 링크: https://developers.openai.com/codex/skills/
  - 링크: https://developers.openai.com/codex/learn/best-practices/#turn-repeatable-work-into-skills

- automations는 background worktree와 기본 sandbox 설정을 상속받아 recurring task를 실행합니다. 즉, 안정화된 반복 작업을 백그라운드 품질 루프로 돌리는 것도 harness의 일부입니다.
  - 링크: https://developers.openai.com/codex/app/automations/#managing-tasks
  - 링크: https://openai.com/index/harness-engineering/

## 8. Agent-first repo의 핵심은 제약을 문서가 아니라 기계적으로도 강제하는 것이다

- OpenAI의 실전 사례는 architecture 문서만으로는 부족하다고 강조합니다. lint, structural test, custom error message, recurring cleanup task처럼 기계적 enforcement가 함께 있어야 합니다.
  - 링크: https://openai.com/index/harness-engineering/

- 특히 agent throughput이 높아질수록 "사람이 매번 잡아내는 리뷰"보다 "한 번 codify하면 전체에 퍼지는 invariants"가 더 중요해집니다.
  - 링크: https://openai.com/index/harness-engineering/

- 따라서 harness engineering은 모델 성능을 짜내는 작업이 아니라, 제약과 피드백 루프를 repo 자체에 심어 두는 작업에 가깝습니다.
  - 링크: https://openai.com/index/harness-engineering/

## 9. 실전용 최소 체크리스트

- `AGENTS.md`가 짧고 실제 명령 중심인지 확인합니다.
  - 링크: https://developers.openai.com/codex/learn/best-practices/#make-guidance-reusable-with-agentsmd

- repo 내부에 source of truth가 될 `docs/`나 동등한 knowledge base가 있는지 확인합니다.
  - 링크: https://openai.com/index/harness-engineering/

- `.codex/config.toml` 또는 전역 config에 sandbox/approval/network 기본값이 명시돼 있는지 확인합니다.
  - 링크: https://developers.openai.com/codex/config-reference/#configtoml

- startup script, env vars, 테스트 명령이 문서화돼 있는지 확인합니다.
  - 링크: https://cdn.openai.com/pdf/6a2631dc-783e-479b-b1a4-af0cfbd38630/how-openai-uses-codex.pdf

- 반복 작업이 있다면 prompt로 남기지 말고 skill이나 automation으로 승격합니다.
  - 링크: https://developers.openai.com/codex/skills/
  - 링크: https://developers.openai.com/codex/app/automations/#managing-tasks

- diff review와 targeted verification이 "선택"이 아니라 done 조건으로 잡혀 있는지 확인합니다.
  - 링크: https://developers.openai.com/codex/learn/best-practices/#improve-reliability-with-testing-and-review
  - 링크: https://openai.com/index/introducing-codex/

## 짧은 결론

- Codex harness의 본질은 더 좋은 프롬프트가 아니라 더 읽기 쉬운 repo, 더 좁은 권한, 더 명확한 프로토콜, 더 반복 가능한 검증 루프입니다.
- 좋은 harness는 에이전트의 자유를 키우는 대신, 자유가 작동할 수 있는 구조와 제약을 먼저 깔아 둡니다.
