# Build Pipeline — 예제 모음

리서치 기준일: 2026-04-05

## 1. 가장 기본적인 app build 설정

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    target: 'baseline-widely-available',
    outDir: 'dist',
    sourcemap: true,
    manifest: true,
    chunkSizeWarningLimit: 700,
  },
})
```

이 설정을 읽는 법은 아래와 같다.

```text
target
  -> 최종 JS syntax 기준선

outDir
  -> 산출물 루트 디렉터리

sourcemap
  -> 배포 디버깅용 source map 생성

manifest
  -> 서버 템플릿이 hashed asset 이름을 역조회할 수 있게 함

chunkSizeWarningLimit
  -> 큰 chunk 경고 기준선
```

- 출처: `.ref/vite-v8/config/build-options.md`

## 2. nested public path와 relative base를 함께 다루는 예

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  base: './',
  build: {
    outDir: 'dist/docs',
  },
})
```

앱 코드에서는 `BASE_URL`을 정적으로 읽는다.

```ts
const iconUrl = `${import.meta.env.BASE_URL}icons/logo.svg`
```

이 패턴이 맞는 이유:

- build가 asset URL을 relative path로 다시 쓴다
- 동적으로 URL을 이어 붙여야 할 때는 `import.meta.env.BASE_URL`을 정확한 식별자로 써야 한다
- `import.meta.env['BASE_URL']`처럼 우회 접근하면 정적 치환이 되지 않는다

- 출처: `.ref/vite-v8/guide/build.md`

## 3. non-HTML custom entry에서 module preload polyfill을 직접 넣는 예

HTML entry가 아니라 JS entry를 직접 넘기는 경우에는 polyfill을 수동 import해야 한다.

```ts
import { defineConfig } from 'vite'
import { resolve } from 'node:path'

export default defineConfig({
  build: {
    rollupOptions: {
      input: resolve(import.meta.dirname, 'src/entry-client.ts'),
    },
  },
})
```

```ts
// src/entry-client.ts
import 'vite/modulepreload-polyfill'
import './main'
```

이 예제의 포인트는 "custom entry를 썼다"는 사실만으로 preload polyfill 자동 주입 조건이 달라진다는 점이다.

- 출처: `.ref/vite-v8/config/build-options.md`

## 4. multi-page app build 예

```ts
import { resolve } from 'node:path'
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    rolldownOptions: {
      input: {
        main: resolve(import.meta.dirname, 'index.html'),
        admin: resolve(import.meta.dirname, 'admin/index.html'),
      },
    },
  },
})
```

이 설정을 쓸 때 기억할 점:

- dev에서는 `/admin/`으로 바로 접근하면 된다
- build에서는 여러 HTML이 각각 entry가 된다
- output HTML 이름은 object key보다 실제 파일 구조를 따른다

- 출처: `.ref/vite-v8/guide/build.md`

## 5. browser library single entry 예

```ts
import { resolve } from 'node:path'
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    lib: {
      entry: resolve(import.meta.dirname, 'lib/main.ts'),
      name: 'MyLib',
      fileName: 'my-lib',
    },
    rolldownOptions: {
      external: ['react'],
      output: {
        globals: {
          react: 'React',
        },
      },
    },
  },
})
```

이 예제의 의미:

- `build.lib.entry`가 HTML entry를 대체한다
- `react`는 번들에 넣지 않고 소비자에게 맡긴다
- single entry라 기본 포맷은 `es`와 `umd`다

- 출처: `.ref/vite-v8/guide/build.md`, `.ref/vite-v8/config/build-options.md`

## 6. multiple entry library와 CSS export 예

```ts
import { resolve } from 'node:path'
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    lib: {
      entry: {
        'my-lib': resolve(import.meta.dirname, 'lib/main.ts'),
        secondary: resolve(import.meta.dirname, 'lib/secondary.ts'),
      },
      name: 'MyLib',
      cssFileName: 'my-lib-style',
    },
    rolldownOptions: {
      external: ['vue'],
    },
  },
})
```

패키지 노출은 보통 이런 식으로 맞춘다.

```json
{
  "files": ["dist"],
  "exports": {
    ".": {
      "import": "./dist/my-lib.js",
      "require": "./dist/my-lib.cjs"
    },
    "./secondary": {
      "import": "./dist/secondary.js",
      "require": "./dist/secondary.cjs"
    },
    "./style.css": "./dist/my-lib-style.css"
  }
}
```

multiple entries면 기본 포맷이 `es`와 `cjs`로 바뀌고, CSS는 별도 파일 1개로 함께 배포한다.

- 출처: `.ref/vite-v8/guide/build.md`, `.ref/vite-v8/config/build-options.md`

## 7. client build와 SSR build를 분리하는 예

```ts
// vite.client.config.ts
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    outDir: 'dist/client',
    manifest: true,
  },
})
```

```ts
// vite.ssr.config.ts
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    ssr: 'src/entry-server.ts',
    outDir: 'dist/server',
    ssrManifest: true,
    emitAssets: true,
  },
})
```

이 구조는 아래 문제를 분리해서 다룬다.

```text
client build
  -> 브라우저가 읽을 hashed asset과 manifest 생성

ssr build
  -> 서버 런타임 entry와 preload/style lookup용 ssr manifest 생성
```

중요한 점은 asset merge가 자동으로 끝나는 게 아니라, 필요한 경우 프레임워크가 후처리 책임을 져야 한다는 것이다.

- 출처: `.ref/vite-v8/config/build-options.md`

## 8. programmatic build에서 디스크 쓰기 없이 결과를 다루는 예

```ts
import { build } from 'vite'

const result = await build({
  build: {
    write: false,
    sourcemap: 'hidden',
  },
})

console.log(result)
```

이 패턴은 다음 상황에 맞는다.

- CI에서 산출물 후처리를 직접 하고 싶을 때
- custom deployment pipeline으로 쓰기 전에 bundle metadata를 검사할 때
- 빌드 산출물을 디스크에 남기지 않고 한 번 더 가공할 때

반대로 파일 변경 감시가 필요하면 `vite build --watch` 또는 `build.watch`를 쓴다.

- 출처: `.ref/vite-v8/guide/build.md`, `.ref/vite-v8/config/build-options.md`

## 9. v7 -> v8 build migration에서 먼저 고칠 설정 예

```ts
// v7 쪽 감각
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks(id) {
          if (id.includes('react')) return 'vendor'
        },
      },
    },
    minify: 'esbuild',
  },
})
```

```ts
// v8에서 우선 정리할 부분
export default defineConfig({
  build: {
    rolldownOptions: {
      output: {
        // 기존 manualChunks 의존도를 먼저 점검한다.
        // object form은 제거되었고 function form도 deprecated다.
      },
    },
    // JS minify 기본값은 oxc
    // CSS minify 기본값은 lightningcss
  },
})
```

이 비교에서 핵심은 단순 rename이 아니다.

- `rollupOptions` -> `rolldownOptions`
- esbuild 기본 minify 감각 버리기
- chunk split 로직이 여전히 `manualChunks`에 묶여 있는지 확인하기

- 출처: `.ref/vite-v8/guide/migration.md`, `.ref/vite-v8/config/build-options.md`, `.ref/vite-v7/config/build-options.md`

## Sources

- 출처: `.ref/vite-v8/guide/build.md`
- 출처: `.ref/vite-v8/config/build-options.md`
- 출처: `.ref/vite-v8/guide/migration.md`
- 출처: `.ref/vite-v7/config/build-options.md`
