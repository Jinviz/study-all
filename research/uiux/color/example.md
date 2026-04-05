# Color, Surface & Depth System — 예제 모음

기준 날짜: 2026-04-05

---

## 1. semantic role 중심 토큰 맵

raw hex를 직접 쓰지 말고, 의미 기반 role을 먼저 만든다. light/dark는 role 값만 교체한다.

```css
:root {
  color-scheme: light;

  --bg-canvas: oklch(0.98 0.004 260);
  --bg-surface: oklch(1 0 0);
  --bg-surface-raised: oklch(0.995 0.003 260);
  --bg-surface-overlay: oklch(1 0 0);

  --text-primary: oklch(0.21 0.02 260);
  --text-secondary: oklch(0.45 0.02 260);
  --text-muted: oklch(0.58 0.015 260);

  --border-subtle: oklch(0.9 0.01 260);
  --border-strong: oklch(0.8 0.014 260);

  --accent-solid: oklch(0.62 0.18 255);
  --accent-soft: oklch(0.93 0.03 255);
  --accent-text: oklch(0.5 0.17 255);

  --success-solid: oklch(0.64 0.16 145);
  --warning-solid: oklch(0.75 0.15 75);
  --danger-solid: oklch(0.63 0.2 28);

  --shadow-raised: 0 8px 24px rgb(15 23 42 / 0.08);
  --shadow-overlay: 0 16px 40px rgb(15 23 42 / 0.16);
}

.dark {
  color-scheme: dark;

  --bg-canvas: oklch(0.17 0.01 260);
  --bg-surface: oklch(0.22 0.012 260);
  --bg-surface-raised: oklch(0.26 0.014 260);
  --bg-surface-overlay: oklch(0.31 0.016 260);

  --text-primary: oklch(0.96 0.005 260);
  --text-secondary: oklch(0.8 0.01 260);
  --text-muted: oklch(0.68 0.012 260);

  --border-subtle: oklch(0.34 0.012 260);
  --border-strong: oklch(0.42 0.014 260);

  --accent-solid: oklch(0.74 0.16 255);
  --accent-soft: oklch(0.33 0.05 255);
  --accent-text: oklch(0.86 0.12 255);

  --shadow-raised: 0 8px 24px rgb(0 0 0 / 0.28);
  --shadow-overlay: 0 18px 48px rgb(0 0 0 / 0.42);
}
```

- 핵심: light/dark는 hex 뒤집기가 아니라 role 값 재매핑이다.
- 출처: Material 3, Atlassian color tokens, Tailwind theme variables, MDN `oklch()`

---

## 2. surface 계층만으로도 depth가 느껴지게 만들기

카드, raised card, modal을 shadow 크기만으로 구분하지 말고 surface tone과 border를 함께 바꾼다.

```css
.card {
  background: var(--bg-surface);
  color: var(--text-primary);
  border: 1px solid var(--border-subtle);
  border-radius: 20px;
}

.card--raised {
  background: var(--bg-surface-raised);
  border-color: var(--border-strong);
  box-shadow: var(--shadow-raised);
}

.card--overlay {
  background: var(--bg-surface-overlay);
  border-color: var(--border-strong);
  box-shadow: var(--shadow-overlay);
}
```

포인트:

- surface tone이 먼저, shadow는 나중이다.
- dark theme에서는 tone 차이가 더 중요하고, shadow는 보조다.
- section 분리는 큰 shadow 대신 canvas/surface 차이로 먼저 푼다.

- 출처: Material 3 elevation, Atlassian elevation, Apple materials

---

## 3. accent는 강한 한 가지와 부드러운 한 가지로 나누기

강한 accent와 옅은 accent background를 분리하면 CTA와 selected state를 동시에 안정적으로 운영할 수 있다.

```css
.button-primary {
  background: var(--accent-solid);
  color: white;
  border: none;
}

.tab[data-selected="true"] {
  background: var(--accent-soft);
  color: var(--accent-text);
}

.link {
  color: var(--accent-text);
}
```

포인트:

- CTA와 selected background를 같은 색 강도로 쓰지 않는다.
- accent를 모든 badge, icon, chart에 동시에 올리지 않는다.
- 선택 상태는 `soft surface + accent foreground`가 대체로 더 안정적이다.

- 출처: Carbon color usage, Material 3 color roles

---

## 4. semantic 상태 색을 brand accent와 분리하기

validation이나 alert는 브랜드 색을 재활용하지 않고 상태 전용 role을 둔다.

```css
.field[data-state="error"] {
  border-color: var(--danger-solid);
}

.field[data-state="error"] .field-help {
  color: var(--danger-solid);
}

.alert[data-tone="success"] {
  background: color-mix(in oklch, var(--success-solid) 14%, var(--bg-surface));
  color: var(--text-primary);
  border: 1px solid color-mix(in oklch, var(--success-solid) 45%, var(--border-subtle));
}
```

포인트:

- success/warning/danger는 브랜드 accent와 목적이 다르다.
- 경고성 UI는 foreground만 바꾸기보다 surface tint를 약하게 섞는 편이 인지성이 높다.
- alpha만 낮춘 빨강/초록은 배경에 따라 쉽게 탁해진다.

- 출처: Material 3 color roles, MDN color functions

---

## 5. Tailwind `@theme`로 색과 shadow를 같이 토큰화하기

Tailwind v4에서는 색, shadow, radius를 theme variable로 선언해 utility API로 바로 연결할 수 있다.

```css
@import "tailwindcss";

@theme {
  --color-brand-500: oklch(0.65 0.17 257);
  --color-brand-100: oklch(0.94 0.03 257);
  --color-surface-0: oklch(1 0 0);
  --color-surface-100: oklch(0.97 0.004 257);
  --color-surface-900: oklch(0.22 0.012 257);

  --shadow-surface-raised: 0 10px 30px rgb(15 23 42 / 0.08);
  --shadow-surface-overlay: 0 20px 48px rgb(15 23 42 / 0.16);
}
```

```html
<div class="bg-surface-0 text-gray-950 shadow-surface-raised dark:bg-surface-900">
  ...
</div>
```

포인트:

- `--color-*`, `--shadow-*`를 같이 관리하면 surface와 depth 규칙이 분리되지 않는다.
- utility-first 환경에서도 raw color 남용을 줄일 수 있다.

- 출처: Tailwind CSS `colors`, `theme`

---

## 6. focus ring과 border를 surface 쌍 기준으로 검증하기

focus는 border보다 더 강하게 보여야 하지만, overlay나 tinted surface 위에서도 여전히 읽혀야 한다.

```css
.field {
  background: var(--bg-surface);
  border: 1px solid var(--border-subtle);
  outline: none;
}

.field:focus-visible {
  border-color: var(--accent-text);
  box-shadow: 0 0 0 3px color-mix(in oklch, var(--accent-solid) 28%, transparent);
}

.dark .field:focus-visible {
  box-shadow: 0 0 0 3px color-mix(in oklch, var(--accent-solid) 40%, transparent);
}
```

포인트:

- dark theme에서는 같은 alpha가 더 약하게 보일 수 있어 별도 조정이 필요하다.
- focus는 text contrast만 아니라 ring-on-surface contrast도 확인해야 한다.

- 출처: WCAG contrast minimum, Atlassian accessibility, Carbon component checklist

---

## 7. AI에게 줄 수 있는 색 시스템 명세 예시

```md
Color direction

- Use neutral surfaces for most of the UI: canvas, surface, raised surface, and overlay.
- Reserve the main accent for CTA, links, and selected states only.
- Define semantic roles for success, warning, danger, and info separately from brand accent.
- Create both light and dark mappings for the same semantic roles.
- Build depth with surface tone + border first, and use shadows sparingly.
- Validate contrast for text, icons, borders, and focus rings on every target surface.
- Prefer OKLCH-based color tokens for palette authoring and tone ramps.
```

- 핵심: "세련되게"가 아니라 role, density, contrast, depth 규칙을 명세해야 결과가 안정된다.
- 출처: research/uiux/ai, Material 3, Atlassian, Carbon, Tailwind

---

## Sources

- https://developer.android.com/develop/ui/compose/designsystems/material3
- https://atlassian.design/foundations/tokens/design-tokens/
- https://atlassian.design/foundations/color
- https://atlassian.design/foundations/elevation/
- https://carbondesignsystem.com/elements/color/usage
- https://carbondesignsystem.com/contributing/component-checklist/
- https://developer.apple.com/design/human-interface-guidelines/materials
- https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value
- https://tailwindcss.com/docs/colors
- https://tailwindcss.com/docs/theme
- https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum
