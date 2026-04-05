# Vite Patterns Reference

research/vite/ 10개 주제에서 추출한 코드 작성 패턴. v7/v8 기준.

## Table of Contents

1. [Config 설계](#config-설계)
2. [Dev Server & HMR](#dev-server--hmr)
3. [Asset & Env](#asset--env)
4. [Build Pipeline](#build-pipeline)
5. [SSR Integration](#ssr-integration)
6. [Plugin 작성](#plugin-작성)
7. [Performance & Dep Optimization](#performance--dep-optimization)
8. [Environment API](#environment-api)
9. [v7 to v8 Migration](#v7-to-v8-migration)

---

## Config 설계

**DO:**
- `defineConfig()`로 감싸거나 function export로 `command`/`mode` 분기. config는 정적 값이 아니라 팩토리.
- config에서 env를 쓰려면 `loadEnv(mode, envDir)`를 명시 호출. `.env*`는 config 실행 후에 로딩됨.
- `isSsrBuild`, `isPreview`는 `=== true`/`=== false`로 비교. 일부 로더에서 `undefined`일 수 있음.
- 옵션이 어느 단계에 적용되는지 구분: shared, server(dev 전용), preview(preview 전용), build(build 전용), optimizeDeps(dev optimizer 전용).
- `preview.*` 기본값이 `server.*`에서 상속됨을 인지. 독립 섹션이지만 부분 상속.
- `appType`으로 HTML middleware 모드 결정: `'spa'`(SPA fallback), `'mpa'`(HTML만), `'custom'`(HTML 없음).

**DON'T:**
- `vite.config.ts`에서 `process.env.VITE_FOO`를 직접 읽지 않는다. `.env`는 config 해석 후 로딩.
- `envPrefix: ''`를 쓰지 않는다. 민감 변수가 client bundle에 노출됨. `define`으로 명시적 노출.
- preview가 server 설정을 전부 복사한다고 가정하지 않는다. 선택적 상속.
- `optimizeDeps`를 build 최적화 옵션으로 오해하지 않는다. dev optimizer 전용.

---

## Dev Server & HMR

**DO:**
- `index.html`을 dev entry point로 취급. 정적 템플릿이 아니라 module graph의 시작점.
- dev server 요청 흐름 이해: `resolveId -> load -> transform` (plugin container 경유).
- `server.strictPort`로 포트 자동 변경 방지. `server.host`로 LAN/container/WSL2 접근 조정.
- v8: `server.forwardConsole`로 브라우저 runtime 오류를 터미널에서 관찰. coding agent나 원격 터미널 중심 작업에서 특히 유용.
- HMR 디버깅: `vite --debug hmr`로 로그 수집. boundary 부재, circular dep, WebSocket 주소 불일치, watcher 한계 네 축 점검.

**DON'T:**
- `vite`와 `vite preview`를 혼동하지 않는다. `vite`는 dev server, `vite preview`는 build 결과 확인용.
- `vite preview`를 production server 대체로 쓰지 않는다.
- dev에서 output generation hooks가 호출된다고 기대하지 않는다. dev는 요청 단위 변환 파이프라인.
- `moduleParsed` hook이 dev에서 호출된다고 가정하지 않는다 (성능상 미호출).

---

## Asset & Env

**DO:**
- asset은 기본적으로 import graph 안에 넣는다. hashing, inlining, plugin 최적화 적용.
- `public/`은 의도적으로 graph를 우회하는 선택. exact filename 유지, `robots.txt` 등에만 사용.
- `public/` 파일은 source code에서 `/icon.png`처럼 root absolute path로 참조.
- import suffix로 소비 방식 선언: `?url`, `?raw`, `?worker`, `?inline`, `?no-inline`.
- `VITE_*` prefix 변수만 client에 노출. 민감 정보는 절대 `VITE_*`로 노출 금지.
- `mode`와 `NODE_ENV`를 구분. `mode`는 `.env` 파일 선택, `NODE_ENV`는 `PROD`/`DEV` 판정.
- `vite-env.d.ts`에서 `ImportMetaEnv`를 augment해 타입 안전성 확보.
- 정적 배포: `dist`, `base`, SPA fallback 세 축으로 판단.

**DON'T:**
- `import.meta.env`를 런타임 config 저장소로 쓰지 않는다. build-time 정적 치환.
- env 값이 number/boolean처럼 보여도 자동 변환되지 않는다. 직접 변환 필수.
- `new URL(..., import.meta.url)` 패턴을 SSR에서 안전한 일반 해법으로 기대하지 않는다. 브라우저 중심 client build 전용.
- `.env`를 바꾼 뒤 서버를 재시작하지 않으면 반영되지 않는다.

---

## Build Pipeline

**DO:**
- app build 기본 entry는 `<root>/index.html`. MPA면 `build.rolldownOptions.input`에 HTML 여러 개 지정.
- `build.target` 기본값 `'baseline-widely-available'`은 major마다 날짜 기준으로 갱신됨. v7: 2025-05-01 기준(`chrome107`, `edge107`, `firefox104`, `safari16`), v8: 2026-01-01 기준(`chrome111`, `edge111`, `firefox114`, `safari16.4`). 업그레이드 시 실제 브라우저 집합 변경 확인.
- `build.target`은 syntax lowering 범위 설정. polyfill은 자동 포함하지 않음. `@vitejs/plugin-legacy` 등 별도 전략 필요.
- v8 아키텍처: dev와 build 파이프라인이 Rolldown/Oxc 기반으로 통합됨. 외부 모델(native ESM dev + bundled prod)은 유지되지만 내부 일관성이 올라감.
- v8 minify 엔진: JS는 Oxc, CSS는 Lightning CSS가 기본. `build.minify: 'esbuild'`는 deprecated fallback.
- build URL 정책 3축: `base`, `build.modulePreload`, `experimental.renderBuiltUrl`.
- `build.manifest`로 hashed asset을 서버 템플릿에서 lookup. manifest는 dependency graph 역할.
- library mode: `build.lib.entry` 필수, external 직접 지정, `import.meta.env.*`는 정적 치환되지만 `process.env.*`는 런타임에 남음.
- v8: `build.rolldownOptions`가 주력 escape hatch. `build.rollupOptions`는 deprecated alias.

**DON'T:**
- `build.target`을 polyfill 스위치로 오해하지 않는다. syntax transform만 담당.
- `build.chunkSizeWarningLimit`을 올려 경고만 없애지 않는다. 실행 시간 관련 신호.
- v8에서 `output.manualChunks` object form을 쓰지 않는다 (제거됨). function form도 deprecated.
- `output.format: 'system' | 'amd'`를 쓰지 않는다 (v8 미지원).
- `import.meta.url`이 UMD/IIFE에서 polyfill된다고 기대하지 않는다 (v8 제거).

---

## SSR Integration

**DO:**
- dev SSR: `createServer({ server: { middlewareMode: true }, appType: 'custom' })`. 둘 다 필요.
- HTML 요청에서 `vite.transformIndexHtml(url, template)` 호출 필수. HMR client 주입과 plugin HTML transform 적용.
- dev: `vite.ssrLoadModule()` 또는 Module Runner로 server entry 실행.
- v8 장기 방향: `ssrLoadModule`보다 Module Runner(`moduleRunner.import(url)`) 사용. runner는 server에서 분리된 실행기로, target runtime이 Node가 아니어도 transport 계층을 붙일 수 있음.
- Module Runner 사용 시 server entry에 `import.meta.hot.accept()` 추가. server file 변경이 전체 module graph 무효화로 번지는 것을 줄임.
- Module Runner 사용 시 stacktrace가 기본 갱신되므로 `vite.ssrFixStacktrace(e)` 불필요 (단, `sourcemapInterceptor: false`면 예외).
- prod: `dist/client/index.html` 읽기 + `import('./dist/server/entry-server.js')`.
- `ssrManifest`는 client build에서 생성. server render 결과를 client asset preload로 복원하는 lookup table.
- SSR dependency 기본 전략: dependency는 기본 externalize(속도/단순성), linked dependency는 HMR 이점을 위해 기본 noExternal. 특정 패키지만 externalize 강제는 `ssr.external`, bundle 강제는 `ssr.noExternal`. `ssr.external`에 명시된 항목은 `ssr.noExternal`보다 우선할 수 있음.
- worker SSR: `ssr.noExternal: true` + `ssr.target: 'webworker'`.

**DON'T:**
- `middlewareMode: true`만으로 SSR이 된다고 생각하지 않는다. `appType: 'custom'`도 함께 설정해야 HTML 책임이 parent server에 남음.
- `ssrManifest`가 server build에서 생성된다고 오해하지 않는다. client build에서 생성.
- SSR에서 `transformIndexHtml` 단계를 건너뛰지 않는다.
- `ssrLoadModule`이 custom environment나 별도 thread/process에서 동작한다고 기대하지 않는다. `ssr` environment + 같은 프로세스 전용.

---

## Plugin 작성

**DO:**
- plugin은 dev와 build를 가로지르는 공통 표면. 한 객체에서 bundler hooks + Vite specific hooks 조합.
- `config`: raw config 수정 (partial 반환 권장). `configResolved`: 최종 config 저장 (판단 기준 확보).
- `configureServer`에서 `server.middlewares`, `server.ws`, `server.moduleGraph` 접근.
- `transformIndexHtml`에 `order: 'pre' | 'post'` 지정으로 HTML pipeline 시점 제어.
- `handleHotUpdate`에서 modules 집합을 좁혀 정확한 HMR 수행. 빈 배열 + custom event로 완전 커스텀 가능.
- ordering 두 층 분리: plugin `enforce`(pre/default/post)와 hook `order`.
- virtual module: user-facing `virtual:`, internal resolved `\0` prefix.
- `normalizePath()`로 Windows 경로 구분자 차이 흡수.
- hook filters로 불필요한 hook 호출 억제. handler 안에서도 한 번 더 검사 (backward compat).
- build-only plugin은 `build.rolldownOptions.plugins`로 분리.

**DON'T:**
- `configureServer`에서 받은 `server` 객체를 다른 hook에서 guard 없이 쓰지 않는다. dev 전용, production build에서 미호출.
- `config` hook에서 plugin을 주입하지 않는다. 이미 user plugins가 resolve된 뒤라 효과 없음.
- virtual module의 `\0` prefix를 실제 파일 파생 submodule에 남발하지 않는다. sourcemap 깨짐.
- plugin이 "truly first middleware"임을 가정하지 않는다. 일부 middleware가 `configureServer` 전에 적용될 수 있음.

---

## Performance & Dep Optimization

**DO:**
- 성능 병목 4구간 분리: dev cold start, initial page load, HMR/reload, build throughput.
- `optimizeDeps.include`: linked package, plugin transform 결과, deep import가 많은 라이브러리 강제 pre-bundle.
- `optimizeDeps.exclude`: 작고 순수 ESM인 패키지만. CJS dependency는 exclude 금지.
- v8: `optimizeDeps.rolldownOptions`로 dep optimizer 커스터마이징. `optimizeDeps.esbuildOptions`는 deprecated.
- `server.warmup`: 자주 쓰는 파일만. request chain의 tail latency 축소용.
- barrel file 대신 개별 파일 import. page load와 reload 모두에서 유리.
- plugin hook에서 cheap guard 먼저, 비싼 transform은 후순위.
- resolve 비용 축소: import path에 확장자 명시.
- build 성능: plugin transform 비용, `css.preprocessorMaxWorkers`, `build.reportCompressedSize: false`.
- cache 무효화 의심 시 `vite --force` 또는 `node_modules/.vite` 삭제.

**DON'T:**
- `optimizeDeps`를 production build 성능 레버로 쓰지 않는다. dev 전용.
- `server.warmup`에 과도하게 파일을 넣지 않는다. startup에 오히려 부담.
- `build.chunkSizeWarningLimit`만 올려 경고를 없애지 않는다. 실제 최적화가 아님.
- HMR이 느릴 때 바로 optimizer를 만지지 않는다. watcher, websocket, 브라우저 캐시, circular dep 먼저 배제.
- devtools cache disable 상태에서 startup 성능을 판단하지 않는다.

---

## Environment API

**DO:**
- Environment API는 RC 단계. 일반 SPA/MPA에서는 기존 top-level config만으로 충분. framework author, runtime provider, 복수 런타임 앱이 주 대상.
- 핵심 모델: 공유 dev server + 독립 environment instance + 환경별 runtime/module graph. "이 코드는 어디서 실행되는가"를 Vite 내부 모델로 승격한 구조.
- config 상속: top-level 기본값이 각 environment에 상속됨. 복수 환경 필요 시 `environments: { server, edge, rsc, ... }`로 명시. `optimizeDeps` 등 일부 옵션은 client 전용 기본값.
- plugin author: `options.ssr` 대신 `this.environment` 사용. 환경 이름, config, module graph, transform pipeline 접근. 장기적으로 `config.consumer`, resolve conditions, runtime 특성으로 분기.
- 환경별 plugin 적용: `applyToEnvironment`로 어느 환경에 적용할지 결정. 필요 시 환경마다 다른 plugin instance 반환.
- per-environment state: 같은 plugin instance가 여러 환경에서 공유되므로 상태는 `Map<Environment, State>`로 환경별 분리.
- `hotUpdate` hook: `handleHotUpdate`의 environment-aware 버전. `this.environment.moduleGraph`, `this.environment.hot` 사용.
- future warning 플래그로 `server.moduleGraph`, `options.ssr`, `handleHotUpdate` 사용 지점 먼저 식별.

**DON'T:**
- Environment API를 "지금 모든 앱이 써야 하는 표준"으로 다루지 않는다. RC 단계이며 기존 앱은 당장 전면 이행 불필요.
- `server.moduleGraph`에 강하게 의존하지 않는다. 장기적으로 `environment.moduleGraph`로 이동 중.
- plugin에서 `options.ssr` boolean에 기반한 하드코딩 분기를 만들지 않는다. 환경이 2개를 넘으면 부족.
- shared mutable state를 환경 단위로 분리하지 않고 plugin 전역에 두지 않는다. 환경 간 오염 위험.

---

## v7 to v8 Migration

**DO:**
- Node 20.19+ / 22.12+ 확인.
- v6 이하면 v7 migration 먼저 완료 후 v8.
- v8 아키텍처 변경 인지: build=Rolldown, dep optimizer=Rolldown, JS transform/minify=Oxc, CSS minify=Lightning CSS. dev와 build 파이프라인이 단일 toolchain으로 통합.
- config 이름 이동: `build.rollupOptions` -> `build.rolldownOptions`, `worker.rollupOptions` -> `worker.rolldownOptions`.
- transform 옵션 이동: top-level `esbuild` -> `oxc`, `optimizeDeps.esbuildOptions` -> `optimizeDeps.rolldownOptions`.
- minify 엔진 변경 인지: JS는 Oxc, CSS는 Lightning CSS.
- `build.target` 기본값 갱신 확인: v7은 2025-05-01 날짜 기준, v8은 2026-01-01 날짜 기준. 실제 브라우저 집합이 달라짐.
- CommonJS default import 동작 변경 확인.
- SSR: `ssrLoadModule`에서 Module Runner로의 방향성 인지. 당장 이행 필수는 아니지만 장기 방향.
- 복잡한 프로젝트: `rolldown-vite` 중간 단계로 bundler 전환 이슈 분리.
- compatibility layer 자동 변환 후에도 deprecated 설정은 최종 제거.

**DON'T:**
- `build.commonjsOptions`를 쓰지 않는다 (v8 no-op).
- `manualChunks` object form을 쓰지 않는다 (v8 제거). function form도 deprecated.
- `build.rollupOptions.watch.chokidar`를 쓰지 않는다 (v8 제거).
- `transformWithEsbuild`에 의존하지 않는다 (deprecated, `esbuild` 직접 설치 필요).
- v8에서 빌드 결과가 다를 때 옵션 값보다 하위 엔진 이동(Rolldown/Oxc/Lightning CSS)을 먼저 의심.
