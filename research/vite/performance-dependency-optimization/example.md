# Performance & Dependency Optimization — 예제 모음

리서치 기준일: 2026-04-05

## 1. scanner가 놓치는 dependency를 미리 include하는 예

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  optimizeDeps: {
    include: [
      'linked-dep',
      'virtualized-big-lib',
      'my-lib/components/**/*.vue',
      'esm-wrapper > nested-cjs-dep',
    ],
    exclude: ['small-pure-esm-lib'],
  },
})
```

이 패턴은 아래 경우에 맞다.

- linked package를 source가 아니라 dependency처럼 pre-bundle하고 싶을 때
- plugin transform 뒤에만 나타나는 import라 초기 scan이 놓칠 때
- 깊은 import가 많아 새 import마다 재번들이 반복될 때
- exclude 대상이 이미 작은 순수 ESM일 때

단, CommonJS 패키지는 exclude하지 않는 편이 맞다.

- 출처: `.ref/vite-v8/guide/dep-pre-bundling.md`, `.ref/vite-v8/config/dep-optimization-options.md`

## 2. entry 탐색 범위를 직접 제어하는 예

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  optimizeDeps: {
    entries: [
      './src/pages/**/*.html',
      './playground/**/index.html',
      '!./playground/**/fixtures/**',
    ],
  },
})
```

기본 HTML crawl이나 `build.rollupOptions.input` 기반 추론이 프로젝트 구조와 안 맞을 때 쓰는 패턴이다.

- 출처: `.ref/vite-v8/config/dep-optimization-options.md`

## 3. cold start 전략을 scanner 중심으로 바꾸는 예

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  optimizeDeps: {
    holdUntilCrawlEnd: false,
    needsInterop: ['legacy-cjs-lib'],
  },
})
```

이 구성의 의도:

- `holdUntilCrawlEnd: false`
  scanner와 `include`가 거의 모든 deps를 찾는 큰 프로젝트에서 병렬 요청을 더 빨리 열어 보기
- `needsInterop`
  interop 오탐 때문에 발생하는 cold start 시 full reload를 줄이기

반대로 scanner miss가 많으면 기본값 `true`가 더 안전하다.

- 출처: `.ref/vite-v8/config/dep-optimization-options.md`, `.ref/vite-v8/blog/announcing-vite5-1.md`

## 4. discovery를 완전히 수동으로 고정하는 예

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  optimizeDeps: {
    noDiscovery: true,
    include: ['react', 'react-dom', 'scheduler'],
  },
})
```

이 방식은 재현성과 통제는 높지만, 새 dependency를 추가할 때마다 직접 `include`를 유지해야 한다. 일반 앱 기본값으로 쓰기보다, 의도적으로 dependency 집합을 고정하고 싶은 환경에서만 적합하다.

- 출처: `.ref/vite-v8/config/dep-optimization-options.md`

## 5. v8 기준 dep optimizer를 Rolldown 쪽으로 조정하는 예

```ts
import { defineConfig } from 'vite'

function specialDepFilesPlugin() {
  return {
    name: 'special-dep-files',
  }
}

export default defineConfig({
  optimizeDeps: {
    rolldownOptions: {
      plugins: [specialDepFilesPlugin()],
    },
  },
})
```

문서가 직접 말하는 범위는 이 정도다.

- `optimizeDeps.rolldownOptions`로 dep scanning/optimization을 커스터마이즈
- `plugins`는 Vite dep plugin과 merge됨
- `optimizeDeps.esbuildOptions`는 deprecated 호환 경로

즉 v8 이후에는 dep optimizer 커스터마이징을 Rolldown 쪽으로 옮겨가는 편이 맞다.

- 출처: `.ref/vite-v8/guide/dep-pre-bundling.md`, `.ref/vite-v8/config/dep-optimization-options.md`

## 6. linked dependency를 다루는 현재(v8) 패턴

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  optimizeDeps: {
    include: ['linked-dep'],
  },
})
```

이 패턴은 linked package가 ESM이 아니거나 source 취급보다 pre-bundle이 나을 때 쓴다. package를 link/unlink한 뒤에는 다음 server start에서 `vite --force`가 필요할 수 있다.

- 출처: `.ref/vite-v8/guide/dep-pre-bundling.md`, `.ref/vite-v8/guide/troubleshooting.md`

## 7. request waterfall을 줄이기 위한 warmup 예

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  server: {
    open: true,
    warmup: {
      clientFiles: [
        './src/components/BigComponent.vue',
        './src/utils/big-utils.js',
      ],
      ssrFiles: ['./src/server/modules/*.js'],
    },
  },
})
```

핵심은 많이 넣는 게 아니라 "자주 쓰이고 transform이 비싼 파일만" 넣는 것이다.

- 출처: `.ref/vite-v8/guide/performance.md`, `.ref/vite-v8/config/server-options.md`

## 8. plugin transform 비용을 줄이는 예

```ts
import type { Plugin } from 'vite'

export function cheapGuardPlugin(): Plugin {
  return {
    name: 'cheap-guard-plugin',
    transform(code, id) {
      if (!id.endsWith('.mdx')) return null
      if (!code.includes('use special runtime')) return null

      return {
        code: expensiveTransform(code),
        map: null,
      }
    },
  }
}
```

이 패턴은 문서가 권하는 cheap guard 전략이다. 파일 확장자나 키워드 체크를 먼저 두고, 비싼 parse/transform은 정말 필요한 경우에만 돌린다.

- 출처: `.ref/vite-v8/guide/performance.md`

## 9. CSS 처리 비용과 build 후처리 비용을 낮추는 예

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  css: {
    preprocessorMaxWorkers: true,
    transformer: 'lightningcss',
  },
  build: {
    reportCompressedSize: false,
    chunkSizeWarningLimit: 700,
  },
})
```

의도는 이렇다.

- `css.preprocessorMaxWorkers`
  CSS preprocessor를 thread로 분산
- `css.transformer: 'lightningcss'`
  가능한 경우 더 native한 CSS 처리 경로 사용
- `build.reportCompressedSize: false`
  큰 프로젝트에서 gzip 계산 비용 제거
- `chunkSizeWarningLimit`
  경고 기준을 조절할 뿐, 실제 성능 최적화 자체는 아님

- 출처: `.ref/vite-v8/config/shared-options.md`, `.ref/vite-v8/config/build-options.md`, `.ref/vite-v8/blog/announcing-vite5-1.md`

## 10. cache와 profiling을 함께 다루는 운영 예

```bash
# optimized deps 캐시 무시 후 재시작
vite --force

# dev cold start / transform 비용 프로파일링
vite --profile --open

# transform 병목 로그 보기
vite --debug transform

# plugin transform 병목 보기
vite --debug plugin-transform

# HMR 순환 의존성 경로 보기
vite --debug hmr
```

그리고 파일 시스템 캐시는 기본적으로 `node_modules/.vite`에 저장된다. 브라우저 devtools에서 cache disable이 켜져 있으면 측정이 크게 왜곡될 수 있다.

- 출처: `.ref/vite-v8/guide/performance.md`, `.ref/vite-v8/guide/dep-pre-bundling.md`, `.ref/vite-v8/guide/troubleshooting.md`, `.ref/vite-v8/config/shared-options.md`

## 11. watcher/HMR 환경 이슈를 완화하는 예

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  server: {
    strictPort: true,
    hmr: {
      clientPort: 5173,
    },
    watch: {
      usePolling: true,
    },
  },
})
```

이 예시는 모든 프로젝트의 기본값이 아니라, 아래처럼 환경 제약이 있을 때만 본다.

- reverse proxy 뒤에서 websocket fallback 에러가 반복될 때
- WSL2나 특정 파일시스템에서 file watch가 안정적으로 동작하지 않을 때

`usePolling`은 CPU 비용이 크므로 마지막 수단에 가깝다.

- 출처: `.ref/vite-v8/config/server-options.md`, `.ref/vite-v8/guide/troubleshooting.md`

## Sources

- 출처: `.ref/vite-v8/guide/performance.md`
- 출처: `.ref/vite-v8/guide/dep-pre-bundling.md`
- 출처: `.ref/vite-v8/guide/troubleshooting.md`
- 출처: `.ref/vite-v8/config/dep-optimization-options.md`
- 출처: `.ref/vite-v8/config/server-options.md`
- 출처: `.ref/vite-v8/config/build-options.md`
- 출처: `.ref/vite-v8/config/shared-options.md`
- 출처: `.ref/vite-v8/blog/announcing-vite5-1.md`
