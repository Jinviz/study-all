# Skills 핵심 포인트

## 개념 / 구조

- Skills는 SKILL.md 파일이 포함된 디렉토리. Claude의 도구 키트에 추가되어 관련 시 자동으로 사용하거나 `/skill-name`으로 직접 호출 가능
  - 링크: https://code.claude.com/docs/en/skills

- Custom commands가 skills로 병합됨. `.claude/commands/deploy.md`와 `.claude/skills/deploy/SKILL.md`는 모두 `/deploy`를 생성하고 동일하게 작동. 기존 `.claude/commands/` 파일은 계속 작동하지만, 같은 이름이면 skill이 우선
  - 링크: https://code.claude.com/docs/en/skills

- Skills는 Agent Skills 오픈 스탠다드(agentskills.io)를 따름. Claude Code 외 다른 AI 도구에서도 사용 가능
  - 링크: https://code.claude.com/docs/en/skills

- Skills와 CLAUDE.md의 차이: CLAUDE.md는 매 세션 로드(전역 지시), Skills는 온디맨드 로드(도메인 지식/워크플로우). 항상 컨텍스트에 있을 필요 없는 작업별 지시는 skills 사용
  - 링크: https://code.claude.com/docs/en/best-practices#write-an-effective-claudemd

- Skills는 context(advisory, ~80% 준수). 100% 보장이 필요하면 Hooks 사용
  - 링크: https://code.claude.com/docs/en/features-overview

## Progressive Disclosure (3단계 로딩)

- L1 Metadata: 항상 로드 (~100 토큰/스킬). name + description만. Claude가 어떤 스킬이 있는지 파악
  - 링크: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#how-skills-work

- L2 Instructions: 스킬 트리거 시 로드 (<5k 토큰). SKILL.md 본문
  - 링크: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#how-skills-work

- L3 Resources: 필요 시 로드 (사실상 무제한). 번들 파일 — bash로 읽기/실행. 스크립트 코드 자체는 컨텍스트에 들어가지 않고 출력만 소비
  - 링크: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#how-skills-work

## SKILL.md 작성

- name과 description 두 필드가 YAML frontmatter에 필요. name: 소문자+숫자+하이픈, 최대 64자. description: 최대 1024자, 비어있으면 안 됨
  - 링크: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#skill-structure

- description은 반드시 3인칭으로 작성. 시스템 프롬프트에 주입되므로 인칭 불일치가 발견 문제를 일으킴. "Processes Excel files" O, "I can help you" X, "You can use this" X
  - 링크: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#writing-effective-descriptions

- description에는 "무엇을 하는지"와 "언제 쓰는지" 모두 포함. Claude가 100+개 스킬에서 올바른 것을 고르는 데 이 필드만 사용
  - 링크: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#writing-effective-descriptions

- description이 250자를 넘으면 스킬 목록에서 잘림. 핵심 사용 사례를 앞에 배치
  - 링크: https://code.claude.com/docs/en/skills#frontmatter-reference

- SKILL.md 본문은 500줄 이하 유지. 초과 시 별도 파일로 분리하여 progressive disclosure 활용
  - 링크: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#progressive-disclosure-patterns

- 기본 가정: Claude는 이미 매우 똑똑하다. Claude가 이미 아는 것은 설명하지 않는다. 각 정보에 대해 "Claude가 정말 이 설명이 필요한가?", "이 단락이 토큰 비용을 정당화하는가?"를 질문
  - 링크: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#concise-is-key

## Frontmatter 옵션

- `disable-model-invocation: true` — Claude 자동 호출 방지, 사용자만 `/name`으로 호출. 배포/커밋 같은 부작용 있는 워크플로우에 사용. 설정 시 description이 컨텍스트에 로드되지 않음
  - 링크: https://code.claude.com/docs/en/skills#control-who-invokes-a-skill

- `user-invocable: false` — `/` 메뉴에서 숨김, Claude만 호출 가능. 사용자가 직접 실행할 의미 없는 배경 지식에 사용
  - 링크: https://code.claude.com/docs/en/skills#control-who-invokes-a-skill

- `allowed-tools` — 스킬 활성 시 Claude가 사용할 수 있는 도구 제한. 읽기 전용 모드 등에 활용
  - 링크: https://code.claude.com/docs/en/skills#restrict-tool-access

- `context: fork` — 격리된 서브에이전트 컨텍스트에서 실행. 스킬 내용이 서브에이전트의 프롬프트가 됨. 대화 이력 접근 불가
  - 링크: https://code.claude.com/docs/en/skills#run-skills-in-a-subagent

- `context: fork`는 명시적 지시가 있는 스킬에서만 의미. 가이드라인만 있고 작업이 없으면 서브에이전트가 아무것도 하지 않고 반환
  - 링크: https://code.claude.com/docs/en/skills#run-skills-in-a-subagent

- `paths` — glob 패턴으로 스킬 활성 조건 제한. 매칭 파일 작업 시에만 자동 로드
  - 링크: https://code.claude.com/docs/en/skills#frontmatter-reference

- `model` — 스킬 활성 시 사용할 모델 지정
  - 링크: https://code.claude.com/docs/en/skills#frontmatter-reference

- `effort` — 스킬 활성 시 effort level 오버라이드 (low, medium, high, max)
  - 링크: https://code.claude.com/docs/en/skills#frontmatter-reference

## 위치 / 우선순위

- Enterprise (managed settings) > Personal (~/.claude/skills/) > Project (.claude/skills/). 플러그인 스킬은 `plugin-name:skill-name` 네임스페이스로 충돌 없음
  - 링크: https://code.claude.com/docs/en/skills#where-skills-live

- 모노레포 지원: 하위 디렉토리의 `.claude/skills/`도 자동 발견. `packages/frontend/` 파일 편집 시 `packages/frontend/.claude/skills/`도 탐색
  - 링크: https://code.claude.com/docs/en/skills#automatic-discovery-from-nested-directories

- `--add-dir`로 추가한 디렉토리의 `.claude/skills/`도 자동 로드되고 라이브 변경 감지됨 (다른 .claude/ 설정과 달리 예외적으로)
  - 링크: https://code.claude.com/docs/en/skills#skills-from-additional-directories

## $ARGUMENTS / 동적 컨텍스트

- `$ARGUMENTS`: 스킬 호출 시 전달된 모든 인자. 스킬 내용에 없으면 `ARGUMENTS: <값>`으로 자동 추가
  - 링크: https://code.claude.com/docs/en/skills#pass-arguments-to-skills

- `$ARGUMENTS[N]` 또는 `$N`: 0-based 인덱스로 개별 인자 접근
  - 링크: https://code.claude.com/docs/en/skills#pass-arguments-to-skills

- `` !`<command>` ``: 셸 명령을 스킬 전송 전 실행하여 출력으로 치환. 전처리이며 Claude는 최종 결과만 봄
  - 링크: https://code.claude.com/docs/en/skills#inject-dynamic-context

- `${CLAUDE_SESSION_ID}`: 현재 세션 ID. 로깅/세션별 파일 생성에 활용
  - 링크: https://code.claude.com/docs/en/skills#available-string-substitutions

- `${CLAUDE_SKILL_DIR}`: 스킬의 SKILL.md가 있는 디렉토리. 번들 스크립트 참조에 활용
  - 링크: https://code.claude.com/docs/en/skills#available-string-substitutions

## 번들 스킬 (내장)

- `/batch <instruction>` — 대규모 병렬 변경. 코드베이스 조사 → 5~30개 독립 단위 분해 → 단위별 git worktree에서 병렬 에이전트 실행 → PR 생성
  - 링크: https://code.claude.com/docs/en/skills#bundled-skills

- `/claude-api` — Claude API/SDK 레퍼런스 로드. anthropic/sdk import 감지 시 자동 활성화
  - 링크: https://code.claude.com/docs/en/skills#bundled-skills

- `/simplify [focus]` — 최근 변경 파일 리뷰. 3개 리뷰 에이전트 병렬 실행 → 집계 → 수정
  - 링크: https://code.claude.com/docs/en/skills#bundled-skills

## Best Practices 체크리스트

### 핵심 품질

- [ ] description이 구체적이고 핵심 키워드 포함
- [ ] description에 "무엇을 하는지"와 "언제 쓰는지" 모두 포함
- [ ] SKILL.md 본문 500줄 이하
- [ ] 상세 내용은 별도 파일에 (필요 시)
- [ ] 시간에 민감한 정보 없음 (또는 "old patterns" 섹션에)
- [ ] 일관된 용어 사용
- [ ] 예시가 구체적, 추상적이지 않음
- [ ] 파일 참조가 1단계 깊이 (SKILL.md에서 직접 참조)
- [ ] progressive disclosure 적절히 활용
- [ ] 워크플로우에 명확한 단계 존재
  - 링크: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#checklist-for-effective-skills

### 코드 / 스크립트

- [ ] 스크립트가 에러를 핸들링 (Claude에게 떠넘기지 않음)
- [ ] 에러 핸들링이 명시적이고 도움이 됨
- [ ] "보두 상수" 없음 (모든 값 정당화)
- [ ] 필요 패키지가 지침에 명시되고 가용 확인됨
- [ ] 스크립트에 명확한 문서화
- [ ] Windows 스타일 경로 없음 (모두 슬래시)
- [ ] 핵심 작업에 검증/확인 단계 포함
- [ ] 품질 핵심 작업에 피드백 루프 포함
  - 링크: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#checklist-for-effective-skills

### 테스트

- [ ] 최소 3개 평가 시나리오 생성
- [ ] Haiku, Sonnet, Opus에서 테스트
- [ ] 실제 사용 시나리오로 테스트
- [ ] 팀 피드백 반영 (해당 시)
  - 링크: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#checklist-for-effective-skills

## 자유도 조절

- High freedom (텍스트 기반 지시): 여러 접근이 유효하거나 맥락에 따라 달라질 때. 예: 코드 리뷰
  - 링크: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#set-appropriate-degrees-of-freedom

- Medium freedom (의사코드/파라미터 스크립트): 선호 패턴이 있지만 약간의 변형이 허용될 때
  - 링크: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#set-appropriate-degrees-of-freedom

- Low freedom (특정 스크립트, 파라미터 거의 없음): 작업이 깨지기 쉽거나 일관성이 중요할 때. 예: DB 마이그레이션
  - 링크: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#set-appropriate-degrees-of-freedom

## Evaluation-driven Development

- 평가를 먼저 만들고, 그 다음 문서 작성. 이렇게 하면 상상한 문제가 아닌 실제 문제를 해결
  - 링크: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#build-evaluations-first

- 순서: 1) 스킬 없이 Claude 실행하여 실패 기록 → 2) 3개 평가 시나리오 → 3) 베이스라인 측정 → 4) 최소 지시 작성 → 5) 반복
  - 링크: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#build-evaluations-first

- Claude A(전문가, 스킬 설계)와 Claude B(사용자, 스킬 테스트) 패턴으로 반복 개발. Claude A가 스킬 작성, Claude B가 실제 작업에서 테스트, 관찰 후 Claude A에게 돌아가 개선
  - 링크: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#develop-skills-iteratively-with-claude

## 트러블슈팅

- 스킬이 트리거되지 않으면: description에 사용자가 자연스럽게 쓸 키워드 포함 확인 → "What skills are available?" 질문 → 요청 재구성 → `/skill-name`으로 직접 호출
  - 링크: https://code.claude.com/docs/en/skills#skill-not-triggering

- 스킬이 너무 자주 트리거되면: description을 더 구체적으로 → `disable-model-invocation: true` 설정
  - 링크: https://code.claude.com/docs/en/skills#skill-triggers-too-often

- description이 잘리면: 스킬 수가 많으면 캐릭터 버짓(컨텍스트 윈도우의 1%, fallback 8000자)에 맞춰 잘림. `SLASH_COMMAND_TOOL_CHAR_BUDGET` 환경변수로 조정하거나 description 앞부분에 핵심 사용 사례 배치
  - 링크: https://code.claude.com/docs/en/skills#skill-descriptions-are-cut-short

## 보안 (Enterprise)

- Skills는 신뢰할 수 있는 출처에서만 사용. 악성 스킬은 임의 코드 실행, 민감한 파일 접근, 데이터 유출 가능
  - 링크: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#security-considerations

- 리스크 평가 항목: 코드 실행(High), 지시 조작(High), MCP 서버 참조(High), 네트워크 접근(High), 하드코딩된 자격증명(High), 파일시스템 접근 범위(Medium), 도구 호출(Medium)
  - 링크: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise#risk-tier-assessment

## 크로스 플랫폼 제한

- Custom Skills는 표면 간 동기화 안 됨. claude.ai, API, Claude Code 각각 별도 업로드/관리 필요
  - 링크: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#cross-surface-availability

- API 요청당 최대 8개 Skills
  - 링크: https://platform.claude.com/docs/en/build-with-claude/skills-guide

- API 환경: 네트워크 접근 불가, 런타임 패키지 설치 불가. Claude Code: 로컬 머신과 동일한 접근 권한
  - 링크: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#runtime-environment-constraints
