```md
sources:
  - https://developers.openai.com/codex/skills/
  - https://developers.openai.com/codex/concepts/customization/#skills
  - https://developers.openai.com/codex/learn/best-practices/#turn-repeatable-work-into-skills
  - https://developers.openai.com/codex/app/commands/#use-a-slash-command
  - https://developers.openai.com/codex/app/automations/#managing-tasks
  - https://developers.openai.com/codex/app-server/#skills
  - https://developers.openai.com/codex/config-reference/#configtoml
date: 2026-04-03
note: 아래 예시는 OpenAI 공식 문서의 예시를 직접 옮기거나, 그 예시를 바탕으로 최소한만 재구성한 것입니다. 실제 repo에서는 trigger phrase, 경로, 검증 단계, 외부 의존성을 반드시 맞춰야 합니다.
```

# Skills 예제 모음

## 1. 최소 `SKILL.md`

```
link: https://developers.openai.com/codex/skills/
```

가장 작은 형태의 공식 예시입니다. 핵심은 `name`과 `description`이 필수라는 점입니다.

```md
---
name: skill-name
description: Explain exactly when this skill should and should not trigger.
---

Skill instructions for Codex to follow.
```

---

## 2. 반복 작업용 skill 예시 `commit`

```
link: https://developers.openai.com/codex/concepts/customization/#skills
```

OpenAI 공식 문서에 실린 대표 예시입니다. description에 "무엇을 하는지"와 "언제 쓰는지"가 같이 들어갑니다.

```md
---
name: commit
description: Stage and commit changes in semantic groups. Use when the user wants to commit, organize commits, or clean up a branch before pushing.
---

1. Do not run `git add .`. Stage files in logical groups by purpose.
2. Group into separate commits: feat -> test -> docs -> refactor -> chore.
3. Write concise commit messages that match the change scope.
4. Keep each commit focused and reviewable.
```

이 예시에서 볼 포인트:
- 한 skill이 한 작업만 맡습니다.
- 모호한 원칙보다 행동 단계가 직접 적혀 있습니다.
- 언제 트리거되어야 하는지가 description에 이미 들어 있습니다.

---

## 3. 디렉터리 구조

```
link: https://developers.openai.com/codex/skills/
```

Codex 공식 문서 기준 기본 구조입니다.

```text
my-skill/
├── SKILL.md
├── scripts/
├── references/
├── assets/
└── agents/
    └── openai.yaml
```

해석:
- `SKILL.md`는 필수입니다.
- `scripts/`는 deterministic behavior가 필요할 때만 추가합니다.
- `references/`는 필요한 지식 문서를 붙일 때 씁니다.
- `agents/openai.yaml`은 App 표시 정보와 의존성 선언에 씁니다.

---

## 4. 저장 위치 예시

```
link: https://developers.openai.com/codex/skills/
link: https://developers.openai.com/codex/concepts/customization/#skills
```

공식 문서를 기준으로 정리하면 다음처럼 운용합니다.

```text
repo-root/
└── .agents/
    └── skills/
        └── release-notes/
            └── SKILL.md
```

```text
$HOME/.agents/skills/
└── explain-code/
    └── SKILL.md
```

보통 이렇게 나뉩니다:
- repo scope: 특정 프로젝트에서만 통하는 release, review, migration workflow
- user scope: 어떤 repo에서도 반복하는 개인 workflow

---

## 5. `agents/openai.yaml` 메타데이터

```
link: https://developers.openai.com/codex/skills/#optional-metadata
```

공식 문서 예시입니다. UI 노출 정보, explicit-only 정책, MCP 의존성을 한 파일에 넣을 수 있습니다.

```yaml
interface:
  display_name: "Optional user-facing name"
  short_description: "Optional user-facing description"
  icon_small: "./assets/small-logo.svg"
  icon_large: "./assets/large-logo.png"
  brand_color: "#3B82F6"
  default_prompt: "Optional surrounding prompt to use the skill with"

policy:
  allow_implicit_invocation: false

dependencies:
  tools:
    - type: "mcp"
      value: "openaiDeveloperDocs"
      description: "OpenAI Docs MCP server"
      transport: "streamable_http"
      url: "https://developers.openai.com/mcp"
```

실무에서 특히 중요한 부분:
- `allow_implicit_invocation: false`이면 `$skill-name`으로만 실행됩니다.
- 특정 MCP가 없으면 동작하지 않는 skill이라면 `dependencies`를 선언하는 편이 안전합니다.

---

## 6. `config.toml`로 skill 비활성화

```
link: https://developers.openai.com/codex/skills/
link: https://developers.openai.com/codex/config-reference/#configtoml
```

공식 문서 예시입니다. skill을 지우지 않고 끌 수 있습니다.

```toml
[[skills.config]]
path = "/path/to/skill/SKILL.md"
enabled = false
```

관련 설정 키:
- `skills.config`
- `skills.config.<index>.path`
- `skills.config.<index>.enabled`

---

## 7. 앱에서 명시 호출

```
link: https://developers.openai.com/codex/app/commands/#use-a-slash-command
link: https://developers.openai.com/codex/app/features/#skills-support
```

Codex app에서는 다음 흐름이 공식 패턴입니다.

```text
1. Thread composer에서 `/`를 입력한다.
2. 목록에서 command 또는 enabled skill을 선택한다.
3. 또는 `$skill-name`을 직접 입력해 skill을 명시 호출한다.
```

메모:
- enabled skill은 slash command 목록에도 나타날 수 있습니다.
- app sidebar의 Skills 패널에서 팀 skill을 탐색할 수도 있습니다.

---

## 8. Automation에서 skill 재사용

```
link: https://developers.openai.com/codex/app/automations/#managing-tasks
```

공식 문서의 핵심 패턴은 "자동화는 cadence, skill은 action"입니다.

예시 프롬프트:

```text
$release-notes Draft weekly release notes from the latest merged PRs.
```

이 패턴이 맞는 경우:
- triage, release note, recurring review처럼 정기 실행되는 작업
- 로컬 수동 프롬프트로 검증한 workflow를 백그라운드 작업으로 옮기고 싶을 때

---

## 9. App Server `turn/start`로 skill 호출

```
link: https://developers.openai.com/codex/app-server/#skills
```

공식 문서의 explicit invocation 예시입니다. user text의 `$skill-name`과 `type: "skill"` item을 함께 보냅니다.

```json
{
  "method": "turn/start",
  "id": 101,
  "params": {
    "threadId": "thread-1",
    "input": [
      {
        "type": "text",
        "text": "$skill-creator Add a new skill for triaging flaky CI."
      },
      {
        "type": "skill",
        "name": "skill-creator",
        "path": "/Users/me/.codex/skills/skill-creator/SKILL.md"
      }
    ]
  }
}
```

핵심 포인트:
- `$skill-name`만 보내도 작동할 수는 있습니다.
- 하지만 공식 문서는 `skill` item을 함께 넣는 방식을 권장합니다.
- 그래야 서버가 바로 full instructions를 주입하고, 이름 해석 때문에 latency가 늘지 않습니다.

---

## 10. `skills/list`와 `skills/config/write`

```
link: https://developers.openai.com/codex/app-server/#skills
```

custom client를 만든다면 이 두 RPC가 거의 기본입니다.

`skills/list` 예시:

```json
{
  "method": "skills/list",
  "id": 25,
  "params": {
    "cwds": ["/Users/me/project"],
    "forceReload": true
  }
}
```

`skills/config/write` 예시:

```json
{
  "method": "skills/config/write",
  "id": 26,
  "params": {
    "path": "/Users/me/.codex/skills/skill-creator/SKILL.md",
    "enabled": false
  }
}
```

이 RPC들이 필요한 이유:
- client에서 현재 cwd 기준 사용 가능한 skills를 직접 보여줄 수 있습니다.
- UI에서 skill on/off 토글을 만들 수 있습니다.

---

## 11. 좋은 첫 skill의 형태

```
link: https://developers.openai.com/codex/learn/best-practices/#turn-repeatable-work-into-skills
link: https://developers.openai.com/codex/skills/
```

공식 best practice를 반영한 첫 버전 재구성 예시입니다.

```md
---
name: pr-review-checklist
description: Review a pull request against the team's checklist. Use when the user asks for PR review, regression review, or checklist-based review.
---

1. Read the changed files first.
2. Check the team's review checklist in references/review-checklist.md.
3. Flag only concrete bugs, risks, regressions, and missing tests.
4. Summarize findings by severity.
5. If there are no findings, state that explicitly.
```

왜 이 정도가 첫 버전으로 적당한가:
- 반복되는 PR review workflow라는 use case가 분명합니다.
- description에 trigger phrase가 들어 있습니다.
- 아직 scripts 없이도 충분한 수준이라 instruction-only로 시작할 수 있습니다.

---

## 짧은 결론

- 최소 skill은 `SKILL.md` 하나로 시작할 수 있습니다.
- description이 trigger 품질을 좌우하므로 예시보다 description 설계가 더 중요합니다.
- App, automation, App Server까지 확장하려면 `$skill-name`, `openai.yaml`, `skills/list`/`skills/config/write` 패턴까지 같이 이해해 두는 편이 좋습니다.
