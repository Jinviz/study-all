# 하네스 구축 사례: joseph0926 블로그 레포

## Source

- 대상 저장소: `joseph0926` (개인 기술 블로그, Turbo + pnpm 모노레포)
- 기술 스택: Next.js 16 / tRPC 11 / Prisma 7 / TypeScript strict / Vitest 4
- 작업일: 2026-03-21
- 참고 레퍼런스: 이 디렉토리의 모든 문서 + ref/vitest-v4, ref/nextjs-v16, ref/playwright-v1.58 + 웹검색

## 한줄 요약

CLAUDE.md를 "목차 패턴"으로 설계하고, 라우팅 대상 문서(architecture/testing/conventions)를 먼저 확정한 뒤, hooks로 강제성을 부여하고, 템플릿 기반 세션 상태 관리(.harness/)를 도입한 과정의 기록이다.

---

## 1. 초안 (v1) — 그리고 무엇이 부족했는가

### 최초 제안

ref/ai 문서 8개를 분석하고 레포 구조를 파악한 후, 3계층 하네스를 제안했다:

```
계층 1: 진입 문서 — CLAUDE.md를 짧은 진입점으로 재설계
계층 2: 검증 루프 — scripts/verify.sh 원커맨드 검증
계층 3: 제약 강제 — import 경계 lint, 커버리지 게이트
```

### 사용자 피드백으로 드러난 4가지 근본 문제

| 문제 | 초안의 상태 | 사용자 지적 |
|------|-----------|-----------|
| **라우팅 대상 없음** | CLAUDE.md가 "docs/ 참조"라고 하지만 docs/가 없음 | "AGENTS.md나 CLAUDE.md가 라우팅해야 하는 문서가 없다" |
| **테스트 전략 없음** | "테스트 동반 필수"라는 규칙만 있고 전략 없음 | "테스트 전략도 없다" |
| **강제성 없음** | verify.sh는 실행 안 해도 그만 | "스크립트도 단순 검증 스크립트라 강제성이 없다" |
| **세션 상태 없음** | 언급조차 없음 | "새 세션이 이전 세션에서 무슨 작업을 했는지 알 수 없다" |

**핵심 교훈**: 하네스의 뼈대(CLAUDE.md, verify.sh)만 만들면 안 된다. 라우팅 대상 문서가 실제로 존재해야 하고, 강제 장치가 자동으로 동작해야 한다.

---

## 2. 개선안 (v2) — 구조는 잡혔으나 내용이 없다

### v2에서 추가한 것

- `.harness/<토픽>/state.md`, `log.md`로 세션 상태 관리
- `docs/architecture.md`, `docs/testing.md`, `docs/conventions.md`를 라우팅 대상으로 정의
- pre-push hook에서 verify.sh 호출 (강제성)
- Claude Code hooks (PostToolUse → auto lint+format)

### 사용자 피드백

> "지금 계획에 각 포인트마다 문서화 없고, 테스트 전략도 없고, 세션 상태 문서도 없다"

v2는 **파일 트리만 정의**했을 뿐, 각 문서의 **실제 내용**은 확정되지 않았다. 특히:

- `docs/testing.md`가 무엇을 포함해야 하는지 불명확
- `state.md`가 단일 파일이면 병렬 세션 충돌 문제
- `log.md`가 무한히 커지는 문제

**핵심 교훈**: 파일 트리 설계와 내용 확정은 별개다. 내용이 없는 문서 계획은 계획이 아니라 위시리스트다.

---

## 3. 확정안 (v3) — 레퍼런스 추가 리서치가 만든 차이

### 레퍼런스 확장

v2까지는 ref/ai/ 문서만 참고했다. v3에서 4개 방향으로 추가 리서치를 수행:

| 리서치 | 발견 | 계획에 미친 영향 |
|--------|------|----------------|
| ref/nextjs-v16 | **Async Server Component는 vitest로 테스트 불가** | 테스트 전략에 E2E(Playwright) 계층 추가 |
| ref/vitest-v4 | `perFile`은 `coverage` 아니라 `coverage.thresholds` 하위 | 타입 에러 사전 방지 (실제로 v3 구현 중 발견) |
| ref/playwright-v1.58 | 블로그 프로젝트 E2E ROI 높음, `--trace=retain-on-failure` | E2E 도입 Phase 계획 |
| 웹검색 2026 | CLAUDE.md 100줄 이내 목차 패턴, hooks JSON 스키마, PreCompact 훅 | CLAUDE.md 재설계, hooks 정확한 구현 |

### v3의 결정적 개선점

**1. 테스트 전략 3계층화**

v2까지는 "Vitest로 unit + integration"이라는 2계층만 있었다. Next.js 16 ref에서 발견한 "Async RSC는 vitest 미지원"이라는 제약으로 인해 Playwright E2E를 3번째 계층으로 추가:

```
Unit (vitest)          — 유틸, 동기 컴포넌트
Integration (vitest)   — tRPC router, 서비스, Prisma
E2E (Playwright)       — Async Server Component, 사용자 흐름 ← NEW
```

이 발견이 없었다면 "비동기 RSC를 vitest로 테스트할 수 없다"는 사실을 구현 단계에서야 알게 되어 계획이 틀어졌을 것이다.

**2. CLAUDE.md "목차 패턴"**

웹검색에서 발견한 원칙:
> "각 줄에 대해 '이것을 제거하면 Claude가 실수할까?'라고 자문하고, 아니면 삭제"

이 기준으로 CLAUDE.md를 50줄로 압축. 상세 내용은 전부 docs/로 라우팅.

**3. Hooks로 강제성 확보**

웹검색에서 확인한 hooks JSON 스키마로 3가지 자동화:
- `PostToolUse(Write|Edit)` → 파일 수정 후 자동 eslint+prettier
- `PreCompact` → compact 전 state.md 갱신 알림
- `Stop` → 세션 종료 시 이력 기록 알림

"린터 작업을 LLM에게 맡기지 말 것"이라는 원칙의 직접 구현.

---

## 4. 구현 중 발견한 병목과 해결

### 병목 1: perFile 타입 에러

**증상**: `coverage.perFile: true`가 TypeScript 에러 발생
```
'{ provider: "v8"; } & CoverageV8Options' 형식에 'perFile'이(가) 없습니다
```

**원인**: vitest v4에서 `perFile`은 `coverage` 직속이 아니라 `coverage.thresholds` 하위 속성

**해결**: ref/vitest-v4 소스코드 (`packages/vitest/src/node/types/coverage.ts:305`)에서 정확한 위치 확인 후 수정

**교훈**: 레퍼런스 문서의 설명과 실제 타입 정의가 다를 수 있다. 타입 소스를 직접 확인하는 것이 가장 정확.

### 병목 2: .harness/ 세션 상태 포맷 불일치 위험

**증상**: state.md와 log.md에 고정 템플릿이 없음

**사용자 지적**: "테스트 템플릿이 없으면 각 토픽마다 다른 포맷으로 기록될 위험"

**해결**: `.harness/README.md`에 state.md와 log.md의 **복사 가능한 고정 템플릿** + 필드 설명 테이블 포함

**state.md 템플릿**:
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

**log.md 엔트리 템플릿**:
```markdown
## YYYY-MM-DD 세션 N
- Goal: 이 세션의 목표
- Work: 수행한 작업 요약
- Result: 완료 | 진행중 | 차단됨
- Next: 다음 세션에서 할 것
---
```

**교훈**: 자유 형식 문서는 시간이 지나면 반드시 드리프트한다. 템플릿으로 고정하고 "그대로 복사"를 명시해야 일관성 유지.

### 병목 3: 단일 state.md의 병렬 세션 충돌

**증상**: 초안의 `.harness/state.md` 단일 파일 설계

**사용자 지적**: "여러 세션이 동시에 작업되면 state.md 단일 문서로 해결이 안 된다"

**해결**: `.harness/<토픽>/state.md` 구조로 변경. 토픽별 디렉토리 격리.

**교훈**: `building-c-compiler.md`의 "lock 파일 같은 명시적 장치" 원칙을 세션 상태에도 적용. 단일 파일은 단일 세션에서만 동작한다.

### 병목 4: log.md 무한 증가

**사용자 지적**: "10개 이상 쌓이면 아카이브로 넘겨야 한다"

**해결**: archive 규칙 정의 — 10개 초과 시 `archive/<토픽>-log-<날짜>.md`로 이동, log.md에는 최근 10개만 유지.

---

## 5. 최종 구조

### 파일 트리

```
joseph0926/
├── CLAUDE.md                        # 진입점 (~50줄, 목차 패턴)
│   ├→ docs/architecture.md          # 구조, 스택, 데이터 흐름, 캐싱
│   ├→ docs/testing.md               # 3계층 테스트 전략 (Unit/Integration/E2E)
│   └→ docs/conventions.md           # 코드 컨벤션
├── .harness/                        # 세션 상태 관리
│   ├── README.md                    # 운영 규칙 + 템플릿
│   └── <토픽>/state.md, log.md      # 토픽별 격리
├── .claude/settings.json            # hooks (PostToolUse, PreCompact, Stop)
├── scripts/verify.sh                # 전체 검증 (lint+format+typecheck+test+build)
└── .husky/pre-push                  # verify.sh 호출로 강제
```

### 강제 장치 4겹

```
[1] pre-commit (기존)     — typecheck + lint-staged
[2] pre-push (강화)       — db:gen + verify.sh (전체 파이프라인)
[3] CI (강화 예정)        — lint + format + typecheck + test --coverage + build + Playwright
[4] Claude Code hooks     — PostToolUse → auto lint+format (에이전트 수정 시 즉시)
```

---

## 6. 적용한 레퍼런스 원칙 매핑

| 원칙 (출처) | 이 레포에서의 구현 |
|------------|-------------------|
| "AGENTS.md는 짧은 진입점" (harness-engineering.md) | CLAUDE.md 50줄, 상세는 docs/로 라우팅 |
| "반복 규칙 → lint/test로 승격" (harness-engineering.md) | PostToolUse hook으로 lint+format 자동화 |
| "린터를 LLM에게 맡기지 말 것" (웹검색) | hooks에서 eslint+prettier 실행, 에이전트는 신경 안 써도 됨 |
| "progress notes = 세션 브리지" (effective-harnesses.md) | .harness/<토픽>/state.md + log.md |
| "lock 파일로 충돌 방지" (building-c-compiler.md) | 토픽별 디렉토리 격리, 한 토픽 = 한 세션 |
| "테스트 하네스 품질이 병렬화 한계" (building-c-compiler.md) | 3계층 테스트 전략 + CI coverage 게이트 |
| "Async RSC는 vitest 미지원" (nextjs-v16 ref) | Playwright E2E 계층 추가 |
| "clean state를 종료 조건으로" (effective-harnesses.md) | 세션 종료 시 state.md 갱신 + log.md 이력 |
| "컨텍스트 윈도우 관리" (unrolling-the-codex-agent-loop.md) | PreCompact hook → state.md 갱신 알림 |

---

## 7. 이중 안전장치: /harness 스킬

하네스 구조(CLAUDE.md + hooks + .harness/)만으로는 에이전트가 흐름을 이탈할 수 있다.
이를 방지하기 위해 `/harness` 스킬을 범용 워크플로우 강제 장치로 추가했다.

### 문제

| 이탈 패턴 | 하네스 구조만으로 막을 수 있는가 |
|-----------|-------------------------------|
| state.md를 안 읽고 바로 작업 시작 | X — CLAUDE.md에 "읽으세요"라고 써도 강제력 없음 |
| 계획 없이 바로 구현 | X — 에이전트 재량 |
| 태스크 문서 없이 구현 | X — 구조 자체가 없었음 |
| verify.sh를 안 돌림 | △ — pre-push에서 막지만 push 전까지는 자유 |
| 세션 종료 시 state.md/log.md 미갱신 | △ — Stop 훅이 알림만 하고 차단하지 않음 |

### 해법: 7-Gate 워크플로우 스킬

`~/.claude/skills/harness/SKILL.md`로 범용 스킬 생성.
`.harness/`가 있는 어떤 레포에서든 `/harness <토픽>`으로 호출.

```
ENTRY → SCOPE → PLAN → TASK → WORK → VERIFY → EXIT
```

각 게이트의 조건 미충족 시 "⛔ [GATE] 사유" 메시지와 함께 차단.

### 새로운 요소: 태스크 문서

계획(PLAN) 승인 후, 구현(WORK) 전에 태스크 문서 작성을 강제:

```
.harness/<토픽>/tasks/<NNN>-<이름>.md
```

태스크 문서에는 Scope(변경 파일), Steps(실행 단계), Acceptance Criteria(검증 기준)가 필수.
이 문서가 있어야:
- compact 후에도 정확한 복귀 가능 (Steps의 `[x]` 상태로 어디까지 했는지 파악)
- 구현 범위 드리프트 방지 (Scope에 명시된 파일만 변경)
- 검증 기준이 사전에 정의됨 (VERIFY 게이트에서 Acceptance Criteria 하나씩 확인)

### 강제 장치 총 정리 (5겹)

```
[1] pre-commit (husky)        — typecheck + lint-staged
[2] pre-push (husky)          — db:gen + verify.sh (전체 파이프라인)
[3] CI (GitHub Actions)       — lint + format + typecheck + test + build
[4] Claude Code hooks         — PostToolUse → auto lint+format
[5] /harness 스킬             — 7-Gate 워크플로우 강제 (차단 수준)
```

1~4는 "코드 품질" 강제, 5는 "작업 프로세스" 강제.

---

## 8. 다음 단계 (미구현)

| 항목 | 상태 | 비고 |
|------|------|------|
| Playwright 설치 + config | 미착수 | Phase 2 |
| E2E 테스트 작성 (admin CRUD) | 미착수 | Phase 2 |
| CI coverage 게이트 | 미착수 | `test:ci --coverage` 추가 |
| CI Playwright 단계 | 미착수 | Playwright 안정화 후 |
| 비주얼 리그레션 테스트 | 미착수 | Phase 3 |
| `'use cache'` 마이그레이션 | 미착수 | Next.js 16 안정화 후 |

---

## 로컬 적용 포인트

다른 프로젝트에 하네스를 도입할 때:

1. **문서 내용을 먼저 확정**한다. 파일 트리만 정의하면 "빈 문서 라우팅" 문제가 발생한다.
2. **테스트 전략은 프레임워크 제약부터 확인**한다. "vitest로 다 된다"는 가정이 Async RSC에서 깨졌다.
3. **템플릿으로 포맷을 강제**한다. 자유 형식 세션 상태는 세션이 쌓일수록 파싱이 어려워진다.
4. **hooks로 린터를 자동화**한다. 에이전트에게 스타일 규칙을 "외우라"고 하면 비효율적이고 불안정하다.
5. **세션 상태는 토픽별로 격리**한다. 단일 파일은 병렬 세션에서 충돌한다.
6. **강제성은 겹겹이** 쌓는다. verify.sh만으로는 부족하고, pre-push + CI + hooks까지 있어야 회피 불가능.
7. **프로세스 강제는 스킬로** 한다. hooks는 코드 품질을 강제하고, 스킬은 작업 프로세스(계획→태스크→구현→검증)를 강제한다.
8. **태스크 문서는 compact 생존 장치**다. plan mode 계획은 compact 시 유실되지만, 태스크 문서 파일은 남는다.
