# Skills 핵심 포인트

## 개념 / 역할

- Skills는 Codex에 반복 가능한 워크플로우를 재사용 가능한 capability로 추가하는 포맷입니다. workflow 자체를 설계하는 단위는 skill이고, 배포 단위는 plugin입니다.
  - 링크: https://developers.openai.com/codex/skills/
  - 링크: https://developers.openai.com/codex/concepts/customization/#skills

- Skills는 Codex CLI, IDE extension, Codex app에서 공통으로 사용됩니다. 따라서 개인 로컬 워크플로우와 팀 공용 워크플로우를 같은 포맷으로 관리할 수 있습니다.
  - 링크: https://developers.openai.com/codex/skills/
  - 링크: https://developers.openai.com/codex/app/features/#skills-support

- AGENTS.md는 지속 규칙, Skills는 반복 작업, Plugins는 설치/배포, Automations는 주기 실행으로 역할이 나뉩니다. OpenAI 문서도 이 구분을 명확히 권장합니다.
  - 링크: https://developers.openai.com/codex/concepts/customization/
  - 링크: https://developers.openai.com/codex/learn/best-practices/

## Progressive Disclosure

- Codex는 skill metadata를 먼저 보고, 실제로 선택된 경우에만 `SKILL.md` 본문을 읽습니다. 추가 `references/`나 `scripts/`는 필요할 때만 읽거나 실행합니다.
  - 링크: https://developers.openai.com/codex/skills/
  - 링크: https://developers.openai.com/codex/concepts/customization/#skills

- 이 구조 덕분에 rich workflow를 넣어도 초반 컨텍스트를 과도하게 부풀리지 않을 수 있습니다. 공식 문서가 skills를 repeatable workflow에 적합하다고 보는 이유도 여기에 있습니다.
  - 링크: https://developers.openai.com/codex/concepts/customization/#skills

## SKILL.md 구조

- 기본 단위는 `SKILL.md`가 있는 디렉터리입니다. `name`과 `description`은 필수이고, `scripts/`, `references/`, `assets/`, `agents/openai.yaml`은 선택입니다.
  - 링크: https://developers.openai.com/codex/skills/

- `scripts/`는 deterministic behavior나 외부 툴 사용이 필요한 경우에만 넣는 것이 권장됩니다. 외부 시스템까지 걸치면 MCP와 함께 쓰는 패턴이 공식 문서에 나옵니다.
  - 링크: https://developers.openai.com/codex/concepts/customization/#skills
  - 링크: https://developers.openai.com/codex/skills/

- OpenAI 문서의 기본 원칙은 "instructions first"입니다. 스크립트는 신뢰성과 재현성을 올릴 때만 추가하고, 그렇지 않으면 지시만으로 시작하는 편이 낫습니다.
  - 링크: https://developers.openai.com/codex/skills/
  - 링크: https://developers.openai.com/codex/learn/best-practices/#turn-repeatable-work-into-skills

## 트리거 / Description

- Skills는 두 방식으로 활성화됩니다. 명시 호출은 `$skill-name` 또는 `/skills` 기반이고, 암시 호출은 사용자 요청이 `description`과 맞을 때 일어납니다.
  - 링크: https://developers.openai.com/codex/skills/
  - 링크: https://developers.openai.com/codex/app/commands/#use-a-slash-command

- 그래서 description이 핵심입니다. 공식 문서는 description에 "무엇을 하는지"와 "언제 써야 하는지"를 같이 적고, 실제 사용자가 말할 trigger phrase를 넣으라고 권장합니다.
  - 링크: https://developers.openai.com/codex/skills/
  - 링크: https://developers.openai.com/codex/learn/best-practices/#turn-repeatable-work-into-skills

- trigger 품질이 애매하면 skill이 과호출되거나 아예 선택되지 않을 수 있습니다. 공식 문서가 "clear scope and boundaries"를 반복해서 강조하는 이유입니다.
  - 링크: https://developers.openai.com/codex/skills/
  - 링크: https://developers.openai.com/codex/concepts/customization/#skills

- 암시 호출을 막고 싶다면 `agents/openai.yaml`에서 `policy.allow_implicit_invocation: false`로 바꿀 수 있습니다. 이 경우 명시 호출 `$skill-name`은 계속 작동합니다.
  - 링크: https://developers.openai.com/codex/skills/#optional-metadata

## 위치 / 스코프 / 우선순위

- Repo skill은 `.agents/skills`에 두고, 개인 skill은 `$HOME/.agents/skills`에 둡니다. 관리자 공용은 `/etc/codex/skills`, OpenAI 기본 제공은 system scope입니다.
  - 링크: https://developers.openai.com/codex/skills/
  - 링크: https://developers.openai.com/codex/concepts/customization/#skills

- Repo에서는 현재 작업 디렉터리부터 repo root까지 올라가며 `.agents/skills`를 스캔합니다. 즉, 하위 작업 영역에 가까운 skill을 둘 수 있는 구조입니다.
  - 링크: https://developers.openai.com/codex/skills/

- 같은 `name`의 skill이 여러 개 있어도 Codex가 merge하지는 않습니다. local authoring용 폴더와 shared distribution용 plugin을 분리해서 생각하는 편이 안전합니다.
  - 링크: https://developers.openai.com/codex/skills/

## Plugin / 배포 전략

- OpenAI 문서는 먼저 로컬 skill 폴더로 authoring하고, 널리 공유할 필요가 생기면 plugin으로 패키징하라고 권장합니다. Skill은 workflow 포맷, plugin은 설치 가능한 묶음입니다.
  - 링크: https://developers.openai.com/codex/skills/
  - 링크: https://developers.openai.com/codex/concepts/customization/#skills

- 이미 검증된 plugin이 있으면 직접 만들기보다 먼저 설치해서 재사용하는 접근이 권장됩니다. 새 workflow는 일단 local로 돌리고, 안정화되면 plugin으로 승격하는 흐름입니다.
  - 링크: https://developers.openai.com/codex/concepts/customization/#skills
  - 링크: https://developers.openai.com/codex/learn/best-practices/#turn-repeatable-work-into-skills

## App / Automations / App Server

- Codex app은 CLI/IDE와 동일한 skills를 지원하며, sidebar에서 팀이 만든 skill을 탐색할 수 있습니다.
  - 링크: https://developers.openai.com/codex/app/features/#skills-support

- 앱 composer에서는 `$`로 skill을 명시 호출할 수 있고, enabled skill은 slash command 목록에도 나타납니다.
  - 링크: https://developers.openai.com/codex/app/commands/#use-a-slash-command

- Automations는 schedule을 맡고, skill은 action과 tools/context를 담당합니다. 공식 문서는 automation 프롬프트 안에 `$skill-name`을 넣어 skill을 명시 호출하는 패턴을 제시합니다.
  - 링크: https://developers.openai.com/codex/app/automations/#managing-tasks

- App Server에서 skill을 호출할 때는 user text에 `$skill-name`만 넣지 말고, `type: "skill"` input item도 함께 넣는 것이 권장됩니다. 그렇지 않으면 모델이 skill을 다시 찾느라 latency가 늘 수 있습니다.
  - 링크: https://developers.openai.com/codex/app-server/#skills

- App Server는 `skills/list`로 discovery, `skills/config/write`로 enable/disable을 지원합니다. custom client를 만들 때 이 RPC가 핵심 운영 포인트입니다.
  - 링크: https://developers.openai.com/codex/app-server/#skills

## 설정 / 메타데이터

- `agents/openai.yaml`에서는 UI용 `interface`, 정책용 `policy`, 의존성 선언용 `dependencies`를 둘 수 있습니다. App에서 보이는 이름/설명/아이콘도 여기서 제어합니다.
  - 링크: https://developers.openai.com/codex/skills/#optional-metadata

- `dependencies.tools`에는 MCP 서버 같은 도구 의존성을 선언할 수 있습니다. Skill이 특정 MCP를 전제로 동작한다면 여기서 명시해 두는 편이 공식 패턴입니다.
  - 링크: https://developers.openai.com/codex/skills/#optional-metadata

- 전역 설정에서는 `skills.config`로 per-skill enablement를 덮어쓸 수 있고, `features.skill_mcp_dependency_install`, `approval_policy.granular.skill_approval` 같은 안전장치도 있습니다.
  - 링크: https://developers.openai.com/codex/config-reference/#configtoml

## Best Practices 체크리스트

### 설계

- [ ] 이 skill이 정말 "한 작업"에 집중하는가
- [ ] 반복해서 같은 프롬프트/수정 지시를 하던 workflow인가
- [ ] 2~3개의 concrete use case로 시작했는가
- [ ] 입력과 출력이 명확한가
- [ ] description이 "무엇을 하는지"와 "언제 쓰는지"를 모두 말하는가
- [ ] 실제 사용자가 말할 trigger phrase가 들어가 있는가
  - 링크: https://developers.openai.com/codex/learn/best-practices/#turn-repeatable-work-into-skills
  - 링크: https://developers.openai.com/codex/skills/

### 구현

- [ ] 처음부터 모든 edge case를 넣으려 하지 않았는가
- [ ] instructions만으로 충분한데 scripts를 과하게 넣지 않았는가
- [ ] imperative step으로 지시를 썼는가
- [ ] inputs / outputs / 검증 기준이 단계 안에 드러나는가
- [ ] 외부 시스템 의존성이 있으면 MCP 또는 dependency metadata를 함께 설계했는가
  - 링크: https://developers.openai.com/codex/skills/
  - 링크: https://developers.openai.com/codex/concepts/customization/#skills
  - 링크: https://developers.openai.com/codex/learn/best-practices/#turn-repeatable-work-into-skills

### 운영

- [ ] trigger test를 해봤는가
- [ ] description만 보고도 올바르게 선택되는지 확인했는가
- [ ] 첫 버전은 local skill로 돌려봤는가
- [ ] 공유가 필요해진 뒤에 plugin으로 패키징할 계획이 있는가
- [ ] App Server나 automation에서 쓸 경우 explicit invocation 패턴을 검토했는가
  - 링크: https://developers.openai.com/codex/skills/
  - 링크: https://developers.openai.com/codex/app-server/#skills
  - 링크: https://developers.openai.com/codex/app/automations/#managing-tasks

## API / 런칭 신호

- OpenAI changelog 기준으로 Skills는 `2026-02`에 Responses API 지원이 공식 런칭되었습니다. local execution과 hosted container-based execution을 모두 지원한다고 명시되어 있습니다.
  - 링크: https://developers.openai.com/api/docs/changelog/

## 짧은 결론

- Codex Skills의 핵심은 "반복 작업을 작은 단위의 reusable workflow로 만든다"입니다.
- 잘 만든 skill은 description이 명확하고, 한 작업에 집중하며, 필요할 때만 더 깊은 instructions/scripts/references를 여는 progressive disclosure 구조를 가집니다.
- 개인 실험은 local skill 폴더에서, 팀 배포는 plugin에서, 자동 실행은 automation과 App Server explicit invocation에서 다루는 흐름이 공식 문서와 가장 잘 맞습니다.
