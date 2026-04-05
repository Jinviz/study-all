---
name: code-write
description: "research/ 패턴을 적용하여 프론트엔드 코드를 작성한다. React 컴포넌트, 훅, React Query 쿼리/뮤테이션, TypeScript 타입 설계, 프론트엔드 아키텍처 등 코드 작성 요청 시 사용한다. '구현해줘', '만들어줘', '작성해줘', '코드 짜줘' 등 코드 생성이 목적인 요청에 사용한다. 코드 리뷰, 테스트 작성, UI/UX 점검만 필요할 때는 사용하지 않는다."
allowed-tools: Read, Glob, Grep, Write, Edit, Bash
---

# Code Write — research 기반 코드 작성

research/에 축적된 패턴을 실제 코드에 적용한다 (research-guided). reference에 규칙이 있는 영역은 반드시 reference를 따른다. reference가 다루지 않는 영역(예: CSS, 서드파티 라이브러리 고유 API)은 일반 지식으로 보충하되, reference 규칙과 충돌하지 않아야 한다.

## When To Use

- React 컴포넌트, 훅, 서버 컴포넌트를 작성할 때
- React Query 쿼리, 뮤테이션, 캐시 전략을 구현할 때
- TypeScript 타입, 제네릭, 인터페이스를 설계할 때
- 프론트엔드 아키텍처 구조(라우트, 레이어 분리)를 잡을 때

## When Not To Use

- 기존 코드 리뷰만 요청할 때 → `code-review`
- 테스트 전략/파일 작성만 요청할 때 → `test-strategy`
- UI/UX 디자인 점검만 요청할 때 → `uiux-review`
- research 내용을 설명하거나 학습할 때 → `socratic`

## 디버그 모드

`--debug` 인자 또는 요청에 "디버그 모드"가 포함되면 활성화된다. 상세 규칙은 `references/debug-mode.md` 참조.

## Workflow

### 1. 요구사항 파악

사용자 요청에서 다음을 추출한다:
- 무엇을 만드는가 (컴포넌트, 훅, 쿼리, 타입, 아키텍처)
- 어떤 기술을 쓰는가 (React, React Query, TypeScript)
- 기존 코드가 있는가 (확장 vs 신규)

### 2. 관련 reference 읽기

요청에 해당하는 reference만 선택적으로 읽는다. 전부 읽지 않는다.

| 요청 키워드 | 읽을 reference |
|------------|---------------|
| 컴포넌트, 훅, RSC, form, action, 렌더링 | `references/react.md` |
| 쿼리, 뮤테이션, 캐시, staleTime, 페이지네이션 | `references/react-query.md` |
| 타입, 제네릭, 인터페이스, narrowing | `references/typescript.md` |
| 라우트, 레이어, 도메인 모델, 플러그인 | `references/architecture.md` |
| 스키마, 검증, z.object, z.string, zod, parse | `references/zod.md` |
| vite, vite.config, build, dev server, HMR, plugin | `references/vite.md` |
| zustand, store, create, useStore, selector, slice, persist | `references/zustand.md` |
| `--debug`, 디버그 모드 | `references/debug-mode.md` |

복수 도메인이 겹치면 모두 읽는다 (예: "React Query 훅을 타입 안전하게" → react-query + typescript).
디버그 모드 활성 시 `references/debug-mode.md`를 반드시 읽는다 (다른 reference와 함께).

### 3. 코드 작성

reference에서 읽은 패턴을 적용하여 코드를 작성한다.

작성 원칙:
- reference에 규칙이 있으면 반드시 따른다 (DO 적용, DON'T 위반 금지)
- 판단이 필요한 지점에서는 reference의 판단 기준을 우선한다
- **reference 밖 영역** (CSS, 서드파티 라이브러리 고유 API 등 reference가 다루지 않는 기술): 일반 지식으로 보충한다. 단, reference 규칙과 충돌하면 reference가 이긴다. 적용 패턴 섹션에 "일반 지식" 출처를 명시한다

#### Mutation 전략 판단

"mutation", "서버 호출", "데이터 변경" 요청이 있을 때 아래 기준으로 결정한다:

| 조건 | 선택 |
|------|------|
| `<form action>`으로 제출하고, 결과를 form state로 받아야 함 | Server Function (`'use server'`) + `useActionState` |
| 캐시 무효화, optimistic update, 재시도 로직이 필요함 | React Query `useMutation` |
| form 제출 + 캐시 무효화 둘 다 필요함 | Server Function에서 mutation 실행 후, 클라이언트에서 `invalidateQueries` |

모호하면 사용자에게 어느 쪽인지 질문한다. 추론으로 건너뛰지 않는다.

#### 패턴 추적 주석 (디버그 모드 전용)

디버그 모드가 활성화된 경우에만 적용한다. 비활성 시 건너뛴다.
주석 형식·밀도·파일 타입별 문법은 `references/debug-mode.md` 참조.

### 4. 검증 실행

코드 작성 후, 실제 검사를 실행한다. 자기 점검만으로 끝내지 않는다.

```
검증 체크리스트:
- [ ] tsc --noEmit (타입 에러 없음)
- [ ] lint 실행 (프로젝트에 설정이 있으면)
- [ ] 관련 테스트 실행 (있으면)
- [ ] 패턴 점검: 적용한 DO / 위반한 DON'T 없는가
```

**피드백 루프**: 검증 실패 시 에러를 읽고 수정한 뒤 다시 검증한다. 검증 통과 전에 완료 선언하지 않는다.

프로젝트에 tsc/lint/test가 없으면 그 사실을 "검증" 섹션에 기록하고, 패턴 점검만 수행한다.

### 5. 패턴 점검

검증 통과 후, 적용한 reference 패턴을 기록한다:
- 어떤 패턴을 적용했는가 (reference 출처 명시)
- 위반한 DON'T가 없는가
- 판단 근거가 research에 있는가

디버그 모드에서는 `// @pattern` 주석이 인라인에 남아 있으므로, 주석과 대조하며 점검한다. 상세 점검 기준은 `references/debug-mode.md` 참조.

점검 결과를 변경 요약에 포함한다.

### 6. 마무리 정리 (디버그 모드 전용)

디버그 모드가 비활성이면 이 단계를 건너뛴다.
검증과 패턴 점검 통과 후, 추적 주석을 제거한다. 절차는 `references/debug-mode.md` 참조.

## Output Format

```
## 변경 요약
[1줄]

## 적용 패턴
- [reference 출처]: [적용한 패턴]
- ...

## 수정 파일
- 파일:라인 (+N, -N)

## 검증
[실행한 명령과 결과]

## 리스크/후속
- [있을 경우만]
```

## Notes

- reference 파일은 research/ analytics.md의 압축본이다. 원본이 필요하면 research/ 경로를 직접 읽는다.
- 새로운 패턴을 발견하면 reference에 추가하지 않는다. research 문서를 수정하지 않는 것과 같은 원칙.
- 사용자가 reference 패턴과 다른 방향을 명시하면 사용자 지시를 따르되, 차이점을 알린다.
- reference 밖 영역에서 일반 지식을 사용한 경우, 적용 패턴 섹션에 "[일반 지식]" 출처로 표기한다.
