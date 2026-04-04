# React DOM SSR & Hydration — 예제 모음

리서치 기준일: 2026-04-04

## 1. CSR-only 앱은 `createRoot`로 시작한다

```jsx
// index.js
import { createRoot } from 'react-dom/client';
import App from './App.js';

const root = createRoot(document.getElementById('root'));
root.render(<App />);
```

- 기존 HTML을 재사용하지 않고 클라이언트에서 새로 렌더한다.
- 서버가 이미 만든 HTML이 있다면 이 경로를 쓰면 안 된다.

- 출처: `.ref/react/reference/react-dom/client/createRoot.md`

## 2. SSR/SSG 앱은 `hydrateRoot`로 붙인다

```jsx
// client.js
import { hydrateRoot } from 'react-dom/client';
import App from './App.js';

hydrateRoot(document.getElementById('root'), <App />);
```

- 서버가 만든 HTML과 같은 tree를 넘겨야 한다.
- 이 단계의 목표는 "새로 그리기"가 아니라 "기존 HTML에 이벤트와 state를 붙이기"다.

- 출처: `.ref/react/reference/react-dom/client/hydrateRoot.md`

## 3. 전체 문서를 JSX로 렌더하고 `document` 자체를 hydrate한다

```jsx
// App.js
export default function App() {
  return (
    <html>
      <head>
        <meta charSet="utf-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1" />
        <title>My app</title>
      </head>
      <body>
        <Router />
      </body>
    </html>
  );
}
```

```jsx
// client.js
import { hydrateRoot } from 'react-dom/client';
import App from './App.js';

hydrateRoot(document, <App />);
```

- root `<div>`가 아니라 document 전체를 재사용하는 패턴이다.
- streaming SSR과 static prerender 예제 모두 이 구조를 기본으로 쓴다.

- 출처: `.ref/react/reference/react-dom/client/hydrateRoot.md`, `.ref/react/reference/react-dom/server/renderToReadableStream.md`, `.ref/react/reference/react-dom/server/renderToPipeableStream.md`, `.ref/react/reference/react-dom/static/prerender.md`

## 4. 피할 수 없는 timestamp 차이만 얕게 suppress한다

```jsx
export default function App() {
  return (
    <h1 suppressHydrationWarning={true}>
      Current Date: {new Date().toLocaleDateString()}
    </h1>
  );
}
```

- 한 요소의 text/attribute 차이만 조용히 넘길 때 쓴다.
- text를 맞춰 patch해 주는 기능이 아니므로 남용하면 안 된다.

- 출처: `.ref/react/reference/react-dom/client/hydrateRoot.md`

## 5. 서버/클라이언트 표시를 일부러 다르게 해야 하면 2-pass로 푼다

```jsx
import { useEffect, useState } from 'react';

export default function App() {
  const [isClient, setIsClient] = useState(false);

  useEffect(() => {
    setIsClient(true);
  }, []);

  return <h1>{isClient ? 'Is Client' : 'Is Server'}</h1>;
}
```

- 첫 렌더는 서버와 동일하게 `Is Server`를 내보내 mismatch를 피한다.
- hydration 직후 한 번 더 동기 렌더가 추가되므로 느린 환경에서는 비용을 의식해야 한다.

- 출처: `.ref/react/reference/react-dom/client/hydrateRoot.md`

## 6. Node SSR은 `renderToPipeableStream` + `onShellReady`가 기본이다

```jsx
import { renderToPipeableStream } from 'react-dom/server';

app.use('/', (request, response) => {
  let didError = false;

  const { pipe } = renderToPipeableStream(<App />, {
    bootstrapScripts: ['/main.js'],
    onShellReady() {
      response.statusCode = didError ? 500 : 200;
      response.setHeader('content-type', 'text/html');
      pipe(response);
    },
    onShellError() {
      response.statusCode = 500;
      response.setHeader('content-type', 'text/html');
      response.send('<h1>Something went wrong</h1>');
    },
    onError(error) {
      didError = true;
      console.error(error);
      logServerCrashReport(error);
    },
  });
});
```

- shell 준비 시점부터 스트리밍을 시작한다.
- shell 밖 오류는 fallback + client retry로 흘러갈 수 있으므로 `didError`는 참고 신호로만 본다.

- 출처: `.ref/react/reference/react-dom/server/renderToPipeableStream.md`

## 7. Edge/Web Streams SSR은 `renderToReadableStream`을 바로 Response에 넣는다

```jsx
import { renderToReadableStream } from 'react-dom/server';

export default async function handler(request) {
  let didError = false;

  try {
    const stream = await renderToReadableStream(<App />, {
      bootstrapScripts: ['/main.js'],
      onError(error) {
        didError = true;
        console.error(error);
      },
    });

    if (isCrawler(request)) {
      await stream.allReady;
    }

    return new Response(stream, {
      status: didError ? 500 : 200,
      headers: { 'content-type': 'text/html' },
    });
  } catch {
    return new Response('<h1>Something went wrong</h1>', {
      status: 500,
      headers: { 'content-type': 'text/html' },
    });
  }
}
```

- 일반 방문자는 progressive streaming을 받고, crawler는 `allReady` 후 최종 HTML을 받게 할 수 있다.

- 출처: `.ref/react/reference/react-dom/server/renderToReadableStream.md`

## 8. `renderToString`은 fallback-only Suspense 한계가 있다

```jsx
import { renderToString } from 'react-dom/server';

const html = renderToString(<App />);
```

- 즉시 string을 반환하므로 스트리밍을 못 한다.
- Suspense가 걸리면 실제 content를 기다리지 않고 fallback HTML만 넣는다.
- 새 구현의 기본값으로 두기보다, 스트림을 못 쓰는 환경에서만 유지하는 편이 맞다.

- 출처: `.ref/react/reference/react-dom/server/renderToString.md`

## 9. `prerender`는 static HTML을 끝까지 기다린다

```jsx
import { prerender } from 'react-dom/static';

async function buildPage() {
  const { prelude } = await prerender(<App />, {
    bootstrapScripts: ['/main.js'],
  });

  return new Response(prelude, {
    headers: { 'content-type': 'text/html' },
  });
}
```

- static generation용이다.
- progressive reveal은 없고, Suspense data까지 다 끝날 때까지 기다린다.

- 출처: `.ref/react/reference/react-dom/static/prerender.md`

## 10. partial pre-rendering은 `prerender` 후 `resume`으로 이어 간다

```jsx
import { prerender } from 'react-dom/static';
import { resume } from 'react-dom/server';

const controller = new AbortController();
const prerendered = prerender(<App />, {
  signal: controller.signal,
});

setTimeout(() => {
  controller.abort();
}, 50);

const { prelude, postponed } = await prerendered;
await sendPrelude(prelude);
await savePostponedState(postponed);

const stream = await resume(<App />, postponed);
await sendResumeStream(stream);
```

- 먼저 계산 가능한 정적 껍데기를 보낸 뒤, 나중에 이어서 SSR stream으로 채운다.
- bootstrap script와 `identifierPrefix` 같은 초기 설정은 `resume`이 아니라 최초 `prerender` 쪽에서 맞춘다.

- 출처: `.ref/react/reference/react-dom/static/prerender.md`, `.ref/react/reference/react-dom/server/resume.md`, `.ref/react/blog/2025/10/01/react-19-2.md`

## 11. React 19 root error handlers로 클라이언트 로그를 분리한다

```jsx
import { hydrateRoot } from 'react-dom/client';
import App from './App.js';

hydrateRoot(document.getElementById('root'), <App />, {
  onCaughtError(error, errorInfo) {
    reportCaught(error, errorInfo.componentStack);
  },
  onUncaughtError(error, errorInfo) {
    reportUncaught(error, errorInfo.componentStack);
  },
  onRecoverableError(error, errorInfo) {
    reportRecoverable(error, errorInfo.componentStack);
  },
});
```

- React 19에서는 render error를 다시 throw하는 모델에 기대기보다 root option으로 수집하는 편이 맞다.
- SSR 복구 경로에서 발생한 recoverable 오류도 여기서 분리 수집할 수 있다.

- 출처: `.ref/react/reference/react-dom/client/createRoot.md`, `.ref/react/reference/react-dom/client/hydrateRoot.md`, `.ref/react/blog/2024/04/25/react-19-upgrade-guide.md`

## sources

- `.ref/react/reference/react-dom/client/createRoot.md`
- `.ref/react/reference/react-dom/client/hydrateRoot.md`
- `.ref/react/reference/react-dom/server/renderToReadableStream.md`
- `.ref/react/reference/react-dom/server/renderToPipeableStream.md`
- `.ref/react/reference/react-dom/server/renderToString.md`
- `.ref/react/reference/react-dom/static/prerender.md`
- `.ref/react/reference/react-dom/server/resume.md`
- `.ref/react/blog/2024/04/25/react-19-upgrade-guide.md`
- `.ref/react/blog/2025/10/01/react-19-2.md`
