# Resource Hints & Asset Loading — 예제 모음

리서치 기준일: 2026-04-04

## 1. hover 시 다음 route의 host 연결과 ESM chunk 다운로드를 같이 예열한다

```jsx
import { preconnect, preloadModule } from 'react-dom';

function ProductLink() {
  function warm() {
    preconnect('https://static.example-cdn.com');
    preloadModule('/build/product-page.js', { as: 'script' });
  }

  return (
    <a href="/products/42" onMouseEnter={warm} onFocus={warm}>
      Open product
    </a>
  );
}
```

- CDN host는 미리 연결해 두고, 실제 route chunk는 module 단위로 먼저 받아 둔다.
- "어떤 파일을 받을지"까지 알고 있으므로 `preconnect`만으로 끝내지 않고 `preloadModule`까지 올린다.

- 출처: `.ref/react/reference/react-dom/preconnect.md`, `.ref/react/reference/react-dom/preloadModule.md`

## 2. 현재 화면이 바로 필요로 하는 stylesheet는 `preinit`, font는 `preload`로 나눈다

```jsx
import { preinit, preload } from 'react-dom';

export default function PromoPage() {
  preinit('/styles/promo.css', {
    as: 'style',
    precedence: 'high',
  });
  preload('/fonts/promo-heading.woff2', {
    as: 'font',
    type: 'font/woff2',
  });

  return <PromoHero />;
}
```

- CSS는 다운로드 후 곧바로 적용돼도 되므로 `preinit`.
- font는 적용 개념이 아니라 fetch만 앞당기면 되므로 `preload`.
- 아직 current page에 적용되면 안 되는 "다음 화면 CSS" 예열이라면 이 패턴보다 `preload(..., {as: 'style'})` 쪽이 더 안전하다.

- 출처: `.ref/react/reference/react-dom/preinit.md`, `.ref/react/reference/react-dom/preload.md`

## 3. responsive hero image는 `imageSrcSet` / `imageSizes`까지 같이 준다

```jsx
import { preload } from 'react-dom';

export default function LandingPage() {
  preload('/images/hero-1600.webp', {
    as: 'image',
    imageSrcSet: [
      '/images/hero-640.webp 640w',
      '/images/hero-1024.webp 1024w',
      '/images/hero-1600.webp 1600w',
    ].join(', '),
    imageSizes: '(max-width: 768px) 100vw, 1024px',
  });

  return <Hero />;
}
```

- 문서는 image preload의 동일성 판단에 `href`뿐 아니라 `imageSrcSet`, `imageSizes`도 포함한다고 설명한다.
- responsive image를 preload할 때는 이 옵션을 빼지 않는 편이 안전하다.

- 출처: `.ref/react/reference/react-dom/preload.md`

## 4. speculative 대상 domain이 많으면 `prefetchDNS`로 얕게 깐다

```jsx
import { prefetchDNS } from 'react-dom';

const speculativeHosts = [
  'https://img.partner-a.com',
  'https://img.partner-b.com',
  'https://img.partner-c.com',
];

function SearchResults() {
  speculativeHosts.forEach(prefetchDNS);
  return <ResultsGrid />;
}
```

- 여러 외부 이미지/파트너 도메인 중 일부만 실제로 쓰일 수 있다면 DNS lookup만 먼저 하는 편이 과한 connection warming보다 낫다.

- 출처: `.ref/react/reference/react-dom/prefetchDNS.md`

## 5. 결제 SDK처럼 host는 확실하지만 파일은 나중에 정해지면 `preconnect`를 쓴다

```jsx
import { preconnect } from 'react-dom';

function CheckoutButton() {
  function warm() {
    preconnect('https://payments.example.com');
  }

  return (
    <button onPointerEnter={warm} onFocus={warm} onClick={openCheckout}>
      Checkout
    </button>
  );
}
```

- 결제 플로우에 진입하면 해당 host로 뭔가는 요청할 것이 확실하지만, 정확한 script/font/style URL은 아직 모를 수 있다.
- 이런 경우는 `preload`보다 `preconnect`가 더 정확한 표현이다.

- 출처: `.ref/react/reference/react-dom/preconnect.md`

## 6. classic script는 "받기만"이면 `preload`, "바로 실행"이면 `preinit`이다

```jsx
import { preload, preinit } from 'react-dom';

function WarmMapResources() {
  preload('https://maps.example.com/sdk.js', { as: 'script' });
  preinit('https://maps.example.com/boot.js', { as: 'script' });
  return null;
}
```

- 같은 script 계열이어도 의도가 다르다.
- SDK 본체를 미리 받아 두기만 원하면 `preload`.
- 다운로드 직후 side effect가 시작돼도 되는 bootstrap script라면 `preinit`.

- 출처: `.ref/react/reference/react-dom/preload.md`, `.ref/react/reference/react-dom/preinit.md`

## 7. ESM route chunk는 `preloadModule`, 즉시 실행할 bootstrap module은 `preinitModule`로 나눈다

```jsx
import { preloadModule, preinitModule } from 'react-dom';

function EditorLauncher() {
  function warm() {
    preloadModule('/chunks/editor-page.js', { as: 'script' });
  }

  function open() {
    preinitModule('/chunks/editor-bootstrap.js', { as: 'script' });
    startEditor();
  }

  return (
    <button onMouseEnter={warm} onFocus={warm} onClick={open}>
      Open editor
    </button>
  );
}
```

- route/page chunk는 미리 fetch만 해 두는 경우가 많으므로 `preloadModule`.
- side effect가 있는 bootstrap module은 `preinitModule`이 더 직접적이다.

- 출처: `.ref/react/reference/react-dom/preloadModule.md`, `.ref/react/reference/react-dom/preinitModule.md`

## 8. SSR/RSC에서는 module scope 호출 대신 render path 안에서 호출한다

```jsx
import { preconnect, preinit } from 'react-dom';

preconnect('https://cdn.example.com');
// 브라우저에서는 동작할 수 있지만,
// SSR/RSC에서는 render path 밖 호출이라 무시될 수 있다.

export default async function DashboardPage() {
  const theme = await getTheme();

  preinit(`https://cdn.example.com/themes/${theme}.css`, {
    as: 'style',
    precedence: 'high',
  });

  return <Dashboard theme={theme} />;
}
```

- server에서는 render 중 또는 render에서 시작된 async context 안 호출만 의미가 있다.
- module scope에 둔 힌트보다, 실제 화면 렌더 함수 안에 둔 힌트가 SSR/RSC에서 안전하다.

- 출처: `.ref/react/reference/react-dom/preconnect.md`, `.ref/react/reference/react-dom/preinit.md`

## sources

- `.ref/react/reference/react-dom/prefetchDNS.md`
- `.ref/react/reference/react-dom/preconnect.md`
- `.ref/react/reference/react-dom/preload.md`
- `.ref/react/reference/react-dom/preloadModule.md`
- `.ref/react/reference/react-dom/preinit.md`
- `.ref/react/reference/react-dom/preinitModule.md`
- `.ref/react/reference/react-dom/components/link.md`
