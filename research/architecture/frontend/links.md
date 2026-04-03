# 프론트엔드 아키텍처 심화 리서치 링크

리서치 일자: 2026-04-03

목적: 빅테크 엔지니어링 블로그와 공개 GitHub/공식 문서를 기준으로, 규모가 큰 프론트엔드에서 실제로 어떤 레이어를 두고 어떤 책임을 분리하는지 정리한다.

소스 정책:
- 빅테크 엔지니어링 블로그, 빅테크 공개 GitHub/공식 문서 우선
- 프레임워크 소개보다 구조적 의사결정에 도움이 되는 자료 우선
- 이 문서는 "정답"보다 "어떤 경계를 어디에 두는가"를 빠르게 비교하기 위한 레퍼런스다

## 빠른 결론

대규모 프론트엔드에서 공통적으로 보이는 패턴은 아래와 같다.

1. 도메인/스키마는 소유권과 식별자를 명확히 둔다
2. 매핑/변환은 resolver나 UI 컴포넌트 안에 흩뿌리지 않고 별도 계층으로 뺀다
3. 데이터 접근은 feature가 아니라 query/loader/API 계층으로 모은다
4. feature는 라우트와 유스케이스의 단위로 잡는다
5. 렌더는 페이지 단위뿐 아니라 component/subtree 단위로 전략을 다르게 가져간다
6. 공유 UI는 컴포넌트보다 tokens/primitives부터 깐다
7. 플랫폼 계층은 plugin/API/override 구조로 만든다
8. 모노레포는 단순 저장소 통합이 아니라 소유권, lint, build, API review가 같이 가야 한다
9. 원격 렌더링이나 MFE는 독립 배포나 sandbox 요구가 있을 때만 쓴다
10. 관측성은 operation 단위가 아니라 field/feature/route 단위까지 내려가야 한다

## 추천 레이어 맵

아래 구조가 이번 리서치에서 가장 재사용성이 높았다.
이 섹션은 아래 링크들의 공통점을 바탕으로 재구성한 synthesis다.

```text
domain/schema ownership
  -> mapping / anti-corruption
    -> data-access / query / loader
      -> feature / route / workflow
        -> render / composition

shared-ui / tokens / primitives
platform / plugin / utility APIs / build system
observability / perf / experimentation
```

핵심은 `도메인 -> 매핑 -> 데이터 접근 -> feature -> render` 순으로 의존을 흐르게 하고, `shared-ui`, `platform`, `observability`는 횡단 계층으로 취급하는 것이다.

## 1. 도메인 / 스키마 소유 레이어

역할:
- 제품이 다루는 개체와 식별자, 공개 가능한 필드, 소유 팀 경계를 정의
- 여러 팀이 같은 데이터를 소비해도 "어떤 형태가 공식 계약인가"를 한 군데에서 고정

### Airbnb - Viaduct
링크: https://viaduct.airbnb.tech/

요약: Airbnb는 Viaduct를 "모든 데이터 소스에 대한 unified interface"로 설명한다. 특히 데이터를 hydrate하는 코드는 데이터를 소유한 팀이 유지해야 한다고 명시한다.

시사점:
- 도메인 모델의 공개 형태는 소비 팀이 아니라 소유 팀이 책임지는 편이 낫다
- frontend가 backend DTO를 직접 조합해 화면 모델을 만들기 시작하면 소유권이 흐려진다

### Airbnb - Viaduct Schemas
링크: https://viaduct.airbnb.tech/docs/getting_started/starwars/architecture/schemas/

요약: SDL 파일을 엔티티별로 모듈화하고, scope와 id 규칙을 schema 수준에서 분리한다. 문서에서도 `character.graphqls`, `film.graphqls`, `species.graphqls`처럼 엔티티별 분리를 권장한다.

시사점:
- 프론트엔드에서도 feature보다 먼저 domain/public contract를 쪼개는 편이 안정적이다
- screen 중심 파일 구조만 두면 나중에 동일 도메인을 여러 화면이 공유할 때 계약이 분산된다

### Meta - Relay Runtime Architecture
링크: https://relay.dev/docs/v17.0.0/principles-and-architecture/runtime-architecture/

요약: Relay는 대규모 앱을 위해 normalized in-memory object graph/cache를 기본으로 삼는다. `Record`, `RecordSource`, `Store`, `Environment`처럼 식별 가능한 엔티티 중심으로 구조가 짜여 있다.

시사점:
- UI 상태보다 먼저 "안정적인 ID를 가진 엔티티 그래프"를 정의해야 캐시, 구독, 부분 업데이트가 성립한다
- domain 레이어에 stable identity가 없으면 이후 계층 전체가 비효율적이 된다

## 2. 매핑 / Anti-Corruption 레이어

역할:
- raw backend data, domain model, view model 사이의 변환을 한곳에 모음
- formatting, normalization, ID 변환, 최소 필드 shaping을 담당

### Airbnb - Viaduct backingData Directive
링크: https://viaduct.airbnb.tech/docs/getting_started/starwars/directives/backing_data/

요약: Viaduct는 `@backingData`로 mapping/shaping/preparation 로직을 resolver에서 분리한다. 문서가 직접 "resolver는 orchestration을 맡고, backing class가 mapping logic을 중앙화한다"고 설명한다.

시사점:
- 프론트엔드에서도 fetch 함수나 React component 안에 shape 변환을 섞지 말고 mapping 계층을 따로 두는 편이 맞다
- 이 레이어는 DTO -> domain model, domain model -> view props 변환의 경계가 된다

### Shopify - Remote DOM
링크: https://github.com/Shopify/remote-dom

요약: Shopify의 Remote DOM은 remote 환경이 만든 트리를 host 환경에서 실제 UI로 매핑한다. receiver가 remote element를 받아 host 쪽 실제 DOM/custom element로 연결하고, allowlist와 custom element mapping으로 제어 범위를 제한한다.

시사점:
- remote/sandbox/extension 구조에서는 매핑 계층이 선택이 아니라 필수다
- 렌더 계층과 도메인 계층을 직접 연결하지 않고, "허용된 표현으로 변환"하는 layer를 둬야 안전하다

### Meta - Relay Runtime Normalization
링크: https://relay.dev/docs/v17.0.0/principles-and-architecture/runtime-architecture/

요약: Relay는 network response를 바로 component state로 넣지 않고 normalized `RecordSource`로 변환한 뒤 publish/notify 흐름으로 읽는다.

시사점:
- 데이터 fetching 결과는 곧바로 render props가 아니라, 중간 표현으로 한 번 정리하는 편이 재사용성과 캐시 효율이 높다

## 3. 데이터 접근 / Query / Loader 레이어

역할:
- API 호출, 캐시, prefetch, invalidation, network orchestration을 담당
- feature가 직접 transport 세부사항을 모르게 막음

### Shopify - Remixing Shopify's Admin
링크: https://shopify.engineering/remixing-admin

요약: Shopify는 101개 팀, 하루 약 350개 PR이 들어오는 Admin에서 route manifest와 Remix loader/action으로 구조를 재편했다. loader를 route마다 두어 code loading과 data fetching을 병렬화하고, prefetch와 cache warming도 route loader 기반으로 통일했다.

시사점:
- 대규모 앱에서는 data requirement를 component 내부 effect가 아니라 route/feature boundary에서 선언하는 편이 훨씬 강하다
- data-access 레이어는 "무엇을 불러오는가"와 "언제 미리 데워둘 것인가"를 같이 책임져야 한다

### Meta - Relay Runtime Store/Subscribe
링크: https://relay.dev/docs/v17.0.0/principles-and-architecture/runtime-architecture/

요약: Relay store는 `lookup`, `subscribe`, `publish`, `notify`, `retain`을 core operation으로 삼는다. 조회와 구독, publish와 notify가 분리되어 있어 downstream render를 최적화한다.

시사점:
- 큰 프론트엔드일수록 fetch만이 아니라 `read/observe/update/retain` 모델을 계층화해야 한다
- data layer는 단순 API client가 아니라 read model의 source of truth가 된다

### Spotify - Backstage Utility APIs
링크: https://backstage.io/docs/frontend-system/architecture/utility-apis/

요약: Backstage는 backend client 같은 기능을 utility API interface로 노출하고, plugin이 구현체를 요청해서 쓰게 만든다. 구현은 core나 plugin이 제공할 수 있고 app에서 override도 가능하다.

시사점:
- feature는 concrete client를 import하기보다 interface를 통해 data-access를 받는 편이 확장과 테스트가 쉽다
- 대형 제품에서는 API client도 shared util이 아니라 replaceable contract가 되는 편이 낫다

## 4. Feature / Route 레이어

역할:
- 사용자 유스케이스, route, workflow, page-level metadata를 소유
- 실제 제품 기능의 소유권 단위

### Shopify - Route Manifests
링크: https://shopify.engineering/remixing-admin

요약: Shopify는 route metadata를 component 옆에 두는 typed route manifest로 바꿨다. build 시점에 globbing해서 전체 sitemap과 route metadata를 만들고, search/AI/navigation이 같은 source of truth를 쓰게 했다.

시사점:
- feature 레이어는 단순 화면 컴포넌트 묶음이 아니라 route metadata와 loading semantics까지 포함해야 한다
- 화면 정보가 여러 시스템에 흩어지면 feature ownership이 무너진다

### Spotify - Backstage Frontend Plugins
링크: https://backstage.io/docs/frontend-system/architecture/plugins/

요약: Backstage는 "plugin instance is considered a frontend feature"라고 명시한다. 또한 override가 복잡해지면 app package 안에 두지 말고 별도 package로 분리해 distinct ownership을 갖게 하라고 권한다.

시사점:
- feature는 folder 이름이 아니라 설치/제거/override 가능한 단위가 될수록 좋다
- ownership이 중요하면 feature override도 자체 package로 올려야 한다

### Shopify - Remix Actions for AI-Friendly UI
링크: https://shopify.engineering/remixing-admin

요약: Shopify는 loader/action + schema 기반으로 Sidekick이 route, form, validation을 이해하도록 했다. 복잡한 UI interaction을 단순 I/O 함수처럼 다루는 방향이다.

시사점:
- feature 레이어는 "화면"만이 아니라 action contract를 같이 가져야 자동화, AI, 테스트가 쉬워진다
- form validation과 action contract가 여기서 끊겨야 downstream tooling이 강해진다

## 5. 렌더 / Composition 레이어

역할:
- 어떤 부분을 서버에서 렌더하고, 어떤 부분을 클라이언트에서 hydrate하고, 어떤 부분을 지연/원격 렌더링할지 결정
- UI 조합과 progressive delivery를 담당

### Shopify - High Performance Hydrogen-powered Storefronts
링크: https://shopify.engineering/high-performance-hydrogen-powered-storefronts

요약: Shopify는 streaming SSR, React Server Components, built-in server/client data primitives, page/subrequest cache policy를 조합한다. 특히 SSR, client fetching, edge delivery 판단은 page와 component level 모두에서 내려야 한다고 말한다.

시사점:
- render layer는 페이지 단위 하나로 끝나지 않는다
- component/subtree 단위로 server/client/edge를 섞을 수 있어야 한다

### Uber - Fusion.js Universal Framework
링크: https://fusionjs.com/docs/core-concepts/universal-framework/

요약: Uber는 universal app에서 store serialization/hydration 로직이 코드베이스 전반에 흩어지기 쉽다고 지적하고, 이를 plugin 하나로 캡슐화하는 구조를 제안한다.

시사점:
- hydration/bootstrap 코드는 app 곳곳에 퍼뜨리기보다 platform plugin으로 감싸는 편이 낫다
- render layer와 application code 사이에 명확한 bootstrap abstraction이 필요하다

### Shopify - Remote DOM Host/Remote Structure
링크: https://github.com/Shopify/remote-dom

요약: host와 remote를 분리하고, remote tree를 host가 controlled set of UI elements로 렌더한다. iframe/Web Worker 등 sandbox 환경에서도 동일 패턴을 유지할 수 있다.

시사점:
- 확장 플랫폼, marketplace, sandboxed UI에는 render layer가 "직접 렌더"가 아니라 "원격 표현을 수신하고 허용된 컴포넌트로 매핑"하는 구조가 유리하다

## 6. 공유 UI / Design Tokens / Primitives 레이어

역할:
- 컴포넌트 이전의 기본 primitive, token, theme contract를 제공
- app/feature가 직접 색상값과 spacing 값을 들고 있지 않게 막음

### GitHub - Primer Primitives
링크: https://primer.style/product/primitives/

요약: Primer는 design token을 CSS variables로 배포하고, `data-color-mode`, `data-light-theme`, `data-dark-theme` 같은 high-level attribute로 theme를 제어한다.

시사점:
- design system은 React component package만으로 끝나지 않는다
- token/primitives를 먼저 깔아야 여러 앱과 feature에서 일관된 theme contract를 유지할 수 있다

### Microsoft - Fluent UI
링크: https://github.com/microsoft/fluentui

요약: Fluent UI repo는 utilities, React components, web components를 한 monorepo에서 함께 제공한다. 즉 design system이 component 하나의 문제가 아니라 여러 소비 계층을 가진 platform asset이라는 점이 드러난다.

시사점:
- shared-ui 레이어는 framework-specific component만이 아니라 utilities/web component/token 같은 다층 package로 보는 편이 맞다

## 7. 앱 셸 / Plugin / Extension 레이어

역할:
- feature를 설치하고, 공통 API를 제공하고, 확장 포인트를 노출
- 제품 전체의 composition root

### Spotify - Backstage Plugins
링크: https://backstage.io/docs/frontend-system/architecture/plugins/

요약: plugin은 frontend feature로 직접 앱에 설치될 수 있다. override가 필요하면 별도 package로 감싸 재배포할 수 있다.

시사점:
- app shell은 feature들을 조합하는 설치 지점이어야 한다
- 개별 feature는 app shell에 종속되기보다 installable unit이 되는 편이 낫다

### Spotify - Backstage Utility APIs
링크: https://backstage.io/docs/frontend-system/architecture/utility-apis/

요약: Utility API는 interface + API ref 형태의 standalone capability다. plugin이나 core가 구현을 제공하고, app override가 우선 적용될 수 있다.

시사점:
- shell은 UI만 조합하는 곳이 아니라 capability graph를 조합하는 곳이기도 하다
- 로깅, API client, identity, config 같은 기능은 replaceable capability로 다루는 편이 크다

### Spotify - Backstage Module Federation
링크: https://backstage.io/docs/frontend-system/building-apps/module-federation/

요약: host가 remote plugin을 동적으로 적재하고, shared dependency를 monorepo dependency 기준으로 해결한다. feature loader와도 통합된다.

시사점:
- 독립 배포가 필요할 때는 shell/plugin/remote 구조를 같이 설계해야 한다
- module federation은 loader와 shared dependency 규칙 없이 붙이면 금방 불안정해진다

## 8. 모노레포 / 패키지 거버넌스 레이어

역할:
- 많은 팀이 동시에 작업해도 repo 구조, build, lint, API review, shared package 변경을 관리

### Microsoft - Rush Stack
링크: https://rushstack.io/

요약: Rush Stack은 large scale monorepos for the web를 위한 reusable tech를 표방한다. build order, deterministic install, policy, standard repo layout, familiar CLI를 중요하게 본다.

시사점:
- 대형 프론트엔드에서 monorepo는 폴더 구조보다 policy와 toolchain 표준화가 더 중요하다
- package layout, lint rollout, API review, log collation 같은 운영 레이어를 미리 준비해야 한다

### Shopify - Admin Route Manifest + Typed/Linted Metadata
링크: https://shopify.engineering/remixing-admin

요약: Shopify는 route manifest를 typed/linted file로 두고 build 과정에서 globbing해 route source of truth로 쓴다. 수백 팀이 동시에 변경해도 정적 분석 가능한 구조가 유지된다.

시사점:
- monorepo 거버넌스는 `폴더를 어디에 두는가`보다 `정적 분석 가능한 계약을 어디에 두는가`가 더 중요하다

### Spotify - Backstage Override Packages
링크: https://backstage.io/docs/frontend-system/architecture/plugins/

요약: plugin override가 커지면 app package 안에 두지 말고 별도 package로 분리하라고 권한다.

시사점:
- shared customization도 패키지로 끌어올려야 ownership과 release unit이 분명해진다

## 9. 원격 렌더링 / Server-Driven UI / Extensibility 레이어

역할:
- untrusted or separately-deployed code를 안전하게 UI에 참여시키기 위한 구조
- extension marketplace, partner surface, embedded apps에 중요

### Shopify - Remote DOM
링크: https://github.com/Shopify/remote-dom

요약: remote environment가 sandbox에서 UI tree를 만들고, host가 이를 controlled custom element set으로 렌더한다. framework-neutral 하며 iframe/Web Worker에도 적용 가능하다.

시사점:
- extension surface는 React component import를 허용하기보다, 제한된 remote schema나 custom element protocol로 여는 편이 안전하다
- 이 구조는 `도메인 -> 원격 표현 -> host mapping -> 실제 render`의 4단 분리를 강제한다

### Spotify - Backstage Module Federation
링크: https://backstage.io/docs/frontend-system/building-apps/module-federation/

요약: Backstage는 remote plugin을 동적으로 적재하되 shared dependency를 강하게 관리한다. host/remotes/shared dependency를 구조적으로 분리한다.

시사점:
- 원격 확장 모델은 sandbox 모델과는 다르지만, 둘 다 "표준화된 진입점 + shared dependency contract + feature loader"가 필요하다

## 10. 관측성 / 성능 / 운영 레이어

역할:
- route, operation, field, feature, dependency 단위로 병목과 장애를 추적
- 아키텍처 결정이 실제로 성능과 운영성에 어떤 영향을 주는지 확인

### Airbnb - Viaduct Observability
링크: https://viaduct.airbnb.tech/docs/service_engineers/observability/

요약: Viaduct는 resolver 코드 변경 없이 execution, operation, field 레벨 metrics를 자동 수집한다. latency, error, attribution을 field path와 tenant module까지 연결한다.

시사점:
- 대규모 프론트엔드도 page-level metric만으로는 부족하다
- route, loader, API field, feature ownership까지 이어지는 attribution 구조가 있어야 병목을 실제 팀 경계에 연결할 수 있다

### Shopify - Remix Loaders + Prefetch
링크: https://shopify.engineering/remixing-admin

요약: Shopify는 loader가 작고 독립적이기 때문에 idle time에 prefetch를 걸고 Apollo cache를 미리 데운다. 이 구조 덕분에 perceived load time을 30% 개선했다고 설명한다.

시사점:
- 성능 최적화는 번들만 줄이는 일이 아니라, data contract를 prefetch 가능한 단위로 만드는 일이다

### Shopify - Hydrogen Rendering/Caching Layers
링크: https://shopify.engineering/high-performance-hydrogen-powered-storefronts

요약: streaming SSR, RSC, server/client fetching, edge caching을 "각 레이어의 최적화"로 본다.

시사점:
- 성능은 render layer만의 문제가 아니라 data-access, cache policy, runtime placement가 같이 움직이는 구조 문제다

## 실무용 구조 제안

이 구조는 위 자료들을 바탕으로 재구성한 제안안이다. 특정 회사의 저장소 구조를 그대로 옮긴 것은 아니다.

이번 리서치를 바탕으로, 일반적인 대규모 프론트엔드에 권할 수 있는 구조는 아래에 가깝다.

```text
apps/
  web/
    app-shell/
    routes/

packages/
  domain/
    catalog/
    checkout/
    account/

  mapping/
    catalog-mappers/
    checkout-mappers/

  data-access/
    catalog-api/
    checkout-api/
    shared-clients/

  features/
    feature-product-list/
    feature-product-detail/
    feature-checkout/

  render/
    server-entry/
    client-entry/
    hydration/
    remote-rendering/

  ui/
    primitives/
    tokens/
    components/

  platform/
    plugins/
    utility-apis/
    analytics/
    auth/
    config/

  observability/
    route-metrics/
    loader-metrics/
    feature-metrics/
```

권장 의존 방향:

```text
domain <- mapping <- data-access <- features <- render/app-shell
ui/primitives <- features, render
platform <- app-shell, data-access, features
observability <- all
```

## 무엇을 먼저 도입할까

작은 팀:
- domain, mapping, data-access, feature, ui/tokens 분리부터
- plugin/app-shell은 최소화
- remote rendering/MFE는 미룸

중간 규모 팀:
- route manifest나 feature metadata를 source of truth로 승격
- utility API나 shared client contract 도입
- observability를 feature/route 단위로 내림

큰 조직:
- plugin/override/package ownership 도입
- typed manifest, static analysis, repo policy, API review 체계 도입
- remote extension 또는 module federation은 독립 배포 요구가 있을 때만 도입

## 읽기 우선순위

1. Shopify - Remixing Shopify's Admin
2. Airbnb - Viaduct home / schemas / backingData / observability
3. Meta - Relay Runtime Architecture
4. Spotify - Backstage plugins / utility APIs / module federation
5. Shopify - Hydrogen architecture
6. Shopify - Remote DOM
7. GitHub - Primer Primitives
8. Microsoft - Rush Stack / Fluent UI

## 짧은 결론

빅테크 프론트엔드 아키텍처를 보면, 결국 중요한 것은 컴포넌트 트리보다 계약과 경계다. 도메인, 매핑, 데이터 접근, feature, render를 분리하고, shared-ui, platform, observability를 횡단 계층으로 올리면 규모가 커져도 구조가 버틴다.
