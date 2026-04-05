# Performance & Dependency Optimization — 핵심 분석

리서치 기준일: 2026-04-05

## 1. Vite 성능은 하나의 숫자가 아니라 네 개의 병목으로 나눠서 봐야 한다

이 주제에서 문서가 다루는 성능은 한 종류가 아니다.

- dev cold start: 서버가 처음 뜨고 첫 페이지를 열 수 있기까지
- initial page load: 브라우저가 엔트리와 import graph를 따라 첫 렌더를 마칠 때까지
- HMR / full reload: 파일 수정 뒤 다시 반영되기까지
- build throughput: production build 완료 시간

같은 설정도 어느 병목을 줄이느냐가 다르다.

- `optimizeDeps`는 기본적으로 dev 의존성 최적화 전용이다
- `server.warmup`은 request waterfall을 줄이는 dev 전용 레버다
- `build.reportCompressedSize`는 build 후 gzip 계산 비용을 줄이는 레버다
- `build.chunkSizeWarningLimit`은 경고 임계값일 뿐, 자체가 성능 최적화는 아니다

즉 "느리다"는 진단만으로는 부족하고, **cold start / page load / HMR / build 중 어느 구간이 느린지 먼저 분리**해야 한다.

- 출처: `.ref/vite-v8/guide/performance.md`, `.ref/vite-v8/config/dep-optimization-options.md`, `.ref/vite-v8/config/server-options.md`, `.ref/vite-v8/config/build-options.md`

## 2. dep pre-bundling의 목적은 CJS 호환성과 브라우저 요청 수 축소다

Vite의 dependency pre-bundling은 dev에서만 적용된다. 역할은 두 개다.

- CommonJS/UMD 패키지를 브라우저가 바로 읽을 수 있는 ESM으로 변환
- 내부 모듈이 많은 ESM 패키지를 하나의 모듈로 접어 브라우저 요청 fan-out 감소

대표 예가 `lodash-es`다. 패키지가 수백 개 내부 모듈을 import하면 서버가 빠르더라도 브라우저 쪽 동시 요청이 병목이 된다. pre-bundling은 이 문제를 브라우저 요청 수 축소로 해결한다.

핵심은 이 기능이 "build 최적화"가 아니라는 점이다. 문서가 명시하듯 **dependency pre-bundling은 development mode에만 적용**된다.

- 출처: `.ref/vite-v8/guide/dep-pre-bundling.md`, `.ref/vite-v8/config/dep-optimization-options.md`

## 3. dev startup이 빠르려면 discovery와 cache invalidation을 이해해야 한다

Vite는 캐시가 없을 때 source를 crawl해서 bare import를 entry로 잡고 dep optimizer를 돈다. 이후 다음 정보가 바뀌지 않으면 파일 시스템 캐시를 재사용한다.

- lockfile 내용
- patches 폴더 mtime
- dependency bundling에 영향을 주는 Vite config
- `NODE_ENV`

브라우저 쪽 최적화도 크다.

- optimized dependency 응답은 강하게 immutable 캐시된다
- devtools에서 cache disable을 켜면 startup/full reload 체감이 크게 나빠질 수 있다
- local linked dep를 바꾸거나 cache가 꼬였으면 `vite --force` 또는 `node_modules/.vite` 삭제가 필요하다

즉 startup 문제는 종종 "Vite가 느리다"가 아니라, **캐시 무효화가 자주 일어나거나 브라우저 캐시를 스스로 꺼 둔 상태**일 수 있다.

- 출처: `.ref/vite-v8/guide/dep-pre-bundling.md`, `.ref/vite-v8/guide/performance.md`, `.ref/vite-v8/config/shared-options.md`, `.ref/vite-v8/guide/troubleshooting.md`

## 4. `optimizeDeps`는 발견 실패를 줄이거나, 재번들 타이밍을 제어하는 도구다

문서상 `optimizeDeps`의 실무적 의미는 아래에 가깝다.

### 4.1 `entries`
- HTML crawling이나 `build.rollupOptions.input` 기반 추론이 맞지 않을 때 entry 집합을 직접 지정

### 4.2 `include`
- linked package를 강제로 pre-bundle
- plugin transform 결과처럼 초기 scan에서 직접 발견되지 않는 import를 선등록
- deep import가 많은 라이브러리를 glob으로 한 번에 pre-bundle

### 4.3 `exclude`
- 작고 이미 순수 ESM인 패키지는 브라우저에 직접 맡길 수 있음
- 단, CommonJS dependency는 exclude하면 안 됨

### 4.4 `noDiscovery`
- 자동 탐지를 끄고 `include`만 최적화
- 매우 통제된 환경에서만 유효

### 4.5 `holdUntilCrawlEnd`
- cold start 초기에 crawler가 끝날 때까지 첫 optimized deps 결과를 보류
- 새 dependency 발견 때문에 full reload가 생기는 것을 줄임
- 이미 scanner와 `include`가 충분히 모든 deps를 찾는다면 `false`가 병렬 요청 면에서 더 유리할 수 있음

### 4.6 `needsInterop`
- interop 감지 불일치로 인한 full reload를 줄여 cold start를 안정화

즉 `optimizeDeps`는 "전부 많이 넣을수록 빠른 옵션 모음"이 아니다. **scanner가 놓치는 지점, linked dep, CJS interop, cold-start reload tradeoff를 명시적으로 다루는 표면**이다.

- 출처: `.ref/vite-v8/config/dep-optimization-options.md`, `.ref/vite-v8/guide/dep-pre-bundling.md`, `.ref/vite-v8/blog/announcing-vite5-1.md`

## 5. 모노레포에서는 "linked dep를 source로 볼지, dependency로 pre-bundle할지"가 갈림길이다

문서 기본값은 이렇다.

- `node_modules` 밖 linked dep는 source code처럼 취급
- 그 패키지가 ESM이면 그대로 dependency graph를 분석
- ESM이 아니면 `optimizeDeps.include`로 강제 pre-bundle

또 하나 중요한 점:

- `npm link` 같은 link/unlink는 optimized deps invalidation에 자동 반영되지 않을 수 있다
- 이런 경우 다음 server start에서 `vite --force`가 필요하다
- docs는 가능하면 link보다 overrides/resolutions를 권장한다

즉 모노레포에서 startup이 흔들릴 때는 **"linked package가 source 취급인지, dep optimizer 대상으로 들어가야 하는지"**를 먼저 판단해야 한다.

- 출처: `.ref/vite-v8/guide/dep-pre-bundling.md`, `.ref/vite-v8/guide/troubleshooting.md`, `.ref/vite-v8/config/dep-optimization-options.md`

## 6. v7 -> v8에서 dep optimizer의 가장 큰 변화는 Rolldown 전환이다

이번 주제에서 v7과 v8의 가장 큰 차이는 개념보다 엔진과 설정 표면이다.

- v7 guide는 dep pre-bundling이 `esbuild`로 수행된다고 설명
- v8 guide는 `Rolldown`으로 수행된다고 설명
- v7은 `optimizeDeps.esbuildOptions`가 주 설정 표면
- v8은 `optimizeDeps.rolldownOptions`가 새 표면이고 `esbuildOptions`는 deprecated

또 v7 guide는 linked dep가 non-ESM이면 `optimizeDeps.include`와 `build.commonjsOptions.include`를 함께 예시로 들지만, v8 guide에서는 dev optimizer 문맥으로 정리되면서 `optimizeDeps.include`만 남긴다.

따라서 migration 관점의 핵심은 이렇다.

- dep optimization 커스터마이징은 이제 Rolldown 쪽 사고로 옮겨간다
- `esbuildOptions`는 호환 경로로만 보고 새 설정은 `rolldownOptions`에 둔다
- `optimizeDeps`를 build 성능 레버로 오해하면 안 된다

- 출처: `.ref/vite-v7/guide/dep-pre-bundling.md`, `.ref/vite-v8/guide/dep-pre-bundling.md`, `.ref/vite-v7/config/dep-optimization-options.md`, `.ref/vite-v8/config/dep-optimization-options.md`

## 7. dev startup/HMR 최적화의 큰 축은 plugin 비용, resolve 비용, import 구조다

`guide/performance`는 config 옵션보다 구조적 비용을 더 강조한다.

### 7.1 plugin 비용
- 무거운 의존성은 plugin 내부에서 dynamic import
- `buildStart`, `config`, `configResolved`에서 긴 작업 금지
- `resolveId`, `load`, `transform`는 cheap guard를 먼저 두고 비싼 transform은 후순위

### 7.2 resolve 비용
- 확장자 생략 import는 다수의 파일 시스템 check를 유발
- `resolve.extensions` 추측 범위를 줄이거나 import path를 명시적으로 쓰는 편이 유리
- plugin author도 `this.resolve`를 필요할 때만 호출해야 함

### 7.3 source graph 비용
- barrel file은 필요한 API 하나를 위해 여러 파일을 함께 fetch/transform하게 만듦
- 개별 파일 import가 page load와 reload 모두에서 더 유리하다

즉 성능 문제의 상당수는 Vite core보다 **plugin hook 비용과 source graph 형태**에서 생긴다.

- 출처: `.ref/vite-v8/guide/performance.md`, `.ref/vite-v7/guide/performance.md`

## 8. `server.warmup`은 startup을 빠르게 하는 옵션이 아니라 waterfall을 줄이는 옵션이다

문서가 보여 주는 포인트는 명확하다.

- Vite는 요청될 때만 transform해서 startup을 빠르게 유지한다
- 하지만 transform이 비싼 파일이 import graph 상류에 있으면 내부 waterfall이 생긴다
- `server.warmup`은 자주 쓰이는 파일을 미리 transform/cache해서 이 waterfall을 줄인다

주의점도 함께 있다.

- 많이 넣을수록 좋은 옵션이 아니다
- 자주 쓰는 파일만 넣어야 한다
- 과도하게 넣으면 오히려 startup에 부담이 간다
- `--open` 또는 `server.open`도 entry warmup에 도움을 준다

즉 `server.warmup`은 startup 속도 자체보다 **first visit 시 request chain의 tail latency를 줄이는 정밀 레버**다.

- 출처: `.ref/vite-v8/guide/performance.md`, `.ref/vite-v8/config/server-options.md`

## 9. 느린 것처럼 보이는 현상 중 일부는 성능 문제가 아니라 환경/관측 문제다

문서가 따로 강조하는 운영 이슈가 있다.

- 브라우저 extension과 devtools cache disable이 startup/reload를 악화
- reverse proxy가 WebSocket proxy를 못 하면 HMR 연결 fallback과 에러가 생김
- WSL2/Windows filesystem 조합은 watch 성능과 정확도를 떨어뜨림
- Linux에서는 file descriptor/inotify/watcher 한도 때문에 요청 정체나 `ENOSPC`가 날 수 있음
- circular dependency가 있으면 HMR 대신 full reload가 발생할 수 있음

즉 HMR이 느리거나 reload가 잦다고 해서 바로 optimizer를 만질 일이 아니다. 먼저 **watcher, websocket, 브라우저 캐시, 순환 의존성**을 배제해야 한다.

- 출처: `.ref/vite-v8/config/server-options.md`, `.ref/vite-v8/guide/troubleshooting.md`, `.ref/vite-v8/guide/performance.md`

## 10. build 성능은 `optimizeDeps`보다 build 파이프라인 자체에서 봐야 한다

공식 문서는 두 가지를 분명히 말한다.

- dependency pre-bundling은 dev 전용
- experimental build-time pre-bundling은 Vite 5.1에서 제거됨

따라서 production build가 느릴 때 `optimizeDeps`를 건드리는 것은 대부분 방향이 틀리다. build 쪽에서는 아래가 더 직접적인 레버다.

- community plugin의 transform 비용과 hook 비용 점검
- CSS 전처리기 thread 사용(`css.preprocessorMaxWorkers`)
- 가능하면 CSS/Lightning CSS 같은 더 가벼운 경로 사용
- 큰 프로젝트에서 `build.reportCompressedSize: false`로 gzip 계산 생략

또 `build.chunkSizeWarningLimit`은 threshold일 뿐 실제 최적화가 아니다. 경고를 없애려 limit만 올리면 아무것도 빨라지지 않는다. 문서가 uncompressed JS 크기를 기준으로 경고하는 이유는 **실행 시간과 관련된 신호**이기 때문이다.

- 출처: `.ref/vite-v8/config/build-options.md`, `.ref/vite-v8/config/shared-options.md`, `.ref/vite-v8/blog/announcing-vite5-1.md`, `.ref/vite-v8/guide/performance.md`

## 11. 실무용 판단 기준

- startup이 느리면: plugin startup hook, `optimizeDeps` discovery, linked dep, cache invalidation부터 본다.
- 첫 로드가 느리면: dep pre-bundling, barrel file, explicit import path, `server.warmup`을 본다.
- HMR이 자주 full reload로 바뀌면: circular dependency, watcher 환경, HMR websocket 경로를 먼저 본다.
- build가 느리면: `optimizeDeps`가 아니라 plugin/CSS/compressed size 계산 비용을 본다.
- v7에서 넘어오면: dep optimizer 커스터마이징을 `esbuildOptions`에서 `rolldownOptions` 중심으로 옮긴다.

## Sources

- 출처: `.ref/vite-v8/guide/performance.md`
- 출처: `.ref/vite-v8/guide/dep-pre-bundling.md`
- 출처: `.ref/vite-v8/guide/troubleshooting.md`
- 출처: `.ref/vite-v8/config/dep-optimization-options.md`
- 출처: `.ref/vite-v8/config/server-options.md`
- 출처: `.ref/vite-v8/config/build-options.md`
- 출처: `.ref/vite-v8/config/shared-options.md`
- 출처: `.ref/vite-v8/blog/announcing-vite5-1.md`
- 출처: `.ref/vite-v7/guide/performance.md`
- 출처: `.ref/vite-v7/guide/dep-pre-bundling.md`
- 출처: `.ref/vite-v7/guide/troubleshooting.md`
- 출처: `.ref/vite-v7/config/dep-optimization-options.md`
