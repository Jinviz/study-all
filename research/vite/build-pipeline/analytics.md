# Build Pipeline — 핵심 분석

리서치 기준일: 2026-04-05

## 1. `vite build`는 dev의 on-demand 모델을 "배포용 번들 파이프라인"으로 전환하는 단계다

Vite에서 build를 이해할 때 핵심은 `vite build`가 단순히 "최종 압축"을 하는 명령이 아니라, dev 때의 unbundled serving 모델에서 production bundle 생성 모델로 사고방식을 바꾸는 지점이라는 점이다.

- 기본 entry는 `<root>/index.html`
- 기본 산출물은 정적 호스팅에 올릴 수 있는 application bundle
- 따라서 build 리서치는 dev server 내부보다 **entry, target, chunk, asset URL, output policy**를 읽는 쪽이 맞다

즉 Build Pipeline의 최소 mental model은 아래다.

```text
entry 결정
  -> target / transform / minify 정책 적용
  -> asset/chunk/output 경로 결정
  -> manifest / SSR manifest / preload 정보 생성
  -> dist 산출물 기록
```

- 출처: `.ref/vite-v8/guide/build.md`, `.ref/vite-v7/guide/build.md`

## 2. `build.target`은 "얼마나 낮게 지원할지"보다 "어디까지 syntax lowering을 맡길지"를 정하는 기준선이다

문서상 `build.target`의 기본값은 v7, v8 모두 `'baseline-widely-available'`이지만, 그 실제 브라우저 집합은 major마다 갱신된다.

| 버전 | 기준 날짜 | 기본 target |
|---|---|---|
| v7 | 2025-05-01 | `chrome107`, `edge107`, `firefox104`, `safari16` |
| v8 | 2026-01-01 | `chrome111`, `edge111`, `firefox114`, `safari16.4` |

여기서 중요한 건 두 층을 구분하는 것이다.

- 기본 target 집합은 major release마다 올라간다.
- 하지만 Vite 자체는 native ESM dynamic import와 `import.meta`에 의존하므로, 더 낮은 target을 주더라도 실제 최소 브라우저 바닥은 별도로 존재한다.

문서상 그 최소 바닥은 아래다.

- Chrome 64+
- Firefox 67+
- Safari 11.1+
- Edge 79+

또 하나 중요한 점:

- Vite는 기본적으로 **syntax transform만 담당**한다.
- polyfill은 자동 포함하지 않는다.
- 구형 브라우저 대응은 `@vitejs/plugin-legacy` 같은 별도 전략이 필요하다.

v7과 v8의 차이도 여기서 분명하다.

- v7: build target lowering을 esbuild가 담당
- v8: build target lowering을 Oxc가 담당
- v7: safely transpile 불가 기능이 있으면 build 실패
- v8: safely transpile 불가 기능이 있으면 warning 출력

즉 `build.target`은 "하위 호환성 옵션"이 아니라, **번들 결과를 어떤 syntax 수준까지 내릴지와 그 책임 범위를 어디까지 Vite에 맡길지**를 정하는 옵션이다.

- 출처: `.ref/vite-v8/guide/build.md`, `.ref/vite-v8/config/build-options.md`, `.ref/vite-v8/guide/migration.md`, `.ref/vite-v7/guide/build.md`, `.ref/vite-v7/config/build-options.md`

## 3. Build 단계의 URL 정책은 `base`, `modulePreload`, `renderBuiltUrl` 세 축으로 읽어야 한다

build에서 URL 관련 혼란은 보통 "어디에 어떤 경로가 박히는가"에서 생긴다. 문서 기준으로 핵심은 아래 세 축이다.

### 3.1 `base`
- JS import asset URL
- CSS `url()`
- HTML 안의 asset reference

이 셋은 build 시 자동으로 `base`를 반영해 rewrite된다.

### 3.2 상대 base
- `base: './'` 또는 `base: ''`를 쓰면 URL이 파일 기준 상대경로가 된다
- 이때는 runtime에서 `import.meta.url`이 필요하다

즉 "배포 경로를 미리 모른다"는 이유로 relative base를 택하면, 사실상 `import.meta` 지원도 함께 전제하는 셈이다.

### 3.3 `build.modulePreload`
- HTML entry 기반 app build에서는 module preload polyfill이 자동 주입된다
- 하지만 `build.rollupOptions.input`으로 **비 HTML custom entry**를 쓰면 polyfill을 직접 import해야 한다
- library mode에는 이 polyfill이 적용되지 않는다

여기에 더해 `resolveDependencies`와 `experimental.renderBuiltUrl`를 쓰면 preload 대상 목록과 최종 built URL을 더 세밀하게 제어할 수 있다. 즉 build 단계 URL 제어는 단순 `base` 하나로 끝나지 않는다.

- 출처: `.ref/vite-v8/guide/build.md`, `.ref/vite-v8/config/build-options.md`, `.ref/vite-v7/guide/build.md`, `.ref/vite-v7/config/build-options.md`

## 4. 앱 build의 기본 모델은 "HTML entry 중심 + 필요 시 MPA 확장"이다

Vite app build의 기본값은 `<root>/index.html`을 entry로 쓰는 것이다. 이것이 중요한 이유는 Vite가 JS entry만 보는 번들러가 아니라, HTML을 build entry의 일부로 취급한다는 점 때문이다.

MPA로 확장할 때도 문서가 요구하는 것은 "HTML 파일 여러 개를 input으로 지정"하는 방식이다.

- `build.rolldownOptions.input` / `build.rollupOptions.input`에 여러 HTML entry 지정
- build 결과 HTML 이름은 input object의 key가 아니라, 실제 HTML 파일의 resolved id 구조를 따른다

즉 app build에서 중요하게 봐야 할 것은:

- entry HTML이 몇 개인가
- `root`와 input 경로를 어떻게 resolve하는가
- output 쪽에서 manifest가 필요한가

특히 `build.manifest`는 backend integration과 연결되는 핵심 옵션이다. hashed asset 이름을 서버 템플릿이 다시 찾을 수 있게 해 주기 때문이다.

- 출처: `.ref/vite-v8/guide/build.md`, `.ref/vite-v8/config/build-options.md`, `.ref/vite-v7/guide/build.md`, `.ref/vite-v7/config/build-options.md`

## 5. Library mode는 app build와 목표가 다르므로, 출력 규칙도 별도 preset으로 봐야 한다

`build.lib`를 켜는 순간 Vite는 "정적 사이트용 app bundle"이 아니라 "배포 가능한 라이브러리 패키지"를 만드는 쪽으로 기본값을 바꾼다.

문서상 핵심 차이는 아래와 같다.

- library는 HTML을 entry로 쓰지 못하므로 `build.lib.entry`가 필수다
- 번들하지 않을 dependency는 `external`로 직접 빼야 한다
- single entry면 기본 포맷은 `es` + `umd`
- multiple entries면 기본 포맷은 `es` + `cjs`
- CSS를 import하면 별도 CSS 파일 1개로 묶인다
- `build.assetsInlineLimit`은 library mode에서 무시되고 asset은 항상 inline된다
- `build.cssCodeSplit` 기본값도 library mode에서는 `false` 쪽으로 바뀐다

또 library mode에는 runtime contract 차이도 있다.

- `import.meta.env.*`는 production build 시 정적으로 치환된다
- `process.env.*`는 소비자 런타임이 바꿀 수 있도록 그대로 남는다

즉 library build는 "앱을 돌리는 것"이 아니라, **소비자에게 건네줄 API/format/package boundary를 설계하는 작업**이다.

- 출처: `.ref/vite-v8/guide/build.md`, `.ref/vite-v8/config/build-options.md`, `.ref/vite-v7/guide/build.md`, `.ref/vite-v7/config/build-options.md`

## 6. Chunking은 v7까지는 Rollup 사고, v8부터는 Rolldown 사고로 옮겨 갔다

v7까지 build의 하위 escape hatch는 `build.rollupOptions`였다. 그래서 chunk 전략도 사실상 Rollup의 `output.manualChunks` 관점에서 이해하는 편이 맞았다.

하지만 v8에서는 중심이 바뀌었다.

- 기본 escape hatch 이름: `build.rolldownOptions`
- 기존 `build.rollupOptions`: alias이지만 deprecated
- chunk 분리는 Rolldown의 `output.codeSplitting`이 공식 방향
- `output.manualChunks`의 object form은 제거
- function form도 deprecated

이 변화는 단순 rename이 아니다. build 파이프라인의 사고방식 자체가 "Rollup 개념을 Vite가 감싼다"에서 "Rolldown 개념을 Vite가 전면 채택한다"로 이동한 것이다.

맥락상 보면:

- v7 migration 문서는 `splitVendorChunkPlugin` 제거 후 `manualChunks`를 직접 쓰라고 안내했다
- v7의 `rolldown-vite` preview 문서는 이미 `manualChunks`보다 더 세밀한 chunk 제어 방향을 예고했다
- v8 migration 문서는 그것을 실제 breaking/deprecation으로 굳혔다

즉 현재 build chunking 주제는 "vendor chunk를 어떻게 나누나"보다, **기존 Rollup 튜닝을 어느 정도까지 Rolldown 세계로 다시 표현해야 하나**가 핵심이다.

- 출처: `.ref/vite-v8/guide/build.md`, `.ref/vite-v8/config/build-options.md`, `.ref/vite-v8/guide/migration.md`, `.ref/vite-v7/guide/build.md`, `.ref/vite-v7/guide/migration.md`, `.ref/vite-v7/guide/rolldown.md`

## 7. SSR/non-client build는 단일 결과물보다 "산출물 조합" 문제로 봐야 한다

`build.ssr`와 관련 옵션은 "SSR build on/off"보다 한 단계 더 복잡하다. 문서상 중요한 포인트는 다음이다.

- `build.ssr`는 string으로 직접 entry를 줄 수도 있고, `true`로 두고 input을 따로 지정할 수도 있다
- `build.ssrManifest`는 production SSR에서 style link와 preload directive 결정을 돕는 별도 산출물이다
- non-client build에서는 asset을 기본적으로 emit하지 않는다
- 필요하면 `build.emitAssets`, `build.ssrEmitAssets`로 강제할 수 있다

하지만 이 옵션이 모든 걸 끝내 주지는 않는다. 문서가 명시하듯, client build와 SSR build 양쪽에서 asset을 만들었다면 **후처리에서 병합하는 책임은 프레임워크 쪽**에 있다.

즉 SSR build는 "한 번 더 build"가 아니라, **client/SSR 산출물을 어떤 계약으로 조합할지**가 핵심이다.

- 출처: `.ref/vite-v8/config/build-options.md`, `.ref/vite-v7/config/build-options.md`

## 8. Build 운영 옵션은 출력물의 모양뿐 아니라 빌드 절차 자체를 제어한다

실무에서 자주 놓치는 지점은 build 옵션 중 일부가 "결과 파일"이 아니라 "빌드 실행 방식"을 바꾼다는 점이다.

### 8.1 산출물 모양 제어
- `build.outDir`
- `build.assetsDir`
- `build.assetsInlineLimit`
- `build.cssCodeSplit`
- `build.sourcemap`
- `build.manifest`
- `build.ssrManifest`

### 8.2 실행 절차 제어
- `build.write`: 디스크 쓰기 생략
- `build.watch`: file watcher 기반 rebuild
- `build.emptyOutDir`: outDir 정리 정책
- `build.copyPublicDir`: public 복사 정책

### 8.3 운영 피드백
- `build.reportCompressedSize`
- `build.chunkSizeWarningLimit`

즉 build 옵션은 "번들 결과를 꾸미는 옵션"만이 아니라, **CI/build harness가 어떤 방식으로 동작할지**를 직접 바꾸는 API이기도 하다.

- 출처: `.ref/vite-v8/config/build-options.md`, `.ref/vite-v7/config/build-options.md`

## 9. minify 단계의 기본 엔진 변경은 v8 build 파이프라인 변화의 핵심 신호다

v7과 v8의 build 차이를 가장 짧게 보여 주는 축 중 하나가 minify 기본값이다.

| 항목 | v7 | v8 |
|---|---|---|
| JS minify 기본값 | esbuild | Oxc |
| CSS minify 기본값 | client는 `build.minify`를 따름, 사실상 esbuild 중심 | Lightning CSS |
| `build.minify: 'esbuild'` | 기본 경로 | deprecated fallback |

이 차이는 곧 build pipeline 전체가 바뀌었음을 드러낸다.

- 번들링: Rollup -> Rolldown
- JS lowering/minify: esbuild -> Oxc
- CSS minify: esbuild 중심 -> Lightning CSS 기본

그래서 v8에서 "겉보기 설정이 비슷한데 build 결과나 경고 양상이 조금 다르다"면, 원인을 옵션 값보다 **하위 엔진 이동**에서 먼저 찾는 편이 맞다.

추가로 library mode에서 `format: 'es'`일 때 whitespace minify를 일부 하지 않는 이유도 동일하다. tree-shaking을 깨지 않기 위해 pure annotation을 보존해야 하기 때문이다.

- 출처: `.ref/vite-v8/config/build-options.md`, `.ref/vite-v8/guide/migration.md`, `.ref/vite-v7/config/build-options.md`

## 10. v7 -> v8 build migration은 "대부분은 호환되지만, chunk/output 가장자리에서 깨질 수 있다"로 요약된다

Vite 8 release post는 대부분의 프로젝트가 compatibility layer 덕분에 큰 설정 수정 없이 올라갈 수 있다고 설명한다. 실제로 다음 항목은 자동 변환 범주에 들어간다.

- 일부 `esbuild` 설정 -> `oxc`
- 일부 `rollupOptions` 설정 -> `rolldownOptions`

하지만 build 관점에서는 아래 항목이 실제 위험 지점이다.

- `build.rollupOptions.output.manualChunks` object form 제거
- function form `manualChunks`도 deprecated
- `build.rollupOptions.watch.chokidar` 제거
- `build.commonjsOptions`는 no-op
- `import.meta.url`이 UMD/IIFE에서 더 이상 polyfill되지 않음
- `output.format: 'system' | 'amd'` 미지원
- 같은 브라우저를 여러 버전으로 중복 지정한 `build.target`은 이제 에러

즉 v8 migration에서 정말 확인해야 하는 것은 "config가 읽히는가"보다, **chunking, output format, legacy edge case, custom watch 설정**이 아직 의미를 갖는가다.

- 출처: `.ref/vite-v8/blog/announcing-vite8.md`, `.ref/vite-v8/guide/migration.md`

## 11. 실무용 요약

- app build의 기본 모델은 HTML entry 기반 정적 산출물 생성이고, library/SSR build는 별도 preset으로 봐야 한다.
- `build.target`은 polyfill 스위치가 아니라 syntax lowering 범위와 브라우저 기준선을 정하는 옵션이다.
- URL 문제는 `base`만 보지 말고 `modulePreload`, relative base, `renderBuiltUrl`까지 함께 봐야 한다.
- v8의 핵심 변화는 `rollupOptions`에서 `rolldownOptions`로의 이름 이동보다, 실제 하위 엔진이 Rolldown/Oxc/Lightning CSS로 바뀐 데 있다.
- migration에서 가장 주의할 build 영역은 chunking, custom output format, watch 옵션, UMD/IIFE의 `import.meta.url` 처리다.

## Sources

- 출처: `.ref/vite-v8/guide/build.md`
- 출처: `.ref/vite-v8/config/build-options.md`
- 출처: `.ref/vite-v8/guide/migration.md`
- 출처: `.ref/vite-v8/blog/announcing-vite8.md`
- 출처: `.ref/vite-v7/guide/build.md`
- 출처: `.ref/vite-v7/config/build-options.md`
- 출처: `.ref/vite-v7/guide/migration.md`
- 출처: `.ref/vite-v7/guide/rolldown.md`
