---
name: code-review
description: "research/ 규칙 + 일반 코드 품질 두 축으로 프론트엔드 코드를 리뷰한다. React 컴포넌트, 훅, React Query 쿼리/뮤테이션, TypeScript 타입, 프론트엔드 아키텍처 코드를 점검하고 이슈 목록을 출력한다. '리뷰해줘', '점검해줘', '코드 봐줘', '체크해줘', 'PR 리뷰', '코드 검토' 등 기존 코드의 품질 점검이 목적인 요청에 사용한다. PR 번호가 주어지면 gh pr diff로 diff를 직접 가져온다. 코드 작성/생성 요청에는 사용하지 않는다."
allowed-tools: Read, Glob, Grep, Agent, Bash(gh *)
---

# Code Review — research 기반 + 일반 품질 코드 리뷰

두 축으로 이슈를 찾는다:
1. **research/ 규칙**: 이 저장소에서 리서치한 구체적 패턴·체크리스트와 대조
2. **일반 코드 품질**: research/에 없더라도 dead code, 논리 불일치, 접근성, 안티패턴 등 누구나 동의할 수 있는 결함

근거 출처를 구분 표기하므로, 어떤 이슈가 research 규칙 기반이고 어떤 이슈가 일반 판단인지 독자가 바로 알 수 있다.

## When To Use

- 기존 React 컴포넌트, 훅, 서버 컴포넌트를 점검할 때
- React Query 쿼리, 뮤테이션, 캐시 전략 코드를 리뷰할 때
- TypeScript 타입 설계를 검토할 때
- 프론트엔드 아키텍처 구조를 평가할 때
- PR 코드 리뷰를 요청받았을 때 (PR 번호 또는 URL이 주어지면 `gh pr diff`로 diff를 가져옴)

## When Not To Use

- 새 코드 작성이 목적일 때 → `code-write`
- 테스트 전략/파일 작성이 목적일 때 → `test-strategy`
- UI/UX 디자인 점검이 목적일 때 → `uiux-review`
- research 내용을 학습할 때 → `socratic`

## Workflow

### 1. 리뷰 대상 파악

입력 형태에 따라 분기한다:

**파일/디렉토리 지정** → 해당 경로를 직접 읽는다.

**PR 번호 또는 URL** → `gh pr diff <number>` 로 diff를 가져오고, `gh pr diff <number> --name-only`로 변경 파일 목록을 얻는다. diff만으로 맥락이 부족하면 변경 파일 전체를 읽어 주변 코드를 확인한다. `gh` 명령이 실패하면(PR 미존재, 인증 오류 등) 사용자에게 원인을 알리고 "파일/디렉토리 경로를 직접 지정해주세요" 또는 "diff를 붙여넣어 주세요" 대안을 제시한다.

**지정 없음** → 사용자에게 대상을 확인한다.

대상 코드를 읽으며 다음을 식별한다:
- 어떤 도메인이 관련되는가 (React, React Query, TypeScript, Architecture)
- 코드의 역할 (컴포넌트, 훅, 쿼리, 타입, 레이어 구조)
- 파일 간 관계 (import 체인, 데이터 흐름)

### 2. 관련 reference 읽기

식별된 도메인에 해당하는 reference만 선택적으로 읽는다.

| 코드에서 발견 | 읽을 reference |
|-------------|---------------|
| useState, useEffect, 컴포넌트, JSX, RSC, form, action | `references/react.md` |
| useQuery, useMutation, queryKey, cache, staleTime | `references/react-query.md` |
| 타입 선언, 제네릭, interface, narrowing, 타입 단언 | `references/typescript.md` |
| 레이어 구조, 도메인 모델, feature 단위, loader | `references/architecture.md` |
| z.object, z.string, z.enum, zod, parse, safeParse, schema 검증 | `references/zod.md` |
| vite.config, build, dev server, HMR, plugin, optimizeDeps, SSR | `references/vite.md` |
| zustand, store, create, useStore, selector, slice, persist, middleware | `references/zustand.md` |

복수 도메인이 관련되면 모두 읽는다.

### 3. 체계적 리뷰

reference의 체크리스트를 대상 코드에 대입한다.

리뷰는 severity 순으로 진행하되, 이슈마다 근거 출처를 명시한다:

**severity 순서**:
1. CRITICAL — 버그나 심각한 설계 오류 (reference 위반 중심)
2. WARNING — 유지보수성, 성능, 관례 위반 (reference 위반 중심)
3. INFO — 개선 제안 (reference 항목 또는 일반 품질)

**근거 출처 구분**:
- reference 기반: `근거: react.md > 섹션 > 규칙`
- 일반 품질: `근거: 일반 — [구체적 이유]`

일반 품질 이슈(reference에 없는 것)는 INFO로만 보고한다. 대상은:
- dead code / unreachable code — 실행 경로가 없는 코드, 값이 설정되지 않는 state
- 논리 불일치 — 같은 데이터의 다른 소스 사용, 의도와 구현의 불일치
- 접근성(a11y) — `<div onClick>` 등 키보드 접근 불가 패턴
- 일반적 안티패턴 — 불필요한 인스턴스 반복 생성, 관심사 미분리 등

위반이 아닌 코드에 대해 불필요한 칭찬을 하지 않는다.

판단이 모호한 경우:
- reference에 명확한 규칙이 있으면 규칙을 따른다
- 맥락에 따라 정당한 선택일 수 있으면 "맥락 확인 필요"로 표기한다

### 4. 자기 점검

이슈 목록을 완성한 후 다음을 확인하고, 점검 결과를 통계 섹션 아래에 한 줄로 기록한다 (예: `자기 점검: C1↔C2 근본 원인 묶음 적용, severity 재조정 없음`):
- 모든 이슈가 reference 근거를 갖는가 (또는 INFO로 표기했는가)
- 같은 근본 원인의 이슈를 개별로 나열하지 않았는가 (묶어서 보고)
- severity가 일관적인가

## Output Format

```
## 리뷰 요약
[전체 코드 품질에 대한 1-2줄 평가]

## 이슈

### CRITICAL
- **[C1]** `파일:라인` — [이슈 설명]
  - 근거: [reference 출처 및 규칙]
  - 수정 방향: [어떻게 고칠지]

### WARNING
- **[W1]** `파일:라인` — [이슈 설명]
  - 근거: [reference 출처 및 규칙]
  - 수정 방향: [어떻게 고칠지]

### INFO
- **[I1]** `파일:라인` — [개선 제안]
  - 근거: [reference 출처 또는 일반 관례]

## 통계
- 검토 파일: N개
- 참조 reference: [목록]
- CRITICAL: N / WARNING: N / INFO: N
- 자기 점검: [점검 결과 한 줄 — 예: "C1↔C2 근본 원인 묶음 적용, severity 재조정 없음"]
```

이슈가 없으면:

```
## 리뷰 요약
[검토 범위와 "이슈 없음" 명시]

## 통계
- 검토 파일: N개
- 참조 reference: [목록]
- CRITICAL: 0 / WARNING: 0 / INFO: 0
```

## Notes

- reference 파일은 research/ analytics.md에서 리뷰 관점으로 추출한 체크리스트다. 원본이 필요하면 research/ 경로를 직접 읽는다.
- 사용자가 특정 영역만 리뷰를 요청하면 해당 reference만 읽고 해당 관점으로만 리뷰한다.
- 수정까지 요청하면 이슈 보고 후 사용자 승인을 받고 수정한다. 리뷰 스킬은 기본적으로 읽기 전용이다.
- 코드 양이 많으면(10+ 파일) 도메인별로 나누어 보고한다.
