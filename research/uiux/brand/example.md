# Brand Expression & Art Direction — 예제 모음

기준 날짜: 2026-04-05

---

## 1. 아트 디렉션 브리프 템플릿

브랜드 표현은 취향 메모가 아니라 재현 가능한 규칙이어야 한다.

```md
Brand expression brief

- Product: team calendar for premium restaurants
- Audience: hosts, managers, floor staff
- Visual thesis: warm hospitality + operational precision
- Brand energy: calm, tactile, upscale, not luxury cliché
- Visual anchor:
  - Landing: full-bleed in-situ dining photo with a calm text area
  - Product: reservation grid and floor map as the primary workspace
- Shape language:
  - cards, inputs, buttons = 6px radius
  - tags and filters = pill
  - people-related elements = circle
  - no glassmorphism
- Icon language:
  - one outline family by default
  - filled icons only for selected state and alerts
- Illustration policy:
  - empty state = neutral spot illustration
  - onboarding = low-fi workflow illustration
  - no collage, no decorative 3D blobs in product
- Signature detail:
  - thin champagne stroke on focused elements
  - narrow editorial crop on landing imagery
- Hard don'ts:
  - no dashboard card mosaic
  - no floating badges over hero image
  - no more than one accent color
```

- 핵심: "예쁘게"가 아니라 visual thesis, anchor, shape, icon, imagery를 분리해 적는다
- 출처: OpenAI, Atlassian, Fluent

---

## 2. 랜딩 히어로의 one-composition 구조

```txt
┌─────────────────────────────────────────────┐
│ Brand                                      │
│                                             │
│ One headline                               │
│ One short supporting sentence              │
│ [Primary CTA] [Secondary CTA]              │
│                                             │
│                Dominant image               │
│         (real context, calm text area)      │
└─────────────────────────────────────────────┘
```

```css
.hero {
  display: grid;
  min-height: 100svh;
  grid-template-columns: minmax(0, 28rem) 1fr;
  gap: 2rem;
}

.hero-media {
  background-image: url("/images/restaurant-service.jpg");
  background-size: cover;
  background-position: center;
}

.hero-copy {
  align-self: center;
  max-inline-size: 32rem;
}
```

- 핵심: 첫 화면은 포스터처럼 한 개의 강한 시각 중심만 둔다
- 출처: OpenAI

---

## 3. 제품 UI에서 브랜드를 절제하는 방식

```css
:root {
  --brand-radius-control: 6px;
  --brand-radius-pill: 999px;
  --brand-stroke-thin: 1px;
  --brand-stroke-strong: 2px;
  --brand-accent: #c7a36a;
  --brand-pattern-opacity: 0.06;
}

.workspace {
  background: var(--surface-base);
}

.panel {
  border: var(--brand-stroke-thin) solid var(--border-subtle);
  border-radius: var(--brand-radius-control);
}

.status-pill {
  border-radius: var(--brand-radius-pill);
}

.marketing-texture {
  opacity: var(--brand-pattern-opacity);
}
```

```md
Product UI rule

- Use the accent only for action, selection, or urgent state.
- Keep the working surface plain.
- Put brand personality into radius, icon choice, and image selection before adding decorative layers.
```

- 핵심: 브랜드를 전경 장식으로 밀어넣지 말고 구조 규칙으로 스며들게 한다
- 출처: Carbon, Fluent, OpenAI

---

## 4. shape language 매핑 예시

```md
Shape language

- Rectangle: main containers, forms, cards
- Circle: people, avatar, presence
- Pill: filters, chips, inline status
- Beak/callout: teaching moment, anchored popover only

Radius scale

- 0: edge-to-edge surfaces
- 4: dense controls
- 8: standard cards and panels
- 12: large overlays only
```

```tsx
function FilterChip({ active, children }: { active: boolean; children: React.ReactNode }) {
  return (
    <button
      className={active ? "chip chip-active" : "chip"}
      aria-pressed={active}
    >
      {children}
    </button>
  );
}
```

- 핵심: shape는 개별 컴포넌트 속성이 아니라 브랜드 vocabulary다
- 출처: Fluent Shapes

---

## 5. icon rules 예시

```md
Icon rules

- Default: outline/regular icons for wayfinding
- Selected: filled variant allowed
- Alerts: filled variant + semantic color
- Product logo is not a navigation icon
- Do not mix two icon families on one page
- Avoid color icons unless they encode a product/app identity
```

```tsx
<NavItem icon={<HomeRegular />} />
<NavItem active icon={<HomeFilled />} />
<StatusBadge icon={<WarningFilled />} tone="danger" />
```

- 핵심: icon family보다 사용 규칙이 더 중요하다
- 출처: Apple SF Symbols, Fluent Iconography

---

## 6. 일러스트 선택 매트릭스

| 상황 | 추천 | 비추천 |
|---|---|---|
| Empty state | spot illustration, neutral pattern | 랜딩용 collage, 과한 3D object |
| Error state | 의미가 분명한 단일 콘셉트 illustration | 장식용 추상 도형 |
| Onboarding | low-fi workflow illustration | 실제 스크린샷을 그대로 축소한 screen-within-screen |
| Promo area | ambient pattern, contextual photo | 복잡한 배경 이미지 + 텍스트 다중 오버레이 |

- 핵심: 이미지 유형은 맥락별로 다르게 선택해야 한다
- 출처: Atlassian, OpenAI

---

## 7. AI에게 줄 수 있는 브랜드 표현 프롬프트 예시

```md
Art direction constraints

- Make the brand unmistakable in the first screen.
- Treat the hero as one composition: brand, one headline, one short sentence, CTA, one dominant visual only.
- Use a real visual anchor, not decorative gradients as the main idea.
- Product UI should stay restrained: calm surfaces, minimal chrome, icons only where they improve scanning.
- Use one icon family only. Outline by default, filled for selected state only.
- Keep illustrations meaningful. Use spot or low-fi workflow visuals in product; no collage or decorative-only graphics.
- Encode the brand through radius, stroke, image treatment, and icon behavior before adding extra decoration.
```

- 핵심: 브랜드 표현은 색 하나가 아니라 hierarchy와 visual vocabulary 규칙으로 전달한다
- 출처: OpenAI, Atlassian, Fluent

---

## Sources

- https://developers.openai.com/blog/designing-delightful-frontends-with-gpt-5-4
- https://atlassian.design/foundations/illustrations/
- https://fluent2.microsoft.design/shapes
- https://fluent2.microsoft.design/iconography
- https://developer.apple.com/videos/play/wwdc2019/206/
- https://carbondesignsystem.com/elements/typography/overview/
