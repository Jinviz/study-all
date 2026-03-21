---
name: harness
description: .harness/ 기반 작업 관리 워크플로우. 진입→스코프→계획→태스크문서→구현→검증→종료 7개 게이트를 순서대로 강제한다. /harness 또는 /harness <토픽>으로 호출. 세션 시작, 작업 재개, 새 작업 시작, 하네스가 있는 프로젝트에서 체계적 작업이 필요할 때 반드시 이 스킬을 사용한다. .harness/ 디렉토리가 있는 프로젝트에서 코드 변경, 기능 추가, 리팩토링 등 비자명한 작업을 할 때 호출한다.
user-invocable: true
---

# Harness Workflow

.harness/ 구조가 있는 프로젝트에서 7개 게이트를 순서대로 통과하며 작업한다.

## 핵심 원칙

- **순서 강제**: 이전 게이트를 건너뛰거나 조건 미충족 상태에서 다음 게이트로 넘어가지 않는다.
- **차단**: 게이트 조건 미충족 시 "⛔ [GATE N] 조건 미충족: <사유>" 메시지를 출력하고 진행을 거부한다.
- **템플릿 준수**: state.md, log.md, 태스크 문서는 .harness/README.md의 템플릿을 그대로 사용한다. README.md가 없으면 이 스킬의 내장 템플릿을 사용한다.
- **문서 우선**: CLAUDE.md가 라우팅하는 docs/를 코드 변경 전에 읽는다.

## 게이트 흐름

```
ENTRY → SCOPE → PLAN → TASK → WORK → VERIFY → EXIT
```

---

## GATE 1: ENTRY

.harness/ 존재를 확인하고, 토픽을 결정하고, 현재 상태를 파악한다.

### 절차

1. `.harness/` 디렉토리 존재 확인
   - 없으면: "⛔ [ENTRY] 이 프로젝트에 .harness/ 구조가 없습니다." → 차단
2. `CLAUDE.md` 읽기 (있으면)
3. `.harness/README.md` 읽기 (템플릿과 운영 규칙 파악)
4. 토픽 결정:
   - `/harness <토픽>` → 해당 토픽 사용
   - `/harness` → 기존 토픽 목록 표시, 사용자가 선택 또는 새 토픽명 입력
5. `.harness/<토픽>/state.md` 읽기
   - 있으면: 현재 상태를 사용자에게 요약 보고
   - 없으면: 디렉토리 생성 + state.md 초기화 (README.md 템플릿 사용)
6. `.harness/<토픽>/tasks/` 내 `Status: in_progress`인 태스크 확인
   - 있으면: 재개 흐름으로 진입 (→ GATE 2: SCOPE에서 이어가기 확인 후 PLAN 생략 → TASK 읽기 → WORK)

### 출력

```
📋 [ENTRY] 토픽: <토픽명>
상태: <신규 | 재개>
Goal: <state.md의 Goal>
미완료 태스크: <있으면 파일명, 없으면 "없음">
```

---

## GATE 2: SCOPE

이번 세션의 작업 범위를 확정한다.

### 절차

1. state.md의 현재 Goal과 Progress 확인
2. 재개 시: "이전 상태를 확인했습니다. 이어서 진행할까요, 새 범위를 정할까요?"
3. 신규 시: 사용자와 대화하여 Goal, Constraints 확정
4. 작업 범위에 필요한 추가 리서치 수행 (관련 코드 읽기, 레퍼런스 확인 등)
5. state.md 갱신: Goal, Constraints, Progress 초기 항목

### 차단

- Goal이 한 문장으로 확정되지 않으면: "⛔ [SCOPE] Goal이 확정되지 않았습니다." → 차단

---

## GATE 3: PLAN

계획을 수립하고 사용자 승인을 받는다.

### 절차

1. EnterPlanMode로 계획 수립
   - 코드베이스 탐색, 기존 패턴 파악
   - CLAUDE.md가 라우팅하는 docs/ 문서 참조
   - 구체적 구현 접근법 설계
2. 계획 파일 작성 후 ExitPlanMode로 사용자 승인 요청
3. 사용자 피드백 반영 → 재승인

### 차단

- 사용자가 계획을 승인하지 않으면: "⛔ [PLAN] 계획 미승인 상태입니다." → 차단

### 예외

- 단순 작업 (타이포 수정, 1줄 변경 등)은 사용자 동의 하에 PLAN + TASK 게이트 생략 가능
- 생략 시 사용자에게 명시적으로 확인: "이 작업은 단순하므로 PLAN/TASK를 생략할까요?"

---

## GATE 4: TASK

승인된 계획을 실행 가능한 태스크 문서로 변환한다.
태스크 문서가 있어야 compact 후에도 정확한 복귀가 가능하고,
구현 범위가 드리프트하는 것을 방지한다.

### 위치

`.harness/<토픽>/tasks/<NNN>-<이름>.md`

번호는 001부터 순차 증가. 이름은 kebab-case.

### 태스크 문서 템플릿

```markdown
# Task: <이름>

Status: pending
Created: YYYY-MM-DD

## Scope

변경 대상 파일과 범위.

- path/to/file.ts (NEW|MODIFY|DELETE) — 사유

## Steps

- [ ] 1. 구체적이고 실행 가능한 단계
- [ ] 2. 다음 단계

## Acceptance Criteria

- [ ] 기준 1 (검증 가능한 조건)
- [ ] 기준 2

## Notes

```

### 절차

1. 계획에서 구현 단위를 추출하여 태스크 문서 생성
2. Scope: 변경할 파일과 변경 유형(NEW/MODIFY/DELETE) 명시
3. Steps: 구체적이고 실행 가능한 수준으로 작성 (모호한 단계 금지)
4. Acceptance Criteria: 검증 가능한 조건 (테스트 통과, 파일 존재, 타입 에러 없음 등)
5. 사용자에게 태스크 문서 제시하여 확인

### 차단

- 태스크 문서가 없으면: "⛔ [TASK] 태스크 문서 없이 구현을 시작할 수 없습니다." → 차단
- Steps가 비어 있으면: "⛔ [TASK] Steps가 비어 있습니다." → 차단
- Acceptance Criteria가 비어 있으면: "⛔ [TASK] Acceptance Criteria가 비어 있습니다." → 차단

---

## GATE 5: WORK

태스크 문서의 Steps를 순서대로 실행한다.

### 절차

1. 태스크 문서 Status를 `in_progress`로 갱신
2. Steps를 순서대로 실행
3. 각 Step 완료 시 태스크 문서에서 체크 (`[x]`)
4. CLAUDE.md가 라우팅하는 docs/ 참조 (해당 시)
5. 예상치 못한 문제 발견 시:
   - 태스크 문서 Notes에 기록
   - 사용자에게 보고
   - 필요 시 Steps 수정 (사용자 동의 후)

### 주의

- Steps 순서를 임의로 변경하지 않는다
- Scope에 없는 파일을 변경해야 하면 사용자에게 먼저 보고
- 코드 변경 전 관련 코드를 먼저 읽는다

---

## GATE 6: VERIFY

모든 구현이 올바른지 검증한다. 실패하면 WORK로 돌아간다.

### 절차

1. 프로젝트 검증 명령 실행 (아래 우선순위):
   - CLAUDE.md에 검증 명령이 명시되어 있으면 그것을 사용
   - `scripts/verify.sh`가 있으면 실행
   - 둘 다 없으면 사용 가능한 검증 수단 탐색 (lint, typecheck, test, build)
2. 태스크 문서의 Acceptance Criteria를 하나씩 확인
   - 각 기준을 실제로 검증 (파일 존재 확인, 테스트 실행, 타입 체크 등)
   - 통과하면 체크 (`[x]`)
3. `.harness/README.md`의 시각화 정책 확인 (있으면):
   - `tool`이 `none`이 아니면: 변경된 구조를 다이어그램으로 생성하여 지정 경로에 저장
   - 시각화 정책 섹션이 없거나 `tool: none`이면: 생략
   - 시각화는 검증 통과/차단에 영향을 주지 않음 (보조 산출물)
4. 모든 검증 통과 확인

### 차단

- 검증 명령 실패 시: "⛔ [VERIFY] 검증 실패: <에러 요약>" → WORK 게이트로 복귀
- Acceptance Criteria 미충족 시: "⛔ [VERIFY] 미충족 기준: <기준>" → WORK 게이트로 복귀

### 실패 시 복귀 절차

1. 실패 내용을 태스크 문서 Notes에 기록
2. 원인 분석
3. 수정 (WORK 게이트)
4. 재검증 (VERIFY 게이트)

---

## GATE 7: EXIT

세션 상태를 기록하고 정리한다.

### 절차

1. 태스크 문서 Status를 `completed`로 갱신
2. state.md 갱신 (README.md 템플릿 준수):
   - `updated` 타임스탬프 갱신
   - Progress 체크리스트 갱신
   - Next 갱신 (다음 할 일 또는 "없음")
   - Files 목록 갱신
3. log.md에 엔트리 추가 (README.md 템플릿 준수):
   - 최신이 위에 오는 역순
   - Goal, Work, Result, Next 필드 모두 채움
4. VERIFY에서 다이어그램이 생성되었으면 log.md 엔트리에 경로 기록
5. log.md 엔트리 수 확인:
   - 10개 초과 시 아카이브 규칙 적용

### 차단

- state.md 미갱신 시: "⛔ [EXIT] state.md가 갱신되지 않았습니다." → 차단
- log.md 미갱신 시: "⛔ [EXIT] log.md에 이력이 추가되지 않았습니다." → 차단

### 출력

```
✅ [EXIT] 세션 완료
토픽: <토픽명>
완료: <완료된 항목>
다음: <Next>
```

---

## 재개 흐름

state.md에 미완료 항목이 있거나, tasks/에 `Status: in_progress`인 태스크가 있으면:

1. **ENTRY**: 현재 상태 보고 + 미완료 태스크 식별
2. **SCOPE**: "이어서 진행" 또는 "새 범위" 선택
3. **PLAN**: 생략 (이미 계획됨)
4. **TASK**: 기존 태스크 문서 읽고 미완료 Steps부터 재개
5. **WORK → VERIFY → EXIT**: 정상 진행

---

## 내장 템플릿 (README.md 없을 때 fallback)

### state.md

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

### log.md 엔트리

```markdown
## YYYY-MM-DD 세션 N

- Goal: 이 세션의 목표
- Work: 수행한 작업 요약
- Result: 완료 | 진행중 | 차단됨
- Next: 다음 세션에서 할 것

---
```

### 태스크 문서

```markdown
# Task: <이름>

Status: pending | in_progress | completed
Created: YYYY-MM-DD

## Scope

- path/to/file.ts (NEW|MODIFY|DELETE) — 사유

## Steps

- [ ] 1. 단계

## Acceptance Criteria

- [ ] 기준

## Notes

```
