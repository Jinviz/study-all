---
name: uiux-review
description: "research/ 기준으로 프론트엔드 UI/UX를 리뷰한다. 컴포넌트의 사용성(UX 원칙, 인지 부하, 접근성), 애니메이션(역할, 접근성, 성능), 시각 디자인(계층, 일관성, 토큰)을 점검하고 이슈를 출력한다. 'UI 리뷰해줘', 'UX 점검', '디자인 검토', '애니메이션 리뷰', '접근성 체크', 'a11y 점검' 등 UI/UX 품질 점검이 목적인 요청에 사용한다. 코드 로직 리뷰나 코드 작성 요청에는 사용하지 않는다."
allowed-tools: Read, Glob, Grep, Agent
---

# UI/UX Review — research 기반 UI/UX 리뷰

컴포넌트의 UI/UX를 research/uiux/에 축적된 원칙과 대조하여 이슈를 찾는다. 코드의 로직이 아니라 사용자 경험 — 사용성, 시각 디자인, 애니메이션, 접근성 — 관점에서 평가한다.

## When To Use

- 컴포넌트/페이지의 UX 품질을 점검할 때
- 애니메이션/인터랙션의 적절성과 접근성을 리뷰할 때
- 시각 디자인(계층, 간격, 색상, 토큰)을 검토할 때
- 접근성(a11y, prefers-reduced-motion, 키보드)을 체크할 때
- UI가 "뭔가 이상한데 뭔지 모르겠다"는 요청에

## When Not To Use

- React/TypeScript 코드 로직 리뷰 → `code-review`
- 새 UI 코드 작성이 목적일 때 → `code-write`
- 테스트 전략/파일 작성 → `test-strategy`
- research 내용을 학습할 때 → `socratic`

## Workflow

### 1. 리뷰 대상 파악

사용자가 지정한 컴포넌트/페이지를 읽는다. 지정이 없으면 확인한다.

대상 코드를 읽으며 다음을 식별한다:
- 어떤 UI 요소가 있는가 (폼, 목록, 모달, 네비게이션, 카드 등)
- 사용자 인터랙션이 있는가 (클릭, 드래그, 스크롤, 입력)
- 애니메이션/전환이 있는가 (motion, transition, keyframe)
- 스타일링 방식 (Tailwind, CSS Modules, styled-components 등)

### 2. 관련 reference 읽기

식별된 관심사에 해당하는 reference만 선택적으로 읽는다.

| 코드에서 발견 | 읽을 reference |
|-------------|---------------|
| 폼, 목록, 네비게이션, 에러 메시지, 로딩 상태 | `references/ux-principles.md` |
| motion, animate, transition, keyframe, whileHover | `references/animation.md` |
| 색상, 간격, 타이포그래피, 디자인 토큰, 다크모드 | `references/design.md` |

대부분의 UI 리뷰는 ux-principles.md를 기본으로 읽고, 애니메이션이나 디자인 토큰이 있으면 추가로 읽는다.

### 3. 체계적 리뷰

리뷰는 두 단계로 진행한다:

**단계 A — reference 기반 리뷰** (CRITICAL/WARNING/INFO):
- reference의 CRITICAL 항목 위반을 먼저 찾는다 — 접근성 차단, 사용성 심각 훼손
- WARNING 항목을 다음으로 — UX 원칙 위반, 인지 부하, 디자인 불일치
- reference의 INFO 항목은 개선 제안으로

**단계 B — 일반 UI/UX 리뷰** (INFO):
reference에 없더라도 다음에 해당하면 INFO로 반드시 보고한다:
- 시각적 불일치 — 간격, 정렬, 색상의 일관성 부족
- 반응형 대응 부재 — 모바일/태블릿 고려 없음
- 사용자 피드백 부재 — 클릭/제출 후 시각적 반응 없음
- 에러 상태 미처리 — 빈 상태, 에러 상태의 UI 부재

reference 이슈와 일반 이슈를 구분하기 위해 근거 필드를 다르게 표기한다:
- reference 이슈: `근거: ux-principles.md > 섹션 > 규칙`
- 일반 이슈: `근거: 일반 — [이유]`

### 4. 자기 점검

이슈 목록을 완성한 후 다음을 확인한다:
- 코드 로직 이슈를 섞지 않았는가 (UI/UX 관점만)
- 같은 근본 원인의 이슈를 개별로 나열하지 않았는가 (묶어서 보고)
- severity가 일관적인가

## Output Format

```
## 리뷰 요약
[UI/UX 전체 품질에 대한 1-2줄 평가]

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
  - 근거: [reference 출처 또는 일반 — 이유]

## 통계
- 검토 파일: N개
- 참조 reference: [목록]
- CRITICAL: N / WARNING: N / INFO: N
```

## Notes

- reference 파일은 research/uiux/ analytics.md에서 리뷰 관점으로 추출한 체크리스트다.
- 이 스킬은 UI/UX 관점에서만 리뷰한다. React 패턴, TypeScript 타입, React Query 캐시 등 코드 로직 이슈는 `code-review` 스킬의 영역이다.
- 사용자가 특정 관점만 요청하면 (예: "애니메이션만 봐줘") 해당 reference만 읽고 해당 관점으로만 리뷰한다.
- 수정까지 요청하면 이슈 보고 후 사용자 승인을 받고 수정한다. 리뷰 스킬은 기본적으로 읽기 전용이다.
