# Resource Hints & Asset Loading — 핵심 분석

리서치 기준일: 2026-04-04

## 1. 이 주제는 "언제 어떤 자원을 브라우저에 미리 알릴지"를 React 렌더링 가까이에서 선언하는 API 묶음이다

- React 19는 `react-dom`에 resource preloading API를 묶어 두었고, 초기 문서 로드와 client update 양쪽에서 자원 발견 시점을 앞당길 수 있게 했다.
- 이 기능군의 목적은 단순한 `<link rel="preload">` 대체가 아니라, streaming SSR, Server Components, Suspense, head 관리와 같이 React가 이미 제어하는 흐름 안에서 자원 로딩을 같이 다루게 하는 데 있다.
- 다만 React 문서는 일관되게 "framework가 이미 이 일을 해 줄 수 있다"는 점을 먼저 경고한다. 따라서 앱 프레임워크가 번들/라우트 단위로 asset loading을 이미 최적화한다면, 수동 호출은 필요한 좁은 지점에만 써야 한다.

- 출처: `.ref/react/reference/react-dom/index.md`, `.ref/react/blog/2024/12/05/react-19.md`, `.ref/react/blog/2024/02/15/react-labs-what-we-have-been-working-on-february-2024.md`

## 2. 선택 기준은 "host만 아는가, 파일까지 아는가"와 "다운로드만 필요한가, 즉시 적용/실행까지 필요한가"다

- host만 알고 아직 어떤 파일을 요청할지 모르면:
  - `prefetchDNS`는 DNS lookup만 먼저 한다.
  - `preconnect`는 실제 연결까지 미리 연다.
- 정확한 자원 URL을 알고 있고 다운로드만 당기면 되면:
  - classic resource는 `preload`
  - ESM module은 `preloadModule`
- 정확한 자원 URL을 알고, 다운로드가 끝나는 즉시 적용/실행돼도 괜찮다면:
  - classic script/stylesheet는 `preinit`
  - ESM module은 `preinitModule`

실무 해석:
- 이 여섯 API는 서로 경쟁 관계라기보다 "추측의 정도"와 "준비 단계"가 다른 같은 계층의 선택지다.
- 우선 host 수준 힌트를 고르고 나서 자원 힌트를 추가하는 방식보다, **정확한 자원을 이미 안다면 더 구체적인 API를 바로 고르는 편이 보통 맞다**.

- 출처: `.ref/react/reference/react-dom/prefetchDNS.md`, `.ref/react/reference/react-dom/preconnect.md`, `.ref/react/reference/react-dom/preload.md`, `.ref/react/reference/react-dom/preloadModule.md`, `.ref/react/reference/react-dom/preinit.md`, `.ref/react/reference/react-dom/preinitModule.md`, `.ref/react/blog/2024/12/05/react-19.md`

## 3. `prefetchDNS`와 `preconnect`는 speculative host warming 용도이고, 같은 origin에는 대개 이점이 없다

- `prefetchDNS`는 "그 도메인에 요청할지 아직 확실하지 않지만 가능성은 있다"는 수준의 가장 싼 힌트다.
- 문서는 speculative 대상이 많을 때는 `preconnect`보다 `prefetchDNS`가 더 적합할 수 있다고 설명한다. 연결을 너무 많이 미리 열면 오히려 overhead가 될 수 있기 때문이다.
- `preconnect`는 "이 host에 뭔가는 요청할 것"이 확실하지만 아직 구체 파일 URL은 모를 때 맞는다.
- 두 API 모두 현재 문서를 서빙한 같은 server에 대해서는 이점이 없다고 문서가 명시한다. 해당 connection / DNS lookup은 이미 끝났기 때문이다.
- 정확한 자원을 안다면 `preload`나 `preinit` 같은 더 구체적인 API를 쓰라는 문서 caveat도 중요하다.

- 출처: `.ref/react/reference/react-dom/prefetchDNS.md`, `.ref/react/reference/react-dom/preconnect.md`

## 4. `preload`는 다운로드만 당기고, `preinit`는 즉시 적용/실행까지 당긴다

- `preload`는 stylesheet, font, image, external script 같은 자원을 미리 다운로드한다.
- `preinit`는 classic script 또는 stylesheet만 대상으로 하며, script는 다운로드 완료 시 실행되고 stylesheet는 document에 삽입돼 바로 효력을 가진다.
- stylesheet를 `preinit`할 때는 `precedence`가 필수다. 이 precedence 모델은 `<link rel="stylesheet">`, `<style>`, `preinit(..., {as: "style"})`가 같은 ordering 개념을 공유한다.
- 따라서 "다음 화면에서 CSS가 필요하다"는 상황에서도 의미가 둘로 나뉜다.
  - 지금은 fetch만 시작하고 실제 적용은 나중에 하고 싶다 → `preload`
  - 지금부터 다운로드가 끝나는 즉시 적용돼도 된다 → `preinit`
- 이 차이는 navigation warming에서 특히 중요하다. 아직 current page에 적용되면 안 되는 stylesheet라면 `preinit`보다 `preload`가 더 안전하다.

운영 원칙:
- font, image처럼 "적용" 개념이 없는 자원은 `preload` 쪽으로 생각하면 된다.
- stylesheet/script는 "다운로드만"과 "즉시 적용/실행"을 분리해서 선택해야 한다.

- 출처: `.ref/react/reference/react-dom/preload.md`, `.ref/react/reference/react-dom/preinit.md`, `.ref/react/reference/react-dom/components/link.md`, `.ref/react/reference/react-dom/components/style.md`, `.ref/react/reference/react-dom/components/script.md`

## 5. ESM은 classic script와 별도 계열로 보고 `preloadModule` / `preinitModule`을 써야 한다

- `preloadModule`과 `preinitModule`은 둘 다 ESM 전용이며 `options.as`는 `'script'`여야 한다.
- 의미 차이는 classic 계열과 동일하다.
  - `preloadModule`: 모듈을 미리 받아 두기만 함
  - `preinitModule`: 모듈을 받아서 즉시 evaluate함
- 문서는 classic script에는 `preload` / `preinit`, ESM에는 module 전용 API를 쓰라고 분리한다.

실무 해석:
- 코드 스플리팅된 route chunk, editor bundle, heavy client island를 예열할 때는 `preloadModule`이 기본 선택지다.
- 다운로드가 끝나자마자 side effect가 발생해도 괜찮은 모듈만 `preinitModule`로 올린다.

- 출처: `.ref/react/reference/react-dom/preloadModule.md`, `.ref/react/reference/react-dom/preinitModule.md`, `.ref/react/reference/react-dom/preload.md`, `.ref/react/reference/react-dom/preinit.md`

## 6. 중복 호출은 대부분 안전하지만, 동일성 기준은 API마다 조금 다르다

- `prefetchDNS`, `preconnect`, `preinit`, `preloadModule`, `preinitModule`은 같은 host 또는 같은 `href`에 대한 중복 호출을 한 번으로 취급한다.
- `preload`도 대체로 같은 `href`면 동일하게 취급하지만, `as: "image"`일 때는 `href`만이 아니라 `imageSrcSet`, `imageSizes`까지 같아야 equivalent call로 본다.
- 이 특성 덕분에 hover/focus 시점에 한 번 호출하고, 실제 렌더 중 다시 호출해도 큰 중복 비용 없이 겹칠 수 있다.

핵심 함정:
- responsive image preload는 identity가 더 엄격하다. `href`만 같다고 같은 요청으로 합쳐질 거라고 가정하면 안 된다.

- 출처: `.ref/react/reference/react-dom/preload.md`, `.ref/react/reference/react-dom/preconnect.md`, `.ref/react/reference/react-dom/prefetchDNS.md`, `.ref/react/reference/react-dom/preloadModule.md`, `.ref/react/reference/react-dom/preinit.md`, `.ref/react/reference/react-dom/preinitModule.md`

## 7. browser에서는 거의 어디서든 호출할 수 있지만, SSR/RSC에서는 "render 중" 호출만 의미가 있다

- 여섯 API 모두 browser에서는 render 중, Effect, event handler 등 어디서든 호출 가능하다고 문서가 밝힌다.
- 하지만 SSR이나 Server Components에서는 공통적으로 제약이 있다.
  - component를 렌더링하는 동안
  - 혹은 component 렌더에서 시작된 async context 안에서
  호출한 경우에만 효과가 있다.
- 그 밖의 호출은 server 환경에서 무시된다.

실무 해석:
- module scope, app bootstrap, request handler 바깥쪽 같은 위치에서 "서버가 알아서 head hint를 넣겠지"라고 기대하면 틀릴 수 있다.
- Server Component나 SSR 함수 내부의 실제 render path에서 호출해야 React가 그 힌트를 HTML/head 결과에 반영할 수 있다.

- 출처: `.ref/react/reference/react-dom/prefetchDNS.md`, `.ref/react/reference/react-dom/preconnect.md`, `.ref/react/reference/react-dom/preload.md`, `.ref/react/reference/react-dom/preloadModule.md`, `.ref/react/reference/react-dom/preinit.md`, `.ref/react/reference/react-dom/preinitModule.md`

## 8. Resource hint는 `<link>`, `<style>`, `<script>`의 special behavior와 연결해서 봐야 실무 판단이 선명해진다

- `<link rel="stylesheet" href="..." precedence="...">`는 React가 head로 이동시키고, stylesheet loading 동안 component를 suspend시키며, 같은 `href`를 dedupe한다.
- `<style href="..." precedence="...">`도 같은 precedence / dedupe 모델에 들어간다.
- `<script async src="...">`는 head 이동과 dedupe를 지원한다.
- `<link>`와 `<script>` 문서는 둘 다 `preinit`를 함께 쓰면 단순 렌더만 하는 것보다 더 빨리 fetch를 시작하게 만들 수 있고, 경우에 따라 HTTP Early Hints로도 이어질 수 있다고 설명한다.
- 2024-02 Labs 글은 이 자산 로딩 흐름이 Suspense와 통합되었다고 정리한다.

운영 원칙:
- "컴포넌트가 CSS 없이는 올바르게 보이면 안 된다"면 `<link rel="stylesheet" precedence="...">` 같은 built-in special behavior를 중심에 두고, `preinit`/`preload`는 discovery를 앞당기는 보조 수단으로 붙이는 편이 안전하다.
- script도 마찬가지로, 실제 사용 위치에는 `<script async ...>` 또는 framework primitive가 있고, `preinit`/`preload`는 그보다 앞선 warming 계층으로 두면 역할 분리가 명확하다.

- 출처: `.ref/react/reference/react-dom/components/link.md`, `.ref/react/reference/react-dom/components/style.md`, `.ref/react/reference/react-dom/components/script.md`, `.ref/react/blog/2024/02/15/react-labs-what-we-have-been-working-on-february-2024.md`

## 9. SSR에서 head 우선순위는 호출 순서보다 자원 성격이 더 중요해 보인다

- React 19 릴리스 글의 예시는 `preinit`, `preload`, `prefetchDNS`, `preconnect`를 한 컴포넌트 안에서 섞어 호출해도 결과 head는 "early loading에 얼마나 유용한지" 기준으로 정렬된다고 설명한다.
- 예시 head에는 `prefetch-dns`와 `preconnect`가 먼저, font/style preload가 그 다음, script가 뒤에 배치된다.

이 문단은 source에 근거한 해석이다:
- 현재 stable API reference는 "호출 순서 보존"을 계약으로 설명하지 않는다.
- 대신 release post는 utility-based prioritization을 직접 보여 준다.
- 따라서 개발자가 호출 순서로 loading priority를 세밀하게 인코딩하려 하기보다, **정확한 API를 고르는 것 자체에 우선순위를 두는 편이 안전하다**.

- 출처: `.ref/react/blog/2024/12/05/react-19.md`

## 10. 실무 체크리스트

- framework가 이미 route/module/css loading을 관리하는지 먼저 확인한다.
- 같은 origin에 대해서는 `prefetchDNS`/`preconnect`를 남발하지 않는다.
- host만 알면 `prefetchDNS`/`preconnect`, 파일까지 알면 `preload*`/`preinit*`로 바로 간다.
- "다운로드만" 필요한지, "즉시 적용/실행"돼도 되는지 분리해서 판단한다.
- classic script와 ESM module을 같은 API로 다루지 않는다.
- SSR/RSC에서는 render path 또는 render에서 시작된 async context 안에서만 호출한다.
- CSS가 실제 표시 correctness에 관여하면 `<link rel="stylesheet" precedence="...">` 또는 `<style href precedence>` 같은 built-in special behavior를 함께 고려한다.
- responsive image preload는 `imageSrcSet` / `imageSizes`까지 포함해 동일성을 관리한다.
- anticipated navigation 최적화라면 hover/focus/click 시점 warming + 실제 렌더 시 재호출 패턴을 허용해도 dedupe 모델 덕분에 대체로 안전하다.

## sources

- `.ref/react/reference/react-dom/index.md`
- `.ref/react/reference/react-dom/prefetchDNS.md`
- `.ref/react/reference/react-dom/preconnect.md`
- `.ref/react/reference/react-dom/preload.md`
- `.ref/react/reference/react-dom/preloadModule.md`
- `.ref/react/reference/react-dom/preinit.md`
- `.ref/react/reference/react-dom/preinitModule.md`
- `.ref/react/reference/react-dom/components/link.md`
- `.ref/react/reference/react-dom/components/style.md`
- `.ref/react/reference/react-dom/components/script.md`
- `.ref/react/blog/2024/12/05/react-19.md`
- `.ref/react/blog/2024/02/15/react-labs-what-we-have-been-working-on-february-2024.md`
