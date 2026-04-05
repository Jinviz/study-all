# Config Surface — 예제 모음

리서치 기준일: 2026-04-05

## 1. 전체 표면을 한 번에 보는 최소 config 골격

```ts
import { defineConfig, loadEnv } from 'vite'

export default defineConfig(({ mode, command, isSsrBuild, isPreview }) => {
  const env = loadEnv(mode, process.cwd(), '')

  return {
    root: 'apps/web',
    base: env.PUBLIC_BASE || '/',
    define: {
      __APP_ENV__: JSON.stringify(env.APP_ENV),
    },
    resolve: {
      alias: {
        '@': '/src',
      },
    },
    server: {
      port: env.APP_PORT ? Number(env.APP_PORT) : 5173,
    },
    preview: {
      port: 4173,
    },
    build: {
      outDir: 'dist',
    },
    optimizeDeps: {
      include: ['linked-ui'],
    },
    worker: {
      format: 'es',
    },
    ssr: {
      noExternal: ['some-esm-package'],
    },
  }
})
```

이 예제의 핵심은 config가 하나의 object여도, 실제로는 여러 하위 표면을 동시에 선언하는 구조라는 점이다.

- 출처: `.ref/vite-v8/config/index.md`, `.ref/vite-v8/config/shared-options.md`

## 2. conditional config에서 `command`와 `isPreview`를 나누는 예

```ts
import { defineConfig } from 'vite'

export default defineConfig(({ command, isPreview }) => {
  if (command === 'serve' && isPreview !== true) {
    return {
      server: {
        open: true,
      },
    }
  }

  return {
    preview: {
      open: false,
    },
  }
})
```

포인트는 두 가지다.

- dev에서 `command`는 `serve`
- `isPreview`는 일부 로더에서 `undefined`일 수 있어 `=== true/!== true`처럼 명시 비교가 안전함

- 출처: `.ref/vite-v8/config/index.md`

## 3. `.env` 값을 config에서 직접 쓰는 올바른 패턴

```ts
import { defineConfig, loadEnv } from 'vite'

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), '')

  return {
    server: {
      port: env.APP_PORT ? Number(env.APP_PORT) : 5173,
    },
    define: {
      __APP_ENV__: JSON.stringify(env.APP_ENV),
    },
  }
})
```

잘못된 직관:

```ts
export default {
  server: {
    port: Number(process.env.APP_PORT),
  },
}
```

왜냐하면 `.env*`는 config 평가 전에 자동 주입되지 않기 때문이다.

- 출처: `.ref/vite-v8/config/index.md`

## 4. preview가 server 기본값을 상속하는 예

```ts
export default defineConfig({
  server: {
    host: '0.0.0.0',
    strictPort: true,
    open: '/docs/index.html',
    proxy: {
      '/api': 'http://localhost:3000',
    },
  },
  preview: {
    port: 8080,
  },
})
```

이때 mental model은 아래다.

```text
preview.host        -> server.host 기본값 사용
preview.strictPort  -> server.strictPort 기본값 사용
preview.open        -> server.open 기본값 사용
preview.proxy       -> server.proxy 기본값 사용
preview.port        -> preview가 직접 지정했으므로 8080 사용
```

즉 preview는 server를 복사하는 게 아니라, 일부 기본값만 상속한다.

- 출처: `.ref/vite-v8/config/preview-options.md`

## 5. `server.fs.allow`와 `server.fs.deny` 충돌 예

```ts
export default defineConfig({
  server: {
    fs: {
      allow: ['..'],
      deny: ['.env', '.env.*', '**/.git/**'],
    },
  },
})
```

이 설정에서 상위 디렉터리를 허용했더라도, `deny` 패턴에 걸리는 민감 파일은 여전히 막힌다.

```text
allow: 넓힌 서빙 범위
deny: 그 안에서도 절대 막을 파일
결론: deny > allow
```

- 출처: `.ref/vite-v8/config/server-options.md`

## 6. `envPrefix` 대신 `define`으로 노출하는 예

```ts
export default defineConfig({
  define: {
    'import.meta.env.APP_INTERNAL_FLAG': JSON.stringify(
      process.env.APP_INTERNAL_FLAG,
    ),
  },
})
```

이 패턴은 `envPrefix: ''`처럼 모든 env를 열어 버리지 않고, 필요한 값만 명시적으로 노출할 때 쓴다.

- 출처: `.ref/vite-v8/config/shared-options.md`

## 7. build 표면을 나누어 쓰는 예

```ts
export default defineConfig({
  build: {
    target: 'es2020',
    outDir: 'dist/client',
    manifest: true,
    sourcemap: true,
    rolldownOptions: {
      output: {
        entryFileNames: 'assets/[name]-[hash].js',
      },
    },
  },
})
```

이 예제를 읽는 법:

```text
target/outDir/manifest/sourcemap
  -> Vite 레벨의 build 정책

rolldownOptions.output.*
  -> 하위 번들러 레벨 escape hatch
```

문제가 Vite 기본 동작의 범위인지, 하위 번들러 출력 제어의 범위인지 먼저 분리하는 데 도움이 된다.

- 출처: `.ref/vite-v8/config/build-options.md`

## 8. v7 -> v8 이름 이동 예

### v7 스타일

```ts
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        chunkFileNames: 'chunks/[name]-[hash].js',
      },
    },
  },
  optimizeDeps: {
    esbuildOptions: {
      target: 'es2020',
    },
  },
  worker: {
    rollupOptions: {},
  },
  esbuild: {
    jsxInject: `import React from 'react'`,
  },
})
```

### v8 스타일

```ts
export default defineConfig({
  build: {
    rolldownOptions: {
      output: {
        chunkFileNames: 'chunks/[name]-[hash].js',
      },
    },
  },
  optimizeDeps: {
    rolldownOptions: {},
  },
  worker: {
    rolldownOptions: {},
  },
  oxc: {
    jsxInject: `import React from 'react'`,
  },
})
```

v8에서는 옛 이름이 완전히 바로 사라진 것은 아니지만, 문서 기준 주력 이름은 Rolldown/Oxc 쪽으로 이동했다.

- 출처: `.ref/vite-v7/config/shared-options.md`, `.ref/vite-v7/config/build-options.md`, `.ref/vite-v7/config/dep-optimization-options.md`, `.ref/vite-v7/config/worker-options.md`, `.ref/vite-v8/config/shared-options.md`, `.ref/vite-v8/config/build-options.md`, `.ref/vite-v8/config/dep-optimization-options.md`, `.ref/vite-v8/config/worker-options.md`

## 9. optimizeDeps에서 linked package를 강제 pre-bundle하는 예

```ts
export default defineConfig({
  optimizeDeps: {
    include: ['linked-dep'],
  },
})
```

이건 monorepo나 link된 패키지가 기본적으로 source 취급될 때, 일부를 dependency optimizer 쪽으로 강제 이동시키는 예다.

- 출처: `.ref/vite-v8/config/dep-optimization-options.md`

## 10. CJS nested dependency 때문에 `exclude`만 쓰면 안 되는 예

```ts
export default defineConfig({
  optimizeDeps: {
    exclude: ['esm-dep'],
    include: ['esm-dep > cjs-dep'],
  },
})
```

포인트는 "ESM dependency를 제외했더라도 그 아래 nested CJS는 여전히 include해야 할 수 있다"는 점이다.

- 출처: `.ref/vite-v8/config/dep-optimization-options.md`

## 11. worker.plugins는 새 인스턴스를 반환해야 하는 예

```ts
function makeWorkerPlugin() {
  return {
    name: 'worker-plugin',
  }
}

export default defineConfig({
  worker: {
    plugins: () => [makeWorkerPlugin()],
  },
})
```

이 패턴을 쓰는 이유는 worker build가 병렬로 돌 수 있기 때문이다. 공유 인스턴스를 재사용하는 방식보다 새 plugin instance를 만드는 함수 패턴이 맞다.

- 출처: `.ref/vite-v8/config/worker-options.md`

## 12. SSR externalization 충돌 예

```ts
export default defineConfig({
  ssr: {
    external: ['react'],
    noExternal: true,
  },
})
```

이 설정의 해석:

```text
기본적으로 noExternal: true -> 가능한 한 번들 안으로 포함
하지만 external에 명시된 'react'는 우선적으로 외부화
```

또 다른 예:

```ts
export default defineConfig({
  ssr: {
    external: true,
    noExternal: true,
  },
})
```

이 경우는 `noExternal`이 우선한다.

- 출처: `.ref/vite-v8/config/ssr-options.md`

## 13. `appType`와 middleware mode 조합 예

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  appType: 'custom',
  server: {
    middlewareMode: true,
  },
})
```

이 조합의 의미:

```text
Vite가 기본 HTML 처리 미들웨어를 담당하지 않음
상위 서버가 HTML 응답과 라우팅을 주도
Vite는 transform/runtime 계층으로 뒤에 붙음
```

SSR 서버나 커스텀 프레임워크 dev server에서 자주 쓰는 구조다.

- 출처: `.ref/vite-v8/config/shared-options.md`, `.ref/vite-v8/config/server-options.md`

## Sources

- 출처: `.ref/vite-v8/config/index.md`
- 출처: `.ref/vite-v8/config/shared-options.md`
- 출처: `.ref/vite-v8/config/server-options.md`
- 출처: `.ref/vite-v8/config/preview-options.md`
- 출처: `.ref/vite-v8/config/build-options.md`
- 출처: `.ref/vite-v8/config/dep-optimization-options.md`
- 출처: `.ref/vite-v8/config/worker-options.md`
- 출처: `.ref/vite-v8/config/ssr-options.md`
- 출처: `.ref/vite-v7/config/shared-options.md`
- 출처: `.ref/vite-v7/config/build-options.md`
- 출처: `.ref/vite-v7/config/dep-optimization-options.md`
- 출처: `.ref/vite-v7/config/worker-options.md`
