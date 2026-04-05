# Versioning & Migration — 예제 모음

리서치 기준일: 2026-04-05

## 1. pre-release를 exact pin으로 잡는 예

```json
{
  "devDependencies": {
    "vite": "8.0.0-beta.3"
  }
}
```

이 패턴의 의미는 "beta를 쓰지 말라"가 아니라, beta를 쓸 거면 range가 아니라 **정확한 버전**으로 묶으라는 것이다.

- 출처: `.ref/vite-v8/releases.md`, `.ref/vite-v7/releases.md`

## 2. `rolldown-vite`를 v7 중간 단계로 쓰는 예

```json
{
  "devDependencies": {
    "vite": "^7.0.0",
    "@vitejs/plugin-react": "^5.0.0"
  }
}
```

```json
{
  "devDependencies": {
    "vite": "npm:rolldown-vite@7.2.2",
    "@vitejs/plugin-react": "^5.0.0"
  }
}
```

이 단계는 "바로 v8로 가기 전", 빌드 깨짐이 Rolldown 때문인지 다른 Vite 8 변화 때문인지 분리하는 용도로 쓴다.

- 출처: `.ref/vite-v7/guide/rolldown.md`, `.ref/vite-v8/guide/migration.md`

## 3. `rolldown-vite`에서 Vite 8로 되돌리는 예

```json
{
  "devDependencies": {
    "vite": "npm:rolldown-vite@7.2.2"
  }
}
```

```json
{
  "devDependencies": {
    "vite": "^8.0.0"
  }
}
```

이 diff는 preview 패키지의 alias를 걷어내고 Vite 8 stable로 돌아오는 가장 짧은 전환이다.

- 출처: `.ref/vite-v8/guide/migration.md`

## 4. v7 스타일 build 설정을 v8 방향으로 옮기는 예

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    rollupOptions: {
      input: {
        main: 'index.html',
      },
    },
    commonjsOptions: {
      include: [/node_modules/],
    },
  },
  optimizeDeps: {
    esbuildOptions: {
      define: {
        __DEV__: 'true',
      },
    },
  },
  esbuild: {
    jsx: 'automatic',
  },
})
```

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    rolldownOptions: {
      input: {
        main: 'index.html',
      },
    },
  },
  optimizeDeps: {
    rolldownOptions: {
      transform: {
        define: {
          __DEV__: 'true',
        },
      },
    },
  },
  oxc: {
    jsx: {
      runtime: 'automatic',
    },
  },
})
```

이 예제의 핵심은 단순 rename보다도 **자동 호환층이 받아 주는 설정과, 직접 다시 설계해야 하는 설정을 구분하는 것**이다.

- `rollupOptions` -> `rolldownOptions`
- `esbuild` -> `oxc`
- `commonjsOptions`는 더 이상 기대할 수 없음
- `manualChunks` 같은 chunk 전략은 기계적 치환보다 재설계 대상으로 보는 편이 안전함

- 출처: `.ref/vite-v8/guide/migration.md`, `.ref/vite-v7/guide/rolldown.md`

## 5. `import.meta.hot.accept`의 URL 인자를 id로 고치는 예

```ts
if (import.meta.hot) {
  import.meta.hot.accept('/src/state.ts', (mod) => {
    console.log(mod)
  })
}
```

```ts
if (import.meta.hot) {
  import.meta.hot.accept('./state.ts', (mod) => {
    console.log(mod)
  })
}
```

v8에서는 URL을 넘기는 방식이 더 이상 지원되지 않으므로, module id 기준으로 바꿔야 한다.

- 출처: `.ref/vite-v8/guide/migration.md`

## 6. CommonJS interop 임시 fallback 예

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  legacy: {
    inconsistentCjsInterop: true,
  },
})
```

이 설정은 v8의 새 CommonJS default import 규칙 때문에 깨지는 패키지가 있을 때 임시 복구용으로만 쓴다. 최종 목표는 이 플래그 유지보다 import 경로와 패키지 문제를 바로잡는 것이다.

- 출처: `.ref/vite-v8/guide/migration.md`

## 7. `build()` 에러 처리를 v8 방식으로 고치는 예

```ts
import { build } from 'vite'

try {
  await build()
} catch (error) {
  console.error(error)
}
```

```ts
import { build } from 'vite'

try {
  await build()
} catch (error) {
  if (error && typeof error === 'object' && 'errors' in error) {
    for (const item of (error as { errors?: Array<{ code?: string }> }).errors ?? []) {
      console.error(item.code)
    }
  }
}
```

v8에서는 `build()`가 `BundleError`를 던질 수 있으므로, plugin이나 custom build harness는 `.errors` 배열을 읽는 쪽으로 바뀌어야 한다.

- 출처: `.ref/vite-v8/guide/migration.md`

## 8. 플러그인에서 `transformWithEsbuild` 의존성을 줄이는 audit 예

```sh
rg -n "transformWithEsbuild|parseAstAsync|parseAst\\b|resolveImportMeta|renderDynamicImport|shouldTransformCachedModule" .
```

이 명령은 v8에서 바로 위험할 수 있는 플러그인 저수준 API 의존 지점을 찾는 데 쓴다.

- 출처: `.ref/vite-v8/guide/migration.md`

## 9. config audit용 grep 예

```sh
rg -n "build\\.rollupOptions|worker\\.rollupOptions|build\\.commonjsOptions|optimizeDeps\\.esbuildOptions|\\besbuild\\s*:" .
```

이 명령은 compatibility layer가 임시로 받아줄 수는 있지만, 장기적으로는 제거해야 할 설정 표면을 먼저 수집하는 데 맞다.

- 출처: `.ref/vite-v8/guide/migration.md`

## 10. output/chunk 위험 지점을 찾는 grep 예

```sh
rg -n "manualChunks|format:\\s*['\"](amd|system)['\"]|import\\.meta\\.url|watch\\.chokidar" .
```

이 명령으로 찾는 항목은 v8에서 실제 동작 변화나 제거가 일어난 edge case들이다.

- 출처: `.ref/vite-v8/guide/migration.md`

## 11. v7에서 제거된 오래된 설정 흔적을 찾는 예

```sh
rg -n "splitVendorChunkPlugin|preprocessorOptions\\.(sass|scss)\\.api|transformIndexHtml:\\s*\\{|enforce:\\s*['\"]pre['\"].*transformIndexHtml" .
```

이 감사는 v6 이하 감각이 아직 남아 있는지 확인하는 용도다. v7까지 제대로 정리되지 않았다면 v8 migration 전에 먼저 치우는 편이 안전하다.

- 출처: `.ref/vite-v7/guide/migration.md`

## 12. Vite 버전 pin 정책을 분기해서 쓰는 예

```json
{
  "devDependencies": {
    "vite": "~8.0.3"
  }
}
```

```json
{
  "devDependencies": {
    "vite": "8.1.0-beta.2"
  }
}
```

운영 원칙은 대체로 이렇게 나뉜다.

- stable: patch 범위 허용은 가능
- beta/experimental 의존: exact pin 권장

- 출처: `.ref/vite-v8/releases.md`, `.ref/vite-v7/releases.md`

## Sources

- 출처: `.ref/vite-v8/releases.md`
- 출처: `.ref/vite-v8/guide/migration.md`
- 출처: `.ref/vite-v7/guide/migration.md`
- 출처: `.ref/vite-v7/guide/rolldown.md`
