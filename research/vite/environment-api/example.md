# Environment API — 예제 모음

리서치 기준일: 2026-04-05

## 1. 기본 top-level 설정 위에 환경을 추가하는 예

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    sourcemap: false,
  },
  optimizeDeps: {
    include: ['lib'],
  },
  environments: {
    server: {},
    edge: {
      resolve: {
        noExternal: true,
      },
    },
  },
})
```

이 설정을 읽는 법:

```text
top-level build.sourcemap
  -> server / edge가 기본값으로 상속

top-level optimizeDeps
  -> client 중심 기본값

edge.resolve.noExternal
  -> edge 환경만 별도 조정
```

- 출처: `.ref/vite-v8/guide/api-environment.md`

## 2. custom environment instance를 쓰는 예

```ts
import { customEnvironment } from 'vite-environment-provider'

export default {
  build: {
    outDir: '/dist/client',
  },
  environments: {
    ssr: customEnvironment({
      build: {
        outDir: '/dist/ssr',
      },
    }),
  },
}
```

이 예제의 핵심은 환경을 단순 옵션 묶음이 아니라, runtime provider가 제공하는 인스턴스로 등록할 수 있다는 점이다.

- 출처: `.ref/vite-v8/guide/api-environment.md`, `.ref/vite-v7/guide/api-environment.md`

## 3. `this.environment`로 기존 `options.ssr`를 대체하는 예

```ts
import type { Plugin } from 'vite'

export function myPlugin(): Plugin {
  return {
    name: 'my-plugin',
    resolveId(id, importer, options) {
      const isSSR = options.ssr // 예전 감각
      const isServerConsumer =
        this.environment.config.consumer === 'server'

      if (isServerConsumer) {
        // server environment specific logic
      }
    },
  }
}
```

실전에서는 quick migration 이후, 이름보다 `consumer`나 환경 config를 더 세밀하게 보는 쪽이 낫다.

- 출처: `.ref/vite-v8/changes/this-environment-in-hooks.md`

## 4. plugin에서 새 environment를 등록하고 구성하는 예

```ts
import type { EnvironmentOptions, UserConfig } from 'vite'

export default function rscEnvironmentPlugin() {
  return {
    name: 'rsc-environment',
    config(config: UserConfig) {
      return {
        environments: {
          rsc: {
            resolve: {
              conditions: ['react-server'],
            },
          },
        },
      }
    },
    configEnvironment(name: string, _options: EnvironmentOptions) {
      if (name !== 'rsc') return

      return {
        resolve: {
          conditions: ['workerd'],
        },
      }
    },
  }
}
```

여기서 역할 분리는 이렇다.

- `config`: environment 등록 + 기본값 추가
- `configEnvironment`: 각 environment의 partially resolved config를 보고 후속 조정

- 출처: `.ref/vite-v8/guide/api-environment-plugins.md`, `.ref/vite-v7/guide/api-environment-plugins.md`

## 5. `hotUpdate`를 environment-aware하게 쓰는 예

```ts
export default function hotUpdatePlugin() {
  return {
    name: 'hot-update-plugin',
    hotUpdate({ modules, timestamp }) {
      if (this.environment.name !== 'client') return

      const invalidatedModules = new Set()
      for (const mod of modules) {
        this.environment.moduleGraph.invalidateModule(
          mod,
          invalidatedModules,
          timestamp,
          true,
        )
      }

      this.environment.hot.send({ type: 'full-reload' })
      return []
    },
  }
}
```

이 패턴은 기존 `handleHotUpdate`보다 두 가지가 다르다.

- 환경마다 별도로 호출됨
- `this.environment.moduleGraph`와 `this.environment.hot`를 사용함

- 출처: `.ref/vite-v8/guide/api-environment-plugins.md`, `.ref/vite-v8/changes/hotupdate-hook.md`

## 6. plugin 상태를 환경별로 분리하는 예

```ts
function perEnvironmentCountPlugin() {
  const state = new Map<object, { count: number }>()

  return {
    name: 'count-transformed-modules',
    perEnvironmentStartEndDuringDev: true,
    buildStart() {
      state.set(this.environment, { count: 0 })
    },
    transform() {
      state.get(this.environment)!.count++
    },
    buildEnd() {
      console.log(this.environment.name, state.get(this.environment)!.count)
    },
  }
}
```

한 plugin instance가 여러 환경에서 공유될 수 있으므로, counter 같은 상태는 `this.environment`를 key로 잡아야 섞이지 않는다.

- 출처: `.ref/vite-v8/guide/api-environment-plugins.md`, `.ref/vite-v8/changes/shared-plugins-during-build.md`

## 7. 환경별 plugin 적용 범위를 제한하는 예

```ts
export default function perEnvironmentPluginWrapper() {
  return {
    name: 'per-environment-plugin',
    applyToEnvironment(environment) {
      if (environment.name === 'client') return true

      return {
        name: `server-only-${environment.name}`,
        transform(code: string) {
          return code
        },
      }
    },
  }
}
```

이 구조는 두 경우에 쓴다.

- 어떤 plugin이 일부 환경에만 켜져야 할 때
- 원래 환경 인식이 없는 plugin을 환경별 인스턴스로 감쌀 때

- 출처: `.ref/vite-v8/guide/api-environment-plugins.md`, `.ref/vite-v7/guide/api-environment-plugins.md`

## 8. dev server에서 환경 인스턴스를 직접 다루는 예

```ts
import { createServer } from 'vite'

const server = await createServer()

const clientEnvironment = server.environments.client
await clientEnvironment.transformRequest('/src/main.ts')

console.log(server.environments.ssr.moduleGraph)
```

이 예제는 `ViteDevServer`를 단일 실행기보다 환경 인스턴스들의 컨테이너로 보는 감각을 보여 준다.

- 출처: `.ref/vite-v8/guide/api-environment-instances.md`, `.ref/vite-v7/guide/api-environment-instances.md`

## 9. legacy API 사용 지점을 future warning으로 찾는 예

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  future: {
    removeServerModuleGraph: 'warn',
    removeServerReloadModule: 'warn',
    removeServerPluginContainer: 'warn',
    removeServerHot: 'warn',
    removeServerTransformRequest: 'warn',
    removeServerWarmupRequest: 'warn',
    removePluginHookSsrArgument: 'warn',
    removePluginHookHandleHotUpdate: 'warn',
  },
})
```

이 설정은 전면 이행 전에 "어디서 아직 mixed server API나 `options.ssr`, `handleHotUpdate`에 기대고 있는가"를 찾는 용도다.

- 출처: `.ref/vite-v8/changes/per-environment-apis.md`, `.ref/vite-v8/changes/this-environment-in-hooks.md`, `.ref/vite-v8/changes/hotupdate-hook.md`

## 10. build에서 shared config를 실험하는 예

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  builder: {
    sharedConfigBuild: true,
  },
})
```

그리고 plugin이 이를 감당할 수 있다면:

```ts
export default function sharedPlugin() {
  const sharedState = new Map()

  return {
    name: 'shared-plugin',
    sharedDuringBuild: true,
    transform(code: string) {
      return code
    },
  }
}
```

이 opt-in은 dev/build plugin pipeline을 더 가깝게 맞춰 보는 실험 성격이다.

- 출처: `.ref/vite-v8/guide/api-environment-plugins.md`, `.ref/vite-v8/changes/shared-plugins-during-build.md`

## Sources

- 출처: `.ref/vite-v8/guide/api-environment.md`
- 출처: `.ref/vite-v8/guide/api-environment-plugins.md`
- 출처: `.ref/vite-v8/guide/api-environment-instances.md`
- 출처: `.ref/vite-v8/changes/per-environment-apis.md`
- 출처: `.ref/vite-v8/changes/this-environment-in-hooks.md`
- 출처: `.ref/vite-v8/changes/shared-plugins-during-build.md`
- 출처: `.ref/vite-v8/changes/hotupdate-hook.md`
- 출처: `.ref/vite-v7/guide/api-environment.md`
- 출처: `.ref/vite-v7/guide/api-environment-plugins.md`
- 출처: `.ref/vite-v7/guide/api-environment-instances.md`
