# CLI & Dev Server — 예제 모음

리서치 기준일: 2026-04-05

## 1. 가장 기본적인 CLI 스크립트 구조

Vite 프로젝트의 기본 npm script는 보통 아래처럼 이해하면 된다.

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

이 세 줄은 각각 서로 다른 단계를 뜻한다.

```text
dev
  -> 소스 파일을 실시간 변환/서빙

build
  -> 최적화된 정적 산출물 생성

preview
  -> build 결과물을 로컬 HTTP 서버로 확인
```

즉 `preview`는 dev server의 대체제가 아니라 build 검증용이다.

- 출처: `.ref/vite-v8/guide/index.md`, `.ref/vite-v8/guide/cli.md`

## 2. root와 config를 바꾸어 시작하는 예

```bash
vite apps/web
vite apps/web --config apps/web/vite.config.ts --mode staging
vite apps/web --host 0.0.0.0 --port 4173 --strictPort
```

이 명령을 mental model로 풀면 아래와 같다.

```text
1. root = apps/web
2. config 파일 위치/모드 결정
3. host/port 정책 결정
4. dev server listen
5. URL 출력 + 필요 시 browser open
```

`--strictPort`를 주면 포트가 자동으로 밀리지 않기 때문에 reverse proxy나 외부 도구와 붙일 때 예측 가능성이 높아진다.

- 출처: `.ref/vite-v8/guide/cli.md`, `.ref/vite-v8/config/server-options.md`

## 3. 요청 하나가 처리되는 최소 흐름

아래 HTML을 생각해 보자.

```html
<!doctype html>
<html>
  <body>
    <script type="module" src="/src/main.ts"></script>
  </body>
</html>
```

`/` 요청 후 Vite 내부 흐름은 대략 이렇게 잡으면 된다.

```text
GET /
  -> index.html 읽기
  -> transformIndexHtml 훅 적용
  -> 브라우저가 /src/main.ts 요청
  -> resolveId
  -> load
  -> transform
  -> bare import가 있으면 dependency URL로 rewrite
  -> 결과 응답
```

이 예시는 dev server가 "정적 파일 서버"가 아니라, 요청마다 plugin pipeline을 실행하는 서버라는 점을 보여 준다.

- 출처: `.ref/vite-v8/guide/index.md`, `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v8/guide/features.md`

## 4. `createServer()`로 임베드하는 예

```ts
import { createServer } from 'vite'

const server = await createServer({
  configFile: false,
  root: import.meta.dirname,
  server: {
    port: 1337,
  },
})

await server.listen()
server.printUrls()
server.bindCLIShortcuts({ print: true })
```

이 예제의 의미는 CLI 없이도 같은 dev server 모델을 코드로 직접 띄울 수 있다는 것이다.

실무에서는 다음 상황에서 유용하다.

- custom Node server에 Vite를 embedding
- 테스트 harness나 로컬 tooling 안에서 dev server 제어
- middleware mode로 상위 서버 아래에 붙이기

- 출처: `.ref/vite-v8/guide/api-javascript.md`

## 5. middleware mode 사고방식

```ts
const vite = await createServer({
  server: {
    middlewareMode: {
      server: parentServer,
    },
  },
})

parentServer.use(vite.middlewares)
```

이 구조에서는 Vite가 "독립 HTTP 서버"라기보다 "상위 서버에 꽂는 middleware + transform runtime"이 된다.

```text
parent http server
  -> vite.middlewares
  -> 필요 시 proxy/ws/hmr 연계
```

이 패턴은 프레임워크나 사내 개발 서버 위에 Vite를 얹을 때의 기본 모델이다.

- 출처: `.ref/vite-v8/guide/api-javascript.md`

## 6. `configureServer`로 미들웨어를 끼워 넣는 예

```js
const myPlugin = () => ({
  name: 'configure-server',
  configureServer(server) {
    server.middlewares.use((req, res, next) => {
      // custom handle request
      next()
    })
  },
})
```

post middleware가 필요하면 함수를 반환한다.

```js
configureServer(server) {
  return () => {
    server.middlewares.use((req, res, next) => {
      next()
    })
  }
}
```

이 예제가 보여 주는 것은, Vite plugin이 단순 코드 변환기만이 아니라 dev server middleware 자체를 확장할 수 있다는 점이다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`

## 7. self-accepting HMR boundary 예

```js
export const count = 1

if (import.meta.hot) {
  import.meta.hot.accept((newModule) => {
    if (newModule) {
      console.log('updated count:', newModule.count)
    }
  })
}
```

이 코드는 이 모듈을 HMR boundary로 만든다.

```text
파일 변경
  -> 서버가 boundary까지 업데이트 전파
  -> boundary가 accept
  -> full reload 없이 부분 반영
```

중요한 점은 `import.meta.hot.accept(` 호출이 정적 분석 가능 형태로 코드에 있어야 한다는 것이다.

- 출처: `.ref/vite-v8/guide/api-hmr.md`

## 8. dependency 수락형 HMR 예

```js
import { foo } from './foo.js'

foo()

if (import.meta.hot) {
  import.meta.hot.accept('./foo.js', (newFoo) => {
    newFoo?.foo()
  })
}
```

이 패턴은 현재 모듈 자체를 다시 실행하지 않고, 특정 direct dependency의 업데이트만 받아 처리하는 예다.

- 출처: `.ref/vite-v8/guide/api-hmr.md`

## 9. HMR에서 상태 정리와 강제 전파 예

```js
if (import.meta.hot) {
  import.meta.hot.dispose((data) => {
    // side effect cleanup
  })

  import.meta.hot.accept((module) => {
    if (cannotHandleUpdate(module)) {
      import.meta.hot.invalidate('state shape changed')
    }
  })
}
```

이 예제는 두 상황을 보여 준다.

- `dispose`: 이전 모듈 인스턴스가 만든 side effect 정리
- `invalidate`: self-accepting boundary라도 처리 불가하면 상위 importers로 업데이트 전파

- 출처: `.ref/vite-v8/guide/api-hmr.md`

## 10. 플러그인에서 full reload를 강제하는 예

```js
handleHotUpdate({ server, modules, timestamp }) {
  const invalidated = new Set()

  for (const mod of modules) {
    server.moduleGraph.invalidateModule(mod, invalidated, timestamp, true)
  }

  server.ws.send({ type: 'full-reload' })
  return []
}
```

이 코드는 "HMR로는 의미 있게 갱신할 수 없는 변경"일 때의 플러그인 대응 예시다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`

## 11. custom HMR event 예

```js
handleHotUpdate({ server }) {
  server.ws.send({
    type: 'custom',
    event: 'special-update',
    data: {},
  })
  return []
}
```

클라이언트는 이렇게 받는다.

```js
if (import.meta.hot) {
  import.meta.hot.on('special-update', (data) => {
    // custom update handling
  })
}
```

이 패턴은 "파일 변경 -> 기본 HMR"이 아니라 "파일 변경 -> 도메인별 커스텀 동기화"가 필요한 툴링에서 유용하다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v8/guide/api-hmr.md`

## 12. 문제 진단 명령 예

### HMR 순환 의존 의심

```bash
vite --debug hmr
```

full reload가 자꾸 일어날 때 circular dependency 경로를 보는 데 쓴다.

### cold start / middleware 병목 의심

```bash
vite --profile --open
```

로딩 후 터미널에서 `p`를 눌러 CPU profile을 저장해 병목 플러그인/미들웨어를 찾는다.

### dependency cache 꼬임 의심

```bash
vite --force
```

linked dependency나 optimizer cache가 꼬였을 때 재최적화 기준 명령이다.

- 출처: `.ref/vite-v8/guide/cli.md`, `.ref/vite-v8/guide/troubleshooting.md`

## 13. 증상별 빠른 체크리스트

| 증상 | 먼저 볼 것 | 다음 단계 |
|---|---|---|
| 포트가 예상과 다름 | `server.port`, `--strictPort` | reverse proxy/HMR clientPort 점검 |
| 브라우저는 열리는데 WS가 안 붙음 | `server.hmr`, proxy의 WS 지원 | `clientPort`, `strictPort` 조정 |
| 파일 변경 감지가 안 됨 | watcher 환경, WSL2 | `server.watch` 계열 조정 |
| HMR 대신 full reload | boundary 부재, circular dependency | `vite --debug hmr` |
| 요청이 멈춤 | Linux fd/inotify limit | OS 한도 상향, watcher ignore |
| 브라우저 오류를 터미널에서 보고 싶음 | `server.forwardConsole` | log level 세분화 |

- 출처: `.ref/vite-v8/config/server-options.md`, `.ref/vite-v8/guide/troubleshooting.md`

## 14. v7 -> v8 관찰 포인트 예

| 항목 | v7 | v8 |
|---|---|---|
| `--configLoader bundle` 설명 | esbuild로 번들 | Rolldown으로 번들 |
| `server.forwardConsole` | 없음 | 있음 |

이 표는 `CLI 이름은 비슷하지만 내부 진단 경험은 달라졌다`는 점을 빠르게 보여 준다.

- 출처: `.ref/vite-v7/guide/cli.md`, `.ref/vite-v8/guide/cli.md`, `.ref/vite-v8/config/server-options.md`

## Sources

- 출처: `.ref/vite-v8/guide/cli.md`
- 출처: `.ref/vite-v8/guide/index.md`
- 출처: `.ref/vite-v8/guide/api-javascript.md`
- 출처: `.ref/vite-v8/guide/api-plugin.md`
- 출처: `.ref/vite-v8/guide/api-hmr.md`
- 출처: `.ref/vite-v8/config/server-options.md`
- 출처: `.ref/vite-v8/guide/troubleshooting.md`
- 출처: `.ref/vite-v7/guide/cli.md`
