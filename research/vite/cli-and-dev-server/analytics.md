# CLI & Dev Server — 핵심 분석

리서치 기준일: 2026-04-05

## 1. CLI는 단순 실행기가 아니라 Vite 동작 모드의 진입점이다

Vite CLI를 이해할 때 핵심은 명령이 많지 않다는 점보다, 각 명령이 **서로 다른 런타임 모델**을 여는 진입점이라는 점이다.

| 명령 | 역할 | 실무 해석 |
|---|---|---|
| `vite` | dev server 시작 | 개발 중 on-demand serve + HMR 모델 진입 |
| `vite build` | production build | 최적화된 산출물 생성 |
| `vite preview` | build 결과 로컬 확인 | 프로덕션과 비슷한 정적 결과 확인용 |
| `vite optimize` | dependency pre-bundle | 이미 deprecated, 보통 직접 호출하지 않음 |

실무적으로 가장 중요한 것은 `vite`와 `vite preview`를 혼동하지 않는 것이다.

- `vite`는 소스 코드와 module graph를 실시간으로 다루는 개발 서버다.
- `vite preview`는 이미 만들어진 `dist` 결과물을 서빙하는 확인용 서버다.
- 따라서 "빌드 결과가 실제로 어떻게 배포될지"를 확인하려면 `vite preview`, "개발 중 요청/변환/HMR 흐름"을 보려면 `vite`를 써야 한다.

- 출처: `.ref/vite-v8/guide/cli.md`, `.ref/vite-v7/guide/cli.md`

## 2. dev server 시작 흐름은 "root 결정 -> config 로딩 -> server 생성 -> URL 출력" 순서다

문서 기준으로 `vite [root]`는 현재 디렉터리 또는 전달된 root를 기준으로 dev server를 시작한다. 이때 중요한 초기화 포인트는 다음이다.

1. root 결정
2. config 파일 탐색 또는 `--config` 사용
3. mode, base, host, port, log level 등 CLI 옵션 병합
4. dev server 생성 및 listen
5. 필요 시 브라우저 open, CLI shortcut bind, URL 출력

JavaScript API 관점에서는 이 흐름이 `createServer()`와 `server.listen()`으로 드러난다. 즉 CLI는 결국 `ViteDevServer`를 만드는 표준 진입점이고, 필요하면 같은 모델을 JS API로 직접 제어할 수 있다.

- 출처: `.ref/vite-v8/guide/cli.md`, `.ref/vite-v8/guide/index.md`, `.ref/vite-v8/guide/api-javascript.md`, `.ref/vite-v7/guide/api-javascript.md`

## 3. `ViteDevServer`를 보면 dev server의 실제 책임이 드러난다

`ViteDevServer` 인터페이스를 보면, Vite dev server는 단순 파일 서버가 아니라 다음 하위 시스템을 묶는 coordinator다.

| 구성요소 | 역할 |
|---|---|
| `middlewares` | connect 기반 HTTP 미들웨어 체인 |
| `httpServer` | 실제 Node HTTP 서버 |
| `watcher` | 파일 변경 감시 |
| `ws` | HMR용 WebSocket 서버 |
| `pluginContainer` | plugin hook 실행 컨테이너 |
| `moduleGraph` | import 관계, URL-파일 매핑, HMR 상태 추적 |
| `transformRequest()` | HTTP pipeline을 거치지 않고도 URL resolve/load/transform |
| `transformIndexHtml()` | HTML entry 변환 |
| `restart()` | 서버 재시작, 필요 시 dependency optimizer 재실행 |

즉 dev server는 "HTTP 응답기"라기보다, **요청 처리 + 파일 감시 + 그래프 유지 + HMR 신호 전파**를 한 번에 담당하는 런타임이다.

- 출처: `.ref/vite-v8/guide/api-javascript.md`, `.ref/vite-v7/guide/api-javascript.md`

## 4. 요청 처리의 핵심은 plugin container를 통한 `resolveId -> load -> transform` 흐름이다

Vite dev server는 incoming module request마다 plugin container를 통해 universal hooks를 실행한다.

- server start 시 1회: `options`, `buildStart`
- 각 모듈 요청마다: `resolveId`, `load`, `transform`
- server close 시: `buildEnd`, `closeBundle`

여기서 중요한 해석은 다음이다.

### dev는 build의 축소판이 아니다
- dev에서는 output generation hooks가 호출되지 않는다.
- `moduleParsed`도 성능 때문에 호출되지 않는다.
- 즉 dev는 "번들 생성 과정"이 아니라, **요청 단위 변환 파이프라인**이다.

### HTML도 요청 파이프라인에 들어간다
- `transformIndexHtml` 훅은 `index.html` 같은 entry HTML을 변환한다.
- 이 때문에 Vite의 HTML은 템플릿 파일이 아니라 dev pipeline의 일부다.

### importer가 항상 완벽하지 않을 수 있다
- unbundled dev server 특성상 일부 `resolveId` 호출의 importer는 generic root `index.html` 절대경로처럼 보일 수 있다.
- 따라서 플러그인 개발 시 "항상 정확한 importer를 받을 것"이라고 가정하면 안 된다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v8/guide/index.md`

## 5. `configureServer`는 dev server 내부로 개입하는 공식 확장 지점이다

`configureServer`는 단순 부가 기능 hook이 아니라, dev server middleware 체인과 내부 객체에 접근하는 핵심 확장 지점이다.

- `server.middlewares.use(...)`로 요청 가로채기 가능
- `server.ws`, `server.moduleGraph`, `server.watcher` 참조 저장 가능
- pre-middleware, post-middleware 위치를 선택 가능

특히 중요한 제약은 이것이다.

- `configureServer`는 dev 전용이다.
- production build에서는 호출되지 않는다.

따라서 플러그인 로직에서 `configureServer`에서 받은 `server` 객체를 다른 훅에서 재사용한다면, 반드시 "serve에서만 존재"한다는 조건을 방어해야 한다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`

## 6. HMR은 WebSocket 이벤트와 HMR boundary 모델 위에서 동작한다

Vite의 HMR은 클라이언트 측 `import.meta.hot` API와 서버 측 `handleHotUpdate`/`ws`가 맞물리는 구조다.

### 클라이언트 측 핵심
- `import.meta.hot.accept(...)`
- `import.meta.hot.dispose(...)`
- `import.meta.hot.prune(...)`
- `import.meta.hot.invalidate(...)`
- `import.meta.hot.on/off/send(...)`

여기서 가장 중요한 개념은 **HMR boundary**다.

- `accept()`를 호출한 모듈이 경계가 된다.
- 변경 전파는 이 경계까지 정밀하게 올라간다.
- 경계가 없거나 처리 불가하면 full reload로 올라간다.

문서가 명시하듯 Vite HMR은 원래 import 자체를 완전히 교체하는 복잡한 proxy 모델을 택하지 않는다. 대신 대부분의 개발 상황에 충분한 단순 모델을 택해 비용을 줄인다.

즉 Vite HMR은 "모듈 시스템 전체를 완벽하게 시뮬레이션"하려는 접근이 아니라, **개발 생산성에 충분한 정밀도와 속도 사이의 절충**이다.

- 출처: `.ref/vite-v8/guide/api-hmr.md`

## 7. 서버 측 HMR 제어는 `handleHotUpdate`와 `server.ws`에서 이뤄진다

플러그인 수준에서 HMR을 제어할 때는 `handleHotUpdate(ctx)`가 기준점이다.

이 hook에서 할 수 있는 일:

- 영향받는 `modules` 집합을 좁혀 더 정확한 HMR 수행
- 빈 배열을 반환하고 full reload 강제
- 빈 배열을 반환하고 custom event를 클라이언트로 송신

이 설계는 중요하다. Vite는 HMR을 완전히 숨기지 않고, 필요하면 플러그인 저자가 HMR 전략 자체를 바꿀 수 있게 해 둔다. 즉 HMR은 고정된 black box가 아니라 **module graph + websocket + plugin hook**으로 노출된 조정 가능한 메커니즘이다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v8/guide/api-hmr.md`

## 8. dev server는 on-demand 모델이라 cold start 최적화와 요청 idle 대기가 함께 존재한다

`waitForRequestsIdle()` 문서는 Vite의 dev server 성격을 잘 보여 준다.

- 기본 모델은 on-demand 처리다.
- 하지만 어떤 도구는 초기 정적 import들이 어느 정도 처리될 때까지 기다려야 DX가 좋아진다.
- 그래서 Vite는 예외적으로 "요청이 잠잠해질 때까지 대기"하는 escape hatch를 제공한다.

이 점은 실무적으로 중요하다. Vite는 원칙적으로 모든 것을 선행 처리하지 않는다. 대신 정말 필요한 도구만 예외 경로를 써서 on-demand 모델의 빈틈을 메운다.

- 출처: `.ref/vite-v8/guide/api-javascript.md`, `.ref/vite-v7/guide/api-javascript.md`

## 9. 진단 포인트는 CLI 플래그, server 옵션, troubleshooting 문서 세 축으로 봐야 한다

문제 진단은 단일 옵션으로 끝나지 않는다. 문서상 유효한 진단 축은 아래 세 가지다.

### 9.1 CLI 진단 플래그
- `vite --debug [feat]`
- `vite --debug hmr`
- `vite --profile`
- `vite --force`

### 9.2 server 옵션 기반 진단
- `server.strictPort`: 포트가 자동 변경되어 주소가 꼬이는 문제 방지
- `server.hmr.*`: reverse proxy/WebSocket 주소 불일치 조정
- `server.host`: LAN, container, WSL2 접근 문제 조정
- `server.forwardConsole` (v8): 브라우저 runtime 오류를 터미널에서 직접 관찰

### 9.3 증상별 troubleshooting
- 요청이 영원히 멈춤: file descriptor / inotify limit 의심
- HMR 대신 full reload: circular dependency 또는 boundary 부재 의심
- 변경 감지 안 됨: watcher/WSL2 조건 의심
- 네트워크 요청 정지: self-signed SSL과 캐시 정책 문제 의심

즉 디버깅 순서는 보통 `CLI 로그 -> server address/HMR 설정 -> OS/watcher 한계 -> module graph/HMR 구조` 순으로 좁히는 편이 맞다.

- 출처: `.ref/vite-v8/guide/cli.md`, `.ref/vite-v8/config/server-options.md`, `.ref/vite-v8/guide/troubleshooting.md`, `.ref/vite-v7/guide/troubleshooting.md`

## 10. v7과 v8의 차이는 CLI 표면보다 내부 구현과 관찰성에 있다

CLI 표면은 v7과 v8에서 거의 동일하다.

- `vite`, `vite build`, `vite preview`, `vite optimize`
- `--host`, `--port`, `--strictPort`, `--force`, `--debug`, `--profile`

하지만 두 가지 차이는 실무적으로 의미가 있다.

### 10.1 `configLoader`의 기본 번들러 설명이 바뀜
- v7 문서: `bundle`은 esbuild 기반
- v8 문서: `bundle`은 Rolldown 기반

이는 "CLI 감각"은 유지되지만 config 로딩 내부 파이프라인도 v8 toolchain 변화에 맞춰 이동했음을 보여 준다.

### 10.2 `server.forwardConsole`은 v8 진단 경험을 바꾼다
- v8에서는 브라우저 runtime error/log를 서버 터미널로 forward 가능
- coding agent나 원격 터미널 중심 작업에서 특히 유용

즉 v8의 변화는 명령 이름보다, **내부 처리 일관성 + 디버깅 가시성** 쪽에 가깝다.

- 출처: `.ref/vite-v7/guide/cli.md`, `.ref/vite-v8/guide/cli.md`, `.ref/vite-v8/config/server-options.md`

## 11. 실무용 요약

- `vite`는 단순 실행 명령이 아니라, module graph와 HMR을 유지하는 dev runtime을 여는 명령이다.
- dev server 요청 흐름의 최소 모델은 `resolveId -> load -> transform`이며, HTML entry도 그 파이프라인 일부다.
- `configureServer`와 `handleHotUpdate`를 이해하면 Vite dev server 확장 포인트의 대부분을 설명할 수 있다.
- HMR 문제는 보통 "boundary 부재", "circular dependency", "WebSocket 주소 불일치", "watcher 한계" 네 축에서 발생한다.
- v8는 CLI 표면보다 관찰성과 내부 toolchain 측면의 변화가 더 크다.

## Sources

- 출처: `.ref/vite-v8/guide/cli.md`
- 출처: `.ref/vite-v8/guide/index.md`
- 출처: `.ref/vite-v8/guide/api-javascript.md`
- 출처: `.ref/vite-v8/guide/api-plugin.md`
- 출처: `.ref/vite-v8/guide/api-hmr.md`
- 출처: `.ref/vite-v8/config/server-options.md`
- 출처: `.ref/vite-v8/guide/troubleshooting.md`
- 출처: `.ref/vite-v7/guide/cli.md`
- 출처: `.ref/vite-v7/guide/api-javascript.md`
- 출처: `.ref/vite-v7/guide/troubleshooting.md`
