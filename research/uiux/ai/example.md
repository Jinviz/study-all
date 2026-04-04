# AI에게 UI/UX 디자인과 구현을 맡길 때의 실전 예제

기준 날짜: 2026-04-04

---

## 1. 가장 실전적인 레퍼런스 패키지 형식

아래 형식은 OpenAI/Codex/Claude Code 공식 문서의 공통분모를 실무용으로 재구성한 템플릿이다.

```md
Goal
- 관리자 대시보드의 `Billing` 페이지를 새로 만든다.
- 대상 사용자는 운영자다.
- 첫 릴리스는 desktop 우선, mobile 대응은 깨지지 않는 수준이면 충분하다.

Visual direction
- 차갑고 건조한 B2B 톤
- 브랜드보다 작업면이 먼저 보이는 제품 UI
- Linear처럼 밀도는 높지만 카드 남발은 피한다

Hard constraints
- 기존 color token만 사용
- radius는 현재 design system 값 유지
- thick border, glow, decorative gradient 금지
- hero section 금지

References
- Existing files:
  - `@src/components/PageShell.tsx`
  - `@src/components/DataTable.tsx`
  - `@src/pages/SettingsPage.tsx`
- Screenshot 1: 현재 대시보드 레이아웃
- Screenshot 2: 참고하고 싶은 billing table 패턴
- Figma frame: `https://www.figma.com/design/...`

Behavior
- loading, empty, error, success state 모두 구현
- keyboard tab 흐름 유지
- filter 변경은 optimistic하지 않게 처리

Implementation constraints
- React + TypeScript
- 새 의존성 추가 금지
- 가능한 한 기존 design system component 재사용

Verification
- dev server 실행
- `/billing` 경로 URL 보고
- 결과 스크린샷을 Screenshot 2와 비교
- 차이 5개 이내로 줄일 때까지 수정
```

- 출처: OpenAI `Prompt engineering / Coding`, OpenAI `Codex workflows`, Anthropic `Claude Code best practices`

---

## 2. Codex용 스크린샷 기반 프로토타입 프롬프트

`스크린샷 + 구현 제약 + 비가시적 동작`의 3단 구조를 그대로 따르는 예시다.

```text
Create a new dashboard based on the attached screenshot.

Constraints:
- Use React, Vite, and Tailwind. Write the code in TypeScript.
- Match spacing, typography, and layout closely.
- Reuse existing components from src/components where possible.
- Avoid decorative gradients, dashboard-card mosaics, and unnecessary borders.

Behavior:
- Define hover, empty, loading, and error states explicitly.
- Keep keyboard navigation usable.
- Ensure the page works on desktop and mobile.

Deliverables:
- A new route/page that renders the UI
- Small supporting components only when needed
- Notes on what could not be inferred from the screenshot

Verification:
- Start the dev server and tell me the exact local URL.
- Compare the rendered result against the screenshot and list the remaining visual differences before making a second pass.
```

- 출처: https://developers.openai.com/codex/workflows/
- 출처: https://developers.openai.com/blog/designing-delightful-frontends-with-gpt-5-4

---

## 3. "AI스럽지 않게" 만들기 위한 하드룰 블록

OpenAI GPT-5.4 프론트엔드 글을 실무 프롬프트에 바로 넣기 좋게 압축한 버전.

```text
Frontend quality bar:
- The first viewport must read as one composition.
- Default to plain layout over card treatment.
- Avoid dashboard-card mosaics, thick borders, ornamental icons, and competing accent colors.
- Use a real visual anchor, not abstract texture as the main idea.
- Keep copy functional and product-oriented.
- If this is app UI, prioritize workspace, navigation, status, and action over marketing hero patterns.
- Preserve the existing visual language if the repo already has one.
```

- 출처: https://developers.openai.com/blog/designing-delightful-frontends-with-gpt-5-4

---

## 4. Claude Code용 이미지 + 검증 루프 프롬프트

Claude Code 공식 문서는 이미지를 붙여 CSS/HTML 구조를 재생성하게 하고, 스크린샷 비교를 검증 기준으로 주는 방식을 강하게 권장한다.

```text
I attached two images.

Image roles:
- Image 1 = target layout and spacing
- Image 2 = visual mood and typography tone

Task:
- Implement the page in the current codebase.
- Reuse existing components and patterns from @src/components and @src/pages/SettingsPage.tsx.
- Keep the layout structure from Image 1, but borrow only the visual tone from Image 2.

Do not:
- introduce new dependencies
- add gradients or glass effects unless already present in the codebase
- invent missing business logic

Verification:
- run the page locally
- take a screenshot of the result
- compare it against Image 1
- list the top visual mismatches
- fix them once more
```

- 출처: https://code.claude.com/docs/en/best-practices
- 출처: https://code.claude.com/docs/en/common-workflows

---

## 5. 여러 레퍼런스 이미지를 보낼 때의 설명 방식

OpenAI image prompting guide와 Claude Vision 문서를 같이 보면, 이미지는 번호와 역할을 명확히 나누는 편이 가장 안정적이다.

```text
Use these references:
- Image 1: current product screenshot. Preserve information architecture and component density.
- Image 2: reference site. Borrow typography scale, whitespace rhythm, and image treatment only.
- Image 3: detail crop. Match the table row spacing and filter bar behavior.

Preserve:
- layout hierarchy
- brand colors
- current navigation model

Change:
- typography
- whitespace
- visual polish of cards and tables

Do not change:
- feature set
- copy structure
- routing
```

- 출처: https://developers.openai.com/cookbook/examples/multimodal/image-gen-1.5-prompting_guide
- 출처: https://platform.claude.com/docs/en/build-with-claude/vision

---

## 6. Figma가 있을 때의 Codex 프롬프트

스크린샷보다 Figma selection URL이 더 낫다고 판단될 때 쓰는 형식이다.

```text
Help me implement this Figma design in code.
Use my existing design system components as much as possible.

References:
- Figma frame URL: <selection URL>
- Existing components:
  - @src/components/Button.tsx
  - @src/components/Input.tsx
  - @src/components/PageShell.tsx

Constraints:
- keep token usage aligned with the current design system
- create new components only when the design cannot be expressed with existing ones
- document any Figma details that cannot be mapped cleanly to the current component model

Verification:
- render the route
- identify any design elements that diverge from the Figma layout, styles, or component hierarchy
```

- 출처: https://developers.openai.com/blog/building-frontend-uis-with-codex-and-figma

---

## 7. 레퍼런스 이미지 준비 체크리스트

### 스크린샷

- 흐리거나 픽셀 깨진 이미지는 피한다
- 작은 텍스트가 중요하면 크롭보다 원본 가독성을 우선한다
- dense UI라면 가능하면 원본 해상도를 유지한다
- 한 장으로 부족하면 역할이 다른 이미지를 2~3장으로 나눈다

### 프롬프트

- 이미지보다 먼저 역할 정의를 적지 말고, 가능하면 `image -> text` 순서를 유지한다
- 각 이미지가 구조/스타일/디테일 중 무엇을 담당하는지 적는다
- preserve/change/do-not-change를 분리한다

### 검증

- 결과를 브라우저에서 띄운다
- 스크린샷을 다시 찍어 원본과 비교한다
- "차이 목록 -> 수정" 한 번 더 반복한다

- 출처: https://platform.claude.com/docs/en/build-with-claude/vision
- 출처: https://developers.openai.com/cookbook/examples/multimodal/document_and_multimodal_understanding_tips
- 출처: https://code.claude.com/docs/en/best-practices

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
