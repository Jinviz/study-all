# Harness 예제 모음

> Anthropic 공식 블로그, 커뮤니티 구현, 로컬 스킬에서 발췌한 하네스 패턴 예제

---

## 1. Initializer Agent — feature_list.json 구조

```
link: https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
```

에이전트가 조기 완료 선언하는 것을 방지. 200+ 기능을 JSON으로 관리하여 모델이 임의 수정하기 어렵게 만듦.

```json
{
  "category": "functional",
  "description": "New chat button creates a fresh conversation",
  "steps": [
    "Navigate to main interface",
    "Click the 'New Chat' button",
    "Verify a new conversation is created",
    "Check that chat area shows welcome state",
    "Verify conversation appears in sidebar"
  ],
  "passes": false
}
```

---

## 2. Coding Agent — 세션 시작 프로토콜

```
link: https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
```

각 세션이 깨끗하게 시작되도록 하는 표준 절차. git log + progress 파일로 상태 파악 → init.sh로 서버 시작 → E2E 기본 테스트 → 기능 작업.

```
[Assistant] I'll start by getting my bearings and understanding the current state of the project.
[Tool Use] <bash - pwd>
[Tool Use] <read - claude-progress.txt>
[Tool Use] <read - feature_list.json>

[Assistant] Let me check the git log to see recent work.
[Tool Use] <bash - git log --oneline -20>

[Assistant] Now let me check if there's an init.sh script to restart the servers.
<Starts the development server>

[Assistant] Excellent! Now let me navigate to the application and verify that some fundamental features are still working.
<Tests basic functionality>

[Assistant] Based on my verification testing, I can see that the fundamental functionality is working well.
Now let me review the tests.json file more comprehensively to understand what needs to be implemented next.
<Starts work on a new feature>
```

---

## 3. 장기 에이전트 실패 모드와 해법 매트릭스

```
link: https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
```

| 문제 | Initializer Agent 행동 | Coding Agent 행동 |
|------|----------------------|------------------|
| 프로젝트 조기 완료 선언 | feature list JSON 설정 | 세션 시작 시 feature list 읽고 미완료 기능 선택 |
| 환경에 버그/미문서화 진행 남김 | git repo + progress 파일 초기화 | 세션 시작: progress + git log 읽기, E2E 테스트. 세션 종료: commit + progress 갱신 |
| 기능 미검증 완료 처리 | feature list 설정 | 모든 기능 셀프 검증 후에만 "passing" 처리 |
| 앱 실행 방법 파악에 시간 낭비 | init.sh 스크립트 작성 | 세션 시작 시 init.sh 읽기 |

---

## 4. V1 3-Agent 하네스 — Sprint Contract 패턴

```
link: https://www.anthropic.com/engineering/harness-design-long-running-apps
```

Generator와 Evaluator가 구현 전 "스프린트 계약"을 맺어 결과물과 성공 기준을 미리 합의.

```
[Planner] → Product Spec 생성 (범위 + 고수준 설계, 구현 세부사항 배제)

[Generator] ← Spec 기반 기능별 스프린트 작업
  └─ Sprint N 시작 전: Sprint Contract 작성 (결과물 + 성공 기준)
  └─ Sprint N 구현: React + Vite + FastAPI + SQLite/PostgreSQL

[Evaluator] ← Sprint Contract 기준으로 평가
  └─ Playwright로 실행 중인 앱과 사용자처럼 상호작용
  └─ UI 기능, API, DB 상태 테스트
  └─ 통과/실패 판정 → Generator에게 피드백
```

성능 비교:
- Solo: 20분 / $9 → 비기능적 게임
- Full harness: 6시간 / $200 → 10 스프린트, 16개 기능

---

## 5. V2 단순화 하네스 — DAW 앱 실행 흐름

```
link: https://www.anthropic.com/engineering/harness-design-long-running-apps
```

Opus 4.6로 Sprint 제거. 단일 패스 Build → QA 사이클.

```
Phase           Duration    Cost
─────────────────────────────────────
Planner         4.7 min     $0.46
Build Round 1   2 hr 7 min  $71.08
QA Round 1      8.8 min     $3.24
Build Round 2   1 hr 2 min  $36.89
QA Round 2      6.8 min     $3.09
Build Round 3   10.9 min    $5.88
QA Round 3      9.6 min     $4.06
─────────────────────────────────────
Total           3 hr 50 min $124.70
```

QA가 발견한 실제 갭: 비상호작용 타임라인 클립, 누락 악기 UI 패널, 스텁 오디오 녹음, 누락 그래픽 효과.

---

## 6. Claude Code 퍼미션 파이프라인

```
link: https://wavespeed.ai/blog/posts/claude-code-agent-harness-architecture/
```

단일 체크가 아닌 다단계 파이프라인.

```
요청 → [1. 일반 퍼미션 규칙]
         allow list → ✅ 즉시 허용
         deny list  → ❌ 즉시 거부
         ask list   → 다음 단계로
       
     → [2. 도구별 커스텀 로직]
         도구가 자체 검증 실행
       
     → [3. 자동화 분류기]
         빠른 판단 (fast-path)
       
     → [4. 사용자 대화형 승인]
         자동 판단 불가 시 폴백
```

---

## 7. 3-Layer 메모리 아키텍처

```
link: https://wavespeed.ai/blog/posts/claude-code-agent-harness-architecture/
```

```
┌─────────────────────────────────────┐
│ Layer 1: MEMORY.md (항상 로드)       │
│   ~150자/줄, 포인터만 저장           │
│   - [Topic A](topic-a.md) — 설명   │
│   - [Topic B](topic-b.md) — 설명   │
├─────────────────────────────────────┤
│ Layer 2: Topic Files (온디맨드)      │
│   실제 프로젝트 지식                  │
│   topic-a.md, topic-b.md, ...       │
├─────────────────────────────────────┤
│ Layer 3: Project State              │
│   CLAUDE.md, git history, 코드      │
│   라이브 상태 — 항상 최신            │
└─────────────────────────────────────┘
```

---

## 8. claude-code-harness — 가드레일 규칙 (R01~R13)

```
link: https://github.com/Chachamaru127/claude-code-harness
```

TypeScript 가드레일 엔진. 컴파일 + 타입체크되는 선언적 규칙.

```
R01~R13 가드레일 규칙 (예시):
- 파괴적 쓰기 차단
- 시크릿 노출 차단 (키, 토큰, 비밀번호)
- force-push 패턴 차단
- Scope 외 파일 수정 차단

보호 2계층:
┌──────────────────────────────────┐
│ Layer 1: Rules (소프트)            │
│ Claude가 "스킬을 써야 한다"       │
│ 자발적으로 인식하게 하는 규칙      │
├──────────────────────────────────┤
│ Layer 2: Hooks (하드)             │
│ 잊었을 때 최종 방어선              │
│ 결정적(deterministic) 실행        │
└──────────────────────────────────┘
```

---

## 9. 로컬 하네스 스킬 — 7-Gate 워크플로우

```
출처: ~/.claude/skills/harness/SKILL.md
```

```
ENTRY ─→ SCOPE ─→ PLAN ─→ TASK ─→ WORK ─→ VERIFY ─→ EXIT
  │        │        │        │       │        │         │
  │        │        │        │       │        │         ├─ state.md 갱신
  │        │        │        │       │        │         └─ log.md 엔트리
  │        │        │        │       │        │
  │        │        │        │       │        ├─ 검증 명령 실행
  │        │        │        │       │        ├─ Acceptance Criteria 확인
  │        │        │        │       │        └─ 실패 → WORK 복귀
  │        │        │        │       │
  │        │        │        │       ├─ Status: in_progress
  │        │        │        │       ├─ Steps 순서대로 실행
  │        │        │        │       └─ 예외 시 Notes 기록 + 사용자 보고
  │        │        │        │
  │        │        │        ├─ tasks/<NNN>-<이름>.md 생성
  │        │        │        └─ Scope / Steps / Acceptance Criteria 필수
  │        │        │
  │        │        ├─ EnterPlanMode
  │        │        └─ 사용자 승인 필수 (단순 작업 시 생략 가능)
  │        │
  │        ├─ Goal 한 문장 확정
  │        └─ Constraints 확정
  │
  ├─ .harness/ 존재 확인
  ├─ 토픽 결정
  └─ state.md 읽기/초기화
```

---

## 10. 로컬 하네스 — state.md 템플릿

```
출처: ~/.claude/skills/harness/SKILL.md
```

```markdown
## STATE (updated: YYYY-MM-DD HH:MM)

Goal:
Constraints:
Progress:
  - [ ] 항목
Next:
Blocked:
Files:
  - 파일경로 (NEW|MODIFY|DELETE)
```

---

## 11. 로컬 하네스 — 태스크 문서 템플릿

```
출처: ~/.claude/skills/harness/SKILL.md
```

```markdown
# Task: <이름>

Status: pending | in_progress | completed
Created: YYYY-MM-DD

## Scope

- path/to/file.ts (NEW|MODIFY|DELETE) — 사유

## Steps

- [ ] 1. 구체적이고 실행 가능한 단계
- [ ] 2. 다음 단계

## Acceptance Criteria

- [ ] 기준 1 (검증 가능한 조건)
- [ ] 기준 2

## Notes

```

---

## 12. 로컬 하네스 — log.md 엔트리 템플릿

```
출처: ~/.claude/skills/harness/SKILL.md
```

```markdown
## YYYY-MM-DD 세션 N

- Goal: 이 세션의 목표
- Work: 수행한 작업 요약
- Result: 완료 | 진행중 | 차단됨
- Next: 다음 세션에서 할 것

---
```

---

## 13. 로컬 하네스 — 게이트 차단 메시지 패턴

```
출처: ~/.claude/skills/harness/SKILL.md
```

각 게이트의 차단 조건과 출력 형식:

```
⛔ [ENTRY] 이 프로젝트에 .harness/ 구조가 없습니다.
⛔ [SCOPE] Goal이 확정되지 않았습니다.
⛔ [PLAN] 계획 미승인 상태입니다.
⛔ [TASK] 태스크 문서 없이 구현을 시작할 수 없습니다.
⛔ [TASK] Steps가 비어 있습니다.
⛔ [TASK] Acceptance Criteria가 비어 있습니다.
⛔ [VERIFY] 검증 실패: <에러 요약>
⛔ [VERIFY] 미충족 기준: <기준>
⛔ [EXIT] state.md가 갱신되지 않았습니다.
⛔ [EXIT] log.md에 이력이 추가되지 않았습니다.
```

---

## 14. 로컬 하네스 — ENTRY/EXIT 출력 형식

```
출처: ~/.claude/skills/harness/SKILL.md
```

```
📋 [ENTRY] 토픽: feature-auth
상태: 신규
Goal: JWT 기반 인증 시스템 구현
미완료 태스크: 없음
```

```
✅ [EXIT] 세션 완료
토픽: feature-auth
완료: JWT 미들웨어 + 로그인 엔드포인트
다음: 리프레시 토큰 구현
```

---

## 15. 하네스 디자인 패턴 — Single Agent 인터페이스

```
link: https://claudelab.net/en/articles/claude-code/claude-code-ai-harness-design-patterns
```

가장 기본적인 하네스 패턴. 제약으로 에이전트를 통제.

```typescript
interface AgentHarness {
  maxTokens: number;     // 최대 토큰 수
  maxRetries: number;    // 최대 재시도 횟수
  timeout: number;       // 타임아웃 (ms)
  costBudget: number;    // 비용 예산 ($)
}
```

---

## 16. 하네스 복잡도 진화 — V1 vs V2

```
link: https://www.anthropic.com/engineering/harness-design-long-running-apps
```

모델 능력 향상에 따른 하네스 단순화 사례.

```
V1 (Sonnet 4.5):
  Planner ─→ Generator ─→ Evaluator
              │                │
              ├─ Sprint 1 ←─ Review
              ├─ Sprint 2 ←─ Review
              ├─ Sprint 3 ←─ Review
              └─ ...
  Context Reset 필수
  Sprint Contract 필수

V2 (Opus 4.6):
  Planner ─→ Generator ─→ Evaluator
              │                │
              ├─ Build 1  ←─ QA 1
              ├─ Build 2  ←─ QA 2
              └─ Build 3  ←─ QA 3
  Context Reset 불필요
  Sprint 제거, 단일 패스 QA

핵심: "하네스의 모든 컴포넌트는 모델이 혼자서 할 수 없다는 가정을 인코딩한다"
→ 모델 개선 시 가정을 정기적으로 스트레스 테스트
```
