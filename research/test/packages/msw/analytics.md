# Package: MSW — 핵심 분석

리서치 기준일: 2026-04-04

## 1. MSW는 "테스트용 fetch mock"이 아니라 독립된 네트워크 계층이다

- MSW 문서는 API mocking을 특정 테스트 도구의 기능이 아니라 애플리케이션 옆에 두는 독립 계층으로 설명한다.
- 이 관점에서 MSW의 핵심 단위는 함수 stub이 아니라 "request X가 오면 response Y를 돌려준다"는 network behavior다.
- 따라서 MSW 도입은 테스트 편의 기능 하나를 추가하는 것보다, 개발/테스트/디버깅에서 같은 네트워크 계약을 재사용하는 방향에 가깝다.

정리:

- MSW는 test runner 종속 도구가 아니다
- mock보다 network behavior라는 mental model이 더 정확하다
- 같은 handler를 로컬 개발, 자동 테스트, 버그 재현에 함께 쓸 수 있다

## 2. 패키지 중심 철학은 standard-first, client-agnostic, zero-code-change다

- HTTP는 `http`, GraphQL은 `graphql`, WebSocket은 `ws` namespace로 다루며, 기본 인터페이스는 Fetch API와 WebSocket 표준을 따른다.
- intercepted request는 실제 `Request`, mocked response는 실제 `Response`를 쓰므로 request client 전환과 무관하게 handler를 유지하기 쉽다.
- comparison 문서도 MSW의 강점을 "코드 수정 없이, 어떤 request client와도 동작하고, browser와 Node에서 재사용 가능하다"는 점으로 정리한다.

정리:

- request client를 바꾸어도 handler contract는 유지된다
- JSON DSL이나 전용 mock 문법보다 웹 표준 API에 더 가깝다
- 테스트 코드가 아니라 네트워크 계약을 자산으로 쌓는 구조다

## 3. 기본 실행 모델은 HTTP/GraphQL의 network-first, WebSocket의 mock-first다

- defaults 문서는 MSW가 기본적으로 네트워크를 가로막지 않고, handler가 명시적으로 처리할 때만 개입한다고 설명한다.
- 즉 HTTP/GraphQL에서는 handler가 없으면 request는 기본 passthrough된다.
- 반대로 WebSocket은 스펙 제약 때문에 기본이 mock-first다. intercepted connection은 기본적으로 열린 실제 서버 연결을 만들지 않는다.
- WebSocket은 필요할 때만 `server.connect()`로 실제 서버 연결을 붙인다.

정리:

- HTTP/GraphQL은 "필요한 것만 mock"이 기본값이다
- WebSocket은 "명시적으로 연결하기 전까지는 실제 서버 연결 없음"이 기본값이다
- 프로토콜마다 기본 동작이 다르므로 같은 감각으로 다루면 오해하기 쉽다

## 4. handler 실행은 fallthrough와 order sensitivity를 전제로 한다

- defaults 문서는 하나의 request가 여러 handler와 매치될 수 있지만, 실제로 request를 handled 상태로 만드는 건 한 handler뿐이라고 설명한다.
- handler는 왼쪽에서 오른쪽으로 평가되고, runtime override는 앞에 prepend되므로 우선순위를 가진다.
- resolver가 `Response`를 반환하면 그 자리에서 handling이 끝난다.
- `passthrough()`를 반환해도 handled로 간주되므로 뒤의 handler는 더 이상 개입하지 못한다.
- 아무것도 반환하지 않으면 다음 handler로 계속 fall through할 수 있다.

정리:

- MSW handler 배열은 단순 목록이 아니라 우선순위가 있는 pipeline이다
- logging/introspection handler와 response handler를 층처럼 쌓을 수 있다
- `passthrough()`와 "return nothing"은 의미가 다르다

## 5. browser와 Node 통합 방식은 다르지만 handler 자산은 같다

### 5-1. Browser

- browser integration은 `setupWorker(...handlers)`로 시작한다.
- `worker.start()`는 Service Worker 등록과 활성화 때문에 비동기이며, 문서는 반드시 await하라고 경고한다.
- worker script는 `msw init <PUBLIC_DIR> --save`로 public directory에 두고 실제로 서빙돼야 한다.
- root가 아닌 경로에 worker를 등록하면 제어 범위가 줄어들 수 있다.

### 5-2. Node

- Node integration은 `setupServer(...handlers)`를 사용한다.
- `server.listen()`은 worker 등록이 없으므로 동기다.
- 테스트 러너에서는 `beforeAll -> afterEach.resetHandlers -> afterAll.close` 패턴이 기본이다.

정리:

- handler는 공유되지만 integration point는 환경별로 분리한다
- browser는 worker script와 async startup이 중요하다
- Node는 process-level interception과 lifecycle hook 배치가 중요하다

## 6. handler 설계의 기본값은 happy path baseline + runtime override다

- structuring-handlers 문서는 성공 상태를 하나의 `handlers.js`에 두고, 에러/예외 상태는 테스트별 runtime override로 분리하라고 권한다.
- network-behavior-overrides 문서는 `setupServer`/`setupWorker`에 준 handler를 initial handlers, `.use()`로 추가한 것을 runtime handlers로 구분한다.
- `.use()`는 runtime handler를 앞에 prepend해서 우선 처리하게 만든다.
- runtime override는 permanent와 `{ once: true }` one-time override 둘 다 가능하다.

정리:

- 공통 happy path는 baseline handler로 유지한다
- 실패/edge case는 테스트 안에서 `.use()`로 추가한다
- baseline 자체를 자주 갈아끼우는 것보다 override/reset 패턴이 예측 가능하다

## 7. handler 수가 커지면 도메인별 분해와 조합이 자연스럽다

- structuring-handlers 문서는 `mocks/handlers/user.ts`, `checkout.ts` 같은 도메인 단위 분할을 권장한다.
- root `handlers/index.ts`에서 배열을 합쳐 전체 네트워크 설명을 만들 수 있다.
- 큰 테스트 스위트에서는 필요한 domain handlers만 선택적으로 `.use(...handlers)` 하는 방식도 가능하다.
- 반복 로직은 utility나 higher-order resolver로 추출하라고 제안한다.

정리:

- "엔드포인트 하나당 파일 하나"보다 "도메인 단위 grouping"이 읽기 쉽다
- 네트워크 설명은 단일 거대 배열보다 조합 가능한 조각으로 관리하는 편이 낫다
- 인증, 에러 포맷, delay 같은 공통 규칙은 resolver helper로 끌어올릴 수 있다

## 8. request assertion보다 application outcome을 검증하는 편이 MSW 철학과 맞다

- avoid-request-assertions 문서는 intercepted request를 직접 assert하는 것을 기본적으로 권장하지 않는다.
- 대신 handler 안에서 request validity를 검사하고, 잘못된 경우 400/500 등 production-like response를 주라고 권한다.
- 테스트 본문은 그 결과로 UI나 호출자 상태가 어떻게 바뀌는지 검증해야 한다.
- 예외는 analytics나 monitoring처럼 애플리케이션에 직접 observable outcome이 없는 one-way request다. 이 경우 life-cycle events로 request를 관찰할 수 있다.

정리:

- MSW 테스트의 기본 assert 대상은 request 자체가 아니라 response outcome이다
- handler는 서버 관점에서 validation과 error path를 기술한다
- direct request assertion은 예외적 상황에만 제한적으로 쓴다

## 9. `onUnhandledRequest`와 runbook은 운영 품질에 큰 영향을 준다

- `server.listen()`과 `worker.start()`는 모두 `onUnhandledRequest` 옵션을 제공하며 기본값은 `warn`이다.
- 테스트 환경에서는 `error`가 더 안전한 기본값인 경우가 많다.
- custom callback을 주면 static asset 자동 무시 기본값에서 opt-out되므로, 필요하면 직접 common asset filtering을 고려해야 한다.
- runbook은 `server.events.on('request:start')`로 실제 intercepted request의 method와 absolute URL을 먼저 보라고 권한다.
- handler가 안 맞으면 predicate, base URL, 환경 설정부터 확인하라는 순서를 제시한다.

정리:

- 품질 관점에서는 unhandled request를 조용히 흘리지 않는 편이 낫다
- MSW 디버깅의 첫 단계는 "intercept는 되는가", 둘째는 "handler가 match되는가"다
- relative URL이 보이면 앱이나 테스트 환경 설정부터 의심해야 한다

## 10. 패키지 한계도 분명하다

- browser limitation으로는 Service Worker 기반 interception 특성상 XHR progress/upload progress event를 재현하지 못한다.
- Firefox는 XHR에 대해 worker에 `fetch` event를 보내지 않아 특정 XHR mock이 동작하지 않을 수 있다.
- Node limitation으로는 `net.connect()`/`net.createConnection()` 기반 direct network call은 intercept하지 못한다.
- 문서는 Undici처럼 `node:net`을 직접 쓰는 라이브러리를 예시로 든다.

정리:

- 브라우저와 Node 모두 "모든 네트워크를 100% 다 본다"는 전제를 두면 안 된다
- 문제가 생기면 라이브러리 버그보다 먼저 interception 경로 한계를 확인해야 한다
- 특수 클라이언트/XHR progress 시나리오는 별도 전략이 필요할 수 있다

## 11. 이 저장소 기준 실무용 해석

아래는 `.ref/msw` 문서를 바탕으로 한 [추론]이다.

- 이 저장소의 test research 문맥에서 MSW는 "프론트엔드 테스트의 기본 네트워크 가상화 계층"으로 읽는 편이 가장 자연스럽다.
- unit-level fetch function mock보다 `Page + Providers + MSW` 조합이 더 높은 fidelity를 준다는 앞선 리서치와도 잘 맞는다.
- package 문서 수준에서는 HTTP happy path baseline, runtime override, Node/browser dual integration, request assertion 회피가 MSW 사용의 핵심 축이다.

## 12. 실무용 체크리스트

- `handlers` 자산이 environment/tool과 분리돼 있는가
- happy path baseline과 per-test override가 분리돼 있는가
- `worker.start()`를 await하고 있는가
- 테스트 setup에서 `resetHandlers()`와 `close()`까지 포함하는가
- `onUnhandledRequest` 정책이 의도적으로 정해져 있는가
- request assertion 대신 response outcome을 검증하고 있는가
- browser/Node limitation 때문에 놓칠 수 있는 request path를 알고 있는가

## Sources

- 출처: .ref/msw/mswjs.io/src/content/docs/philosophy.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/comparison.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/quick-start.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/defaults.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/integrations/browser.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/integrations/node.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/best-practices/structuring-handlers.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/best-practices/network-behavior-overrides.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/best-practices/avoid-request-assertions.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/http/index.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/http/handling-requests.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/graphql/index.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/websocket/index.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/api/ws.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/api/setup-server/listen.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/api/setup-worker/start.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/limitations.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/runbook.mdx
