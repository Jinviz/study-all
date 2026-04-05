# SSR & Runtime Integration — 예제 모음

리서치 기준일: 2026-04-05

## 1. 가장 기본적인 SSR 파일 구조

```text
.
├── index.html
├── server.js
└── src/
    ├── main.ts
    ├── entry-client.ts
    └── entry-server.ts
```

각 파일의 역할은 보통 이렇게 나눈다.

```text
index.html
  -> client entry와 ssr placeholder를 가진 HTML shell

src/main.ts
  -> client/server 공용 app 생성 코드

src/entry-client.ts
  -> hydrate 또는 mount

src/entry-server.ts
  -> render(url) 제공

server.js
  -> Vite와 parent server를 결합
```

- 출처: `.ref/vite-v8/guide/ssr.md`

## 2. `ssrLoadModule` 기반 dev SSR 서버 예

```ts
import fs from 'node:fs'
import path from 'node:path'
import express from 'express'
import { createServer as createViteServer } from 'vite'

async function createServer() {
  const app = express()

  const vite = await createViteServer({
    server: { middlewareMode: true },
    appType: 'custom',
  })

  app.use(vite.middlewares)

  app.use('*', async (req, res, next) => {
    const url = req.originalUrl

    try {
      let template = fs.readFileSync(
        path.resolve(import.meta.dirname, 'index.html'),
        'utf-8',
      )

      template = await vite.transformIndexHtml(url, template)

      const { render } = await vite.ssrLoadModule('/src/entry-server.ts')
      const appHtml = await render(url)
      const html = template.replace('<!--ssr-outlet-->', appHtml)

      res.status(200).set({ 'Content-Type': 'text/html' }).end(html)
    } catch (error) {
      vite.ssrFixStacktrace(error as Error)
      next(error)
    }
  })

  app.listen(5173)
}

createServer()
```

이 예제의 핵심은 "Vite가 HTML 응답을 대신 만드는 것"이 아니라, parent server가 최종 응답을 만들고 Vite는 transform과 module execution만 담당한다는 점이다.

- 출처: `.ref/vite-v8/guide/ssr.md`, `.ref/vite-v8/guide/api-javascript.md`

## 3. Module Runner 기반 dev SSR 서버 예

```ts
import fs from 'node:fs'
import path from 'node:path'
import express from 'express'
import { createServer } from 'vite'

const vite = await createServer({
  server: { middlewareMode: true },
  appType: 'custom',
  environments: {
    server: {},
  },
})

const serverEnvironment = vite.environments.server
const app = express()

app.use(vite.middlewares)

app.use('*', async (req, res) => {
  const url = req.originalUrl
  let template = fs.readFileSync(
    path.resolve(import.meta.dirname, 'index.html'),
    'utf-8',
  )

  template = await vite.transformIndexHtml(url, template)

  const { render } = await serverEnvironment.runner.import(
    '/src/entry-server.ts',
  )

  const appHtml = await render(url)
  const html = template.replace('<!--ssr-outlet-->', appHtml)

  res.status(200).set({ 'Content-Type': 'text/html' }).end(html)
})
```

이 패턴은 `ssrLoadModule` 예제와 거의 같지만, 모듈 실행기를 `serverEnvironment.runner`로 분리해 장기적으로 custom runtime으로 확장하기 쉽다.

- 출처: `.ref/vite-v8/guide/api-environment-frameworks.md`, `.ref/vite-v8/changes/ssr-using-modulerunner.md`

## 4. dev/prod 분기 서버 예

```ts
import fs from 'node:fs'
import path from 'node:path'
import express from 'express'
import { createServer as createViteServer } from 'vite'

const isProd = process.env.NODE_ENV === 'production'
const app = express()

let vite: Awaited<ReturnType<typeof createViteServer>> | undefined
if (!isProd) {
  vite = await createViteServer({
    server: { middlewareMode: true },
    appType: 'custom',
  })
  app.use(vite.middlewares)
} else {
  app.use('/assets', express.static('dist/client/assets'))
}

app.use('*', async (req, res, next) => {
  const url = req.originalUrl

  try {
    const templatePath = isProd ? 'dist/client/index.html' : 'index.html'
    let template = fs.readFileSync(
      path.resolve(import.meta.dirname, templatePath),
      'utf-8',
    )

    if (!isProd) {
      if (!vite) throw new Error('Vite dev server is not initialized')
      template = await vite.transformIndexHtml(url, template)
    }

    const { render } = isProd
      ? await import('./dist/server/entry-server.js')
      : await vite!.ssrLoadModule('/src/entry-server.ts')

    const appHtml = await render(url)
    const html = template.replace('<!--ssr-outlet-->', appHtml)

    res.status(200).set({ 'Content-Type': 'text/html' }).end(html)
  } catch (error) {
    if (!isProd && vite) vite.ssrFixStacktrace(error as Error)
    next(error)
  }
})
```

이 구조를 읽는 포인트는 render 함수 계약은 유지하고, 템플릿과 로더만 dev/prod에 따라 교체한다는 점이다.

- 출처: `.ref/vite-v8/guide/ssr.md`

## 5. client build + server build + `ssrManifest` 스크립트 예

```json
{
  "scripts": {
    "dev": "node server.js",
    "build:client": "vite build --outDir dist/client --ssrManifest",
    "build:server": "vite build --outDir dist/server --ssr src/entry-server.ts"
  }
}
```

이 예제의 의미는 아래와 같다.

```text
build:client
  -> 브라우저용 asset + ssr-manifest 생성

build:server
  -> 서버가 import할 SSR entry 산출물 생성
```

`ssr-manifest.json`이 client build에서 나온다는 점이 핵심이다.

- 출처: `.ref/vite-v8/guide/ssr.md`, `.ref/vite-v8/config/build-options.md`

## 6. server entry의 HMR 경계를 좁히는 예

```ts
export async function render(url: string) {
  return `<div>url: ${url}</div>`
}

if (import.meta.hot) {
  import.meta.hot.accept()
}
```

이 코드는 Module Runner 기반 SSR dev에서 server file 변경이 전체 server module graph invalidation으로 번지는 것을 줄이는 데 도움을 준다.

- 출처: `.ref/vite-v8/guide/api-environment-frameworks.md`

## 7. SSR dependency 외부화 정책을 명시하는 예

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  ssr: {
    noExternal: ['some-esm-only-package'],
    external: ['large-native-addon'],
    resolve: {
      conditions: ['module', 'node', 'development'],
      externalConditions: ['node', 'development'],
    },
  },
})
```

이 설정을 읽는 법:

- `noExternal`: Vite transform을 거쳐야 하는 패키지
- `external`: 런타임이 직접 해석하게 둘 패키지
- `conditions`: non-externalized dependency의 해석 조건
- `externalConditions`: externalized import의 해석 조건

특히 `externalConditions`를 바꾸면 dev와 prod의 Node `--conditions`도 맞춰야 한다.

- 출처: `.ref/vite-v8/config/ssr-options.md`

## 8. worker runtime용 SSR 설정 예

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  ssr: {
    target: 'webworker',
    noExternal: true,
  },
  build: {
    ssr: 'src/entry-server.ts',
  },
})
```

이 조합은 worker 환경에서 self-contained SSR bundle을 만들고 싶을 때의 출발점이다. 이때 Node built-in에 기대는 코드는 에러로 드러난다.

- 출처: `.ref/vite-v8/guide/ssr.md`, `.ref/vite-v8/config/ssr-options.md`

## 9. plugin에서 client/SSR transform을 분기하는 예

```ts
import type { Plugin } from 'vite'

export default function ssrAwarePlugin(): Plugin {
  return {
    name: 'ssr-aware-plugin',
    transform(code, id, options) {
      if (!id.endsWith('.tsx')) return

      if (options?.ssr) {
        return code.replace('__RUNTIME__', '"server"')
      }

      return code.replace('__RUNTIME__', '"client"')
    },
  }
}
```

이 패턴은 SSR이 별도 번들 단계가 아니라, 같은 transform hook 안의 다른 실행 컨텍스트라는 점을 보여 준다.

- 출처: `.ref/vite-v8/guide/ssr.md`, `.ref/vite-v8/guide/api-plugin.md`

## 10. `ssr-manifest.json`을 preload에 쓰는 예

```ts
import fs from 'node:fs'
import { render } from './dist/server/entry-server.js'

const manifest = JSON.parse(
  fs.readFileSync('dist/client/.vite/ssr-manifest.json', 'utf-8'),
)

export async function renderPage(url: string) {
  const ctx = { modules: new Set<string>() }
  const appHtml = await render(url, ctx)

  const preloadFiles = [...ctx.modules].flatMap((id) => manifest[id] ?? [])

  return {
    appHtml,
    preloadFiles,
  }
}
```

이 예제의 핵심은 server render가 끝난 뒤 `ctx.modules` 같은 module ID 집합을 기준으로 client preload 대상을 역조회한다는 점이다.

- 출처: `.ref/vite-v8/guide/ssr.md`

## Sources

- 출처: `.ref/vite-v8/guide/ssr.md`
- 출처: `.ref/vite-v8/config/build-options.md`
- 출처: `.ref/vite-v8/config/ssr-options.md`
- 출처: `.ref/vite-v8/guide/api-javascript.md`
- 출처: `.ref/vite-v8/guide/api-environment-frameworks.md`
- 출처: `.ref/vite-v8/guide/api-plugin.md`
- 출처: `.ref/vite-v8/changes/ssr-using-modulerunner.md`
