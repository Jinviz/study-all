# SSR & Runtime Integration — 핵심 분석

리서치 기준일: 2026-04-05

## 1. 한 줄 모델

Vite의 SSR은 "서버 프레임워크를 대체하는 기능"이 아니라, **사용자 서버가 HTML 요청을 소유한 채 Vite의 변환 파이프라인과 모듈 실행기를 끼워 넣는 통합 계약**이다.

그래서 이 주제에서 먼저 봐야 할 것은 프레임워크 이름이 아니라 아래 경계다.

```text
parent server
  -> index.html 읽기
  -> Vite HTML transform 적용
  -> server entry 실행
  -> render 결과를 HTML에 주입
  -> 응답 반환
```

즉 SSR & Runtime Integration의 핵심은 렌더링 자체보다, **누가 요청을 받고 어떤 단계에서 Vite를 호출하는가**다.

- 출처: `.ref/vite-v8/guide/ssr.md`, `.ref/vite-v7/guide/ssr.md`

## 2. dev SSR의 기본 흐름은 "middleware mode + custom HTML ownership"이다

dev에서 권장되는 구조는 Vite를 독립 서버로 두는 것이 아니라, parent server 안에 middleware로 집어넣는 방식이다.

문서상 기본 흐름은 아래와 같다.

1. `createServer({ server: { middlewareMode: true }, appType: 'custom' })`
2. `app.use(vite.middlewares)`
3. HTML 요청에서 `index.html` 읽기
4. `vite.transformIndexHtml(url, template)` 호출
5. server entry를 `vite.ssrLoadModule()` 또는 Module Runner로 실행
6. `render(url)` 결과를 placeholder에 주입
7. 응답 반환

여기서 중요한 건 `middlewareMode`만으로 충분하지 않다는 점이다.

- `middlewareMode: true`는 Vite를 parent server 안으로 넣는 스위치다.
- `appType: 'custom'`은 Vite의 기본 HTML 처리 middleware를 끄는 스위치다.

둘을 함께 써야 HTML 요청의 최종 책임이 parent server에 남는다. 이게 SSR integration의 출발점이다.

- 출처: `.ref/vite-v8/guide/ssr.md`, `.ref/vite-v8/config/server-options.md`, `.ref/vite-v8/config/shared-options.md`, `.ref/vite-v7/guide/ssr.md`

## 3. `index.html`은 SSR에서도 여전히 클라이언트 진입점이며, 서버는 그 템플릿을 "가공"한다

SSR을 도입하면 흔히 HTML이 서버 전용 템플릿으로 바뀐다고 생각하기 쉽지만, Vite 문서는 그렇지 않다. `index.html`은 여전히 `entry-client`를 참조하는 클라이언트 진입점이고, 서버는 그 안의 placeholder만 치환한다.

즉 역할 분리는 아래처럼 읽는 편이 맞다.

- `index.html`: client script와 HTML shell의 기준 파일
- `entry-client.*`: hydrate / mount
- `entry-server.*`: SSR render 함수
- `server.*`: Vite와 app server를 연결하는 조립 코드

이 구조가 중요한 이유는 `transformIndexHtml`가 단순 문자열 후처리가 아니라, HMR client 주입과 plugin HTML transform 적용 지점이기 때문이다. SSR 서버는 이 단계를 건너뛰면 안 된다.

- 출처: `.ref/vite-v8/guide/ssr.md`, `.ref/vite-v8/guide/api-javascript.md`, `.ref/vite-v7/guide/ssr.md`

## 4. dev와 prod의 차이는 render 함수보다 "로더와 템플릿 출처"에 있다

Vite 문서의 SSR 예제는 dev와 prod가 완전히 다른 구조라고 설명하지 않는다. 오히려 같은 render contract를 유지하면서 **server entry를 어떻게 불러오고 어떤 HTML을 읽는지**만 바꾼다.

### dev
- root의 `index.html`을 읽음
- `vite.transformIndexHtml()` 적용
- `vite.ssrLoadModule('/src/entry-server.js')` 또는 runner import 사용

### prod
- `dist/client/index.html`을 읽음
- `import('./dist/server/entry-server.js')` 사용
- `dist/client`를 정적으로 서빙

즉 production SSR은 "다른 앱"이 아니라, **dev에서 Vite가 동적으로 하던 일을 build 산출물 기반으로 치환한 형태**다.

- 출처: `.ref/vite-v8/guide/ssr.md`, `.ref/vite-v7/guide/ssr.md`

## 5. `ssrManifest`는 server build가 아니라 client build에서 생성하는 preload 계약이다

SSR 초심자가 가장 헷갈리기 쉬운 부분 중 하나가 manifest 생성 위치다. 문서상 `ssr-manifest.json`은 server build가 아니라 **client build에서 생성**된다.

이유는 명확하다.

- server render 중 어떤 module ID가 사용됐는지 수집하고
- 그 module ID를 client chunk / asset / CSS와 매핑해야 하기 때문이다

즉 `ssrManifest`의 사고방식은 "서버 산출물 메타데이터"가 아니라, **서버 render 결과를 client asset preload/link로 복원하는 lookup table**에 가깝다.

실무에서는 이 manifest를 아래 용도로 쓴다.

- async route preload
- SSR HTML의 style link 삽입
- 103 Early Hints 같은 서버 최적화

- 출처: `.ref/vite-v8/guide/ssr.md`, `.ref/vite-v8/config/build-options.md`, `.ref/vite-v7/guide/ssr.md`

## 6. SSR dependency 전략의 기본값은 "externalize"이고, 예외를 명시하는 쪽이 맞다

SSR에서 Vite는 dependency를 기본적으로 externalize한다. 이유는 dev와 build 모두에서 속도와 단순성을 얻기 위해서다.

기본 규칙은 아래처럼 정리된다.

- 기본: dependency는 externalize
- 예외: linked dependency는 HMR 이점을 위해 기본적으로 noExternal
- 특정 패키지만 externalize 강제: `ssr.external`
- 특정 패키지만 bundle 강제: `ssr.noExternal`
- 전체 bundle 강제: `ssr.noExternal: true`

추가로 두 가지 함정이 있다.

### 6.1 우선순위
- `ssr.external`에 문자열 배열로 명시된 항목은 `ssr.noExternal`보다 우선할 수 있다

### 6.2 alias
- externalized dependency는 결국 런타임의 패키지 해석을 타므로, alias로 패키지를 다른 패키지로 바꾸는 경우 실제 `node_modules` 패키지 alias를 쓰는 편이 안전하다

즉 SSR에서 dependency 설정은 bundler 취향 문제가 아니라, **"이 코드를 Vite 파이프라인 안에서 변환할지, 런타임에게 그대로 넘길지"를 정하는 경계 설정**이다.

- 출처: `.ref/vite-v8/guide/ssr.md`, `.ref/vite-v8/config/ssr-options.md`, `.ref/vite-v7/config/ssr-options.md`

## 7. runtime target을 바꾸면 SSR은 단순 Node 앱이 아니라 배포 런타임 적응 문제가 된다

Vite의 SSR 기본 target은 Node지만, 문서는 `ssr.target: 'webworker'`도 공식적으로 다룬다. 이 지점부터 SSR은 "서버 렌더링" 자체보다 **어떤 런타임 제약 아래 코드를 실행할지**가 더 중요해진다.

문서상 핵심 변화는 아래다.

- `ssr.target`이 `node`면 서버 조건을 기본으로 해석
- `ssr.target`이 `webworker`면 browser 계열 resolve 조건이 기본으로 사용됨
- `ssr.noExternal: true`는 worker 런타임에서 self-contained bundle을 만드는 방향으로 자주 함께 사용됨
- 이때 Node built-in import가 있으면 에러로 드러남

또 `ssr.resolve.conditions`, `ssr.resolve.externalConditions`를 따로 두는 이유도 여기 있다. non-externalized dependency와 externalized import가 **서로 다른 해석 경로**를 가질 수 있기 때문이다.

실무적으로는 이렇게 읽는 편이 맞다.

- Node SSR: externalization 중심
- Worker SSR: 번들 self-containment 중심

- 출처: `.ref/vite-v8/guide/ssr.md`, `.ref/vite-v8/config/ssr-options.md`, `.ref/vite-v7/guide/ssr.md`

## 8. `ssrLoadModule`은 여전히 유효하지만, 방향성은 Module Runner 쪽이다

v7과 v8의 SSR guide는 여전히 `vite.ssrLoadModule()` 예제를 보여 준다. 하지만 변경 문서는 분명하게 방향을 제시한다.

- `server.ssrLoadModule(url)`은 `ssr` environment에서만 동작
- Vite dev server와 **같은 프로세스**에서만 실행 가능
- custom environment / 별도 thread / 별도 process에는 한계가 있음

이 제약 때문에 Vite는 `ModuleRunner` 기반 접근을 제시한다.

- runner는 server에서 분리된 실행기 개념이다
- `moduleRunner.import(url)`로 모듈을 가져온다
- target runtime이 Node가 아니어도 transport 계층을 붙일 수 있다

즉 `ssrLoadModule`은 "현재 low-level SSR 서버를 빨리 만드는 API"이고, `ModuleRunner`는 **runtime 분리와 framework authoring까지 감당하는 장기 방향**이다.

- 출처: `.ref/vite-v8/changes/ssr-using-modulerunner.md`, `.ref/vite-v8/guide/api-environment-frameworks.md`, `.ref/vite-v8/guide/api-environment-runtimes.md`, `.ref/vite-v7/changes/ssr-using-modulerunner.md`

## 9. Module Runner를 쓰면 stacktrace 처리와 HMR 경계가 달라진다

`ssrLoadModule` 예제에서는 에러 처리 시 `vite.ssrFixStacktrace(e)`를 직접 호출한다. 반면 Module Runner 변경 문서는 runner API를 쓰면 stacktrace가 기본적으로 갱신되므로, 보통 이 호출이 필요 없다고 설명한다. 단 `sourcemapInterceptor: false`면 예외다.

또 framework guide는 dev에서 runnable environment를 쓸 때 server entry에 아래 코드를 권장한다.

```js
if (import.meta.hot) {
  import.meta.hot.accept()
}
```

이유는 runner 기반 SSR dev에서 server file 변화가 전체 server module graph 무효화로 번지는 것을 줄이기 위해서다.

즉 Module Runner 전환은 import API 하나 바꾸는 문제가 아니라, **오류 추적과 HMR 경계까지 포함한 실행 모델 변경**이다.

- 출처: `.ref/vite-v8/guide/api-environment-frameworks.md`, `.ref/vite-v8/changes/ssr-using-modulerunner.md`, `.ref/vite-v8/guide/ssr.md`

## 10. SSR 통합에서 plugin과 CLI는 "보조 경계"로 이해하는 편이 맞다

SSR은 서버 파일에서만 이뤄지는 것 같지만, 실제로는 plugin과 CLI가 같이 얽힌다.

### 10.1 plugin 측 경계
- `resolveId`
- `load`
- `transform`

이 세 hook은 `options?.ssr`를 받아 client/SSR 변환을 분기할 수 있다. 즉 plugin author는 SSR을 런타임 밖의 별도 단계가 아니라, **같은 모듈 파이프라인 안의 다른 실행 컨텍스트**로 다뤄야 한다.

### 10.2 CLI 측 경계
- `vite dev`
- `vite preview`

이 명령도 SSR 앱에서 쓸 수 있고, `configureServer` / `configurePreviewServer` post hook으로 SSR middleware를 붙일 수 있다. 즉 반드시 완전한 custom Node launcher를 만들지 않아도 된다.

결국 SSR integration은 server.js 하나의 문제가 아니라, **server middleware + HTML transform + plugin SSR branch + build output contract**가 같이 맞물리는 구조다.

- 출처: `.ref/vite-v8/guide/ssr.md`, `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/ssr.md`

## 11. v7과 v8의 외부 SSR 계약은 대체로 안정적이고, 변화 압력은 내부 실행 계층에 집중돼 있다

v7과 v8의 SSR guide를 비교하면 public integration story는 거의 같다.

- middleware mode
- custom appType
- `transformIndexHtml`
- dev에서는 dynamic server entry load
- prod에서는 client/server dual build
- `ssrManifest`
- `ssr.external` / `ssr.noExternal`

즉 사용자가 체감하는 low-level SSR 통합 계약은 비교적 안정적이다. 대신 변화는 내부 실행 계층과 주변 기능에서 나타난다.

- `ssrLoadModule`의 미래 deprecated 방향 문서화
- Environment API / Module Runner 쪽으로 확장 경로 제시
- v8 release에서 `.wasm?init`의 SSR 지원 추가
- Vite 8 전체적으로 Rolldown/Oxc 기반 통합이 진행되며 runtime integration 기반이 더 일관되게 정리됨

그래서 v7 -> v8에서 SSR migration을 읽을 때도 "SSR guide가 바뀌었나?"보다 **현재 서버가 `ssrLoadModule`에 얼마나 강하게 묶여 있는가, target runtime이 Node 전제인가**를 먼저 보는 편이 맞다.

- 출처: `.ref/vite-v8/guide/ssr.md`, `.ref/vite-v8/blog/announcing-vite8.md`, `.ref/vite-v7/guide/ssr.md`, `.ref/vite-v7/blog/announcing-vite7.md`

## 12. 실무용 요약

- Vite SSR은 서버 렌더러보다 "사용자 서버와 Vite 파이프라인의 접착층"으로 이해해야 한다.
- dev 핵심 계약은 `middlewareMode + appType: 'custom' + transformIndexHtml + server entry 실행`이다.
- prod 핵심 계약은 client build와 server build를 분리하고, `ssrManifest`를 client asset lookup table로 쓰는 것이다.
- dependency는 기본 externalize, worker/runtime 특수 케이스는 `ssr.noExternal`과 `ssr.target`으로 조정한다.
- 장기 방향은 `ssrLoadModule`보다 Module Runner / Environment API 쪽이다.

## Sources

- 출처: `.ref/vite-v8/guide/ssr.md`
- 출처: `.ref/vite-v8/config/ssr-options.md`
- 출처: `.ref/vite-v8/config/server-options.md`
- 출처: `.ref/vite-v8/config/shared-options.md`
- 출처: `.ref/vite-v8/config/build-options.md`
- 출처: `.ref/vite-v8/guide/api-javascript.md`
- 출처: `.ref/vite-v8/guide/api-environment-frameworks.md`
- 출처: `.ref/vite-v8/guide/api-environment-runtimes.md`
- 출처: `.ref/vite-v8/changes/ssr-using-modulerunner.md`
- 출처: `.ref/vite-v8/blog/announcing-vite8.md`
- 출처: `.ref/vite-v7/guide/ssr.md`
- 출처: `.ref/vite-v7/config/ssr-options.md`
- 출처: `.ref/vite-v7/guide/api-environment-frameworks.md`
- 출처: `.ref/vite-v7/changes/ssr-using-modulerunner.md`
- 출처: `.ref/vite-v7/blog/announcing-vite7.md`
