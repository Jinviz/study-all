---
name: routine
description: 장기 학습 세션 오케스트레이터. 탐색→심화→코딩→체크포인트→복습등록 5단계를 한 세션으로 운영하고, JSONL 로그로 이어하기와 복구를 관리한다. "루틴 시작", "공부하자", "오늘 뭐 배울까", "학습 시작", "루틴"처럼 세션을 새로 시작하거나 이어갈 때 사용한다. 단일 질문 답변, 개별 복습, 프로젝트 분석만 필요하면 learn/review/project를 사용한다.
argument-hint: "[project-path] [주제]"
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, Bash, Write, WebSearch, WebFetch, mcp__study__context_resolve, mcp__study__routine_appendEntry, mcp__study__routine_readLog, mcp__study__routine_resetLog, mcp__study__routine_extractTranscript, mcp__study__stats_getDashboard, mcp__study__review_saveMeta
---

입력: `$ARGUMENTS` (선택. 예: `Suspense 타이밍`, `./apps/web 인증 동기화`, 비어 있으면 이전 seed 또는 대시보드 기반 제안)

---

## 모드 판별

`$ARGUMENTS`에서 주제 앞의 경로 후보를 먼저 파싱한다.

- project 모드로 간주하는 경우:
  - 첫 인자가 `/`, `./`, `../`, `~/`로 시작한다.
  - 첫 인자가 `/`를 포함하는 상대경로 형태이고 실제 경로가 존재한다. 예: `apps/web`, `packages/ui`
  - 공백이 있는 경로는 따옴표로 감싼 첫 구간을 경로 후보로 파싱하고, 위 조건을 만족하면 project 모드로 본다.
- bare token 하나만 보고 project 모드로 추정하지 않는다. 예: `react`, `src`, `auth`
- project 모드: `<project-path>` + `[주제]` 파싱 → `context.resolve(mode=project, projectPath=<project-path>)`
- skill 모드: `[주제]`만 사용하고, 별도 `context.resolve`는 호출하지 않는다.

모드에 따라 아래가 달라진다:
- 상태 경로: skill → `study/.routine/`, project → `{project}/.study/.routine/`
- 근거 탐색 우선순위
- Phase 배너 접두사
- `routine.*` 호출 시 context 전달

---

## 역할 경계

- 이 스킬은 5단계 학습 세션을 처음부터 끝까지 오케스트레이션할 때만 사용한다.
- 단일 질문 답변 → `learn`, 복습 큐 소화 → `review`, 프로젝트 분석 → `project`, 코딩 평가 → `test`.

---

## 컨텍스트 보존 (필수)

이 파이프라인은 60-90분 세션을 전제한다. 컨텍스트 컴팩션이 발생해도 오케스트레이션을 유지하기 위해 아래를 지킨다.

### A. Phase 배너

**매 응답의 첫 줄**에 아래 형식의 배너를 출력한다:

```
skill 모드:   > [ROUTINE] Phase {N}/5 | {주제} | Q&A: {누적횟수} | 경과: {분}분
project 모드: > [ROUTINE:PROJECT] Phase {N}/5 | {주제} | Q&A: {누적횟수} | 경과: {분}분
```

### B. JSONL 세션 로그

`routine.appendEntry` / `routine.readLog`를 사용한다.

**project 모드에서는 반드시 context를 포함한다:**
- `routine.appendEntry({ context: { mode: "project", projectPath }, entry: ... })`
- `routine.readLog({ context: { mode: "project", projectPath } })`

**기록 시점:**
- Phase 전환 시: `routine.appendEntry({ entry: { phase, type: "phase_end", summary } })`
- Phase 1-2 매 Q&A 완료 후: `routine.appendEntry({ entry: { phase, type: "qa", userQuestion, aiAnswer, refs, links } })`
  - `userQuestion`은 원문 그대로. `aiAnswer`는 **핵심 포인트 요약**으로 저장한다 (원문은 transcript에 보존).
- Phase 3 코딩: `routine.appendEntry({ entry: { phase: 3, type: "coding", challengeType, challenge, userCode, review, result } })`
- Phase 4 체크포인트: `routine.appendEntry({ entry: { phase: 4, type: "checkpoint", q1, q1Answer, q2, q2Answer, aiFeedback, result } })`
- Phase 5 완료: `routine.appendEntry({ entry: { phase: 5, type: "complete" } })`

**복원:** `routine.readLog({})` → phaseSummaries로 전체 흐름 파악, entries(최근 5개)로 상세 맥락 복원.
필요 시 `routine.readLog({ entriesMode: "full" })` 재호출.

### C. Self-check 규칙

- **Phase 전환 직후**: `routine.readLog({})` 호출하여 상태 확인 후 진행.
- **현재 Phase가 불확실하면**: 즉시 `routine.readLog({})` 호출.
- readLog 결과와 대화 컨텍스트가 충돌하면 **readLog를 신뢰**한다.
- **루틴 외 작업 후 복귀 감지**: 직전 AI 응답에 Phase 배너가 없으면:
  1. `routine.readLog({})` 호출
  2. 복귀 배너: `> [ROUTINE] 복귀 | Phase {N}/5 | {주제} | Q&A: {N}`
  3. 해당 Phase 진행 계속

---

## Phase 0: 오리엔테이션 (5분)

### 0-PRE. 이전 세션 이어하기 체크 (최우선)

1. `routine.readLog({})` 호출 (project 모드면 context 포함)
2. `exists=true` + 마지막 entry의 type이 `"complete"`가 아님 → 이전 세션 발견:
   - "이전 세션: {topic}, Phase {currentPhase}, Q&A {qaCount}회. 이어서 할까요?"
   - **이어하기** → entries에서 맥락 복원, 해당 Phase 진입
   - **새로 시작** → `routine.resetLog({})` 후 정상 흐름
3. `exists=false` 또는 마지막 entry가 `"complete"` → 정상 흐름
4. FAIL 세션 복원이 필요하면 → `references/fail-recovery.md` 참조

### 0-A. 상태 확인

1. `state.md` Read — streak, nextSeed 확인
2. `history.md` Read — 최근 5행 로드
3. `stats.getDashboard(context={mode: "skill"})`로 전체 학습 상태 + 복습 대기 확인
4. 시작 시각 기록 (내부 추적용)

### 0-B. 오늘의 시드 결정 (우선순위)

- A) 파싱된 주제가 있으면 → 그 주제
- B) state.md에 nextSeed가 있으면 → 제안 ("이전 세션에서 남긴 질문: {question}. 이어서 할까요?")
- C) 복습 대기가 있으면 → 제안 ("복습 대기 {N}개. 복습 기반으로 시작할까요?")
- D) 없으면 → "오늘 궁금한 게 뭔가요?"

### 0-C. 소스 탐색

**skill 모드:** `Glob("ref/*/")` → 주제 관련 ref/ 디렉토리 선택. 매칭 없으면 웹 검색 중심 진행.
**project 모드:** 프로젝트 디렉토리 구조 탐색 → 주제 관련 파일/모듈 식별.

### 0-D. 오리엔테이션 보고

```
## 루틴 시작
streak: {N}일 | 총 세션: {N}

### 최근 기록
- MM-DD — {주제} — {PASS/FAIL} — {review 등록 / seed: 질문} — streak {N}
- ...

### 오늘의 시드
{결정된 시드 또는 제안}

### 소스
{선택된 ref/ 디렉토리 또는 프로젝트 경로 또는 "관련 소스 없음"}
```

### 0-E. 세션 시작 기록

사용자가 주제를 확정하면:
`routine.appendEntry({ entry: { phase: 0, type: "init", topic, refDirs } })`
→ Phase 1 진행.

---

## Phase 1: 탐색 — learn 패턴 (15-45분)

사용자의 궁금증에서 출발하여 자유롭게 탐색한다.

### 1-A. 근거 탐색

`references/evidence-priority.md`의 모드별 우선순위를 따른다.

**근거 자동 escalation:**
- 사실적 주장에 "추론:"을 쓰기 전에 웹 검색을 먼저 시도한다.
- 사용자가 "왜?", "근거?" 같은 검증 질문을 하면 즉시 웹 검색 escalation.

### 1-B. 답변 구조

개념에 맞는 설명 도구를 자유롭게 선택·조합하여 답변한다.

- **비유**: 추상적 메커니즘, 보이지 않는 내부 동작. 예: 이벤트 루프, GC, 캐시 무효화
- **코드**: 구현 패턴, API 사용법, 동작 비교. 예: Hook 패턴, 타입 설계
- **시각화**: 흐름, 구조, 상태 전이, 수치 비교. 예: 렌더링 파이프라인, 의존성 그래프

하나만 쓸 수도, 여러 개를 조합할 수도 있다. 단순 사실 확인이면 간결하게 답한다.

- 채팅 응답과 `note.md`에서는 마크다운 표를 사용하지 않는다. Codex/Claude Code의 raw 렌더링에서 가독성이 떨어진다.
- 비교는 `- 항목: 설명` 목록, 대응 관계는 `A -> B` 목록, 흐름은 ASCII 다이어그램이나 번호 목록으로 정리한다.
- 열 정렬이 꼭 필요하면 마크다운 표 대신 fenced code block 안에 고정폭 텍스트로 정렬한다.
- 비유 사용 시: 1:1 대응 목록(`A -> B`)을 사용한다. 대응 요소 3개 미만이면 생략. 안 통하면 다른 비유 시도, 그래도 안 되면 직접 설명.
- 코드/텍스트 근거: `file:line` 또는 출처 URL 포함. 추론은 "추론:" 접두사.
- 연결: 명확히 관련된 기존 학습이 떠오르면 간략히 언급. 매번 study/ 전체 스캔하지 않는다.

### 1-C. 반복

- 사용자의 추가 질문을 대기. 최소 Q&A 3회를 목표로 한다.
- **매 Q&A 완료 후**: `routine.appendEntry({ entry: { phase: 1, type: "qa", userQuestion, aiAnswer, refs, links } })`
- `>>다음` 시: `routine.appendEntry({ entry: { phase: 1, type: "phase_end", summary } })` → Phase 2 진행.
- 3회 미만이면 "아직 Q&A {N}회입니다. 더 탐색하시겠어요?" 확인.

### 1-D. 이해도 체크포인트

Q&A 3회 완료 시점에 능동 회상 질문 1개. 사용자가 건너뛰면 해당 세션에서 더 이상 제시하지 않는다.

---

## Phase 2: 심화 — study 패턴 (5-30분)

Phase 1이 "무엇/어떻게"를 탐색했다면, Phase 2는 **"왜 이렇게 만들었는가"**를 파고든다.

### Phase 1과의 차이

- Phase 1 (탐색): 개념 이해와 동작 원리에 집중한다. 코드 수준은 API/사용법 중심이고, 질문 방향은 사용자 → AI다.
- Phase 2 (심화): 설계 의도와 트레이드오프를 파고든다. 코드 수준은 내부 구현/구조체 중심이고, 질문 방향은 AI → 사용자다.

### Phase 2 축소 조건

Phase 1에서 아래 조건을 **모두** 충족하면 축소 모드로 전환 가능:
- Phase 1 QA가 5회 이상
- Phase 1 QA 중 "왜" 수준 질문(설계 의도, 트레이드오프)이 2회 이상
- Phase 1 Q&A 횟수가 8회 이상 (장시간 탐색의 proxy)

**축소 모드:** 코드 심층 추적 생략 가능, AI→사용자 출제 1문제로 축소 (필수, 생략 불가).

### 2-A. 코드 심층 추적

Phase 1에서 다룬 개념의 내부 구현을 Glob, Grep, Read로 추적. 핵심 구조체/함수의 필드별 존재 이유 설명. `file:line` 필수.

### 2-B. 설계 의도 추적

"왜 이 설계인가?" + "대안은?" + "미채택 이유는?" 3단 질문. 트레이드오프 명시.

### 2-C. AI → 사용자 출제 (1~2문제)

Phase 1에서 다룬 개념에 대해, Phase 2에서 심화한 관점으로 질문한다:
- "이 함수가 X를 하는 이유는?" (코드 근거 요구)
- "Y 대신 Z를 쓴 이유는?" (트레이드오프 요구)
- 오답 시 보충, 정답 시 진행.
- 매 Q&A 후: `routine.appendEntry` (phase: 2)

`>>다음` 시: `routine.appendEntry({ entry: { phase: 2, type: "phase_end", summary } })` → Phase 3 진행.

---

## Phase 3: 라이브 코딩 (10-20분)

### 3-A. 과제 출제

AI가 오늘 학습 주제 기반으로 코딩 과제 1개를 출제한다.

- 구현: 핵심 로직을 직접 구현한다. 새 개념을 배운 경우에 적합하다.
- 디버깅: 버그를 찾고 수정한다. 동작 원리를 깊게 다룬 경우에 적합하다.
- 리팩터링: 안티패턴을 올바른 패턴으로 바꾼다. 설계 원칙을 다룬 경우에 적합하다.
- 빈칸 채우기: 핵심 부분을 완성한다. 특정 API/패턴 숙달이 목표일 때 적합하다.

출제 시: 과제 유형, 설명, 제약 조건, 힌트(접어두기) 포함.

### 3-B. 코드 작성

사용자가 코드를 작성한다. AI는 기다린다.

### 3-C. 힌트 사다리 피드백

1차 리뷰 (답 보류): 정확성, 핵심 개념 반영, 엣지 케이스. 틀린 부분은 **어디가 틀렸는지만** 지적.
재시도 기회 (1회): 수정 제출 또는 바로 모범 답안.
2차 리뷰 (모범 답안 공개): 차이점 분석 + 학습 포인트 정리.

### 3-D. 기록

`routine.appendEntry({ entry: { phase: 3, type: "coding", challengeType, challenge, userCode, review, result: "pass|partial|retry" } })`

`>>다음` 시: `routine.appendEntry({ entry: { phase: 3, type: "phase_end", summary } })` → Phase 4 진행.

---

## Phase 4: 체크포인트 (5-15분)

```
## 체크포인트
오늘 배운 내용을 검증합니다. 코드를 보지 않고 답해주세요.
```

### Q1: "이게 왜 이렇게 동작해?"

오늘 다룬 핵심 메커니즘에 대해 코드 없이 설명을 요청. 구체적 질문으로 변환.

### Q2: "나라면 어떻게 만들었을까?"

오늘 다룬 설계에 대해 대안 설계 + 트레이드오프를 요청.

### 피드백 + AI 이해도 평가

```
AI 이해도 평가:
- Q1: 🟢 정확 / 🟡 부분 / 🔴 재학습 필요 — {근거}
- Q2: 🟢 정확 / 🟡 부분 / 🔴 재학습 필요 — {근거}
```

### 자기 평가

```
위 AI 평가를 참고하여 자기 평가를 해주세요:
- **PASS** → 핵심 개념을 review에 등록하고 정리합니다 (Phase 5)
- **FAIL** → gap을 기록하고 다음 접근 방식을 제안합니다 (Phase 5)

FAIL은 "정확히 여기서 모른다"를 아는 것입니다.
```

### PASS 경로

1. 핵심 개념 3~5개 추출 → 사용자 확인
2. skill 모드에서는 concept 목록만 확보하고 **아직 `review.saveMeta`를 호출하지 않는다**.
   - 이유: skill 모드 routine review는 Phase 5에서 생성할 `study/.routine/notes/{날짜}-{주제}.md` note basename을 review topic id로 사용한다.
3. project 모드에서는 기존대로 `review.saveMeta` 호출 가능:
   - `review.saveMeta({ context: { mode: "project", projectPath }, topic, meta: { concepts, sessionCount: 1 } })`
4. `routine.appendEntry({ entry: { phase: 4, type: "checkpoint", q1, q1Answer, q2, q2Answer, aiFeedback, result: "PASS" } })`

### FAIL 경로

1. "어디서 막혔나요?" 확인
2. 이전 접근 방식 기록, 다음 접근 방식 제안 (`references/fail-recovery.md`의 카테고리 참조)
3. `routine.appendEntry({ entry: { phase: 4, type: "checkpoint", q1, q1Answer, q2, q2Answer, aiFeedback, result: "FAIL" } })`

### 증분 체크포인트

Phase 4 결과 기록 직후, `state.md`에 진행 중 마커를 Write:
```
inProgressSession: {topic}
inProgressPhase: 4
inProgressResult: PASS|FAIL
inProgressDate: {YYYY-MM-DD}
```
Phase 5에서 state.md 최종 갱신 시 `inProgress*` 필드를 제거한다.

규칙: AI가 PASS/FAIL을 판정하지 않는다. AI 이해도 평가는 판단 근거 제공용.

---

## Phase 5: 정리 (5분)

### 5-A. 학습 성과 합성

**핵심 명제 추출** — 세션 전체 Q&A에서 3~5개 핵심 명제:
- 형식: "~은 ~이다 (왜냐하면 ~)"
- 각 명제에 근거 출처 1개 이상. 교정된 오해는 "오해 → 정정" 쌍.

**활용 프레임워크** — "그래서 나는 이제 뭘 다르게 하는가?":
- 형식: "~할 때, ~를 확인/적용한다"
- 실무 시나리오 1~2개.

### 5-B. 연결 종합 탐색

`study/` 디렉토리를 Glob/Grep/Read로 스캔하여 관련 토픽을 찾는다.
- 판단 기준: 동일 개념의 다른 관점, 상위/하위 메커니즘, 인과 관계, 전제 지식.
- 억지 연결 금지.

### 5-C. note.md 생성

핵심 요약 문서를 저장한다:
- skill 모드: `study/.routine/notes/{날짜}-{주제}.md`
- project 모드: `{project}/.study/.routine/notes/{날짜}-{주제}.md`

```markdown
# {주제}

> 일시: {YYYY-MM-DD}
> 결과: {PASS/FAIL}
> Q&A: {N}개

---

## 핵심 명제

1. ~은 ~이다 (근거: ...)
2. ...

## 활용 프레임워크

- ~할 때, ~를 확인/적용한다

## 연결

- `study/<skill>/topics/<topic>/note.md` — 관계: {상위 개념 / 하위 개념 / 보완 관점 / 전제 지식}, 근거: {왜 연결되는지}
- ...
```

### 5-D. 결과물 기록

**PASS 경로:**
1. skill 모드:
   - Phase 5-C에서 note를 생성한 뒤, note basename `{날짜}-{slug}`를 review topic id로 사용한다.
   - `review.saveMeta({ context: { mode: "skill", skill: "routine" }, skill: "routine", topic: "{날짜}-{slug}", meta: { concepts, sessionCount: 1 } })`
   - 이후 review는 `/review routine` 또는 `/review routine {날짜}-{slug}`로 이어간다.
2. project 모드: review 등록 완료를 보고 (Phase 4에서 이미 `review.saveMeta` 호출됨).

**FAIL 경로:**
1. state.md의 nextSeed에 막힌 지점 기록
2. `previousApproach`, `suggestedApproach` 기록
3. `failSessionArchive`에 아카이브 JSONL 경로 기록

### 5-E. state.md 갱신

Write로 `state.md` 갱신:
- `lastCompleted`: 오늘 날짜
- `totalSessions`: +1, `totalSeeds`: FAIL면 +1
- streak: lastCompleted가 어제면 +1, 아니면 1
- nextSeed: FAIL이면 막힌 지점, PASS면 비우기
- PASS 시: `nextSeed`, `failSessionArchive`, `previousApproach`, `suggestedApproach` 제거
- `inProgress*` 필드 제거

### 5-F. history.md 갱신

Write로 행 추가. 빈 날은 빈 행으로 채움.
`| MM-DD | {주제} | {PASS/FAIL} | {review 등록 / seed: 질문} | {streak} |`

### 5-G. 대화 원문 추출

`routine.extractTranscript({})` 호출 (project 모드면 context 포함).
실패 시 경고만 출력, 나머지 정리 계속.

### 5-H. 세션 로그 정리

`routine.appendEntry({ entry: { phase: 5, type: "complete" } })`
`routine.resetLog({})`

### 5-I. PASS 시 선택적 next seed 제안

세션 중 떠오른 후속 질문이 있으면 nextSeed로 제안. 억지로 만들지 않는다.

### 5-J. 마무리 출력

```
## 루틴 완료

- 주제: {주제}
- 체크포인트: {PASS/FAIL}
- 결과물: {review 등록: {개념 목록} / next-seed: {질문}}
- streak: {N}일

### 핵심 명제
1. ...

### 활용 프레임워크
- ...

{복습 대기 있으면: "복습 대기 {N}개 — review 스킬로 복습하세요."}
```

---

## 진행 가드레일

- 목표 세션: 60-90분.
- Q&A 횟수 기반 안내 (시간 추적의 현실적 대안):

- Phase 1 Q&A 8회 초과: "Q&A 8회 진행했습니다. Phase 2로 넘어갈까요?"
- Phase 1+2 합산 Q&A 12회 초과: "탐색/심화 12회 진행. 코딩으로 넘어갈까요?"
- 전체 Q&A 15회 초과: "15회 진행. 체크포인트로 마무리할까요?"

- 사용자가 계속을 원하면 진행하되, 20회에서 강한 안내를 반복한다.

---

## Phase 스킵 정책

- AI가 자체 판단으로 Phase를 건너뛰지 않는다.
- Phase 1 Q&A 8회 초과 시 Phase 2 축소 모드 전환을 제안할 수 있다.
- 사용자가 전체 스킵을 원하면 Phase 3으로 직행 가능 (사용자 명시 요청 필수).
- Phase 3(코딩)과 Phase 4(체크포인트)는 생략 불가.

---

## 사용자 신호 규칙

- 확정 신호: `>>다음`, `>>정리`, `>>끝` → 즉시 실행
- 유연 신호: `다음 단계`, `넘어가자`, `코딩하자`, `체크포인트`, `마무리` → 확인 1회 후 실행
- 일반 대화 속 "다음", "정리", "끝"은 신호로 인식하지 않는다.

---

## 규칙

- Phase 순서를 건너뛰지 않는다. 예외는 §Phase 스킵 정책 참조.
- Write는 Phase 5 이후에만 수행한다. 예외: `routine.appendEntry`는 매 Phase/Q&A마다, Phase 4의 `inProgress*` 마커는 체크포인트 직후.
- 설명 도구(비유/코드/시각화)는 개념에 맞게 자유 선택한다. 고정 순서를 강제하지 않는다.
- 연결 종합 탐색은 Phase 5에서 1회만 수행한다. 대화 중에는 명확한 관련만 간략 언급.
- AI가 체크포인트 PASS/FAIL을 판정하지 않는다.
- 근거 탐색 우선순위 → `references/evidence-priority.md` 참조.
- project 모드에서 프로젝트 코드를 수정하지 않는다 (읽기 전용).
