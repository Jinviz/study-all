# React DOM SSR & Hydration — 핵심 분석

리서치 기준일: 2026-04-04

## 1. `createRoot`와 `hydrateRoot`는 같은 boot API가 아니다

- `createRoot`는 **비어 있는 클라이언트 DOM을 React가 새로 점유**할 때 쓰는 진입점이다.
- `hydrateRoot`는 **서버나 빌드 단계에서 이미 만들어 둔 HTML에 React를 붙이는 진입점**이다.
- 서버 렌더링이나 정적 생성으로 초기 HTML이 이미 있다면 `createRoot`를 쓰면 안 된다. 첫 `root.render`에서 기존 HTML을 지우고 처음부터 다시 만든다.
- 반대로 클라이언트 전용 앱인데 `hydrateRoot`를 쓰는 것도 맞지 않다.
- 둘 다 보통 앱당 한 번만 호출하고, 여러 root가 있다면 `useId` 충돌 방지를 위해 `identifierPrefix`를 관리해야 한다.

실무 해석:
- "초기 HTML을 재사용할 것인가"가 진입점 선택의 기준이다.
- SSR/SSG 경로에서는 `hydrateRoot`, CSR-only 경로에서는 `createRoot`를 기본값으로 둔다.

- 출처: `.ref/react/reference/react-dom/client/createRoot.md`, `.ref/react/reference/react-dom/client/hydrateRoot.md`, `.ref/react/reference/react-dom/client/index.md`

## 2. Hydration의 계약은 "best effort patch"가 아니라 "동일한 첫 렌더"다

- `hydrateRoot`는 서버 HTML과 클라이언트 첫 렌더 결과가 **동일**하다고 가정한다.
- mismatch는 개발 모드 경고 정도로 끝나는 사소한 문제가 아니라, React 문서 기준으로 **bug**로 취급해야 한다.
- React는 일부 mismatch에서 복구를 시도하지만, attribute 차이를 항상 고쳐 준다고 보장하지 않는다.
- 흔한 원인은 다음과 같다.
  - root 주변 불필요한 공백/개행
  - render 중 `typeof window !== 'undefined'` 같은 분기
  - `window.matchMedia` 같은 브라우저 전용 API 사용
  - 서버와 클라이언트가 다른 데이터를 렌더
- 정말 피할 수 없는 차이 한 요소에는 `suppressHydrationWarning`를 쓸 수 있지만, **한 단계 깊이의 escape hatch**일 뿐이며 mismatched text를 patch하려고 시도하지 않는다.
- 의도적으로 서버/클라이언트 UI를 다르게 보여야 하면 `useEffect` 이후 2-pass rendering으로 처리할 수 있지만, hydration 직후 한 번 더 동기 렌더가 일어나므로 비용이 있다.

운영 원칙:
- 첫 렌더는 무조건 동일하게 맞추고, 차이는 hydration 이후에만 낸다.
- `suppressHydrationWarning`은 timestamp 같은 좁은 예외에만 쓴다.

- 출처: `.ref/react/reference/react-dom/client/hydrateRoot.md`

## 3. Hydration 중 `root.render`를 섣불리 호출하면 재사용 경로를 깨뜨린다

- hydrated root에서도 `root.render`는 존재하지만, 보통 직접 쓸 일은 드물다.
- hydration이 끝나기 전에 `root.render`를 호출하면 React는 기존 서버 HTML을 **버리고 전체 root를 client rendering으로 전환**한다.
- hydration이 끝난 뒤 tree 구조가 맞는 상태에서 `root.render`를 호출하면 state를 보존할 수 있다.
- 따라서 hydration 직후 추가 초기화가 필요해 보여도, 우선은 component state update로 해결하는 편이 안전하다.

- 출처: `.ref/react/reference/react-dom/client/hydrateRoot.md`

## 4. SSR API 선택은 "런타임"과 "스트리밍 필요 여부"로 나눈다

- Web Streams 환경(Deno, modern edge, 일부 최신 런타임)에서는 `renderToReadableStream`을 쓴다.
- Node.js 환경에서는 `renderToPipeableStream`이 권장 경로다.
- `renderToString`은 legacy API다.
  - 스트리밍을 지원하지 않는다.
  - data를 기다리지 못한다.
  - Suspense에서 실제 콘텐츠 대신 fallback만 HTML에 넣는다.
- 정리하면 선택 기준은 다음과 같다.

| 상황 | 우선 선택 |
|---|---|
| Node 서버에서 progressive SSR | `renderToPipeableStream` |
| Edge/Deno/Web Streams 런타임에서 progressive SSR | `renderToReadableStream` |
| build time/SSG에서 모든 data를 기다린 정적 HTML | `prerender` 또는 `prerenderToNodeStream` |
| 스트림이 전혀 없는 환경의 레거시 유지 | `renderToString` |

실무 해석:
- 지금 새로 설계하는 SSR에서 `renderToString`을 기본값으로 두면 안 된다.
- `renderToString`은 "스트리밍이 안 되는 환경에서만 유지하는 fallback"에 가깝다.

- 출처: `.ref/react/reference/react-dom/server/index.md`, `.ref/react/reference/react-dom/server/renderToReadableStream.md`, `.ref/react/reference/react-dom/server/renderToPipeableStream.md`, `.ref/react/reference/react-dom/server/renderToString.md`

## 5. 스트리밍 SSR의 핵심은 shell과 Suspense 경계 설계다

- 스트리밍 SSR에서 **shell**은 어떤 `<Suspense>`에도 감싸이지 않은 바깥 부분이다.
- shell이 먼저 준비되면 React는 그 시점부터 HTML을 흘려 보낼 수 있다.
- Suspense 안쪽의 느린 부분은 fallback을 먼저 보내고, 준비되면 나중에 교체한다.
- shell을 root-level spinner 하나로 두면 너무 빨리 스트리밍되더라도 UX가 나빠질 수 있다.
- 문서가 권장하는 방향은 "최소하지만 완결된 레이아웃"이 shell이 되게 Suspense를 배치하는 것이다.

핵심 구분:
- `renderToReadableStream`은 Promise가 **shell 준비 시점**에 resolve된다.
- `renderToPipeableStream`은 `onShellReady`에서 streaming 시작 시점을 직접 잡는다.
- crawler나 static generation은 `stream.allReady` 또는 `onAllReady`를 써서 모든 content가 준비된 뒤 최종 HTML을 보낼 수 있다.

- 출처: `.ref/react/reference/react-dom/server/renderToReadableStream.md`, `.ref/react/reference/react-dom/server/renderToPipeableStream.md`

## 6. SSR 에러 처리는 "shell 안"과 "shell 밖"을 분리해서 봐야 한다

- shell 내부에서 에러가 나면 의미 있는 초기 HTML을 보낼 수 없으므로, fallback HTML 문서를 별도로 보내는 쪽으로 처리한다.
  - Web Streams 쪽은 `try/catch`
  - Node 쪽은 `onShellError`
- shell 밖, 즉 Suspense boundary 내부에서 에러가 나면 React는 서버에서 fallback을 보내고 **클라이언트에서 재시도**한다.
- 이 경우 사용자는 로딩 fallback만 보다가 정상 렌더로 복구될 수 있고, 서버 `onError`와 클라이언트 `onRecoverableError`는 모두 호출될 수 있다.
- 상태 코드는 shell을 내보내기 전에만 확정할 수 있다. 한 번 스트리밍을 시작하면 바꿀 수 없다.
- React 19에서는 render error가 예전처럼 다시 throw되는 모델이 아니라, `createRoot`/`hydrateRoot`의 `onCaughtError`, `onUncaughtError`, `onRecoverableError`로 수집하는 모델이 공식화됐다.

운영 원칙:
- 서버 에러 로깅은 `onError`, 클라이언트 recoverable hydration/SSR 에러 로깅은 `onRecoverableError`로 분리한다.
- status code가 중요한 콘텐츠면 Suspense boundary 바깥, 즉 shell 쪽으로 끌어올리는 것이 더 명확하다.

- 출처: `.ref/react/reference/react-dom/server/renderToReadableStream.md`, `.ref/react/reference/react-dom/server/renderToPipeableStream.md`, `.ref/react/reference/react-dom/client/createRoot.md`, `.ref/react/reference/react-dom/client/hydrateRoot.md`, `.ref/react/blog/2024/04/25/react-19-upgrade-guide.md`

## 7. `prerender`는 SSR의 축이 아니라 SSG/partial pre-rendering의 축이다

- `prerender`는 static API다. Suspense data까지 모두 기다린 뒤 결과를 내놓는다.
- 따라서 progressive reveal이 목적이면 `prerender`가 아니라 `renderToReadableStream`/`renderToPipeableStream`을 써야 한다.
- `prerender`는 정적 HTML 생성용이고, 필요하면 hydration을 위한 bootstrap script를 함께 넣을 수 있다.
- `prerender`는 abort할 수 있고, abort 시 미완성 Suspense boundary는 fallback 상태로 prelude에 포함된다.
- 이 미완성 상태는 `postponed`로 남고, 이후:
  - `resume`으로 이어서 **SSR stream**으로 마저 보낼 수 있고
  - `resumeAndPrerender`로 이어서 **정적 HTML**로 끝낼 수 있다

실무 해석:
- `prerender`는 "SSR의 느린 버전"이 아니라 "모든 data를 기다리는 static generation API"다.
- 부분 선계산 후 나중에 이어 그리는 설계가 필요할 때 partial pre-rendering과 같이 본다.

- 출처: `.ref/react/reference/react-dom/static/prerender.md`, `.ref/react/reference/react-dom/static/resumeAndPrerender.md`, `.ref/react/reference/react-dom/server/resume.md`, `.ref/react/reference/react-dom/static/index.md`

## 8. Partial Pre-rendering은 `prelude`와 `postponed`를 분리 저장하는 모델이다

- partial pre-rendering은 "지금 계산 가능한 정적 껍데기"와 "나중에 이어 그릴 상태"를 분리한다.
- `prerender` 결과의 `prelude`는 즉시 CDN/클라이언트로 보낼 수 있는 HTML이고, `postponed`는 나중에 resume하기 위한 opaque state다.
- 이후 요청/상황에 따라 `resume` 또는 `resumeAndPrerender`를 선택한다.
- 중요한 제약:
  - bootstrap script 설정은 `resume`이 아니라 **초기 `prerender` 쪽**에서 넣는다
  - `identifierPrefix`도 `prerender`와 hydration 사이에서 일관돼야 한다
  - prerender 자체에는 request-unique nonce를 넣지 못한다
- React 19.2 문서에서는 이 흐름을 Partial Pre-rendering의 대표 시나리오로 소개한다.

- 출처: `.ref/react/reference/react-dom/static/prerender.md`, `.ref/react/reference/react-dom/server/resume.md`, `.ref/react/reference/react-dom/static/resumeAndPrerender.md`, `.ref/react/blog/2025/10/01/react-19-2.md`

## 9. 실무 체크리스트

- 초기 HTML이 이미 있으면 `createRoot`가 아니라 `hydrateRoot`를 쓴다.
- 서버/클라이언트 첫 렌더는 반드시 같게 맞춘다.
- `suppressHydrationWarning`은 좁은 escape hatch로만 쓴다.
- Node는 `renderToPipeableStream`, Edge/Web Streams는 `renderToReadableStream`을 기본값으로 둔다.
- shell은 "최소하지만 완결된 레이아웃"이 되게 설계한다.
- status code 결정이 중요하면 shell과 Suspense 경계를 먼저 다시 본다.
- crawler/SSG는 `allReady` 또는 static API를 쓴다.
- `renderToString`은 신규 기본값이 아니라 레거시 fallback이다.
- partial pre-rendering에서는 `prerender` 단계의 bootstrap/identifier 설정과 `resume` 단계의 continuation 책임을 분리한다.

## sources

- `.ref/react/reference/react-dom/client/index.md`
- `.ref/react/reference/react-dom/client/createRoot.md`
- `.ref/react/reference/react-dom/client/hydrateRoot.md`
- `.ref/react/reference/react-dom/server/index.md`
- `.ref/react/reference/react-dom/server/renderToReadableStream.md`
- `.ref/react/reference/react-dom/server/renderToPipeableStream.md`
- `.ref/react/reference/react-dom/server/renderToString.md`
- `.ref/react/reference/react-dom/static/index.md`
- `.ref/react/reference/react-dom/static/prerender.md`
- `.ref/react/reference/react-dom/server/resume.md`
- `.ref/react/reference/react-dom/static/resumeAndPrerender.md`
- `.ref/react/blog/2024/04/25/react-19-upgrade-guide.md`
- `.ref/react/blog/2025/10/01/react-19-2.md`
