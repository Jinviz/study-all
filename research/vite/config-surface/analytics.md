# Config Surface — 핵심 분석

리서치 기준일: 2026-04-05

## 1. Vite 설정은 "큰 옵션 객체 1개"가 아니라 "단계별 하위 표면들"의 묶음이다

Vite 설정을 이해할 때 가장 먼저 버려야 할 감각은 "옵션을 여기저기 넣는 단일 JSON"이라는 생각이다. 문서 기준으로 Vite config는 실제로는 아래 같은 여러 하위 표면의 묶음이다.

| 표면 | 적용 범위 | 역할 |
|---|---|---|
| `shared` | dev, build, preview 전반 | 프로젝트 루트, base, alias, env, plugin, transform 전역 기준 |
| `server` | dev 전용 | 개발 서버 주소, HMR, FS 접근, watch, middleware |
| `preview` | preview 전용 | build 결과 로컬 서빙 정책 |
| `build` | build 전용 | 타깃, 출력물, manifest, library/SSR build 제어 |
| `optimizeDeps` | dev optimizer 전용 | dependency pre-bundling 제어 |
| `worker` | dev/build/preview 공통 | worker bundle 형식/플러그인/번들러 옵션 |
| `ssr` | dev + build | SSR externalization, resolve 조건, target |

즉 Config Surface 리서치는 "옵션 암기"보다 **어떤 옵션이 어느 단계에 적용되는지**를 먼저 구분해야 한다.

- 출처: `.ref/vite-v8/config/shared-options.md`, `.ref/vite-v8/config/server-options.md`, `.ref/vite-v8/config/preview-options.md`, `.ref/vite-v8/config/build-options.md`, `.ref/vite-v8/config/dep-optimization-options.md`, `.ref/vite-v8/config/worker-options.md`, `.ref/vite-v8/config/ssr-options.md`

## 2. 설정 파일 자체도 하나의 런타임이다

Vite는 `vite.config.*`를 단순 정적 데이터 파일로 보지 않는다. 문서상 지원 형태는 아래 세 가지다.

- plain object export
- `defineConfig()`로 감싼 object
- function / async function export

이 function export는 `command`, `mode`, `isSsrBuild`, `isPreview`를 받아 분기할 수 있다. 따라서 설정 파일은 "값 저장소"라기보다 **빌드/서브커맨드에 따라 다른 config를 생성하는 팩토리**에 가깝다.

특히 주의할 점:

- dev에서 `command`는 `serve`다.
- `vite`, `vite dev`, `vite serve`는 모두 같은 `serve` 경로다.
- `isSsrBuild`, `isPreview`는 일부 로더에서 `undefined`일 수 있으므로 `=== true/false` 비교가 권장된다.

- 출처: `.ref/vite-v8/config/index.md`, `.ref/vite-v7/config/index.md`

## 3. config 로딩 우선순위는 "CLI 진입 -> config 해석 -> env 로딩" 순서다

문서상 설정 로딩에서 가장 자주 헷갈리는 지점은 `.env`와 config 실행 시점이다.

### 먼저 적용되는 것
- 현재 프로세스의 `process.env`
- CLI에서 넘긴 `--config`, `--mode` 같은 실행 인자
- `vite.config.*` 자체의 코드

### 나중에 적용되는 것
- `.env`, `.env.local`, `.env.[mode]`, `.env.[mode].local`

즉 `.env*`는 config 실행 시 자동으로 `process.env`에 주입되지 않는다. 이유는 어떤 `.env` 파일을 읽을지 결정하려면 최종 `root`, `envDir`, `mode`가 먼저 필요하기 때문이다.

그래서 설정 자체를 env 값으로 바꾸고 싶다면 `loadEnv()`를 명시적으로 호출해야 한다.

이 순서를 이해하지 못하면 "왜 `vite.config.ts`에서 `process.env.VITE_FOO`가 비어 있지?" 같은 혼란이 반복된다.

- 출처: `.ref/vite-v8/config/index.md`, `.ref/vite-v7/config/index.md`

## 4. 실질적인 우선순위는 "전역 기준 -> 단계별 override -> 개별 충돌 규칙"으로 읽어야 한다

사용자가 요청한 "우선순위"는 하나의 규칙이 아니라 세 층으로 나뉜다.

### 4.1 전역 기준과 단계별 override
- `shared`는 기본 바탕이다.
- `server`, `preview`, `build`, `worker`, `ssr`, `optimizeDeps`는 특정 단계에서 그 위에 추가되는 표면이다.

예를 들어 `preview.host`, `preview.strictPort`, `preview.https`, `preview.open`, `preview.proxy`, `preview.cors`는 기본값이 각각 `server.*`에서 상속된다. 즉 preview는 server와 별개 섹션이지만, **기본값은 server를 재사용**한다.

### 4.2 CLI가 config를 덮는 지점
- 문서상 `mode`는 config에 써도 CLI `--mode`로 override 가능하다.
- `--config`는 아예 읽을 설정 파일을 바꾼다.

### 4.3 개별 충돌 규칙
- `server.fs.deny`는 `server.fs.allow`보다 우선한다.
- `ssr.external`에 명시한 string 목록은 `ssr.noExternal`보다 우선한다.
- 하지만 `ssr.noExternal: true` 와 `ssr.external: true`가 동시에 오면 `ssr.noExternal`이 우선한다.

즉 Vite config는 "마지막에 쓴 값이 무조건 이긴다"식으로 이해하면 안 된다. 문서에 적힌 **섹션별 기본값 상속**과 **옵션별 충돌 규칙**을 따로 봐야 한다.

- 출처: `.ref/vite-v8/config/index.md`, `.ref/vite-v8/config/preview-options.md`, `.ref/vite-v8/config/server-options.md`, `.ref/vite-v8/config/ssr-options.md`

## 5. shared options는 Vite 전체 세계관을 정하는 기준선이다

공유 옵션에서 가장 실무 영향이 큰 축은 아래와 같다.

### 5.1 경로/배포 기준
- `root`: 프로젝트 기준점, `index.html` 위치
- `base`: dev/prod 자산 public path
- `publicDir`: 변환 없이 서빙/복사할 정적 자산 디렉터리
- `cacheDir`: optimizer/cache 저장 위치

### 5.2 코드 해석 기준
- `resolve.alias`
- `resolve.dedupe`
- `resolve.conditions`
- `resolve.mainFields`
- `resolve.tsconfigPaths`

### 5.3 전역 치환/노출 기준
- `define`
- `envDir`
- `envPrefix`

### 5.4 변환/도구체인 기준
- `plugins`
- `oxc` / `esbuild`
- `css.*`
- `json.*`

### 5.5 앱 런타임 형태
- `appType`
- `future`

이 중 `root`, `base`, `define`, `plugins`, `resolve.*`, `env*`, `appType`는 나머지 섹션 해석에도 계속 영향을 주는 상위 기준이다.

- 출처: `.ref/vite-v8/config/shared-options.md`, `.ref/vite-v7/config/shared-options.md`

## 6. `root`, `base`, `envDir`는 단순 경로 옵션이 아니라 나머지 설정 해석의 기준점이다

이 세 옵션은 값 하나를 바꾸는 수준이 아니라 "다른 옵션이 무엇을 가리키는지"를 바꾼다.

- `root`는 `index.html` 기준점이자 상대 경로 해석의 중심이다.
- `base`는 dev/prod 자산 URL 생성 기준이다.
- `envDir`는 어떤 디렉터리의 `.env*`를 읽을지 정한다.

특히 config 문서가 `.env*` 자동 로딩을 config 해석 뒤로 미루는 이유도 `root`와 `envDir`가 먼저 정해져야 하기 때문이다.

- 출처: `.ref/vite-v8/config/index.md`, `.ref/vite-v8/config/shared-options.md`

## 7. `define`와 `envPrefix`는 비슷해 보여도 용도가 다르다

둘 다 "값을 코드에 넣는다"는 점에서 자주 혼동되지만 역할이 다르다.

| 옵션 | 역할 | 적합한 상황 |
|---|---|---|
| `envPrefix` | `import.meta.env.*`로 노출할 env 범위 지정 | 앱 코드가 환경변수를 직접 읽어야 할 때 |
| `define` | 전역 상수 치환 | 빌드 타임 상수나 unprefixed env를 명시적으로 노출할 때 |

문서가 `envPrefix: ''`를 금지하는 이유도 여기 있다. Vite는 env 전체 공개를 기본 기능으로 보지 않고, 필요하면 `define`으로 명시적으로 노출하라고 유도한다.

- 출처: `.ref/vite-v8/config/index.md`, `.ref/vite-v8/config/shared-options.md`, `.ref/vite-v7/config/shared-options.md`

## 8. server와 preview는 "별개 섹션 + 부분 상속" 관계다

많이 하는 실수는 preview가 server 설정을 전부 공유한다고 생각하는 것이다. 문서 기준으로 더 정확한 해석은 아래다.

- `server`는 dev runtime용
- `preview`는 build 결과 local serving용
- 다만 `preview.*`의 여러 기본값은 `server.*`를 참조한다

예를 들어:
- `preview.host` 기본값은 `server.host`
- `preview.strictPort` 기본값은 `server.strictPort`
- `preview.https`, `preview.open`, `preview.proxy`, `preview.cors`도 각각 `server.*`를 따른다
- 하지만 `preview.port` 기본값은 별도로 `4173`이다

즉 preview는 단순 복사가 아니라, **선택적 상속을 가진 독립 섹션**이다.

- 출처: `.ref/vite-v8/config/preview-options.md`

## 9. build 섹션은 "출력 제어"와 "번들러 escape hatch"가 함께 있는 표면이다

`build`는 단순 output directory 설정 묶음이 아니다. 실질적으로는 세 층으로 읽는 것이 좋다.

### 9.1 출력 성격 제어
- `build.target`
- `build.outDir`
- `build.assetsDir`
- `build.assetsInlineLimit`
- `build.sourcemap`
- `build.manifest`
- `build.ssrManifest`

### 9.2 모드 전환
- `build.lib`
- `build.ssr`

### 9.3 하위 번들러 escape hatch
- v8: `build.rolldownOptions`
- v7: `build.rollupOptions`

즉 build 섹션은 "Vite 기본 build 정책"과 "하위 번들러 직접 제어"가 공존하는 곳이다. 이때 escape hatch를 쓰는 순간, Vite 관점보다 하위 번들러 관점으로 사고가 이동한다는 점을 의식해야 한다.

- 출처: `.ref/vite-v8/config/build-options.md`, `.ref/vite-v7/config/build-options.md`

## 10. optimizeDeps는 build 최적화가 아니라 dev optimizer 설정이다

이 섹션은 이름 때문에 build tuning처럼 보이지만, 문서상 분명히 **dev의 dependency optimizer 전용**이다.

핵심 포인트:

- `entries`: 어떤 entry를 crawl해서 dependency를 찾을지
- `include`: linked package나 deep import를 강제로 미리 번들링
- `exclude`: 미리 번들링하지 않을 dependency
- `force`: cache 무시
- `noDiscovery`: 자동 탐색 중지
- `holdUntilCrawlEnd`: cold start에서 full reload를 줄이기 위해 첫 결과를 늦춰서 내보낼지

실무 판단 기준도 분명하다.

- 큰 dependency / CJS / linked package면 `include` 후보
- 이미 잘 동작하는 작은 ESM dependency면 `exclude` 가능
- 하지만 CJS dependency는 보통 `exclude`하면 안 된다

- 출처: `.ref/vite-v8/config/dep-optimization-options.md`, `.ref/vite-v7/config/dep-optimization-options.md`

## 11. worker와 SSR은 "독립 빌드 표면"으로 봐야 한다

### worker
- `worker.format`
- `worker.plugins`
- `worker.rolldownOptions`

여기서 중요한 caveat은 `worker.plugins`가 **함수**여야 하고, 병렬 worker build에서 새 plugin instance를 반환해야 한다는 점이다. 문서상 `config` hook에서 `config.worker`를 수정하는 방식은 무시될 수 있다.

### SSR
- `ssr.external`
- `ssr.noExternal`
- `ssr.target`
- `ssr.resolve.conditions`
- `ssr.resolve.externalConditions`
- `ssr.resolve.mainFields`

SSR 쪽은 단순 "서버 빌드 on/off"가 아니라, 어떤 dependency를 번들링하고 어떤 dependency를 외부 런타임에 맡길지 결정하는 표면이다.

- 출처: `.ref/vite-v8/config/worker-options.md`, `.ref/vite-v8/config/ssr-options.md`, `.ref/vite-v7/config/worker-options.md`, `.ref/vite-v7/config/ssr-options.md`

## 12. `appType`는 HTML middleware 구성 방식을 고르는 상위 스위치다

`appType`는 사소한 옵션처럼 보이지만 dev server와 preview의 HTML 처리 방식에 직접 영향이 있다.

- `'spa'`: HTML middleware + SPA fallback
- `'mpa'`: HTML middleware
- `'custom'`: HTML middleware 없음

실무적으로 `server.middlewareMode: true`와 함께 커스텀 서버를 붙일 때 `appType: 'custom'`이 자주 같이 등장하는 이유가 여기 있다. 즉 `appType`는 "앱의 라우팅 형태"이자 "Vite가 어디까지 HTML 요청을 책임질지"를 정하는 옵션이다.

- 출처: `.ref/vite-v8/config/shared-options.md`, `.ref/vite-v8/config/server-options.md`, `.ref/vite-v7/config/shared-options.md`

## 13. v7 -> v8 변화는 설정 키 이름과 하위 엔진 이동에 집중된다

Config Surface 차원에서 눈에 띄는 변화는 아래와 같다.

### 13.1 config loader
- v7: `--configLoader bundle`은 esbuild 기반
- v8: `--configLoader bundle`은 Rolldown 기반

### 13.2 transform 옵션
- v7: `esbuild`가 1급 설정
- v8: `oxc`가 1급 설정, `esbuild`는 deprecated alias

### 13.3 build/worker/deps bundler escape hatch
- v7: `build.rollupOptions`, `worker.rollupOptions`, `optimizeDeps.esbuildOptions`
- v8: `build.rolldownOptions`, `worker.rolldownOptions`, `optimizeDeps.rolldownOptions`가 주력, 이전 이름은 alias/deprecated

### 13.4 build target 변환 엔진
- v7 build target 변환: esbuild
- v8 build target 변환: Oxc

따라서 v8 config는 표면적으로는 비슷해 보여도, 내부 도구체인 기준 이름이 Rolldown/Oxc 쪽으로 재정렬되고 있다.

- 출처: `.ref/vite-v7/config/index.md`, `.ref/vite-v8/config/index.md`, `.ref/vite-v7/config/shared-options.md`, `.ref/vite-v8/config/shared-options.md`, `.ref/vite-v7/config/build-options.md`, `.ref/vite-v8/config/build-options.md`, `.ref/vite-v7/config/dep-optimization-options.md`, `.ref/vite-v8/config/dep-optimization-options.md`, `.ref/vite-v7/config/worker-options.md`, `.ref/vite-v8/config/worker-options.md`

## 14. 실무용 요약

- Vite config는 flat option list가 아니라, 단계별 적용 범위를 가진 하위 표면들의 집합이다.
- 우선순위는 "shared vs specific section", "CLI override", "옵션별 충돌 규칙"으로 나눠서 봐야 한다.
- `.env*`는 config 실행 전에 자동 주입되지 않으므로 config에서 쓰려면 `loadEnv()`를 호출해야 한다.
- `preview`는 `server`를 복제하는 것이 아니라 일부 기본값만 상속하는 독립 섹션이다.
- v8에서는 config surface의 명칭과 하위 엔진이 Rolldown/Oxc 기준으로 이동하고 있다.

## Sources

- 출처: `.ref/vite-v8/config/index.md`
- 출처: `.ref/vite-v8/config/shared-options.md`
- 출처: `.ref/vite-v8/config/server-options.md`
- 출처: `.ref/vite-v8/config/preview-options.md`
- 출처: `.ref/vite-v8/config/build-options.md`
- 출처: `.ref/vite-v8/config/dep-optimization-options.md`
- 출처: `.ref/vite-v8/config/worker-options.md`
- 출처: `.ref/vite-v8/config/ssr-options.md`
- 출처: `.ref/vite-v7/config/index.md`
- 출처: `.ref/vite-v7/config/shared-options.md`
- 출처: `.ref/vite-v7/config/build-options.md`
- 출처: `.ref/vite-v7/config/dep-optimization-options.md`
- 출처: `.ref/vite-v7/config/worker-options.md`
