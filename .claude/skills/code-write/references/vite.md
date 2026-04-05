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
8. [v7 to v8 Migration](#v7-to-v8-migration)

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
- v8: `server.forwardConsole`로 브라우저 runtime 오류를 터미널에서 관찰.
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
- `build.target`은 syntax lowering 범위 설정. polyfill은 자동 포함하지 않음. `@vitejs/plugin-legacy` 등 별도 전략 필요.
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
- prod: `dist/client/index.html` 읽기 + `import('./dist/server/entry-server.js')`.
- `ssrManifest`는 client build에서 생성. server render 결과를 client asset preload로 복원하는 lookup table.
- dependency 기본 externalize. linked dep는 기본 noExternal. 필요 시 `ssr.external`/`ssr.noExternal` 조정.
- worker SSR: `ssr.noExternal: true` + `ssr.target: 'webworker'`.

**DON'T:**
- `middlewareMode: true`만으로 SSR이 된다고 생각하지 않는다. `appType: 'custom'`도 함께 설정해야 HTML 책임이 parent server에 남음.
- `ssrManifest`가 server build에서 생성된다고 오해하지 않는다. client build에서 생성.
- SSR에서 `transformIndexHtml` 단계를 건너뛰지 않는다.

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

## v7 to v8 Migration

**DO:**
- Node 20.19+ / 22.12+ 확인.
- v6 이하면 v7 migration 먼저 완료 후 v8.
- config 이름 이동: `build.rollupOptions` -> `build.rolldownOptions`, `worker.rollupOptions` -> `worker.rolldownOptions`.
- transform 옵션 이동: top-level `esbuild` -> `oxc`, `optimizeDeps.esbuildOptions` -> `optimizeDeps.rolldownOptions`.
- minify 엔진 변경 인지: JS는 Oxc, CSS는 Lightning CSS.
- CommonJS default import 동작 변경 확인.
- 복잡한 프로젝트: `rolldown-vite` 중간 단계로 bundler 전환 이슈 분리.
- compatibility layer 자동 변환 후에도 deprecated 설정은 최종 제거.

**DON'T:**
- `build.commonjsOptions`를 쓰지 않는다 (v8 no-op).
- `manualChunks` object form을 쓰지 않는다 (v8 제거). function form도 deprecated.
- `build.rollupOptions.watch.chokidar`를 쓰지 않는다 (v8 제거).
- `transformWithEsbuild`에 의존하지 않는다 (deprecated, `esbuild` 직접 설치 필요).
- v8에서 빌드 결과가 다를 때 옵션 값보다 하위 엔진 이동(Rolldown/Oxc/Lightning CSS)을 먼저 의심.
