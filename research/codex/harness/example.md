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
  - https://developers.openai.com/codex/config-reference/#configtoml
  - https://developers.openai.com/codex/skills/
  - https://developers.openai.com/codex/app/automations/#managing-tasks
date: 2026-04-04
note: 아래 예시는 공식 문서와 OpenAI engineering 글에서 보이는 패턴을 Codex harness 관점으로 재구성한 것이다. 실제 repo에 맞게 축약하거나 변경하는 것이 전제다.
```

# Codex Harness 예제 모음

## 1. 최소 Codex harness 레이아웃

```
link: https://openai.com/index/harness-engineering/
link: https://developers.openai.com/codex/concepts/customization/
link: https://developers.openai.com/codex/guides/agents-md/
```

작은 repo라도 아래 네 축이 있으면 Codex용 harness를 시작하기 쉽습니다.

```text
repo/
├─ AGENTS.md
├─ .codex/
│  └─ config.toml
├─ .agents/
│  └─ skills/
│     └─ release-check/
│        └─ SKILL.md
├─ docs/
│  ├─ index.md
│  ├─ testing.md
│  └─ architecture.md
└─ src/
```

역할:
- `AGENTS.md`: entrypoint. 무엇을 먼저 읽고 어떤 명령으로 검증할지 지시
- `.codex/config.toml`: sandbox, approval, profile 같은 durable control plane
- `.agents/skills/`: 반복되는 workflow를 prompt 밖으로 분리
- `docs/`: source of truth. 큰 repo일수록 `AGENTS.md`보다 여기가 더 중요

## 2. 보수적인 로컬 기본 설정

```
link: https://developers.openai.com/codex/agent-approvals-security/
link: https://developers.openai.com/codex/config-reference/#configtoml
link: https://developers.openai.com/codex/learn/best-practices/#configure-codex-for-consistency
```

공식 문서 흐름을 따르면 기본값은 "작업 디렉터리 안에서는 자동화, 네트워크는 닫기, 웹 검색은 캐시" 쪽이 안전합니다.

```toml
web_search = "cached"

approval_policy = "on-request"
sandbox_mode = "workspace-write"

[sandbox_workspace_write]
network_access = false

[profiles.readonly_review]
approval_policy = "never"
sandbox_mode = "read-only"
```

해석:
- 평소 작업은 `workspace-write + on-request`
- 외부 네트워크가 필요한 명령은 별도 승인을 받음
- 빠른 리뷰/탐색은 `readonly_review` 같은 profile로 분리 가능

## 3. "목차형" `AGENTS.md`

```
link: https://developers.openai.com/codex/guides/agents-md/
link: https://developers.openai.com/codex/learn/best-practices/#make-guidance-reusable-with-agentsmd
link: https://openai.com/index/harness-engineering/
```

큰 repo에서는 `AGENTS.md`를 거대한 규칙집으로 만들기보다, 다음처럼 짧은 map으로 두는 편이 낫습니다.

```md
# AGENTS.md

## Start here

- Read `docs/index.md` for the repo map
- Read `docs/architecture.md` before changing module boundaries
- Read `docs/testing.md` before running verification

## Workflow

- For changes spanning multiple files, start in Ask mode and write a short plan
- Prefer the nearest existing pattern over introducing a new abstraction
- Ask before adding new production dependencies

## Verification

- Run `pnpm lint`
- Run `pnpm test`
- If behavior changes, update the nearest source-of-truth doc in `docs/`
```

이 패턴의 포인트:
- `AGENTS.md`는 항상 읽히는 entrypoint
- 자세한 지식은 `docs/`로 분산
- Codex가 "어디를 먼저 읽을지"를 빠르게 알 수 있음

## 4. Codex가 잘 받는 issue-shaped prompt

```
link: https://cdn.openai.com/pdf/6a2631dc-783e-479b-b1a4-af0cfbd38630/how-openai-uses-codex.pdf
link: https://developers.openai.com/codex/learn/best-practices/
```

OpenAI 내부 실전 팁을 따르면, 모호한 대화형 요청보다 GitHub issue처럼 구조화한 입력이 안정적입니다.

```md
Title: Refactor billing retry flow to remove duplicate backoff logic

Context
- Current retry logic is duplicated in `src/billing/retry.ts` and `src/billing/worker.ts`
- Follow the same pattern used in `src/notifications/retry.ts`

Constraints
- Do not add new dependencies
- Preserve existing public function signatures
- Keep logging fields backward compatible

Acceptance criteria
- Shared retry helper is introduced
- Billing paths use the shared helper
- Existing behavior is preserved
- Relevant tests are updated or added

Verification
- Run `pnpm test -- billing`
- Summarize the final diff and any residual risk
```

핵심:
- 파일 경로
- 따라야 할 기존 패턴
- 제약
- acceptance criteria
- verification 명령

## 5. App Server 대화 primitive 재구성

```
link: https://openai.com/index/unlocking-the-codex-harness/
```

Codex App Server의 thread/turn/item 구조를 가장 단순하게 그리면 아래와 같습니다.

```text
client -> initialize
server -> result

client -> thread/start
server -> thread/started

client -> turn/start("run tests and summarize failures")
server -> turn/started

server -> item/started(userMessage)
server -> item/completed(userMessage)

server -> item/started(commandExecution)
server -> item/commandExecution/requestApproval("pnpm test")
client -> allow
server -> item/completed(commandExecution)

server -> item/started(agentMessage)
server -> agentMessage/delta("Ran 3 test suites...")
server -> agentMessage/delta("1 failure remains...")
server -> item/completed(agentMessage)

server -> turn/completed
```

이 모델이 useful한 이유:
- UI는 item lifecycle만 이해해도 progress를 렌더링할 수 있음
- approval은 turn을 잠시 멈추는 server-initiated request로 다뤄짐
- diff, tool execution, assistant text를 모두 같은 item 추상화로 다룰 수 있음

## 6. 반복 작업을 skill + automation으로 올리는 패턴

```
link: https://developers.openai.com/codex/skills/
link: https://developers.openai.com/codex/app/automations/#managing-tasks
link: https://openai.com/index/harness-engineering/
```

반복되는 유지보수 작업은 대화로 매번 지시하지 말고 skill과 automation으로 고정하는 쪽이 하네스 품질에 유리합니다.

예시 skill 디렉터리:

```text
.agents/skills/doc-gardener/
├─ SKILL.md
└─ agents/
   └─ openai.yaml
```

예시 `SKILL.md`:

```md
---
name: doc-gardener
description: Review repo docs for stale guidance, fix broken cross-links, and update quality notes. Use when the user asks for docs maintenance or when a recurring docs cleanup task runs.
---

1. Start from `AGENTS.md` and `docs/index.md`.
2. Find stale or duplicated guidance.
3. Update the nearest source-of-truth file.
4. Do not broaden scope into unrelated refactors.
5. Report what changed and how it was verified.
```

예시 recurring prompt:

```text
$doc-gardener
Review AGENTS.md and docs/ for stale or duplicated guidance.
Prefer a background worktree.
Open a focused PR only when a concrete doc fix is needed.
```

## 7. OpenAI식 docs tree 재구성 예시

```
link: https://openai.com/index/harness-engineering/
```

OpenAI engineering 글의 패턴을 단순화하면, repo 지식 저장소는 대략 이런 모양입니다.

```text
docs/
├─ index.md
├─ architecture/
│  ├─ index.md
│  └─ domain-boundaries.md
├─ product/
│  ├─ index.md
│  └─ onboarding.md
├─ exec-plans/
│  ├─ active/
│  ├─ completed/
│  └─ tech-debt.md
├─ generated/
│  └─ db-schema.md
├─ testing.md
├─ reliability.md
└─ security.md
```

포인트:
- `AGENTS.md`는 위 트리를 가리키는 map
- active/completed plan을 repo 안에 둬서 세션이 끊겨도 복구 가능
- generated docs도 repo-local artifact로 유지해 agent legibility를 높임

## 짧은 결론

- Codex harness 예시는 결국 `짧은 AGENTS.md + 구조화된 docs + 보수적인 config + 반복 작업의 skill화`로 수렴합니다.
- App Server나 automations 같은 고급 기능도 결국 이 기본 구조 위에서 안정적으로 작동합니다.
