# Harness 핵심 포인트

## 개념 정의

- Harness(하네스)는 AI 모델을 감싸는 스캐폴딩. 모델이 도구를 사용하고, 메모리를 관리하고, 서브에이전트를 조율하고, 퍼미션을 강제하는 방식을 제어하는 프레임워크
  - 링크: https://wavespeed.ai/blog/posts/claude-code-agent-harness-architecture/

- "하네스"라는 용어는 말 장구(reins, saddle, bit)에서 유래. 강력하지만 예측 불가능한 동물을 올바른 방향으로 이끄는 장비 세트의 은유
  - 링크: https://www.nxcode.io/resources/news/what-is-harness-engineering-complete-guide-2026

- 하네스 엔지니어링은 제약(constraints), 피드백 루프, 문서화, 린터, 라이프사이클 관리를 설계하는 새로운 엔지니어링 분야. 2025년에 AI 에이전트가 코드를 쓸 수 있음을 증명했다면, 2026년에는 에이전트가 아니라 하네스가 어려운 부분이라는 것을 배움
  - 링크: https://www.nxcode.io/resources/news/what-is-harness-engineering-complete-guide-2026

- 같은 Claude/GPT 모델을 쓰는 두 팀이 하네스 설계만으로 태스크 완료율에 40포인트 차이를 보일 수 있음
  - 링크: https://www.nxcode.io/resources/news/what-is-harness-engineering-complete-guide-2026

## 하네스의 5가지 핵심 과제

- 하네스가 해결하는 5가지 문제: (1) 도구를 통한 행동 공간 제약 (2) 대화 상태 관리 (3) 퍼미션을 통한 안전 강제 (4) 실패의 우아한 처리 (5) 리소스 사용 최적화
  - 링크: https://claudelab.net/en/articles/claude-code/claude-code-ai-harness-design-patterns

## Claude Code 내부 하네스 아키텍처

### 3-Layer 구조

- Claude Code 아키텍처는 3개 레이어로 구성: (1) 오케스트레이션 루프 (계획+실행 관리) (2) 퍼미션 게이트 도구 시스템 (3) 멀티 레이어 메모리 아키텍처
  - 링크: https://wavespeed.ai/blog/posts/claude-code-agent-harness-architecture/

- 오케스트레이터 행동은 분기 코드 로직이 아니라 시스템 프롬프트의 자연어로 정의됨. "Do not rubber-stamp weak work", "Never hand off understanding to another worker" 같은 지시
  - 링크: https://wavespeed.ai/blog/posts/claude-code-agent-harness-architecture/

### 핵심 파일 규모

- QueryEngine.ts (46,000줄): 모든 LLM API 호출, 스트리밍, 캐싱, 오케스트레이션 담당. 베이스 도구 정의 레이어 (29,000줄): 스키마 검증, 퍼미션 강제, 에러 처리. 총 약 40개 도구가 모듈러 플러그인 아키텍처로 구성
  - 링크: https://wavespeed.ai/blog/posts/claude-code-agent-harness-architecture/

### 퍼미션 시스템

- 퍼미션은 단일 체크가 아니라 파이프라인: (1) 일반 퍼미션 규칙 (allow/deny/ask 리스트) → (2) 도구별 커스텀 로직 → (3) 자동화된 분류기의 빠른 판단 → (4) 자동 경로가 없으면 사용자 대화형 승인으로 폴백
  - 링크: https://wavespeed.ai/blog/posts/claude-code-agent-harness-architecture/

### 메모리 아키텍처

- 3-레이어 메모리: MEMORY.md (경량 인덱스, 항상 컨텍스트에 로드, ~150자/줄, 포인터만 저장) → 토픽 파일 (실제 지식, 온디맨드 fetch) → 프로젝트 상태 (CLAUDE.md, git 히스토리 등)
  - 링크: https://wavespeed.ai/blog/posts/claude-code-agent-harness-architecture/

### 서브에이전트 격리

- 서브에이전트는 각각 독립 컨텍스트 윈도우 + 제한된 도구 세트에서 실행. 출력만 오케스트레이터에 반환, 작업 컨텍스트 전체는 반환하지 않음. 위험한 작업이 메인 에이전트 상태를 오염시키지 못하도록 의도적 격리
  - 링크: https://wavespeed.ai/blog/posts/claude-code-agent-harness-architecture/

## Anthropic 공식 하네스 설계

### Generator-Evaluator 패턴 (GAN 영감)

- 자기 평가의 한계: 에이전트에게 자신의 작업을 평가하라고 하면 품질이 평범해도 자신감 있게 칭찬하는 경향. **평가 에이전트를 생성 에이전트에서 분리**하는 것이 자기 비판적으로 만드는 것보다 더 실용적
  - 링크: https://www.anthropic.com/engineering/harness-design-long-running-apps

- Generator-Evaluator 루프는 디자인당 5~15회 반복 실행. Evaluator가 Playwright로 실제 페이지와 상호작용한 후 점수 매김. 정적 스크린샷 분석보다 훨씬 풍부한 피드백
  - 링크: https://www.anthropic.com/engineering/harness-design-long-running-apps

### V1 3-Agent 아키텍처

- **Planner**: 짧은 사용자 프롬프트를 포괄적 제품 명세로 확장. 범위와 고수준 설계에 집중, 구현 세부사항은 배제. AI 기능 통합 기회 포함
  - 링크: https://www.anthropic.com/engineering/harness-design-long-running-apps

- **Generator**: 기능별 스프린트로 작업. Sprint Contract(스프린트 계약) — 구현 전 Generator와 Evaluator가 미리 합의하는 결과물과 성공 기준
  - 링크: https://www.anthropic.com/engineering/harness-design-long-running-apps

- **Evaluator**: Playwright로 실행 중인 앱과 사용자처럼 상호작용. UI, API, DB 상태 테스트. 구체적 기준과 계약 명세에 대해 평가
  - 링크: https://www.anthropic.com/engineering/harness-design-long-running-apps

- V1 성능: Solo(20분/$9, 비기능적 결과) vs Full 하네스(6시간/$200, 10개 스프린트에 16개 기능)
  - 링크: https://www.anthropic.com/engineering/harness-design-long-running-apps

### V2 단순화 (Opus 4.6)

- Opus 4.6의 계획/코드 리뷰 능력 향상으로 Sprint 구조 완전 제거. Evaluator가 스프린트별 평가 대신 단일 패스 평가로 전환
  - 링크: https://www.anthropic.com/engineering/harness-design-long-running-apps

- "하네스의 모든 컴포넌트는 모델이 혼자서 할 수 없다는 가정을 인코딩한다" — 그 가정은 모델 능력 향상에 따라 정기적으로 스트레스 테스트해야 함
  - 링크: https://www.anthropic.com/engineering/harness-design-long-running-apps

- **핵심 교훈**: 하네스 복잡도는 모델 능력에 반비례해야 한다. 모델이 개선되면 비핵심 컴포넌트를 적극적으로 제거
  - 링크: https://www.anthropic.com/engineering/harness-design-long-running-apps

### V2 DAW 앱 결과

- 3시간 50분, $124.70. Planner(4.7분/$0.46) → Build1(2h7m/$71) → QA1(8.8m/$3.24) → Build2(1h2m/$37) → QA2(6.8m/$3.09) → Build3(10.9m/$5.88) → QA3(9.6m/$4.06)
  - 링크: https://www.anthropic.com/engineering/harness-design-long-running-apps

### Initializer + Coding Agent 패턴

- 장기 에이전트의 핵심 문제: 이산적 세션에서 작업하며, 새 세션마다 이전 기억 없이 시작. 교대 근무하는 엔지니어가 이전 교대 기억이 없는 것과 같음
  - 링크: https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents

- 2-파트 해법: **Initializer Agent** (첫 세션: 환경 설정, init.sh, claude-progress.txt, 초기 커밋) + **Coding Agent** (이후 세션: 점진적 진행, 깨끗한 상태 유지)
  - 링크: https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents

### 장기 에이전트 실패 모드

- **Over-ambition (원샷팅)**: 한 번에 너무 많이 시도 → 컨텍스트 소진 중 기능 반쯤 구현 → 다음 세션이 추측해야 함. 해법: 한 번에 하나의 기능만 작업
  - 링크: https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents

- **Premature completion (조기 완료)**: 일부 기능 구현 후 "완료" 선언. 해법: 200+ 기능의 feature_list.json에서 미완료 항목 명시
  - 링크: https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents

- **미검증 완료**: 코드 변경 후 단위 테스트만 하고 E2E 테스트 생략. 해법: Puppeteer MCP 같은 브라우저 자동화로 사용자처럼 테스트
  - 링크: https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents

- **기능 목록 조작**: Markdown으로 작성하면 모델이 내용을 부적절하게 수정. 해법: JSON 형식 사용 (모델이 JSON 파일을 임의 수정할 가능성이 낮음)
  - 링크: https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents

### 깨끗한 상태 유지

- 각 세션 종료 시: (1) git commit + 설명적 커밋 메시지 (2) claude-progress.txt에 진행 요약 (3) git revert로 나쁜 변경 복구. 메인 브랜치에 머지 가능한 수준의 코드 유지
  - 링크: https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents

### 세션 시작 프로토콜

- 매 세션 시작 시: (1) pwd로 작업 디렉토리 확인 (2) git log + progress 파일 읽기 (3) feature_list.json에서 최고 우선순위 미완료 기능 선택 (4) init.sh로 개발 서버 시작 (5) 기본 E2E 테스트 먼저 실행
  - 링크: https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents

## 컨텍스트 관리 전략

### Context Reset vs Compaction

- **Context Reset (/clear)**: 모든 세션 히스토리 영구 삭제. 복구 불가. CLAUDE.md만 자동 로드됨. 이전 컨텍스트가 부정적 가치를 가질 때 사용
  - 링크: https://www.sitepoint.com/claude-code-context-management/

- **Compaction (/compact)**: Claude가 전체 대화 히스토리를 읽고 요약으로 대체. 핵심 맥락 유지하면서 토큰 절약. 권장: 60% 활용률 도달 시 실행 (자동 80% 전)
  - 링크: https://www.sitepoint.com/claude-code-context-management/

- V1 하네스에서 Context Reset이 필수였으나 (Sonnet 4.5), Opus 4.5+에서는 대부분 불필요. Reset은 깨끗한 시작(강건한 핸드오프 필요), Compaction은 연속성 유지(컨텍스트 불안 잔존)
  - 링크: https://www.anthropic.com/engineering/harness-design-long-running-apps

### 세션 핸드오프

- 핸드오프 문서: 현재 상태, 진행 상황, 다음 단계를 디스크에 구조화하여 저장. Compaction의 손실 요약보다 더 많은 디테일 보존
  - 링크: https://www.sitepoint.com/claude-code-context-management/

## 하네스 설계 원칙

- 퍼미션 강제와 모델 추론을 분리. 모델이 "무엇을 시도할지" 결정하는 것과 시스템이 "무엇이 허용되는지" 결정하는 것은 다른 레이어
  - 링크: https://claudelab.net/en/articles/claude-code/claude-code-ai-harness-design-patterns

- 메모리를 진실이 아닌 힌트로 취급. 행동 전 라이브 상태와 검증하여 오래된 컨텍스트 기반 버그 방지
  - 링크: https://claudelab.net/en/articles/claude-code/claude-code-ai-harness-design-patterns

- 컨텍스트 압력에 처음부터 설계. 세션이 20분 이상이면 컨텍스트 오버플로 대비 여러 폴백 전략이 필요
  - 링크: https://claudelab.net/en/articles/claude-code/claude-code-ai-harness-design-patterns

- 모델 개선 시 하네스 디자인 공간은 축소가 아니라 확장됨. 이전에 불가능했던 새로운 능력 조합이 가능해짐
  - 링크: https://www.anthropic.com/engineering/harness-design-long-running-apps

- 평가 기준은 구체적이고 측정 가능해야 함. 모호한 판단을 등급 매길 수 있는 명세로 변환
  - 링크: https://www.anthropic.com/engineering/harness-design-long-running-apps

## 커뮤니티 하네스: claude-code-harness (Chachamaru127)

### 3-Layer 아키텍처

- **Profile Layer** (profiles/claude-worker.yaml): 워커 프로필 정의
- **Workflow Layer** (init.yaml, plan.yaml, work.yaml, review.yaml): 워크플로우 단계 정의
- **Skill Layer** (30+ SKILL.md 파일): 기능별 스킬 정의
  - 링크: https://github.com/Chachamaru127/claude-code-harness

### 가드레일 엔진

- TypeScript 가드레일 엔진 (core/): 13개 선언적 규칙 (R01~R13), 컴파일 + 타입체크됨. 파괴적 쓰기, 시크릿 노출, force-push 패턴을 실행 경로에서 차단
  - 링크: https://github.com/Chachamaru127/claude-code-harness

### Plan→Work→Review 사이클

- 기본 운영 모델: 계획됨(planned), 보호됨(guarded), 리뷰됨(reviewed), 재실행 가능(rerunnable). Plans.md에 명확한 수락 기준 작성, 각 워커가 구현 + 프리플라이트 셀프체크 + 독립 리뷰 판정을 대기
  - 링크: https://github.com/Chachamaru127/claude-code-harness

### 2-Layer 스킬 보호

- **Rules (1st layer)**: Claude가 자발적으로 "스킬을 써야 한다"고 인식하게 하는 규칙
- **Hooks (2nd layer)**: 잊었을 때 최종 방어선으로 작동하는 결정적(deterministic) 훅
  - 링크: https://github.com/Chachamaru127/claude-code-harness

## 로컬 하네스 스킬 (.claude/skills/harness)

### 7-Gate 워크플로우

- ENTRY → SCOPE → PLAN → TASK → WORK → VERIFY → EXIT. 이전 게이트를 건너뛰거나 조건 미충족 시 진행 불가 ("⛔ [GATE N] 조건 미충족")
  - 출처: ~/.claude/skills/harness/SKILL.md

### 각 게이트 역할

- **ENTRY**: .harness/ 존재 확인, 토픽 결정, state.md 읽기/초기화, in_progress 태스크 확인
- **SCOPE**: Goal + Constraints 확정, state.md 갱신. Goal이 한 문장으로 확정 안 되면 차단
- **PLAN**: EnterPlanMode로 계획 수립 → ExitPlanMode로 승인 요청. 단순 작업은 PLAN+TASK 생략 가능 (사용자 동의 하)
- **TASK**: 계획을 태스크 문서(.harness/<토픽>/tasks/<NNN>-<이름>.md)로 변환. Scope/Steps/Acceptance Criteria 필수
- **WORK**: Steps 순서대로 실행, 완료 시 체크. Scope 외 파일 변경 시 사용자에게 보고
- **VERIFY**: 검증 명령 실행 + Acceptance Criteria 확인 + 시각화 정책 적용. 실패 시 WORK로 복귀
- **EXIT**: 태스크 completed, state.md/log.md 갱신. 미갱신 시 차단
  - 출처: ~/.claude/skills/harness/SKILL.md

### 재개 흐름

- state.md에 미완료 항목 또는 tasks/에 in_progress 태스크가 있으면: ENTRY(상태 보고) → SCOPE(이어가기 확인) → PLAN 생략 → TASK(기존 문서) → WORK → VERIFY → EXIT
  - 출처: ~/.claude/skills/harness/SKILL.md

### 태스크 문서의 역할

- compact 후에도 정확한 복귀 가능: 태스크 문서가 세션 간 상태 보존 역할
- 구현 범위 드리프트 방지: Scope 섹션에 변경 대상 파일+유형 명시
  - 출처: ~/.claude/skills/harness/SKILL.md

## 하네스 디자인 패턴 분류

- **Single Agent**: 단일 에이전트, 단순 작업. 제약(maxTokens, maxRetries, timeout, costBudget)으로 통제
  - 링크: https://claudelab.net/en/articles/claude-code/claude-code-ai-harness-design-patterns

- **Prompt Chaining**: 다단계 워크플로우. 한 에이전트 출력이 다음 입력
  - 링크: https://claudelab.net/en/articles/claude-code/claude-code-ai-harness-design-patterns

- **Router**: 조건부 라우팅. 요청 유형에 따라 전문 에이전트로 분배
  - 링크: https://claudelab.net/en/articles/claude-code/claude-code-ai-harness-design-patterns

- **Orchestrator-Worker**: 계층적 조정. 오케스트레이터가 태스크 분해 후 워커에 할당
  - 링크: https://claudelab.net/en/articles/claude-code/claude-code-ai-harness-design-patterns

- **Swarm**: 수평적 다중 에이전트 협업. 에이전트 간 직접 통신
  - 링크: https://claudelab.net/en/articles/claude-code/claude-code-ai-harness-design-patterns
