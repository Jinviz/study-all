# AI에게 UI/UX 디자인과 구현을 맡길 때의 운영 원칙

기준 날짜: 2026-04-04

---

## 1. 한줄 결론

- 공식 문서들을 합치면, 좋은 결과는 거의 항상 `디자인 시스템 + 시각 레퍼런스 + 기존 코드 패턴 + 명시적 검증`의 조합에서 나온다.
- `스크린샷만` 던지는 방식은 빠른 프로토타입에는 유효하지만, 실제 구현 품질을 끌어올리려면 행동 규칙과 구현 제약을 반드시 텍스트로 보강해야 한다.
- `AI스러운 디자인`은 모델 문제가 아니라 입력 문제인 경우가 많다. 시각적 가드레일이 없으면 카드 모자이크, 과한 그라디언트, 약한 브랜딩, 목적 없는 장식으로 수렴하기 쉽다.

---

## 2. 공식 문서가 공통으로 말하는 것

| 출처 | 직접 강조하는 것 | 실무 해석 |
|---|---|---|
| OpenAI `Designing delightful frontends with GPT-5.4` | 낮은 reasoning부터 시작, 디자인 시스템을 먼저 정의, 스크린샷/무드보드 제공, 내러티브를 미리 정함 | 첫 프롬프트에서 미감까지 전부 맡기지 말고, 시각 방향과 금지 규칙을 먼저 좁혀야 한다 |
| OpenAI `Prompt engineering / Coding` | 대형 코드베이스에서는 principles, UI/UX, structure, components, pages, agent instructions를 프롬프트에 넣으라고 권장 | 디자인 요청도 결국은 구조화된 요구사항 문서에 가깝게 줘야 한다 |
| OpenAI `Codex workflows` | 스크린샷은 시각 요구사항만 주며, framework/routing/component style/hover state는 별도 텍스트로 써야 함 | 스크린샷은 출발점이지 전체 명세가 아니다 |
| OpenAI `Codex + Figma` | Figma selection URL과 `get_design_context`로 layout/style/component 정보를 코드 생성에 넘김 | Figma나 구조화된 디자인 데이터가 있으면 스크린샷보다 우선하는 편이 낫다 |
| Anthropic `Claude Code best practices` | 테스트, 스크린샷, expected outputs 같은 검증 기준을 함께 주라고 강조 | 디자인 작업도 `보는 기준`이 없으면 품질이 흔들린다 |
| Anthropic `Claude Code common workflows` | 이미지를 붙여 UI 요소를 설명시키고, CSS/HTML 구조를 재생성하게 할 수 있음 | Claude Code는 스크린샷 기반 구현 보조에 직접 적합하다 |
| Anthropic `Vision` | 이미지 품질, 텍스트 가독성, image-then-text 구조, 다중 이미지 입력 규칙 제시 | 레퍼런스 이미지는 해상도와 전달 순서가 성능에 직접 영향을 준다 |
| Anthropic `Prompt improver` | example inputs와 ideal outputs를 권장 | "좋은 결과 예시"를 명시적으로 넣는 것이 프롬프트 튜닝의 핵심이다 |

---

## 3. 왜 결과가 "AI스럽게" 보이는가

### 공식 문서의 직접 근거

- OpenAI는 프론트엔드 작업에서 `generic, overbuilt layouts`를 피하라고 직접 말한다.
- 같은 글에서 피해야 할 패턴으로 `dashboard-card mosaics`, `thick borders on every region`, `decorative gradients behind routine product UI`, `multiple competing accent colors`, `ornamental icons`를 적시한다.
- 랜딩/브랜딩 UI에서는 `first viewport = one composition`, `brand first`, `real visual anchor`를 강하게 요구한다.
- app UI에서는 promise나 mood보다 orientation, status, action을 우선하라고 말한다.

### 운영 해석

아래는 위 공식 문서들을 묶은 해석이다.

- 입력이 추상적일수록 모델은 안전한 평균값으로 수렴한다. 그 평균값이 흔히 "AI스럽다"는 인상을 만든다.
- 브랜딩 정보 없이 "예쁘게 만들어줘"만 주면, 모델은 재사용 가능한 일반 SaaS 패턴으로 도망친다.
- 스크린샷 없이 텍스트만 주면 레이아웃 리듬, 타이포 스케일, 이미지 톤, 밀도 감각이 쉽게 평준화된다.
- 검증 루프가 없으면 첫 결과의 어색함이 다음 턴까지 누적된다.

### 실무용 안티패턴 체크리스트

- 첫 화면에 카드, KPI, 배지, 보조 정보가 동시에 몰려 있다
- 브랜드 고유성보다 헤드라인/장식이 더 강하다
- gradient, glass, glow가 정보 구조보다 먼저 눈에 들어온다
- 장식 아이콘과 색이 많지만 스캔 속도는 빨라지지 않는다
- 실제 콘텐츠 대신 "디자인 코멘터리 같은 카피"가 보인다
- 제품 UI인데 홈페이지 히어로 카피처럼 말한다

---

## 4. 레퍼런스는 어떤 순서로 주는 것이 좋은가

### 4-1. 기존 코드/디자인 시스템

- 기존 앱을 수정하는 일이라면, 가장 먼저 현재 코드베이스의 컴포넌트, 토큰, 패턴을 참조시켜야 한다.
- OpenAI GPT-5 prompting guide는 모델이 기존 코드베이스에 `blend in` 해야 한다고 말하며, 설계 원칙과 디렉터리 구조를 요약해서 주는 것이 효과적이라고 설명한다.

### 4-2. Figma나 구조화된 디자인 데이터

- Figma selection URL처럼 레이아웃, 스타일, 컴포넌트 정보를 구조적으로 뽑을 수 있으면 스크린샷보다 강한 레퍼런스다.
- Codex + Figma 글은 `get_design_context`가 layout, styles, component information을 추출해 코드 생성에 넘긴다고 설명한다.
- 즉, 픽셀 스냅샷보다 `의도와 구조`가 남아 있는 참조가 구현 충실도에 더 유리하다.

### 4-3. 스크린샷과 무드보드

- 빠른 프로토타입이나 방향 탐색에는 가장 실용적이다.
- OpenAI는 스크린샷/무드보드를 모델의 시각 가드레일로 쓰라고 설명한다.
- Codex workflows도 스크린샷을 target UI로 쓰는 방식을 공식 예시로 제공한다.

### 4-4. 다중 이미지 세트

- OpenAI image prompting guide는 `Image 1`, `Image 2`처럼 번호와 역할을 붙여 관계를 설명하라고 권장한다.
- Claude Vision도 여러 이미지를 한 요청에 포함해 비교/대조할 수 있다고 설명한다.
- 따라서 `구조 레퍼런스 1장 + 스타일 레퍼런스 1장 + 디테일 레퍼런스 1장` 조합이 실전적이다.

---

## 5. 스크린샷만 주면 부족한 이유

- Codex workflows는 이미지가 시각 요구사항을 제공하지만, framework, routing, component style 같은 구현 제약은 별도로 지정해야 한다고 말한다.
- hover state, validation rule, keyboard interaction 같은 `비가시적 동작`은 텍스트로 추가하라고도 명시한다.
- Claude Code best practices는 UI 작업에도 스크린샷 비교 같은 검증 기준을 같이 주라고 강조한다.

실무적으로는 다음 4개가 같이 있어야 한다.

- 시각 레퍼런스: 스크린샷, 무드보드, Figma frame
- 구조 레퍼런스: 기존 파일, 디자인 시스템, 컴포넌트 경로
- 행동 레퍼런스: hover, loading, empty, validation, keyboard
- 검증 레퍼런스: 어떤 화면이 되면 성공인지, 무엇을 비교할지

---

## 6. 레퍼런스 이미지는 어떻게 준비해야 하는가

### 공식 문서의 직접 규칙

- Claude Vision: 이미지는 선명해야 하고, 텍스트가 작거나 잘려 있으면 안 된다.
- Claude Vision: 가능하면 `image-then-text` 구조를 선호한다.
- OpenAI vision/document guide: dense scans, screenshots, tiny labels에는 `detail="original"`을 권장한다.
- OpenAI image prompting guide: `change only X`, `keep everything else the same`, `preserve identity/geometry/layout/brand elements`처럼 보존 조건을 반복하라고 권장한다.

### 실무 해석

- 스크린샷은 하나만 던지기보다 역할을 나눠 붙이는 것이 좋다.
- 작은 텍스트나 상태 배지가 중요한 UI는 확대 크롭보다 원본 해상도 유지가 더 중요하다.
- 레퍼런스를 보낼 때는 "무엇을 베끼고, 무엇을 바꾸고, 무엇은 절대 건드리지 말아야 하는지"를 분리해야 drift가 줄어든다.

---

## 7. AI에게 디자인과 구현을 맡길 때 권장 입력 구조

OpenAI와 Anthropic 문서를 합친 운영 템플릿은 아래와 같다.

1. 목표: 무엇을 만드는가, 누구를 위한가, 어느 화면인가
2. 시각 방향: 브랜드, 분위기, 밀도, 참고 제품
3. 하드 제약: 색, 타이포, spacing, radius, 금지 패턴
4. 레퍼런스: 스크린샷/Figma/기존 파일 경로/디자인 시스템
5. 행동 명세: hover, focus, empty, loading, error, responsive
6. 구현 제약: framework, routing, component reuse, new deps 금지 여부
7. 검증: 어떤 URL을 띄우고, 어떤 스크린샷과 비교하고, 어떤 차이를 고칠지

핵심은 `디자인 지시`와 `코딩 지시`를 분리하지 않는 것이다. 공식 문서들은 공통적으로, 좋은 결과가 나오는 프롬프트가 `미감 + 제약 + 검증`을 함께 가진다고 보여준다.

---

## 8. 추천 워크플로

### 방향 탐색

- 낮은 reasoning 또는 짧은 턴으로 2~3개 시각 방향을 먼저 뽑는다
- 무드보드/레퍼런스 스크린샷으로 가드레일을 세운다

### 1차 구현

- 선택한 방향과 하드 제약을 프롬프트 상단에 고정한다
- 기존 코드베이스가 있으면 관련 파일과 컴포넌트 경로를 같이 준다

### 시각 검증

- 렌더링 결과를 스크린샷으로 다시 비교한다
- "차이 목록을 적고 수정" 루프를 명시한다

### 정교화

- 큰 재작성 대신 `헤더만`, `여백만`, `색만`, `카드만 제거`처럼 국소 수정으로 간다
- OpenAI Codex workflows도 live update 루프에서 `Change only...`, `Keep the layout...` 같은 작은 수정 프롬프트를 권장한다

---

## Sources

- https://developers.openai.com/blog/designing-delightful-frontends-with-gpt-5-4
- https://developers.openai.com/api/docs/guides/prompt-engineering/#coding
- https://developers.openai.com/cookbook/examples/gpt-5/gpt-5_prompting_guide
- https://developers.openai.com/codex/workflows/
- https://developers.openai.com/blog/building-frontend-uis-with-codex-and-figma
- https://developers.openai.com/cookbook/examples/multimodal/document_and_multimodal_understanding_tips
- https://developers.openai.com/cookbook/examples/multimodal/image-gen-1.5-prompting_guide
- https://code.claude.com/docs/en/best-practices
- https://code.claude.com/docs/en/common-workflows
- https://platform.claude.com/docs/en/build-with-claude/vision
- https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-tools
