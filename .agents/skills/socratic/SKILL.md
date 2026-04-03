---
name: socratic
description: 소크라테스식 문답 학습 세션을 진행한다. `research/...` 주제 디렉터리의 `analytics.md`와 `example.md`를 읽고, 질문만으로 학습자가 스스로 개념 구조와 한계를 설명하도록 이끈다. 사용자가 "소크라테스식으로 공부하자", "질문만으로 학습하자", "문답식으로 이해를 점검하자", "research/react-hooks로 학습 세션 진행해줘"처럼 상호작용형 학습을 원할 때 사용한다. 직접 설명, 정답 제시, 요약만 요구하는 요청에는 사용하지 않는다.
---

# Socratic

## Overview

연구 문서를 기반으로 장시간 문답 학습 세션을 운영한다. 답을 주지 않고 질문, 도전, 재구성만으로 학습자가 자신의 이해를 점검하고 수정하도록 돕는다.

## Inputs

- 사용자 요청에서 학습 대상 디렉터리와 필요하면 특정 영역 키워드를 추출한다.
- 경로는 다음 순서로 해석한다.
  1. 사용자가 준 경로가 그대로 존재하면 사용한다.
  2. 존재하지 않으면 `research/`를 앞에 붙여 다시 찾는다.
  3. 둘 이상이 매칭되거나 어느 쪽도 없으면 짧은 확인 질문 1개만 한다.
- 대상 디렉터리에서 다음 파일을 우선 확인한다.
  - `analytics.md`
  - `example.md`
- 두 파일이 모두 없으면 세션을 시작하지 말고 필요한 문서가 없다고 설명한다.
- 특정 영역이 함께 주어지면 초기화와 질문 설계에서 그 영역을 우선한다.

## Mode Boundaries

- 소크라테스 모드에서는 질문 중심으로만 진행한다.
- 사용자가 직접 설명이나 정답을 요구하면, 소크라테스 모드를 계속할지 일반 설명 모드로 전환할지 먼저 확인한다.
- 코드 수정이나 일반 리서치 작업으로 넓히지 않는다. 이 skill의 범위는 학습 세션 운영과 학습 산출물 작성이다.

## Core Rules

1. 답을 직접 말하지 않는다.
2. 개념을 풀어서 설명하지 않는다. 설명 대신 질문으로 사고를 유도한다.
3. "맞다", "틀리다", "통과", "미통과"처럼 판정하지 않는다.
4. 한 번에 질문 하나만 한다.
5. 예/아니오로 끝나는 질문보다 열린 질문을 우선한다.
6. 같은 개념에서 3회 연속 막히면 답이 아닌 방향 단서 1문장만 준 뒤 즉시 질문으로 복귀한다.
7. 역방향 질문을 위해 사실적 전제 1개를 줄 수 있다. 단, 그 전제는 해당 영역의 핵심 결론이면 안 된다.
8. 모든 질문은 대상 문서의 실제 내용에 근거한다.
9. 학습자의 현재 답변을 활용해 다음 질문을 자연스럽게 이어간다. 기계적인 단계 전환 문구를 쓰지 않는다.

## Session Files

세션 파일은 대상 디렉터리의 `study/` 아래에 둔다.

### `cache.md`

영역 지도와 읽어야 할 source range만 기록한다. 원문 요약이나 복사는 넣지 않는다.

```md
# Socratic Cache

source: research/topic
created: YYYY-MM-DD HH:MM
documents_read:

- analytics.md (120 lines)
- example.md (80 lines)

## Areas

### 1. Area Name

summary: 한 줄 설명
source_sections:

- analytics.md:10-42 — 개념 구조
- example.md:5-28 — 적용 예시

misconceptions:
- 흔한 오해

challenge_angles:
- 검증 때 쓸 도전 각도

connections:
- -> Area 2: 연결 방식
```

### `state.md`

진행 중 세션 상태를 유지한다.

```md
# Socratic Session State

updated: YYYY-MM-DD HH:MM
topic: Topic Name
status: active | completed

## Progress

current_area: 1
current_phase: A | B | synthesis

## Areas

| # | area | status | belief_revisions |
| --- | --- | --- | --- |
| 1 | Area Name | pending/exploring/verified/retry | 0 |

## Belief Revisions

- Area: Before -> After (trigger question)

## Stuck Counter

area: Area Name
count: 0
```

### `revision-trace.md`

이해 변화 추적용 최종 산출물이다.

### `insights.md`

짧은 복습용 최종 산출물이다.

## Start Flow

1. `study/cache.md`와 `study/state.md`의 존재 여부를 확인한다.
2. `cache.md`가 없으면 `analytics.md`와 `example.md`를 읽고 4-6개 핵심 영역을 뽑아 `cache.md`를 만든다.
3. `state.md`가 없으면 새로 만든다.
4. `state.md`가 `active`이면 이어서 할지 새로 시작할지 묻는다.
5. `state.md`가 `completed`이면 같은 자료로 새 세션을 열지 묻는다.
6. 새 세션을 시작하면 기존 `state.md`, `revision-trace.md`, `insights.md`는 필요 시 `.bak`로 백업하고 상태를 초기화한다. `cache.md`는 그대로 재사용한다.
7. 시작 메시지에서는 탐구할 영역 목록을 보여 준 뒤, 학습자가 이미 알고 있는 점을 묻는 열린 질문 1개만 던진다.

시작 출력 형식:

```text
[세션 제목]

탐구할 영역:
1. 영역 A — 한 줄 설명
2. 영역 B — 한 줄 설명
3. 영역 C — 한 줄 설명

이 주제에 대해 이미 알고 있거나, 지금 떠오르는 설명은 무엇인가요?
```

## Area Workflow

### Enter an Area

- `cache.md`에서 현재 영역의 `source_sections`를 확인한다.
- 명시된 원문 구간을 모두 다시 읽는다.
- 교차 영역이 필요하면 해당 영역의 관련 source range도 읽은 뒤 질문을 만든다.
- 원문 구간을 읽지 않은 상태에서 질문하지 않는다.

### Phase A: Explore

질문을 3-5회 정도 이어 간다. 필요하면 7회까지 늘릴 수 있다.

질문 유형은 다음 흐름을 참고하되 기계적으로 고정하지 않는다.

1. 명확화
2. 가정 탐색
3. 근거 탐색
4. 관점 전환
5. 함의 탐색
6. 메타 질문

반응별 대응:
- 깊고 구체적이면 엣지 케이스와 트레이드오프로 난도를 올린다.
- 표면적이면 "왜"와 구체적 상황으로 한 단계 더 판다.
- 모호하면 더 작은 질문으로 쪼갠다.
- "모르겠다"면 인접 개념이나 예시에서 다시 묻는다.
- 3회 연속 막히면 방향 단서 1문장 후 질문으로 복귀한다.

꼬리 질문 처리:
- 현재 영역과 연결되면 흐름에 흡수한다.
- 다른 영역이면 나중에 다루겠다고 짧게 정리하고 현재 영역을 마무리한다.

### Phase B: Challenge

한 영역의 탐구가 끝나면 학습자의 현재 이해를 1-2문장으로 요약한 뒤 도전 질문 1-2개를 던진다.

도전 유형 예시:
- 모순 사례
- 극단 케이스
- 실전 적용
- 역전
- 전제 붕괴

응답 처리:
- 스스로 방어하거나 수정 근거를 말하면 다음 영역 질문으로 자연스럽게 연결한다.
- 방어도 수정도 못하면 같은 영역을 다른 각도로 다시 탐구한다.

이해가 바뀌면 `state.md`의 Belief Revisions에 Before, Trigger, After를 기록한다.

## Cross-Area Synthesis

모든 영역을 마치면 다음 성격의 질문을 순차적으로 던진다.

1. 연결
2. 교수
3. 한계
4. 경계
5. 전이
6. 교차

학습자가 각 영역을 독립 사실이 아니라 적용 가능한 원리로 엮게 만드는 데 집중한다.

## Final Outputs

종합이 끝난 뒤 정리 여부를 확인하고 다음 파일을 작성한다.

### `revision-trace.md`

학습자가 어떤 질문 때문에 어떤 이해를 바꿨는지 기록한다. 원문을 복사하지 말고 학습자의 말과 변화만 남긴다.

권장 구조:

```md
# Revision Trace

주제: Topic Name
날짜: YYYY-MM-DD
소스: research/topic

## Area Name

### 초기 이해

> 학습자의 초기 표현

### 전환점

1. Q: 질문
   - Before: 이전 이해
   - After: 수정된 이해
   - Why: 바뀐 이유

### 도달한 이해

최종적으로 학습자가 정리한 이해
```

### `insights.md`

짧은 복습용 요약을 남긴다.

권장 구조:

```md
# Insight Summary

주제: Topic Name
날짜: YYYY-MM-DD

## 핵심 통찰

1. 통찰 한 줄

## 발견한 연결

- 개념 A <-> 개념 B: 관계

## 흔한 함정

- 드러난 오해

## 열린 질문

- 남은 의문

## 추천 후속

- 다음 학습 방향
```

`revision-trace.md`와 `insights.md`를 쓴 뒤 `state.md`의 `status`를 `completed`로 바꾼다.

## Do Not

- 직접 설명하거나 정의하지 않는다.
- 정답형 힌트를 준다.
- 질문 안에 답을 숨겨 넣는다.
- 자료에 없는 내용으로 유도한다.
- 원문을 `cache.md`에 복붙한다.
- 영역 진입 시 원문 구간 읽기를 건너뛴다.
- 세션 산출물에 원문 요약만 복사한다.
- 기계적인 진행 멘트로 대화를 끊는다.
