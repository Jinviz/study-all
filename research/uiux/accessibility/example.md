# Accessibility as Aesthetic Quality — 예제 모음

기준 날짜: 2026-04-05

---

## 1. 보이는 focus ring을 기본값으로 두기

기본 outline을 지우는 대신 `:focus-visible` 기준으로 더 강한 ring을 준다. radius와 offset이 맞아야 임시 덧칠처럼 보이지 않는다.

```css
:root {
  --focus-ring: #1d70b8;
  --focus-ring-outer: rgb(255 255 255 / 0.92);
}

.control {
  border-radius: 10px;
  outline: none;
}

.control:focus-visible {
  outline: 2px solid var(--focus-ring);
  outline-offset: 3px;
  box-shadow: 0 0 0 6px var(--focus-ring-outer);
}

@supports not selector(:focus-visible) {
  .control:focus {
    outline: 2px solid var(--focus-ring);
    outline-offset: 3px;
    box-shadow: 0 0 0 6px var(--focus-ring-outer);
  }
}
```

포인트:

- ring은 최소 2px 이상이 안전하다.
- `outline-offset`을 주면 element boundary와 시각적으로 분리돼 더 잘 보인다.
- fallback을 남겨야 구형 브라우저에서도 focus가 사라지지 않는다.

- 출처: W3C Focus Appearance, MDN `:focus-visible`, Atlassian radius

---

## 2. 시각 크기와 hit area를 분리한 icon button

아이콘이 작아도 누르는 면적은 넓게 잡을 수 있다.

```css
.icon-button {
  inline-size: 2rem;
  block-size: 2rem;
  display: inline-grid;
  place-items: center;
  position: relative;
  border-radius: 999px;
}

.icon-button::before {
  content: "";
  position: absolute;
  inset: 50%;
  inline-size: 2.75rem;
  block-size: 2.75rem;
  transform: translate(-50%, -50%);
}

.icon-button > svg {
  inline-size: 1rem;
  block-size: 1rem;
}
```

포인트:

- 보이는 아이콘은 작게 두되 target area는 더 넓힌다.
- pagination arrow, close button, kebab menu에 특히 유용하다.
- 작은 target을 유지해야 한다면 주변 간격까지 같이 설계해야 한다.

- 출처: W3C Target Size, Android minimumInteractiveComponentSize

---

## 3. sticky header가 있는 페이지에서 focus 가림 방지

키보드 탐색 시 focus된 요소가 sticky header 아래로 숨어 버리면 화면이 덜 안정적으로 느껴진다.

```css
:root {
  --sticky-header-height: 4.5rem;
}

[id] {
  scroll-margin-top: calc(var(--sticky-header-height) + 1rem);
}

.skip-link {
  position: absolute;
  inset-inline-start: 1rem;
  inset-block-start: 0.5rem;
  transform: translateY(-150%);
}

.skip-link:focus-visible {
  transform: translateY(0);
}
```

포인트:

- `scroll-margin-top`만으로도 anchor/focus 가림 문제를 많이 줄일 수 있다.
- skip link를 화면 바깥에 숨기더라도 focus 시에는 바로 드러나야 한다.

- 출처: W3C Focus Not Obscured, MDN `:focus-visible`

---

## 4. 400% zoom에서도 무너지지 않는 읽기 레이아웃

읽기 중심 화면은 확대 시 단일 컬럼으로 접히는 것이 기본값에 가깝다.

```css
.article-shell {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 68ch) minmax(0, 16rem);
  gap: 2rem;
}

.article-main {
  grid-column: 2;
  min-inline-size: 0;
}

.article-aside {
  grid-column: 3;
}

@media (max-width: 56rem) {
  .article-shell {
    grid-template-columns: minmax(0, 1fr);
  }

  .article-main,
  .article-aside {
    grid-column: 1;
  }
}
```

포인트:

- main reading column은 `ch` 기준으로 폭을 제한한다.
- 확대나 작은 viewport에서 aside를 억지로 옆에 두지 않는다.
- table 같은 예외 영역만 별도 scroll container로 분리하는 편이 안전하다.

- 출처: W3C Reflow, Resize Text

---

## 5. text spacing override를 버티는 컴포넌트

tight한 fixed height가 많으면 spacing override에서 바로 깨진다.

```css
.field {
  min-block-size: 2.75rem;
  padding-block: 0.625rem;
  padding-inline: 0.875rem;
  display: grid;
  align-items: center;
}

.field-label {
  line-height: 1.5;
}

.helper-text {
  line-height: 1.5;
  margin-top: 0.5rem;
}
```

포인트:

- `height` 고정보다 `min-block-size`와 padding 조합이 안전하다.
- body/helper/validation copy는 line-height 1.5 기준을 버틸 수 있어야 한다.
- label/helper/error를 너무 빽빽하게 붙이면 기본 상태에서도 이미 읽기성이 나쁘다.

- 출처: W3C Text Spacing, Resize Text

---

## 6. hover와 focus 모두에 열리는 도움말

툴팁이나 hover card는 pointer 전용 디테일로 만들면 쉽게 어색해진다.

```html
<div class="hint">
  <button
    class="hint-trigger"
    aria-describedby="billing-help"
    aria-expanded="false"
  >
    Billing policy
  </button>

  <div class="hint-popover" id="billing-help" role="tooltip">
    Charges are prorated and renewed at 00:00 UTC.
  </div>
</div>
```

```css
.hint {
  position: relative;
  inline-size: fit-content;
}

.hint-popover {
  position: absolute;
  inset-block-start: calc(100% + 0.5rem);
  inset-inline-start: 0;
  inline-size: max-content;
  max-inline-size: 24rem;
  padding: 0.875rem 1rem;
  border: 1px solid #d0d7de;
  border-radius: 0.875rem;
  background: white;
  box-shadow: 0 12px 28px rgb(15 23 42 / 0.14);
  opacity: 0;
  pointer-events: none;
  transform: translateY(-4px);
  transition: opacity 120ms ease, transform 120ms ease;
}

.hint:hover .hint-popover,
.hint:focus-within .hint-popover {
  opacity: 1;
  pointer-events: auto;
  transform: translateY(0);
}
```

포인트:

- hover뿐 아니라 `:focus-within`에서도 열려야 한다.
- 추가 콘텐츠 위로 포인터를 올려도 유지되어야 한다.
- 실제 제품에서는 `Escape`로 닫기, viewport collision 대응까지 붙이는 편이 안전하다.

- 출처: W3C Content on Hover or Focus

---

## 7. reduced motion에서 scale을 dissolve로 대체하기

움직임을 줄이면 화면이 더 차분하고 정제돼 보일 때가 많다.

```css
.attention-chip {
  animation: pulse 1s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.06); }
}

@media (prefers-reduced-motion: reduce) {
  .attention-chip {
    animation: dissolve 1.6s linear infinite;
  }
}

@keyframes dissolve {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.55; }
}
```

포인트:

- 위치/크기 이동보다 opacity 변화가 더 안전한 경우가 많다.
- reduced motion 대응은 동시에 장식 과잉을 걷어내는 디자인 정제이기도 하다.

- 출처: W3C Animation from Interactions, MDN `prefers-reduced-motion`

---

## 8. AI에게 줄 수 있는 접근성 품질 명세 예시

```md
Accessibility quality direction

- Keep text contrast strong enough for reading and use distinct non-text contrast for borders, icons, and focus states.
- Make keyboard focus immediately visible with a custom focus ring that is larger than a hairline border.
- Do not let sticky UI hide the focused element.
- Keep interactive targets comfortably large; icon-only controls need expanded hit areas.
- Ensure reading layouts survive 200% text resize and 400% zoom without breaking into two-dimensional scrolling.
- Support hover and keyboard focus consistently for any supplemental content.
- Respect reduced-motion preferences by removing or replacing non-essential motion.
```

- 핵심: 접근성을 "통과 여부"가 아니라 결과물의 시각적 안정성과 조작 품질 명세로 줘야 한다.
- 출처: W3C, MDN, GOV.UK, Atlassian, Android

---

## Sources

- https://www.w3.org/WAI/WCAG22/Understanding/focus-appearance
- https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum
- https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum
- https://www.w3.org/WAI/WCAG21/Understanding/reflow
- https://www.w3.org/WAI/WCAG21/Understanding/resize-text
- https://www.w3.org/WAI/WCAG22/Understanding/text-spacing
- https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus
- https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html
- https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:focus-visible
- https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion
- https://design-system.service.gov.uk/get-started/focus-states/
- https://atlassian.design/foundations/radius/
- https://developer.android.com/reference/kotlin/androidx/compose/material/package-summary#minimumInteractiveComponentSize(androidx.compose.ui.Modifier)
