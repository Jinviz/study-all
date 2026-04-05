# Typography & Editorial Rhythm — 예제 모음

기준 날짜: 2026-04-05

---

## 1. 작업 중심 제품 UI용 토큰

설정, 대시보드, 테이블, 폼처럼 작업 밀도가 높은 화면용 기본형.

```css
:root {
  --font-ui: Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  --font-mono: "SFMono-Regular", "SF Mono", Consolas, "Liberation Mono", monospace;

  --text-display: 2rem/1.2 var(--font-ui);
  --text-title: 1.125rem/1.4 var(--font-ui);
  --text-body: 0.9375rem/1.6 var(--font-ui);
  --text-label: 0.8125rem/1.4 var(--font-ui);
  --text-mono: 0.8125rem/1.5 var(--font-mono);
}

.page-title {
  font: var(--text-display);
  font-weight: 700;
  letter-spacing: -0.02em;
}

.panel-title {
  font: var(--text-title);
  font-weight: 600;
}

.body-copy {
  font: var(--text-body);
  color: var(--text-primary);
  max-inline-size: 66ch;
}

.field-label,
.tab-label,
.table-head {
  font: var(--text-label);
  font-weight: 600;
}

.metric,
.price,
.timestamp,
.table-number {
  font: var(--text-mono);
  font-variant-numeric: tabular-nums;
}
```

- 핵심: sans 1개 + mono 1개, body 폭 제한, 숫자 정렬 분리
- 출처: Material 3, web.dev, MDN

---

## 2. 브랜드/에디토리얼 구간만 serif를 쓰는 방식

제품 전체를 serif로 바꾸지 않고, 히어로와 prose 구간에만 분위기를 준다.

```css
:root {
  --font-ui: Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  --font-editorial: Iowan Old Style, "Palatino Linotype", "Book Antiqua", Georgia, serif;
}

.hero-kicker {
  font-family: var(--font-ui);
  font-size: 0.875rem;
  line-height: 1.4;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.hero-title {
  font-family: var(--font-editorial);
  font-size: clamp(2.5rem, 6vw, 5rem);
  line-height: 1.05;
  letter-spacing: -0.03em;
  max-inline-size: 12ch;
}

.hero-summary {
  font-family: var(--font-ui);
  font-size: 1rem;
  line-height: 1.7;
  max-inline-size: 60ch;
}
```

- 핵심: serif는 headline용, body는 여전히 sans로 유지
- 출처: Apple WWDC20, Carbon style strategies, web.dev

---

## 3. 긴 본문 폭과 행간을 강제하는 prose 컨테이너

```css
.prose {
  max-inline-size: 66ch;
  font-size: 1rem;
  line-height: 1.65;
}

.prose p + p {
  margin-top: 1em;
}

.prose blockquote {
  max-inline-size: 45ch;
  line-height: 1.9;
}
```

```html
<article class="prose">
  <h1>좋은 UI는 큰 헤드라인보다 좋은 읽기 흐름에서 시작한다</h1>
  <p>설명문이 컨테이너 전체 폭을 다 쓰기 시작하면, 같은 폰트와 같은 색을 써도 바로 러프해 보인다.</p>
  <p>긴 텍스트는 폭을 줄이고 줄 간격을 확보해야 화면이 안정적으로 보인다.</p>
</article>
```

- 핵심: 읽기 영역은 full width가 아니라 measure 관리가 핵심
- 출처: web.dev, WCAG 2.2 Visual Presentation

---

## 4. 숫자 정렬이 필요한 KPI/테이블 예시

```css
.kpi-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 16px;
}

.kpi-label {
  font-size: 0.75rem;
  line-height: 1.4;
  text-transform: uppercase;
  letter-spacing: 0.06em;
}

.kpi-value,
.table-cell-number {
  font-family: var(--font-mono);
  font-size: 1.5rem;
  line-height: 1.2;
  font-variant-numeric: tabular-nums slashed-zero;
}
```

```tsx
export function RevenueCard() {
  return (
    <section className="kpi-card">
      <div className="kpi-label">Monthly Recurring Revenue</div>
      <div className="kpi-value">$128,430</div>
      <div className="kpi-delta">+12.4%</div>
    </section>
  );
}
```

- 핵심: 숫자는 텍스트가 아니라 데이터 컴포넌트로 다뤄야 한다
- 출처: MDN `font-variant-numeric`, Apple system typography variants

---

## 5. AI에게 줄 수 있는 타이포그래피 명세 예시

```md
Typography direction

- Use one UI sans family and one mono family only.
- Keep long-form text at 60-66ch max width.
- Body copy should read comfortably at around 1.5-1.65 line-height.
- Headings should be tighter and more compact than body copy.
- Use mono + tabular numerals for metrics, prices, timestamps, IDs, and code-like values.
- Do not use decorative display fonts in forms, tables, or settings pages.
- Serif is allowed only for hero headlines or editorial reading sections.
```

- 핵심: "예쁘게" 대신 역할, 폭, 행간, 숫자 규칙을 명시해야 결과가 안정된다
- 출처: research/uiux/ai, Material 3, web.dev

---

## Sources

- https://web.dev/learn/design/typography/
- https://www.w3.org/WAI/WCAG22/Understanding/visual-presentation
- https://www.w3.org/WAI/WCAG21/Understanding/text-spacing.html
- https://developer.android.com/develop/ui/compose/designsystems/material3
- https://developer.apple.com/videos/play/wwdc2020/10175/
- https://carbondesignsystem.com/elements/typography/style-strategies/
- https://developer.mozilla.org/en-US/docs/Web/CSS/font-variant-numeric
