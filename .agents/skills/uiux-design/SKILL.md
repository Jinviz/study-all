---
name: uiux-design
description: AI 기반 UI/UX 화면 설계와 구현 흐름을 운영한다. 레퍼런스 이미지가 있을 때는 구조, 스타일, 디테일 역할을 분리해 brief 정리, 구현, 스크린샷 비교 수정 루프로 진행하고, 이미지가 없거나 "느낌만" 참고할 때는 텍스트 브리프와 방향 탐색부터 시작한다. 사용자가 "UI/UX 짜줘", "레퍼런스 기반으로 화면 구현해줘", "이미지 없이 디자인 방향부터 잡아줘", "이 레퍼런스의 느낌만 참고해서 바꿔줘", "결과 화면을 자체 피드백해줘"처럼 화면 설계, 구현, 시각 검증을 원할 때 사용한다.
---

# UIUX Design

## Overview

레퍼런스 유무에 따라 입력 패키지를 정리하고, AI가 평균적인 SaaS 패턴으로 흐르지 않도록 가드레일을 세운 뒤, 구현과 시각 검증까지 이어 간다.

## Source Of Truth

- 이 저장소에서는 먼저 `research/uiux/ai/analytics.md`와 `research/uiux/ai/example.md`를 읽는다.
- 두 문서를 source of truth로 삼고, 본 skill은 그것을 실행 절차로 압축해 사용한다.
- 저장소에 기존 디자인 시스템이나 컴포넌트가 있으면 레퍼런스 이미지보다 먼저 확인한다.

## Input Package

작업 전에 아래 항목을 최대한 짧게 확정한다.

- `Screen`: 어떤 화면인지
- `Goal`: 사용자가 첫 화면에서 무엇을 이해하거나 해야 하는지
- `References`: 이미지, Figma, 기존 파일 경로
- `Preserve`: 유지할 것
- `Change`: 바꿀 것
- `Do not change`: 건드리지 말 것
- `States`: hover, focus, empty, loading, error, mobile 같은 상태
- `Constraints`: framework, 디자인 시스템 재사용, 새 dependency 금지 여부

입력이 비어 있어도 바로 구현하지 말고 아래 규칙으로 처리한다.

1. 구조 레퍼런스가 없으면 `방향 탐색`부터 시작한다.
2. 사용자가 이미지의 "느낌만" 원하면 구조 복제를 금지한다.
3. `Preserve / Change / Do not change`가 없으면 가장 중요한 것부터 짧게 재구성한다.

## Workflow Decision Tree

1. 구조를 따라야 하는 이미지나 Figma가 있으면 `Structure-Led` 모드로 간다.
2. 이미지가 있지만 분위기만 참고해야 하면 `Mood-Only` 모드로 간다.
3. 이미지가 없으면 `Direction-First` 모드로 간다.

## Structure-Led Mode

구조와 스타일을 모두 반영해야 하는 경우 아래 순서로 진행한다.

1. 각 레퍼런스의 역할을 분리한다.
- `Image 1`: 구조
- `Image 2`: 스타일
- `Image 3`: 디테일

2. 구현 전에 다음 한 줄을 분명히 적는다.
- 무엇을 베끼는가
- 무엇을 바꾸는가
- 무엇을 절대 바꾸지 않는가

3. 기존 코드베이스가 있으면 먼저 읽는다.
- 토큰
- 기존 컴포넌트
- 라우팅 구조
- 상태 처리 패턴

4. 1차 구현에서는 구조와 정보 계층을 먼저 맞춘다.
- spacing
- typography scale
- card density
- CTA 위치
- 상태 UI

5. 구현 후 반드시 시각 검증을 수행한다.
- 결과를 렌더링한다
- 스크린샷을 다시 찍는다
- 레퍼런스와 비교해 상위 차이 3-5개를 적는다
- 큰 재작성 대신 국소 수정으로 한 번 더 다듬는다

## Mood-Only Mode

이미지의 느낌만 참고하고 구조는 유지해야 하는 경우 아래 순서로 진행한다.

1. 먼저 아래 두 문장을 명시한다.
- `Borrow only the visual tone.`
- `Do not copy layout or feature structure.`

2. 이미지에서 빌릴 속성만 분해한다.
- typography contrast
- color temperature
- whitespace rhythm
- gradient intensity
- image treatment

3. 구조적으로 유지할 대상을 명시한다.
- current information architecture
- feature grouping
- section order
- routing

4. 코딩 전에 무엇을 빌리고 무엇을 빌리지 않는지 3-5줄로 요약한다.

5. 구현 후에는 `구조 drift`를 우선 점검한다.
- 섹션 순서가 바뀌지 않았는가
- 기능 구성이 달라지지 않았는가
- 카드 수가 늘지 않았는가

## Direction-First Mode

레퍼런스 이미지가 없으면 바로 구현하지 말고 방향 탐색부터 시작한다.

1. 먼저 2-3개 시각 방향만 제안한다. 아직 코드는 작성하지 않는다.
2. 각 방향마다 아래만 적는다.
- tone
- composition
- typography
- density
- risks

3. 사용자가 방향을 고르거나, 맥락상 가장 적합한 방향이 분명하면 하나를 선택한다.
4. 선택한 방향을 하드 제약과 함께 상단에 고정한 뒤 구현한다.

이미지가 없을수록 자유를 늘리지 말고 하드룰을 더 명확히 적는다.

## Hard Rules

다음 규칙을 기본 가드레일로 사용한다.

1. 첫 viewport는 하나의 composition으로 읽히게 만든다.
2. 기본값은 카드 처리보다 plain layout에 둔다.
3. `dashboard-card mosaics`, thick borders, ornamental icons, competing accent colors를 피한다.
4. gradient, glow, glass는 정보 구조보다 앞에 나오지 않게 한다.
5. copy는 기능적이고 제품 지향적으로 유지한다.
6. app UI에서는 workspace, navigation, status, action을 marketing hero보다 우선한다.
7. 기존 저장소의 시각 언어가 있으면 거기에 섞이게 만든다.

## Implementation Rules

1. 디자인 지시와 코딩 지시를 분리하지 않는다.
2. hover, focus, empty, loading, error, responsive를 명시한다.
3. 새 dependency는 사용자가 명시적으로 허용하지 않으면 추가하지 않는다.
4. 반복 패턴이 2회 이상 생기기 전까지는 과한 추상화를 하지 않는다.
5. 첫 구현은 구조와 계층을 맞추는 데 집중하고, 미세한 polish는 두 번째 패스에서 다룬다.

## Review Loop

1차 구현 뒤에는 완료를 선언하지 말고 먼저 자체 리뷰를 수행한다.

검토 항목:

- 첫 viewport가 하나의 composition으로 읽히는가
- 정보보다 장식이 먼저 보이지 않는가
- copy가 설명문이 아니라 UI 문장으로 읽히는가
- 카드가 필요 이상으로 많지 않은가
- CTA와 상태 정보가 즉시 보이는가
- 모바일에서 우선순위가 유지되는가

수정 방식:

1. 상위 시각 차이 3-5개를 적는다.
2. `Change only...`, `Keep the layout...` 식의 국소 수정으로 간다.
3. 추가보다 제거를 우선 검토한다.
4. 결과가 여전히 generic하면 장식을 더하지 말고 구조와 밀도를 줄인다.

## Deliverables

작업 결과에는 아래가 포함되어야 한다.

- 어떤 입력 패키지로 시작했는지의 짧은 요약
- 어떤 모드로 진행했는지
- 무엇을 구현했는지
- 무엇을 검증했는지
- 아직 남은 시각적 리스크가 무엇인지
