# Server Cache & Async Resources — 핵심 분석

리서치 기준일: 2026-04-04

## 1. 이 주제의 핵심은 "서버에서 시작한 비동기 작업을 어디서 공유하고, 어디서 기다리고, 언제 포기할지"를 React가 직접 조정한다는 점이다

- `cache`는 서버 렌더 안에서 중복 계산과 중복 fetch를 공유하게 해 준다.
- `use`는 Promise나 context 값을 렌더링 중 읽게 해 주며, Promise일 경우 Suspense와 Error Boundary에 연결된다.
- `cacheSignal`은 해당 cached work의 lifetime이 끝났을 때 abort를 알린다.
- 서버 렌더러는 Suspense 경계를 기준으로 데이터를 기다리거나, fallback을 먼저 보내고 나중에 이어서 보낸다.

실무 해석:
- 이 주제는 단일 API보다도 `cache` + `use` + Suspense + server renderer의 조합을 한 모델로 이해해야 한다.

- 출처: `.ref/react/reference/react/cache.md`, `.ref/react/reference/react/cacheSignal.md`, `.ref/react/reference/react/use.md`, `.ref/react/reference/react-dom/server/renderToReadableStream.md`, `.ref/react/reference/react-dom/static/prerender.md`

## 2. `cache`는 Server Components 전용의 request-scoped 공유 캐시다

- `cache(fn)`은 결과를 입력 기반으로 memoize한 새 함수를 반환한다.
- 이 캐시는 **서버 요청 단위**로 유지되고, 각 서버 요청마다 전체 cache가 invalidation된다.
- 같은 원본 함수라도 `cache(fn)`을 여러 번 호출하면 서로 다른 memoized function이 만들어지고 cache를 공유하지 않는다.
- 같은 memoized function을 여러 컴포넌트에서 import해서 호출해야 cache hit가 난다.
- `cache`는 결과뿐 아니라 **throw된 error도 cache**한다.

핵심 함정:
- component 안에서 `cache(fn)`을 다시 만들면 매 렌더마다 별도 cache가 생긴다.
- component 밖에서 memoized function을 호출해도 함수는 실행되지만 React cache는 사용되지 않는다.

- 출처: `.ref/react/reference/react/cache.md`

## 3. `cache`가 async function을 감싸면 "결과값"보다 먼저 "Promise 자체"를 공유한다

- async function을 `cache`로 감싸면 첫 호출에서 생성된 Promise가 cache된다.
- 이후 동일한 입력으로 호출하면 같은 Promise를 돌려주므로, 두 번째 호출은 새 fetch를 만들지 않고 같은 비동기 작업에 합류한다.
- 이 덕분에 부모에서 먼저 `getUser(id)`를 호출해 작업을 시작하고, 자식에서 나중에 `await getUser(id)` 하거나 `use(getUser(id))`로 기다리는 preload 패턴이 가능하다.

실무 해석:
- `cache`는 단순 dedupe가 아니라 "in-flight Promise 공유"가 본질이다.
- 그래서 server tree 여러 군데에서 같은 데이터를 읽더라도 동일 snapshot을 공유할 수 있다.

- 출처: `.ref/react/reference/react/cache.md`

## 4. `use`는 Promise를 읽을 수 있지만, server에서는 `async`/`await`가 기본이고 `use`는 client resume 쪽이 더 중요하다

- `use(resource)`는 Promise 또는 context를 읽는다.
- Promise를 받으면 pending 동안 suspend하고, Suspense fallback을 보여 준다. rejected Promise는 nearest Error Boundary로 올라간다.
- 문서는 Server Component에서 데이터를 읽을 때는 `use`보다 `async`/`await`를 선호하라고 명시한다.
  - `await`는 그 지점부터 렌더를 이어 간다.
  - `use`는 Promise가 풀린 뒤 컴포넌트를 다시 렌더한다.
- 반면 Client Component에서는 async component를 쓸 수 없으므로, 서버에서 만든 Promise를 받아 `use`로 읽는 패턴이 중요하다.

운영 원칙:
- server에서 반드시 먼저 필요한 핵심 데이터는 `await`.
- 아래 fold이거나 늦게 와도 되는 데이터는 Promise를 먼저 시작해 두고 client 쪽 Suspense + `use`로 이어받는 구조가 자연스럽다.

- 출처: `.ref/react/reference/react/use.md`, `.ref/react/reference/rsc/server-components.md`

## 5. Promise streaming의 좋은 패턴은 "server에서 시작, client에서 resume"이다

- Server Component는 Promise를 만들고 굳이 `await`하지 않은 채 Client Component에 prop으로 넘길 수 있다.
- Client Component는 그 Promise를 `use`로 읽고, Suspense boundary 아래에서 fallback을 보여 준다.
- 이렇게 하면 상단의 핵심 서버 콘텐츠는 막지 않으면서, 하위 우선순위 데이터는 나중에 도착하는 대로 드러낼 수 있다.
- 문서는 Client Component에서 Promise를 새로 만들기보다 **Server Component에서 Promise를 만들고 넘기라**고 권장한다. 서버에서 만든 Promise는 re-render 간 안정적이지만, client에서 직접 만든 Promise는 매 렌더마다 다시 만들어질 수 있기 때문이다.
- 서버에서 client로 넘기는 Promise의 resolved value는 serializable해야 한다.

- 출처: `.ref/react/reference/react/use.md`, `.ref/react/reference/rsc/server-components.md`

## 6. Suspense가 실제로 반응하는 비동기 소스는 제한적이다

- 서버 스트리밍 문서와 `prerender` 문서는 모두 같은 점을 강조한다.
- Suspense를 활성화하는 것은:
  - Suspense-enabled framework data fetching
  - `lazy`
  - `use`로 Promise 값을 읽는 것
- 반대로 Effect나 event handler 안 fetch는 Suspense가 잡아 주지 않는다.

실무 해석:
- `cache(fetchSomething)`만 있다고 자동으로 Suspense가 작동하는 것은 아니다.
- 렌더 중 `await`하거나 `use`로 읽는 경로, 혹은 framework가 제공하는 Suspense 통합 경로가 있어야 한다.

- 출처: `.ref/react/reference/react-dom/server/renderToReadableStream.md`, `.ref/react/reference/react-dom/static/prerender.md`, `.ref/react/reference/react/cache.md`, `.ref/react/reference/react/use.md`

## 7. `cacheSignal`은 "render abort signal"이 아니라 "cache lifetime signal"에 더 가깝다

- `cacheSignal()`은 렌더링 중 호출되면 `AbortSignal`을 반환하고, 그 외에는 `null`을 반환한다.
- 이 signal은 React가 해당 render/cached work를 더 이상 필요로 하지 않을 때 abort된다.
  - render 성공
  - render aborted
  - render failed
- 따라서 장시간 query나 fetch가 `AbortSignal`을 받을 수 있다면 `cacheSignal()`을 연결해 쓸 수 있다.
- 문서는 특히 deduped fetch 예제로 `cache(fetch)` + `signal: cacheSignal()` 조합을 보여 준다.

핵심 함정:
- render 밖에서 시작한 async work는 `cacheSignal`로 제대로 취소되지 않는다.
- Client Component에서는 현재 항상 `null`이지만, 문서는 미래에도 항상 null일 것이라고 가정하지 말라고 경고한다.

- 출처: `.ref/react/reference/react/cacheSignal.md`, `.ref/react/blog/2025/10/01/react-19-2.md`

## 8. abort 후 에러는 "실패"와 "취소"를 구분해서 다뤄야 한다

- `cacheSignal()?.aborted`를 보면 지금 에러가 실제 failure인지, React가 더 이상 이 결과를 쓰지 않아 취소된 것인지 구분할 수 있다.
- 문서는 cancellation 때문에 closed connection 같은 예외가 날 수 있으므로, abort된 경우는 로깅하지 않고 무시하는 패턴을 예시로 든다.

운영 원칙:
- infra/db layer에서 abort를 에러로만 취급하면 noisy logging이 생기기 쉽다.
- 취소는 정상 종료 경로로 분리하는 편이 운영에 유리하다.

- 출처: `.ref/react/reference/react/cacheSignal.md`

## 9. 서버 렌더링은 `renderToReadableStream`/`renderToPipeableStream`, 정적 생성은 `prerender`로 나뉜다

- streaming SSR API는 shell이 준비되면 먼저 HTML을 보내고, 늦는 Suspense boundary는 fallback을 먼저 보낸 뒤 나중에 실제 HTML과 inline script로 교체한다.
- `renderToReadableStream`/`renderToPipeableStream`의 abort는 "더 기다리지 않고 남은 fallback을 flush한 뒤 나머지는 client render로 넘긴다"는 성격이다.
- 반면 `prerender`는 모든 Suspense boundary가 해결될 때까지 기다린 뒤 정적 HTML을 만든다.
- 그래서 `prerender`는 SSG용, `renderToReadableStream`은 progressive streaming용으로 역할이 갈린다.

- 출처: `.ref/react/reference/react-dom/server/renderToReadableStream.md`, `.ref/react/reference/react-dom/server/renderToPipeableStream.md`, `.ref/react/reference/react-dom/static/prerender.md`

## 10. React 19.2의 partial pre-rendering은 abort를 "포기"가 아니라 "나중에 resume" 가능한 상태로 바꿨다

- `prerender`는 abort signal과 함께 쓰면 미완성 Suspense boundary를 fallback 상태로 남긴 `prelude`와, 나중에 이어 그릴 수 있는 `postponed` 상태를 반환할 수 있다.
- 이후:
  - `resume` / `resumeToPipeableStream`으로 SSR stream을 이어 만들거나
  - `resumeAndPrerender` / `resumeAndPrerenderToNodeStream`으로 다시 정적 HTML을 완성할 수 있다
- React 19.2 블로그는 이것을 Partial Pre-rendering이라고 부르며, 정적 부분은 CDN에 미리 두고 동적 부분은 나중에 resume하는 시나리오를 설명한다.

이 문단은 source에 근거한 해석이다:
- 기존 abort semantics는 "남은 부분은 client가 이어 받는다"에 가까웠다.
- 19.2의 prerender/resume 계열은 여기에 "postponed state를 저장해 서버가 나중에 다시 이어 그릴 수 있다"는 축을 추가한다.

- 출처: `.ref/react/reference/react-dom/static/prerender.md`, `.ref/react/blog/2025/10/01/react-19-2.md`

## 11. 실무 체크리스트

- Server Components에서 공유해야 하는 fetch/계산은 module-level `cache(fn)`으로 묶는다.
- 같은 cache를 쓰려면 같은 memoized function을 import해서 호출한다.
- 부모에서 먼저 호출해 Promise를 cache에 올리고, 자식에서 `await`/`use`로 소비하는 preload 패턴을 우선 검토한다.
- server 핵심 데이터는 `await`, 아래 fold 데이터나 낮은 우선순위 데이터는 Promise pass-through + client `use`를 고려한다.
- Suspense가 잡지 못하는 Effect/event handler fetch를 렌더링 경로와 혼동하지 않는다.
- 장시간 fetch/query는 `cacheSignal()`을 받을 수 있게 설계하고, abort 에러는 별도로 분기한다.
- SSR 스트리밍과 SSG를 혼동하지 않는다. progressive reveal이 목적이면 streaming SSR, 완전한 HTML 산출이 목적이면 `prerender`다.
- partial pre-rendering이 필요하면 `postponed` 상태 저장과 `resume*` API 연결 지점을 함께 설계한다.

## sources

- `.ref/react/reference/react/cache.md`
- `.ref/react/reference/react/cacheSignal.md`
- `.ref/react/reference/react/use.md`
- `.ref/react/reference/rsc/server-components.md`
- `.ref/react/reference/react-dom/server/renderToReadableStream.md`
- `.ref/react/reference/react-dom/server/renderToPipeableStream.md`
- `.ref/react/reference/react-dom/static/prerender.md`
- `.ref/react/blog/2025/10/01/react-19-2.md`
