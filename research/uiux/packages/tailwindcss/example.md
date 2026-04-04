# Tailwind CSS v4 — 예제 모음

기준 날짜: 2026-04-04

## 1. 최소 시작점 — Vite + app.css

```ts
// vite.config.ts
import { defineConfig } from "vite";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [tailwindcss()],
});
```

```css
/* src/app.css */
@import "tailwindcss";

@theme {
  --font-display: "Satoshi", sans-serif;
  --color-brand-500: oklch(0.68 0.16 250);
  --color-brand-600: oklch(0.61 0.16 250);
  --breakpoint-3xl: 120rem;
}
```

- v4 기준 최소 시작점은 CSS import와 plugin 설정이다.
- token을 `@theme`에 두면 `font-display`, `bg-brand-500`, `3xl:*` 같은 API가 생긴다.
- 출처: `.ref/tailwindcss/docs/upgrade-guide.mdx`, `.ref/tailwindcss/docs/functions-and-directives.mdx`, `.ref/tailwindcss/docs/theme.mdx`

## 2. 카드 UI — utility + responsive + state + dark

```tsx
export function ProfileCard() {
  return (
    <article className="mx-auto max-w-sm overflow-hidden rounded-2xl bg-white shadow-lg ring ring-black/5 dark:bg-slate-900 dark:ring-white/10 sm:max-w-2xl">
      <div className="flex flex-col sm:flex-row">
        <img
          className="h-56 w-full object-cover sm:h-full sm:w-48 sm:shrink-0"
          src="/images/profile.jpg"
          alt="Designer portrait"
        />

        <div className="space-y-4 p-6">
          <div>
            <p className="text-sm font-medium text-brand-500">Product Design</p>
            <h2 className="text-xl font-semibold text-slate-900 dark:text-white">
              Lee Jiyoon
            </h2>
            <p className="text-sm text-slate-600 dark:text-slate-300">
              Accessible interface systems for multi-device products.
            </p>
          </div>

          <button className="inline-flex rounded-full bg-slate-900 px-4 py-2 text-sm font-medium text-white hover:bg-slate-700 focus:outline-2 focus:outline-offset-2 focus:outline-brand-500 active:bg-slate-950 dark:bg-white dark:text-slate-900 dark:hover:bg-slate-200">
            View portfolio
          </button>
        </div>
      </div>
    </article>
  );
}
```

- 모바일 기본 레이아웃을 먼저 만들고 `sm:*`로 큰 화면에서 바꾼다.
- 인터랙션 상태와 다크 모드를 별도 CSS 파일 없이 같은 class 맥락에서 관리한다.
- 출처: `.ref/tailwindcss/docs/styling-with-utility-classes.mdx`, `.ref/tailwindcss/docs/responsive-design.mdx`, `.ref/tailwindcss/docs/hover-focus-and-other-states.mdx`, `.ref/tailwindcss/docs/dark-mode.mdx`

## 3. React에서 안전한 variant 패턴 — 동적 조합 대신 정적 맵

```tsx
const toneClasses = {
  primary: "bg-brand-500 text-white hover:bg-brand-600",
  subtle: "bg-slate-100 text-slate-900 hover:bg-slate-200",
  danger: "bg-red-600 text-white hover:bg-red-500",
} as const;

type ButtonTone = keyof typeof toneClasses;

export function Button({
  tone = "primary",
  children,
}: {
  tone?: ButtonTone;
  children: React.ReactNode;
}) {
  return (
    <button
      className={`rounded-lg px-4 py-2 text-sm font-medium ${toneClasses[tone]}`}
    >
      {children}
    </button>
  );
}
```

```tsx
// 피해야 할 패턴
<button className={`bg-${tone}-600 hover:bg-${tone}-500`} />
```

- Tailwind는 source를 plain text로 스캔하므로 완성된 class 이름이 코드에 있어야 한다.
- 컴포넌트 API는 "prop -> 정적 class set"으로 설계하는 편이 안전하다.
- 출처: `.ref/tailwindcss/docs/detecting-classes-in-source-files.mdx`

## 4. monorepo / 외부 UI 패키지 스캔 명시

```css
/* packages/web/src/app.css */
@import "tailwindcss" source("./");

@source "../../ui";
@source "../stories";
@source not "../src/legacy";
```

- 현재 작업 디렉터리 기준 탐색이 어긋나는 구조에서는 `source(...)`와 `@source`를 명시한다.
- 외부 UI 패키지, Storybook, shared component 경로를 명시적으로 등록할 수 있다.
- 출처: `.ref/tailwindcss/docs/detecting-classes-in-source-files.mdx`

## 5. 커스텀 토큰과 커스텀 variant

```css
@import "tailwindcss";

@theme {
  --color-surface-950: oklch(0.18 0.02 260);
  --color-accent-500: oklch(0.74 0.14 210);
  --ease-snappy: cubic-bezier(0.2, 0, 0, 1);
}

@custom-variant theme-midnight (&:where([data-theme="midnight"] *));

@utility content-auto {
  content-visibility: auto;
}
```

```html
<section class="bg-white text-slate-900 theme-midnight:bg-surface-950 theme-midnight:text-white">
  <div class="content-auto transition duration-300 ease-snappy">
    ...
  </div>
</section>
```

- 반복적으로 쓰는 selector 조건은 `@custom-variant`로 승격한다.
- 반복적으로 쓰는 low-level 속성은 `@utility`로 등록하면 `hover:`나 `lg:`와 함께 쓸 수 있다.
- 출처: `.ref/tailwindcss/docs/functions-and-directives.mdx`, `.ref/tailwindcss/docs/theme.mdx`

## 6. 예외 처리 — arbitrary value/property를 국소적으로 사용

```html
<div class="top-[117px] lg:top-[344px] [mask-type:luminance] [--card-radius:18px] rounded-[var(--card-radius)]">
  ...
</div>
```

```html
<li class="lg:[&:nth-child(-n+3)]:hover:underline">
  Featured item
</li>
```

- token으로 승격할 필요가 없는 단발성 예외는 arbitrary value/property/variant로 처리한다.
- 다만 이런 표기가 반복되기 시작하면 `@theme`나 `@utility`로 올려야 문서성과 일관성이 유지된다.
- 출처: `.ref/tailwindcss/docs/adding-custom-styles.mdx`, `.ref/tailwindcss/docs/hover-focus-and-other-states.mdx`

## 7. CSS Modules와 함께 써야 할 때

```css
/* Button.module.css */
@reference "../app.css";

.button {
  @apply rounded-lg px-4 py-2 font-medium bg-brand-500 text-white;
}

.buttonSecondary {
  background: var(--color-slate-100);
  color: var(--color-slate-900);
}
```

- module 안에서 `@apply`를 쓰려면 전역 stylesheet를 `@reference`로 가져와야 한다.
- 가능하면 module 안에서는 CSS 변수 사용을 우선하고, Tailwind 처리가 꼭 필요한 경우만 `@apply`를 쓴다.
- 출처: `.ref/tailwindcss/docs/functions-and-directives.mdx`, `.ref/tailwindcss/docs/compatibility.mdx`

## 8. Preflight를 전제로 base 보강하기

```css
@import "tailwindcss";

@layer base {
  h1 {
    font-size: var(--text-3xl);
    font-weight: var(--font-weight-semibold);
  }

  a {
    color: var(--color-brand-500);
    text-decoration-line: underline;
  }
}
```

```html
<ul role="list" class="space-y-2">
  <li>One</li>
  <li>Two</li>
</ul>
```

- heading, list, margin reset은 기본으로 들어오므로 필요한 기본 스타일은 `@layer base`에서 다시 정의한다.
- marker 없는 목록이 의미상 list라면 `role="list"`를 추가해 접근성 손실을 보완한다.
- 출처: `.ref/tailwindcss/docs/preflight.mdx`, `.ref/tailwindcss/docs/adding-custom-styles.mdx`

## Sources

- `.ref/tailwindcss/docs/styling-with-utility-classes.mdx`
- `.ref/tailwindcss/docs/detecting-classes-in-source-files.mdx`
- `.ref/tailwindcss/docs/theme.mdx`
- `.ref/tailwindcss/docs/adding-custom-styles.mdx`
- `.ref/tailwindcss/docs/functions-and-directives.mdx`
- `.ref/tailwindcss/docs/responsive-design.mdx`
- `.ref/tailwindcss/docs/hover-focus-and-other-states.mdx`
- `.ref/tailwindcss/docs/dark-mode.mdx`
- `.ref/tailwindcss/docs/preflight.mdx`
- `.ref/tailwindcss/docs/compatibility.mdx`
- `.ref/tailwindcss/docs/upgrade-guide.mdx`
