# Product Teardown & Anti-pattern Library — 분석

기준 날짜: 2026-04-05

---

## 1. 한줄 결론

- 좋은 제품을 베끼려면 스크린샷을 복사하는 게 아니라 `왜 이 화면이 이렇게 보이는가`를 분해해야 한다.
- teardown의 목적은 예쁜 디테일 수집이 아니라 `재현 가능한 규칙 추출`이다. 구성, 위계, 밀도, 카피, 상태, 상호작용, 브랜드 신호를 각각 떼어 봐야 한다.
- 안티패턴 라이브러리는 레퍼런스 라이브러리만큼 중요하다. 무엇을 넣을지보다 무엇을 빼야 하는지가 결과 품질을 더 크게 가른다.

---

## 2. 왜 teardown이 필요한가

- 레퍼런스 사이트만 보면 결과적으로 "좋아 보이는 화면"은 많이 보이지만, 왜 좋은지는 놓치기 쉽다.
- 특히 AI나 빠른 구현 루프에서는 아래 문제가 자주 생긴다.
  - 카드와 배지를 많이 붙인 뒤 "풍성함"으로 착각
  - 색과 아이콘을 더 넣으면 브랜드가 생긴다고 오해
  - 마케팅 페이지와 제품 UI의 규칙을 섞음
  - 한 제품의 강점 하나를 베끼다가 맥락까지 같이 가져오지 못함

teardown은 이런 오류를 줄이기 위해 "보이는 결과"를 "운영 규칙"으로 바꾸는 과정이다.

---

## 3. teardown에서 반드시 분해할 축

| 축 | 무엇을 본다 | 질문 |
|---|---|---|
| Composition | 첫 화면 구조, section 순서, dominant visual | 첫 화면에 한 개의 강한 아이디어가 있는가 |
| Hierarchy | 가장 큰 텍스트, 보조문장, CTA, 정보 밀도 | 무엇이 먼저 읽히고 무엇이 나중에 읽히는가 |
| Surface & Density | 카드 사용량, 경계선, background tone, whitespace | layout로 해결한 것과 chrome으로 해결한 것은 무엇인가 |
| Navigation & Action | nav 수, filter, primary action, selection 방식 | 사용자가 다음 행동을 얼마나 빨리 알 수 있는가 |
| Copy | 제목, 섹션 카피, utility copy | 제품 언어인가, 마케팅 문구인가 |
| Brand Signal | color, type, icon, imagery, signature detail | 로고를 가려도 이 제품 계열임을 느낄 수 있는가 |
| Motion & State | hover, focus, loading, empty, transition | 정적인 예쁨이 아니라 작동감이 있는가 |

핵심은 "무엇이 보이는가"보다 "무엇이 제거되어 있는가"를 같이 보는 것이다.

---

## 4. 대표 제품 teardown 신호

아래는 공식 문서와 공식 제품/브랜드 페이지를 읽고 정리한 것이다. 제품 화면에 대한 일부 판단은 공식 출처를 바탕으로 한 관찰 해석이다.

### 4-1. Linear

공식 근거:

- Linear는 2023 redesign 회고에서 목표를 `reduce visual noise`, `increase the hierarchy and density`, `neutral and timeless appearance`로 설명한다.
- 같은 글에서 heading에는 Inter Display를 쓰고, 나머지 텍스트는 regular Inter를 유지했다고 말한다.

관찰 해석:

- Linear의 핵심은 "화려함"이 아니라 `높은 밀도 + 낮은 잡음`이다.
- surface를 최소화하고 정보 자체의 정렬과 타이포로 계층을 만든다.
- accent는 넓게 쓰지 않고, selection이나 중요한 상태에 집중한다.
- 따라서 Linear에서 복사할 것은 dark mode가 아니라 `dense but readable workspace`라는 운영 철학이다.

### 4-2. Vercel / Geist

공식 근거:

- Geist는 high contrast, accessible color system을 명시한다.
- 또한 `Grid`가 새로운 Vercel aesthetic의 큰 부분이고, `Icons`는 developer tools에 맞게 tailor되었다고 설명한다.
- Vercel Design 페이지는 Vercel brand와 Geist Design System의 steward로서 `care and craft`, `meticulous interactions`를 강조한다.

관찰 해석:

- Vercel의 브랜드 신호는 검정/흰색만이 아니라 `정교한 grid`, `절제된 iconography`, `상호작용의 정확성`에서 나온다.
- 레이아웃의 precision이 브랜드 역할을 하고, 장식적 요소는 거의 전면에 나오지 않는다.
- 따라서 Vercel teardown에서는 색보다 `spacing discipline`과 `interaction polish`를 더 크게 봐야 한다.

### 4-3. Notion

공식 근거:

- Notion AI 글은 Notion이 `just work` 해야 하며, AI는 blank input 위의 thin wrapper가 아니라 blocks와 workflows에 자연스럽게 맞아야 한다고 말한다.
- 같은 글은 Notion이 `simpler, more delightful, and more useful`해져야 하며, delight는 attention-grabbing visuals가 아니라 `the simplest, smoothest way possible`에 있다고 설명한다.
- 또한 AI를 standalone vertical feature가 아니라 모든 block과 surface에 걸친 horizontal layer로 본다고 말한다.

관찰 해석:

- Notion의 teardown 포인트는 미감보다 `system model`이다.
- blocks라는 기본 단위를 바꾸지 않고, 기능을 맥락에 맞게 package해서 간결하게 노출한다.
- 즉 Notion에서 배울 것은 beige 톤이 아니라 `content-first surface + context-aware controls`다.

### 4-4. Apple

공식 근거:

- Apple HIG는 훌륭한 앱이 clear visual hierarchy를 만들고, people expect consistency를 가지며, platform conventions를 따르라고 설명한다.
- 같은 가이드는 interface가 content를 돋보이게 해야 하고, control은 기능을 드러내되 콘텐츠를 압도하지 않아야 한다는 방향을 일관되게 유지한다.
- Apple의 glyph/symbol 관련 세션은 symbol이 familiarity를 만들고, text와 align되며, 같은 visual family 안에서 움직여야 한다고 설명한다.

관찰 해석:

- Apple teardown에서 중요한 것은 glossy look이 아니라 `system feel`이다.
- UI 요소가 주인공이 아니라 content/device/story가 주인공이고, control은 이를 보조한다.
- 따라서 Apple을 참고할 때는 큰 hero 이미지나 유리 질감보다 `hierarchy + restraint + consistent symbol family`를 추출해야 한다.

---

## 5. 안티패턴 라이브러리

### 5-1. Generic SaaS first impression

- OpenAI는 `Generic SaaS card grid as the first impression`을 실패 예시로 든다.
- 첫 화면이 카드 모자이크, KPI strip, badge cluster로 시작하면 브랜드보다 템플릿 인상이 먼저 난다.

교정 원칙:

- 첫 화면의 purpose를 1개로 줄인다
- dominant visual 1개만 남긴다
- card가 interaction container가 아니면 제거를 우선 검토한다

### 5-2. App UI made of stacked cards

- OpenAI는 `dashboard-card mosaics`, `thick borders on every region`을 피하라고 말한다.
- 카드가 많아질수록 정보 계층이 아니라 구획만 많아지고, 결과적으로 읽기 속도와 브랜드 밀도가 동시에 떨어진다.

교정 원칙:

- section, grid, divider, whitespace로 먼저 해결한다
- interaction이 아닌 표면은 plain layout로 낮춘다

### 5-3. Decorative imagery with no narrative

- OpenAI는 `Imagery must do narrative work`라고 말하고, decorative texture만으로는 first viewport의 main idea가 될 수 없다고 설명한다.
- Atlassian도 product 안에서 decorative-only image와 collage를 피하라고 명시한다.

교정 원칙:

- 이미지가 실제 장소, 제품, 맥락, 감정 상태를 보여주는지 확인한다
- 그렇지 않다면 texture나 pattern의 수준으로 낮추고 main anchor에서는 제외한다

### 5-4. Ornamental icons

- OpenAI는 scanning을 개선하지 않는 ornamental icon을 안티패턴으로 직접 적시한다.
- Fluent도 icon은 semantic purpose가 있어야 한다고 말한다.

교정 원칙:

- 아이콘이 없어도 정보 전달이 그대로인지 확인한다
- 그대로라면 icon을 제거하거나 label과 역할을 다시 정리한다

### 5-5. Excessive illustrations in product

- Atlassian은 excessive illustrations가 cognitive load를 늘린다고 설명한다.
- 또한 product experience에서는 collage, decorative-only graphics를 피하라고 명시한다.

교정 원칙:

- empty/error/onboarding처럼 이유가 있는 상태에만 illustration을 둔다
- 일반 product flow에서는 icon, copy, ambient pattern으로 충분한지 먼저 본다

### 5-6. Strong headline, weak brand

- OpenAI는 branded landing page에서 `brand first, headline second` 원칙을 제시한다.
- headline이 강한데 브랜드 정체성이 약하면 "잘 만든 카피 랜딩"으로만 남고, 제품 인상이 남지 않는다.

교정 원칙:

- brand or product name이 first viewport에서 unmistakable한지 본다
- signature detail이 headline 밖에서도 반복되는지 본다

---

## 6. teardown 결과를 어떻게 저장할 것인가

좋은 teardown 문서는 "이 제품 좋음"이 아니라 아래 형태를 가진다.

| 필드 | 내용 |
|---|---|
| Product / Surface | 어떤 제품의 어떤 화면을 봤는가 |
| First impression | 첫 3초에 읽히는 것 |
| What works | 가져올 수 있는 규칙 |
| What not to copy literally | 맥락 의존성이 큰 요소 |
| Anti-pattern avoided | 이 제품이 의도적으로 제거한 것 |
| Transferable rule | 우리 제품에도 옮길 수 있는 원칙 |

중요한 것은 픽셀을 옮기는 것이 아니라 "규칙"을 저장하는 것이다.

---

## 7. 실무용 teardown 워크플로

1. 첫 화면, 주요 작업 화면, empty/error/loading state를 각각 캡처한다.
2. 위 7개 축으로 각각 메모한다.
3. `복사할 것`과 `복사하면 안 되는 것`을 분리한다.
4. 마지막에 `우리 제품에 적용 가능한 규칙 3개`만 남긴다.
5. 안티패턴 항목과 연결해, 무엇을 제거해야 비슷한 품질이 나는지 적는다.

---

## 8. 판단 체크리스트

- [ ] 이 teardown이 시각 결과가 아니라 운영 규칙을 남기고 있는가
- [ ] first viewport, primary workspace, state 화면을 모두 봤는가
- [ ] brand signal과 utility signal을 분리해서 기록했는가
- [ ] 복사 가능한 규칙과 제품 고유 맥락을 분리했는가
- [ ] "이 제품이 의도적으로 제거한 것"을 적었는가
- [ ] anti-pattern 교정 원칙까지 연결했는가

---

## Sources

- https://developers.openai.com/blog/designing-delightful-frontends-with-gpt-5-4
- https://linear.app/now/how-we-redesigned-the-linear-ui
- https://vercel.com/geist/introduction
- https://vercel.com/design
- https://www.notion.com/blog/the-design-thinking-behind-notion-ai
- https://developer.apple.com/design/human-interface-guidelines/
- https://developer.apple.com/videos/play/wwdc2019/206/
- https://atlassian.design/foundations/illustrations/
