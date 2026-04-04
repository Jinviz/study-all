---
name: test-strategy
description: "research/ 기반으로 프론트엔드 테스트 전략을 설계하고 테스트 파일을 작성한다. 기능/컴포넌트/페이지의 테스트 계획, 테스트 레벨 선택(unit/component/integration/e2e), mock 전략, 테스트 파일 초안을 만든다. '테스트 짜줘', '테스트 전략', '이거 어떻게 테스트해', '테스트 코드 작성', 'vitest로 테스트', 'e2e 테스트', 'msw 핸들러' 등 테스트 설계·작성이 목적인 요청에 사용한다. 코드 리뷰, 코드 작성, UI/UX 점검에는 사용하지 않는다."
allowed-tools: Read, Glob, Grep, Write, Edit, Bash, Agent
---

# Test Strategy — research 기반 테스트 설계·작성

research/test/에 축적된 원칙과 도구별 패턴을 적용하여 테스트를 설계하고 작성한다 (research-guided). reference에 규칙이 있는 영역은 반드시 reference를 따른다. reference가 다루지 않는 영역(예: 접근성 테스트 도구, CI 환경 설정, 특정 라이브러리 고유 API)은 일반 지식으로 보충하되, reference 규칙과 충돌하지 않아야 한다.

## When To Use

- 기능/컴포넌트/페이지의 테스트 전략을 잡을 때
- 테스트 파일을 새로 작성하거나 기존 테스트를 개선할 때
- mock 전략(MSW 핸들러, vitest mock)을 설계할 때
- e2e 테스트(Playwright)를 작성할 때

## 디버그 모드

`--debug` 인자 또는 요청에 "디버그 모드"가 포함되면 활성화된다. 상세 규칙은 `references/debug-mode.md` 참조.

## When Not To Use

- 프로덕션 코드 작성만 요청할 때 → `code-write`
- 기존 코드 리뷰만 요청할 때 → `code-review`
- UI/UX 점검만 요청할 때 → `uiux-review`

## Workflow

### 1. 대상 파악

테스트 대상에서 다음을 추출한다:
- 무엇을 테스트하는가 (컴포넌트, 훅, API 호출, 페이지 플로우, 유틸 함수)
- 핵심 리스크는 무엇인가 (사용자에게 보이는 어떤 행동이 깨지면 안 되는가)
- 기존 테스트가 있는가 (확장 vs 신규)

### 2. 관련 reference 읽기

요청에 해당하는 reference만 선택적으로 읽는다.

| 요청 키워드 | 읽을 reference |
|------------|---------------|
| 테스트 전략, 레벨 선택, mock 설계, 포트폴리오 | `references/strategy.md` |
| vitest, unit 테스트, component 테스트, msw 핸들러 | `references/vitest.md` |
| e2e, playwright, 브라우저 테스트, 인증 플로우 | `references/playwright.md` |
| `--debug`, 디버그 모드 | `references/debug-mode.md` |

전략 판단이 필요하면 항상 `strategy.md`를 먼저 읽는다. 도구 선택은 전략 판단 후에.
디버그 모드 활성 시 `references/debug-mode.md`를 반드시 읽는다 (다른 reference와 함께).

### 3. 전략 설계

reference의 판단 기준으로 테스트 전략을 결정한다:

#### 레벨 선택
| 대상 | 기본 레벨 |
|------|----------|
| 순수 함수, reducer, validator, formatter | unit (vitest, node) |
| 단일 UI 컴포넌트 (props/events/states) | component (vitest, jsdom) |
| 복수 컴포넌트 + router + store + API | integration (vitest, jsdom + msw) |
| 인증, 다중 페이지, 퍼시스턴스, 서버 전용 로직 | e2e (playwright, real browser) |

#### Mock 전략
| 우선순위 | 방식 |
|---------|------|
| 1순위 | real — 실제 로직 사용 (가능하면) |
| 2순위 | fake — 제어 가능한 대체 (memfs, 인메모리 DB) |
| 3순위 | MSW — HTTP 경계에서 네트워크 mock |
| 4순위 | vi.mock — 내부 함수 mock (최후 수단) |

모호하면 사용자에게 질문한다. "이 기능에서 가장 깨지면 안 되는 행동이 뭔가요?"

### 4. 테스트 작성

reference 패턴을 적용하여 테스트 파일을 작성한다.

작성 원칙:
- reference에 규칙이 있으면 반드시 따른다 (DO 적용, DON'T 위반 금지)
- **reference 밖 영역** (접근성 테스트 도구, CI 설정, 특정 라이브러리 고유 API 등 reference가 다루지 않는 기술): 일반 지식으로 보충한다. 단, reference 규칙과 충돌하면 reference가 이긴다. 적용 패턴 섹션에 "일반 지식" 출처를 명시한다
- 관찰 가능한 사용자 행동을 테스트한다 (구현 세부사항 X)
- 시맨틱 셀렉터 우선: `getByRole` > `getByLabelText` > `getByTestId` > CSS
- 조건부 대기 사용 (sleep/timeout 금지)
- 좁은 assertion — 하나의 불변식에 집중
- 각 테스트는 독립 실행 가능 (`it.only`로 통과)
- MSW는 baseline 핸들러 + per-test override 패턴

#### 패턴 추적 주석 (디버그 모드 전용)

디버그 모드가 활성화된 경우에만 적용한다. 비활성 시 건너뛴다.
주석 형식·밀도·파일 타입별 문법은 `references/debug-mode.md` 참조.

### 5. 검증 실행

테스트 작성 후 실제로 실행한다.

```
검증 체크리스트:
- [ ] 테스트 실행 (vitest run / playwright test)
- [ ] 모든 테스트 통과
- [ ] 독립 실행 확인 (it.only 또는 --grep)
- [ ] 패턴 점검: reference DO/DON'T 준수 확인
```

**피드백 루프**: 실패 시 에러를 읽고 수정한 뒤 재실행. 통과 전 완료 선언 금지.

프로젝트에 테스트 러너가 없으면 기록하고 패턴 점검만 수행한다.

### 6. 패턴 점검

검증 통과 후, 적용한 reference 패턴을 기록한다:
- 어떤 패턴을 적용했는가 (reference 출처 명시)
- 위반한 DON'T가 없는가
- 판단 근거가 research에 있는가

디버그 모드에서는 `// @pattern` 주석이 인라인에 남아 있으므로, 주석과 대조하며 점검한다. 상세 점검 기준은 `references/debug-mode.md` 참조.

점검 결과를 변경 요약에 포함한다.

### 7. 마무리 정리 (디버그 모드 전용)

디버그 모드가 비활성이면 이 단계를 건너뛴다.
검증과 패턴 점검 통과 후, 추적 주석을 제거한다. 절차는 `references/debug-mode.md` 참조.

## Output Format

```
## 테스트 전략 요약
[대상] → [레벨] + [mock 방식]

## 적용 패턴
- [reference 출처]: [적용한 패턴]
- ...

## 테스트 파일
- 파일:라인 (+N, -N)

## 검증
[실행한 명령과 결과]

## 리스크/후속
- [있을 경우만]
```

## Notes

- 같은 리스크를 두 레벨에서 중복 테스트하지 않는다. 낮은 레벨에서 충분하면 높은 레벨에서 빼라.
- reference 파일은 research/test/ analytics.md의 압축본이다. 원본이 필요하면 research/ 경로를 직접 읽는다.
- 사용자가 reference 패턴과 다른 방향을 명시하면 사용자 지시를 따르되, 차이점을 알린다.
- reference 밖 영역에서 일반 지식을 사용한 경우, 적용 패턴 섹션에 "[일반 지식]" 출처로 표기한다.
