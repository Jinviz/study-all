# Research → Reference 매핑

research/ 소스와 스킬 reference 파일의 대응 관계. sync-references 스킬이 이 파일을 읽어 동기화 대상을 결정한다.

## 소스 구조

모든 research 주제는 하위 디렉토리별 analytics.md를 가진다:
```
research/{topic}/{subtopic}/analytics.md
```
매핑은 디렉토리 단위(`research/{topic}/`)로 지정하고, 스킬은 `research/{topic}/*/analytics.md` glob으로 하위 전체를 읽는다.

## 매핑 테이블

| Research 디렉토리 | 스킬 | Reference 파일 | 형식 |
|---|---|---|---|
| `research/react/` | code-write | `references/react.md` | DO/DON'T |
| `research/react/` | code-review | `references/react.md` | 체크리스트 |
| `research/react-query/` | code-write | `references/react-query.md` | DO/DON'T |
| `research/react-query/` | code-review | `references/react-query.md` | 체크리스트 |
| `research/typescript/` | code-write | `references/typescript.md` | DO/DON'T |
| `research/typescript/` | code-review | `references/typescript.md` | 체크리스트 |
| `research/architecture/` | code-write | `references/architecture.md` | DO/DON'T |
| `research/architecture/` | code-review | `references/architecture.md` | 체크리스트 |
| `research/zod/` | code-write | `references/zod.md` | DO/DON'T |
| `research/zod/` | code-review | `references/zod.md` | 체크리스트 |
| `research/vite/` | code-write | `references/vite.md` | DO/DON'T |
| `research/vite/` | code-review | `references/vite.md` | 체크리스트 |
| `research/zustand/` | code-write | `references/zustand.md` | DO/DON'T |
| `research/zustand/` | code-review | `references/zustand.md` | 체크리스트 |
| `research/test/` | test-strategy | `references/strategy.md` | 전략 가이드 |
| `research/test/` | test-strategy | `references/vitest.md` | 도구 패턴 |
| `research/test/` | test-strategy | `references/playwright.md` | 도구 패턴 |
| `research/uiux/` | uiux-review | `references/ux-principles.md` | 원칙 |
| `research/uiux/` | uiux-review | `references/animation.md` | 체크리스트 |
| `research/uiux/` | uiux-review | `references/design.md` | 체크리스트 |

## 매핑 제외 (동기화 대상 아님)

| 항목 | 이유 |
|---|---|
| `research/claude-code/` | 메타 정보 (Claude Code 자체 설정). 스킬 작성 패턴의 원본이지 코드 패턴이 아님 |
| `research/codex/` | 아직 스킬에 반영할 reference 없음 |
| `code-write/references/debug-mode.md` | 스킬 고유 기능. research 소스 없음 |
| `test-strategy/references/debug-mode.md` | 스킬 고유 기능. research 소스 없음 |

## 형식 설명

### DO/DON'T (code-write)

```markdown
## 섹션명

**DO:**
- 패턴 설명. 부가 조건이 있으면 한 줄로.

**DON'T:**
- 안티패턴 설명.
```

### 체크리스트 (code-review)

```markdown
## 도메인명

| 점검 항목 | 위반 시 | 중요도 |
|---|---|---|
| 조건/규칙 | 발생하는 문제 | CRITICAL/WARNING/INFO |
```

### 전략 가이드 (test-strategy)

제목 + 판단 기준표 + 예시 구조. 해당 reference의 기존 패턴을 따른다.

### 도구 패턴 (test-strategy: vitest, playwright)

도구별 설정/사용법/팁. 해당 reference의 기존 패턴을 따른다.

### 원칙 (uiux-review)

UX 원칙 + 적용 기준. 해당 reference의 기존 패턴을 따른다.

## 매핑 추가 방법

새 research 주제가 추가되면:

1. 이 테이블에 행 추가
2. 형식 결정 (기존 형식 중 선택 또는 신규 정의)
3. 대상 스킬의 SKILL.md reference 라우팅 테이블에도 행 추가
