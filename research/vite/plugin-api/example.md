# Plugin API — 예제 모음

리서치 기준일: 2026-04-05

## 1. 가장 단순한 transform plugin 예

```ts
const fileRegex = /\.demo$/

export default function demoPlugin() {
  return {
    name: 'vite-plugin-demo',
    transform: {
      filter: {
        id: fileRegex,
      },
      handler(code, id) {
        if (!fileRegex.test(id)) return null

        return {
          code: `export default ${JSON.stringify(code)}`,
          map: null,
        }
      },
    },
  }
}
```

이 예제의 포인트:

- v8 스타일 object hook + filter 사용
- handler 안에서도 한 번 더 검사해 하위 버전 호환성 확보
- 반환값은 일반 JS module 형태

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/api-plugin.md`

## 2. virtual module 예

```ts
import { exactRegex } from '@rolldown/pluginutils'

export default function postsPlugin() {
  const virtualModuleId = 'virtual:posts'
  const resolvedVirtualModuleId = '\0' + virtualModuleId

  return {
    name: 'vite-plugin-posts',
    resolveId: {
      filter: {
        id: exactRegex(virtualModuleId),
      },
      handler() {
        return resolvedVirtualModuleId
      },
    },
    load: {
      filter: {
        id: exactRegex(resolvedVirtualModuleId),
      },
      handler() {
        return `export const posts = ['a', 'b']`
      },
    },
  }
}
```

```ts
import { posts } from 'virtual:posts'
console.log(posts)
```

이 패턴을 읽는 법:

```text
user-facing id
  -> virtual:posts

internal resolved id
  -> \0virtual:posts
```

즉 namespace 충돌을 피하면서 node resolution 같은 일반 해석기를 우회하는 구조다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/api-plugin.md`

## 3. `configResolved`로 serve/build 분기 기준을 저장하는 예

```ts
export default function modeAwarePlugin() {
  let command: 'serve' | 'build' = 'serve'

  return {
    name: 'mode-aware',
    configResolved(config) {
      command = config.command
    },
    transform(code: string) {
      if (command === 'serve') {
        return code
      }

      return code.replace('__BUILD__', 'true')
    },
  }
}
```

핵심은 설정 변경은 `config`, 최종 판단 기준 저장은 `configResolved`라는 점이다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/api-plugin.md`

## 4. `configureServer`에서 pre/post middleware를 나누는 예

```ts
export default function middlewarePlugin() {
  return {
    name: 'middleware-plugin',
    configureServer(server) {
      server.middlewares.use((req, _res, next) => {
        console.log('before internal middleware:', req.url)
        next()
      })

      return () => {
        server.middlewares.use((req, _res, next) => {
          console.log('after internal middleware:', req.url)
          next()
        })
      }
    },
  }
}
```

이 예제는 두 지점을 동시에 보여 준다.

- hook 본문: pre-middleware
- 반환 함수: post-middleware

그리고 production build에서는 이 hook 자체가 호출되지 않으므로, 다른 hook에서 `server`를 쓴다면 반드시 존재 여부를 확인해야 한다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/api-plugin.md`

## 5. `transformIndexHtml`에서 script 태그를 pre 단계에 주입하는 예

```ts
export default function htmlEntryPlugin() {
  return {
    name: 'html-entry-plugin',
    transformIndexHtml: {
      order: 'pre',
      handler() {
        return [
          {
            tag: 'script',
            attrs: { type: 'module', src: '/src/entry-extra.ts' },
            injectTo: 'head',
          },
        ]
      },
    },
  }
}
```

여기서 `order: 'pre'`가 중요한 이유:

- 이 script가 이후 Vite plugin pipeline을 타야 하기 때문
- 단순 HTML 끝단 삽입이면 default/post도 가능하지만, entry 취급을 원하면 pre가 맞다

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/api-plugin.md`

## 6. `handleHotUpdate`로 full reload를 강제하는 예

```ts
export default function fullReloadOnSchemaChange() {
  return {
    name: 'full-reload-on-schema-change',
    handleHotUpdate({ file, modules, server, timestamp }) {
      if (!file.endsWith('.schema.json')) return

      const invalidatedModules = new Set()
      for (const mod of modules) {
        server.moduleGraph.invalidateModule(
          mod,
          invalidatedModules,
          timestamp,
          true,
        )
      }

      server.ws.send({ type: 'full-reload' })
      return []
    },
  }
}
```

이 패턴은 부분 HMR보다 전체 앱 재시작이 더 안전한 파일 변화에 맞는다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/api-plugin.md`

## 7. custom HMR event를 주고받는 예

```ts
export default function specialUpdatePlugin() {
  return {
    name: 'special-update-plugin',
    handleHotUpdate({ server, file }) {
      if (!file.endsWith('.md')) return

      server.ws.send({
        type: 'custom',
        event: 'docs:updated',
        data: { file },
      })

      return []
    },
  }
}
```

```ts
if (import.meta.hot) {
  import.meta.hot.on('docs:updated', ({ file }) => {
    console.log('docs updated:', file)
  })
}
```

이 패턴은 HMR boundary 모델에 직접 맞추기 어려운 custom runtime 업데이트에 유용하다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/api-plugin.md`

## 8. build-only plugin을 명시적으로 분리하는 예

```ts
import legacyReportPlugin from 'rollup-plugin-legacy-report'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [
    {
      ...legacyReportPlugin(),
      apply: 'build',
      enforce: 'post',
    },
  ],
})
```

v8라면 build 설정 아래로 내릴 수도 있다.

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    rolldownOptions: {
      plugins: [myBuildOnlyPlugin()],
    },
  },
})
```

이 구조가 맞는 상황:

- dev request pipeline에서는 의미가 없음
- bundle output이나 generate/write 단계에만 의미가 있음

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/api-plugin.md`

## 9. path 비교 전에 `normalizePath`를 거치는 예

```ts
import { normalizePath } from 'vite'

export default function pathAwarePlugin() {
  const target = normalizePath('src/generated/demo.ts')

  return {
    name: 'path-aware',
    transform(_code, id) {
      if (normalizePath(id).endsWith(target)) {
        return null
      }
    },
  }
}
```

이 예제는 Windows와 POSIX 경로 구분자 차이를 먼저 흡수한 뒤 비교하는 패턴이다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/api-plugin.md`

## 10. v7 -> v8 migration에서 loader plugin을 고치는 예

```ts
// v8 / Rolldown 쪽에서 더 안전한 형태
export default function txtLoader() {
  return {
    name: 'txt-loader',
    load(id: string) {
      if (!id.endsWith('.txt')) return

      return {
        code: `export default "hello"`,
        moduleType: 'js',
      }
    },
  }
}
```

이 예제의 요점:

- 다른 module type을 JS module로 바꾸는 경우
- v8 / Rolldown에서는 `moduleType: 'js'`를 명시해야 안전할 수 있음

- 출처: `.ref/vite-v8/guide/migration.md`

## 11. `this.meta`와 `viteMetadata`를 읽는 예

```ts
import type { Plugin } from 'vite'

export default function inspectBuildPlugin(): Plugin {
  return {
    name: 'inspect-build',
    buildStart() {
      console.log('vite:', this.meta.viteVersion)
      console.log('rolldown:', this.meta.rolldownVersion)
    },
    generateBundle(_, bundle) {
      for (const output of Object.values(bundle)) {
        const css = output.viteMetadata?.importedCss
        const assets = output.viteMetadata?.importedAssets

        if (!css?.size && !assets?.size) continue
        console.log(output.fileName, {
          css: css ? [...css] : [],
          assets: assets ? [...assets] : [],
        })
      }
    },
  }
}
```

이 패턴은 v8에서만 기대할 수 있는 추가 정보 표면을 보여 준다.

- `this.meta.rolldownVersion`으로 Rolldown powered Vite 감지
- `viteMetadata`로 output chunk와 연결된 CSS / asset 확인

- 출처: `.ref/vite-v8/guide/api-plugin.md`

## Sources

- 출처: `.ref/vite-v8/guide/api-plugin.md`
- 출처: `.ref/vite-v8/guide/migration.md`
- 출처: `.ref/vite-v7/guide/api-plugin.md`
- 출처: `.ref/vite-v7/guide/migration.md`
