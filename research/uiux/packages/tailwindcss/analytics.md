# Tailwind CSS v4 — 핵심 분석

기준 날짜: 2026-04-04

## 1. 개요

Tailwind CSS v4는 "미리 정한 컴포넌트 클래스"보다 "작은 utility를 마크업에서 조합"하는 쪽에 무게를 둔 CSS 프레임워크다.

- 스타일링의 기본 단위는 utility class다.
- 디자인 토큰의 기본 단위는 CSS 기반 `@theme` 변수다.
- 상태, 반응형, 다크 모드는 variant prefix로 같은 문맥에서 다룬다.
- v4에서는 `@import "tailwindcss"`를 시작점으로 쓰고, `@theme`, `@source`, `@utility`, `@custom-variant` 같은 CSS 지시어가 핵심 API다.

- 출처: `.ref/tailwindcss/docs/styling-with-utility-classes.mdx`, `.ref/tailwindcss/docs/functions-and-directives.mdx`, `.ref/tailwindcss/docs/theme.mdx`

## 2. Tailwind를 이해하는 핵심 모델

### 2-1. utility-first

- `flex`, `gap-4`, `rounded-xl`, `text-sm`처럼 단일 목적 class를 조합해 UI를 만든다.
- 구조와 스타일이 같은 파일에 있어 수정 위치를 찾기 쉽고, selector 영향 범위를 따질 일이 줄어든다.
- inline style과 비슷해 보이지만, 실제로는 design token과 variant 체계를 공유한다는 점이 다르다.

### 2-2. variant-first

- `hover:`, `focus:`, `dark:`, `md:`처럼 조건부 스타일이 같은 class 문자열 안에 붙는다.
- 상태 조합도 가능하다. 예: `dark:md:hover:bg-slate-800`
- 반응형은 mobile-first라서 "기본값은 무접두사, 큰 화면에서 override"가 기본 사고방식이다.

### 2-3. token-first

- 색상, 폰트, 브레이크포인트, easing 같은 값은 `@theme` 변수에 두고 utility API로 노출한다.
- 즉, Tailwind는 "utility class"만 제공하는 게 아니라 "token을 utility API로 바꾸는 엔진"에 가깝다.

- 출처: `.ref/tailwindcss/docs/styling-with-utility-classes.mdx`, `.ref/tailwindcss/docs/hover-focus-and-other-states.mdx`, `.ref/tailwindcss/docs/responsive-design.mdx`, `.ref/tailwindcss/docs/theme.mdx`

## 3. 빌드 모델: class 검출 규칙이 설계를 바꾼다

Tailwind는 source 파일을 코드로 파싱하지 않고 plain text로 스캔한다.

- 문자열 결합이나 interpolation으로 만든 class는 검출되지 않는다.
- `bg-${color}-500` 같은 패턴은 실패하기 쉽다.
- props나 상태값은 "완성된 class 이름의 정적 맵"으로 연결해야 안전하다.
- monorepo, 외부 UI 패키지, 다중 stylesheet 환경에서는 `@source`로 탐색 경로를 명시할 수 있다.

실무 판단:

- Tailwind 도입 전, 현재 코드베이스가 "동적 class 조합"에 얼마나 의존하는지 먼저 확인해야 한다.
- 디자인 시스템 컴포넌트는 `"variant -> 정적 class map"` 패턴으로 통일하는 편이 안전하다.
- 라이브러리 소비 구조가 복잡할수록 `@source` 전략을 먼저 정해야 한다.

- 출처: `.ref/tailwindcss/docs/detecting-classes-in-source-files.mdx`, `.ref/tailwindcss/docs/functions-and-directives.mdx`

## 4. 커스터마이징 우선순위

Tailwind v4에서는 커스터마이징 수단이 많지만, 모두 같은 무게로 쓰면 유지보수가 어려워진다.

권장 우선순위:

1. 기본 utility 조합으로 해결한다.
2. 반복되는 값은 `@theme`로 token화한다.
3. 토큰으로 해결되지 않는 예외는 arbitrary value/property/variant로 국소 처리한다.
4. 재사용되는 패턴만 `@utility` 또는 `@custom-variant`로 승격한다.
5. `@apply`는 주로 서드파티 CSS override나 markup을 직접 제어하기 어려운 경우에만 쓴다.

핵심 이유:

- `@theme`는 utility API를 확장하므로 시스템 레벨 변경에 적합하다.
- arbitrary value는 빠르지만 남용하면 token 체계가 무너진다.
- `@apply`를 남발하면 다시 "이름 없는 CSS 추상화"로 되돌아가기 쉽다.

- 출처: `.ref/tailwindcss/docs/theme.mdx`, `.ref/tailwindcss/docs/adding-custom-styles.mdx`, `.ref/tailwindcss/docs/functions-and-directives.mdx`

## 5. 상태, 반응형, 다크 모드 운영 원칙

### 반응형

- 기본 breakpoint는 `sm`, `md`, `lg`, `xl`, `2xl`이다.
- 무접두사는 모바일 포함 전체에 적용되고, 접두사 variant는 해당 breakpoint 이상에서 덮어쓴다.
- 모바일 스타일을 `sm:`으로 쓰는 실수가 흔하다. 모바일은 기본 class로 작성해야 한다.

### 상태

- `hover`, `focus`, `active`, `first`, `last`, `odd`, `even` 등 거의 모든 조건을 variant로 처리할 수 있다.
- 상태 조합이 같은 class 문자열 안에 남아 있어, 컴포넌트의 상호작용 규칙을 markup에서 바로 읽을 수 있다.

### 다크 모드

- 기본 `dark:`는 `prefers-color-scheme` 기반이다.
- 수동 토글이 필요하면 `@custom-variant dark (...)`로 class selector나 data attribute selector로 재정의한다.
- 즉, 다크 모드는 별도 테마 시스템이라기보다 variant 전략의 한 종류로 보는 편이 맞다.

- 출처: `.ref/tailwindcss/docs/responsive-design.mdx`, `.ref/tailwindcss/docs/hover-focus-and-other-states.mdx`, `.ref/tailwindcss/docs/dark-mode.mdx`, `.ref/tailwindcss/docs/theme.mdx`

## 6. Preflight와 CSS 레이어를 이해해야 한다

`@import "tailwindcss"`를 쓰면 Preflight가 기본 base layer로 함께 들어온다.

영향이 큰 기본 동작:

- 모든 기본 margin 제거
- 모든 heading을 무스타일화
- `ul`, `ol`, `menu`의 bullet/number 제거
- 이미지, SVG 등을 block 요소로 처리
- border 기본값 재정의

실무 리스크:

- 기존 HTML 스타일 가정이 많은 프로젝트에서는 화면이 예상보다 크게 바뀔 수 있다.
- Google Maps 같은 서드파티 DOM은 border reset 영향이 생길 수 있다.
- list marker를 지운 상태에서 의미상 목록이면 `role="list"` 같은 접근성 보완이 필요하다.

즉, Tailwind 도입은 utility만 추가하는 일이 아니라 base reset까지 받아들이는 일이다.

- 출처: `.ref/tailwindcss/docs/preflight.mdx`

## 7. 함께 쓰는 도구에 대한 입장

### Sass/Less/Stylus

- Tailwind v4는 자체적으로 import, 변수, nesting, prefixing까지 다루는 CSS build tool 쪽에 가깝다.
- 공식 문서는 Sass/Less/Stylus와의 병행을 권장하지 않는다.

### CSS Modules / Vue/Svelte style block

- 같이 쓸 수는 있지만 권장 조합은 아니다.
- 각 CSS module 또는 component style block이 별도로 처리되면 Tailwind가 여러 번 실행되어 build 성능이 나빠질 수 있다.
- 이 문맥에서 `@apply`나 `@variant`를 쓰려면 `@reference`로 전역 stylesheet 문맥을 가져와야 한다.
- 가능하면 markup utility 중심으로 유지하고, CSS module 안에서는 CSS 변수 활용을 우선하는 편이 낫다.

### 에디터

- v4 문법은 일반 CSS 경고를 만들 수 있다.
- IntelliSense와 Prettier plugin은 사실상 실무 기본 도구에 가깝다.

- 출처: `.ref/tailwindcss/docs/compatibility.mdx`, `.ref/tailwindcss/docs/functions-and-directives.mdx`, `.ref/tailwindcss/docs/editor-setup.mdx`

## 8. 도입 판단 기준

잘 맞는 경우:

- 컴포넌트 단위 UI 개발이 중심인 제품
- 디자인 토큰과 상태 규칙을 빠르게 일관화해야 하는 팀
- CSS selector 설계보다 UI 조립 속도와 변경 안전성이 중요한 경우
- React/Vue/Svelte 등에서 markup 중심으로 스타일을 관리하려는 경우

주의가 필요한 경우:

- 오래된 브라우저를 반드시 지원해야 하는 경우
- 동적 문자열 조합으로 class를 만드는 패턴이 많은 경우
- CSS Modules, Sass, 컴포넌트 내부 `<style>`에 강하게 의존하는 경우
- 기존 UA 스타일이나 reset 없는 기본 HTML 렌더링에 의존하는 경우

보수적으로 봐야 하는 경우:

- Safari 16.4 / Chrome 111 / Firefox 128보다 낮은 브라우저 지원이 필수일 때
- v3 구성과 plugin 체인에 강하게 묶여 있는데 마이그레이션 여력이 부족할 때

- 출처: `.ref/tailwindcss/docs/compatibility.mdx`, `.ref/tailwindcss/docs/detecting-classes-in-source-files.mdx`, `.ref/tailwindcss/docs/preflight.mdx`, `.ref/tailwindcss/docs/upgrade-guide.mdx`

## 9. v3 -> v4 전환 시 기억할 점

- `@tailwind base/components/utilities` 대신 `@import "tailwindcss"`를 쓴다.
- PostCSS plugin은 `tailwindcss`가 아니라 `@tailwindcss/postcss`로 분리됐다.
- CLI도 `@tailwindcss/cli` 패키지로 분리됐다.
- Vite에서는 공식 `@tailwindcss/vite` plugin 사용이 권장된다.
- 업그레이드 도구는 `npx @tailwindcss/upgrade`이며 Node.js 20 이상이 필요하다.

이건 단순한 문법 변경이 아니라 "JS config 중심"에서 "CSS-first config"로 무게중심이 이동한 변화다.

- 출처: `.ref/tailwindcss/docs/upgrade-guide.mdx`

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
- `.ref/tailwindcss/docs/editor-setup.mdx`
- `.ref/tailwindcss/docs/upgrade-guide.mdx`
