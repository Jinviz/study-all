# Vite Review Checklist

research/vite/ 10개 주제에서 추출한 리뷰 기준. v7/v8 기준.
각 항목: severity + 탐지 패턴 + 위반 시 수정 방향.

## Table of Contents

1. [Config 설계](#config-설계)
2. [Dev Server & HMR](#dev-server--hmr)
3. [Asset & Env](#asset--env)
4. [Build Pipeline](#build-pipeline)
5. [SSR Integration](#ssr-integration)
6. [Plugin 작성](#plugin-작성)
7. [Performance & Dep Optimization](#performance--dep-optimization)

---

## Config 설계

### CRITICAL

- **config에서 `process.env.VITE_*` 직접 참조** -- `.env*`는 config 실행 후 로딩됨. 값이 항상 `undefined`. -> `loadEnv(mode, envDir)` 명시 호출.
- **`envPrefix: ''` 설정** -- 모든 env가 client bundle에 노출. 민감 변수 유출 위험. -> `define`으로 명시적 노출.

### WARNING

- **`optimizeDeps` 옵션을 build 최적화로 사용** -- dev optimizer 전용. production build에 영향 없음. -> build 성능은 plugin/CSS/sourcemap 레버 사용.
- **preview가 server 설정을 전부 상속한다고 가정** -- 선택적 상속. `preview.port` 기본값은 `4173`으로 독립. -> 각 옵션의 실제 기본값 확인.
- **`isSsrBuild`/`isPreview`를 truthy 비교** -- 일부 로더에서 `undefined`. -> `=== true`/`=== false` 비교.
- **v8 deprecated 옵션 사용** -- `build.rollupOptions`, `worker.rollupOptions`, `optimizeDeps.esbuildOptions`, top-level `esbuild`. -> Rolldown/Oxc 대응 옵션으로 이동.

---

## Dev Server & HMR

### WARNING

- **`vite preview`를 production server로 사용** -- local preview 전용. production 대체 불가. -> 별도 서버/호스팅 사용.
- **dev에서 output generation hooks 의존** -- dev는 요청 단위 변환 파이프라인. bundle output hooks 미호출. -> build-only 로직 분리.
- **`moduleParsed` hook dev 의존** -- dev에서 성능상 미호출. -> 대안 hook 사용.
- **HMR full reload 반복 시 optimizer만 조정** -- circular dep, watcher 한계, WebSocket 주소 불일치, boundary 부재가 먼저. -> `vite --debug hmr`로 원인 분류.

### INFO

- **v8 `server.forwardConsole` 미활용** -- 브라우저 runtime 오류를 터미널에서 직접 관찰 가능. -> 원격/agent 작업 시 활성화 검토.

---

## Asset & Env

### CRITICAL

- **`VITE_*` prefix로 민감 정보 노출** -- client bundle에 정적 치환되어 노출. -> server-side에서만 사용하거나 `define`으로 비밀 아닌 값만 노출.
- **`import.meta.env`에 런타임 동적 값 기대** -- build-time 정적 치환. 런타임 변경 불가. -> 런타임 config는 별도 API/fetch.

### WARNING

- **`public/` 파일을 `public/icon.png`로 참조** -- root absolute path `icon.png`로 참조해야 함. -> `/icon.png` 형태 사용.
- **`new URL(..., import.meta.url)` SSR 사용** -- 브라우저 중심 client build 전용. SSR에서 의미가 다름. -> SSR 안전 대안 사용.
- **`mode`와 `NODE_ENV` 혼동** -- `mode`는 `.env` 파일 선택, `NODE_ENV`는 `PROD`/`DEV` 판정. 다른 질문에 답함. -> 각각 올바른 용도로 사용.
- **env 값의 자동 타입 변환 기대** -- 모든 env 값은 문자열. -> 직접 변환 필수 (`Number()`, `=== 'true'` 등).
- **`.env` 변경 후 서버 미재시작** -- `.env`는 Vite 시작 시 1회 로드. -> 서버 재시작 필요.

### INFO

- **`vite-env.d.ts`에 `ImportMetaEnv` 미보강** -- 커스텀 env 변수의 타입 안전성 부재. -> augment 추가.
- **특별한 이유 없이 `public/` 과다 사용** -- graph 우회이므로 hashing/최적화 미적용. -> import graph 안으로 이동 검토.

---

## Build Pipeline

### CRITICAL

- **v8에서 `output.manualChunks` object form 사용** -- v8에서 제거됨. 빌드 실패. -> 대안 chunking 전략 사용.
- **`output.format: 'system' | 'amd'` 사용** -- v8 미지원. -> `es` 또는 `cjs` 사용.

### WARNING

- **`build.target`을 polyfill 스위치로 사용** -- syntax transform만 담당. polyfill 미포함. -> `@vitejs/plugin-legacy` 등 별도 전략.
- **library mode에서 `import.meta.env.*` 런타임 변경 기대** -- production build 시 정적 치환됨. -> 소비자 조절 필요 시 `process.env.*` 사용.
- **`build.manifest` 미활성화 (backend integration 시)** -- hashed asset을 서버 템플릿에서 찾을 수 없음. -> `build.manifest: true`.
- **`build.chunkSizeWarningLimit`만 올려 경고 제거** -- 실행 시간 관련 신호. 근본 원인 미해결. -> 실제 chunk 분할/최적화.
- **v8에서 `build.rollupOptions` 사용** -- deprecated alias. -> `build.rolldownOptions` 사용.
- **`import.meta.url` UMD/IIFE polyfill 기대 (v8)** -- v8에서 제거됨. -> ESM output 사용.

---

## SSR Integration

### CRITICAL

- **`middlewareMode: true` 없이 custom SSR 서버 구성** -- Vite가 독립 HTTP 서버로 동작. parent server와 충돌. -> `server: { middlewareMode: true }`.
- **`appType: 'custom'` 누락 (SSR 시)** -- Vite 기본 HTML middleware가 SSR 응답과 충돌. -> `appType: 'custom'` 추가.
- **SSR에서 `transformIndexHtml` 생략** -- HMR client 주입과 plugin HTML transform 미적용. -> 반드시 호출.

### WARNING

- **`ssrManifest`가 server build에서 생성된다고 가정** -- client build에서 생성됨. -> client build 시 `build.ssrManifest: true`.
- **SSR dependency를 무조건 bundle** -- 기본 externalize가 속도/단순성에 유리. -> `ssr.external`/`ssr.noExternal`로 필요한 것만 조정.
- **worker SSR에서 Node built-in import 사용** -- `ssr.target: 'webworker'` 시 Node 모듈 미지원. -> Node 의존성 제거 또는 polyfill.

---

## Plugin 작성

### CRITICAL

- **`config` hook에서 plugin 동적 주입** -- 이미 user plugins가 resolve된 뒤. 효과 없음. -> `plugins` 배열에 직접 포함.
- **`configureServer`의 `server` 객체를 guard 없이 다른 hook에서 사용** -- production build에서 `configureServer` 미호출. `server`가 `undefined`. -> 존재 여부 guard 필수.

### WARNING

- **virtual module `\0` prefix를 실제 파일 파생 submodule에 남발** -- sourcemap 깨짐. -> user-facing `virtual:` prefix와 구분.
- **Windows 경로 비교 시 `normalizePath()` 미사용** -- 경로 구분자 차이로 비교 실패. -> `normalizePath()` 적용.
- **plugin이 "truly first middleware"임을 가정** -- 일부 middleware가 `configureServer` 전에 적용. -> 순서 의존 제거.
- **v8 unsupported hooks 의존** -- `shouldTransformCachedModule`, `resolveImportMeta`, `renderDynamicImport`, `resolveFileUrl` 미지원. -> 대안 구현.
- **다른 module type을 JS로 변환 시 `moduleType` 미지정 (v8)** -- 파싱 오류. -> `moduleType: 'js'` 반환.

### INFO

- **hook filters 미활용** -- 불필요한 hook 호출. 성능 저하. -> filter object로 호출 범위 제한.
- **ordering 혼동** -- plugin `enforce`(pre/default/post)와 hook `order`는 별개 층. -> 두 층 분리해서 확인.

---

## Performance & Dep Optimization

### WARNING

- **`optimizeDeps`로 production build 성능 최적화 시도** -- dev 전용. build에 영향 없음. -> build 성능은 plugin/CSS/sourcemap 레버.
- **CJS dependency를 `optimizeDeps.exclude`에 추가** -- pre-bundling 실패. 런타임 오류. -> CJS는 exclude 금지.
- **barrel file에서 전체 re-export** -- page load와 reload 모두 느려짐. 다수 파일 fetch/transform 유발. -> 개별 파일 import.
- **`server.warmup`에 과다 파일 등록** -- startup에 오히려 부담. -> 자주 쓰는 핵심 파일만.
- **devtools cache disable 상태에서 성능 판단** -- immutable cache 미적용. 체감 성능 왜곡. -> cache 활성 상태에서 측정.
- **HMR 느림 시 바로 optimizer 조정** -- watcher, websocket, 브라우저 캐시, circular dep이 더 흔한 원인. -> 환경/관측 문제 먼저 배제.

### INFO

- **resolve 비용 미인지** -- 확장자 생략 import는 다수 fs check 유발. -> import path에 확장자 명시.
- **plugin hook에서 cheap guard 미배치** -- 모든 모듈에 비싼 transform 적용. -> 조건 검사 먼저, transform 후순위.
