# 프론트엔드 아키텍처 핵심 포인트

리서치 기준일: 2026-04-03

이 문서는 [links.md](/Users/kimyounghoon/Downloads/@work/study-all/research/architecture/frontend/links.md)에서 정리한 심화 리서치를 바탕으로, 실제 설계 리뷰에 바로 쓸 수 있는 핵심 원칙과 체크리스트만 다시 압축한 문서다.

## 핵심 레이어 맵

대규모 프론트엔드에서 재사용성이 높았던 구조는 아래와 같다.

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

핵심은 `도메인 -> 매핑 -> 데이터 접근 -> feature -> render` 순으로 주 흐름을 만들고, `shared-ui`, `platform`, `observability`는 여러 레이어를 가로지르는 횡단 계층으로 두는 것이다.

## 1. 도메인 / 스키마 소유

- 도메인 레이어는 개체, 식별자, 공개 필드, ownership을 정의하는 곳이다.
  - 대표 링크: https://viaduct.airbnb.tech/

- 데이터를 hydrate하는 로직은 데이터를 소유한 팀이 유지하는 편이 맞다.
  - 대표 링크: https://viaduct.airbnb.tech/

- 엔티티 계약은 화면 기준이 아니라 domain/public contract 기준으로 나누는 편이 안정적이다.
  - 대표 링크: https://viaduct.airbnb.tech/docs/getting_started/starwars/architecture/schemas/

- 안정적인 ID가 없는 도메인 모델은 cache, partial update, subscribe 구조 전체를 약하게 만든다.
  - 대표 링크: https://relay.dev/docs/v17.0.0/principles-and-architecture/runtime-architecture/

정리:
- screen model보다 domain model이 먼저다
- feature 폴더보다 public contract 경계가 먼저다
- identity 없는 데이터는 나중에 반드시 비용을 만든다

## 2. 매핑 / Anti-Corruption

- raw response, domain model, view model 사이의 shape 변환은 별도 레이어로 분리하는 편이 낫다.
  - 대표 링크: https://viaduct.airbnb.tech/docs/getting_started/starwars/directives/backing_data/

- resolver, loader, component 안에 mapping을 섞어 두면 변경 지점이 흩어진다.
  - 대표 링크: https://viaduct.airbnb.tech/docs/getting_started/starwars/directives/backing_data/

- remote/sandbox/extension 구조에서는 허용된 표현으로의 변환 계층이 필수다.
  - 대표 링크: https://github.com/Shopify/remote-dom

- network response를 바로 component state로 쓰기보다 normalized intermediate representation으로 옮기는 편이 장기적으로 유리하다.
  - 대표 링크: https://relay.dev/docs/v17.0.0/principles-and-architecture/runtime-architecture/

정리:
- DTO -> domain -> view props 변환을 분리한다
- format/normalize/coerce 로직은 UI에서 걷어낸다
- remote 표현은 host가 직접 검증하고 매핑한다

## 3. 데이터 접근 / Query / Loader

- feature는 transport 세부사항보다 data requirement를 선언하는 쪽에 가까워야 한다.
  - 대표 링크: https://shopify.engineering/remixing-admin

- route/feature boundary에 loader나 query contract를 두면 code loading, data fetching, prefetch를 함께 최적화할 수 있다.
  - 대표 링크: https://shopify.engineering/remixing-admin

- data-access 계층은 fetch만이 아니라 `read`, `observe`, `update`, `retain`, `invalidate`의 source of truth가 되는 편이 강하다.
  - 대표 링크: https://relay.dev/docs/v17.0.0/principles-and-architecture/runtime-architecture/

- concrete client를 직접 import하기보다 interface나 utility API를 통해 주입받는 편이 override와 테스트에 유리하다.
  - 대표 링크: https://backstage.io/docs/frontend-system/architecture/utility-apis/

- BFF는 유용하지만 전체 backend replacement가 아니다. 특히 server rendering 중 내부 Route Handler를 다시 호출하는 구조는 피하는 편이 맞다.
  - 대표 링크: https://nextjs.org/docs/app/guides/backend-for-frontend

정리:
- component effect에서 데이터 요구를 끌어올린다
- data-access는 fetch helper가 아니라 contract layer다
- server state와 client state를 구분한다

## 4. Feature / Route / Workflow

- feature는 폴더 이름이 아니라 제품 기능의 소유권 단위여야 한다.
  - 대표 링크: https://backstage.io/docs/frontend-system/architecture/plugins/

- route metadata는 component 외부 시스템과 공유되는 공식 계약이므로 typed manifest 같은 정적 구조를 두는 편이 좋다.
  - 대표 링크: https://shopify.engineering/remixing-admin

- feature는 page component만이 아니라 loader, action, validation, eligibility, navigation metadata를 함께 가져야 한다.
  - 대표 링크: https://shopify.engineering/remixing-admin

- installable/overrideable feature 단위는 대규모 제품에서 ownership을 분명하게 만든다.
  - 대표 링크: https://backstage.io/docs/frontend-system/architecture/plugins/

정리:
- feature는 route와 workflow를 함께 소유한다
- manifest가 여러 시스템의 single source of truth가 된다
- UI interaction은 action contract까지 포함해 본다

## 5. 렌더 / Composition

- 렌더 전략은 페이지 단위 하나로 끝나지 않는다. component/subtree 수준까지 내려가야 한다.
  - 대표 링크: https://shopify.engineering/high-performance-hydrogen-powered-storefronts

- SSR, client fetching, edge delivery는 배타적인 선택지보다 조합 가능한 수단으로 보는 편이 맞다.
  - 대표 링크: https://shopify.engineering/high-performance-hydrogen-powered-storefronts

- hydration/bootstrap 로직은 앱 전체에 퍼뜨리지 말고 platform abstraction이나 plugin으로 감싸는 편이 낫다.
  - 대표 링크: https://fusionjs.com/docs/core-concepts/universal-framework/

- remote rendering은 직접 import가 아니라 수신, 검증, 매핑, 렌더의 단계를 가진다.
  - 대표 링크: https://github.com/Shopify/remote-dom

- SSR을 쓰더라도 hydration 비용과 상호작용 지연을 같이 보지 않으면 성능 판단이 틀어질 수 있다.
  - 대표 링크: https://web.dev/articles/rendering-on-the-web

정리:
- render layer는 delivery strategy를 담당한다
- server/client/edge를 component 단위까지 섞는다
- bootstrap과 hydration은 application code에서 분리한다

## 6. Shared UI / Tokens / Primitives

- design system은 component package 하나로 끝나지 않는다.
  - 대표 링크: https://primer.style/product/primitives/

- tokens/primitives가 먼저 있어야 여러 앱과 feature가 같은 theme contract를 쓸 수 있다.
  - 대표 링크: https://primer.style/product/primitives/

- CSS variables나 theme attribute 같은 high-level contract가 있으면 다크모드, 접근성 변형, 브랜드 테마를 일관되게 운영하기 쉽다.
  - 대표 링크: https://primer.style/product/primitives/

- shared-ui 레이어는 utilities, primitives, React components, web components처럼 다층 package를 가질 수 있다.
  - 대표 링크: https://github.com/microsoft/fluentui

- story는 데모가 아니라 UI 상태의 캡처이며, docs와 regression test의 공통 기준점이 될 수 있다.
  - 대표 링크: https://storybook.js.org/docs/

정리:
- 컴포넌트보다 token이 먼저다
- UI 공유는 package 하나가 아니라 층위가 있다
- 상태 예시와 문서도 아키텍처의 일부다

## 7. Platform / Plugin / App Shell

- app shell은 feature를 설치하고 조합하는 composition root여야 한다.
  - 대표 링크: https://backstage.io/docs/frontend-system/architecture/plugins/

- utility API는 logging, identity, config, backend client 같은 capability를 replaceable contract로 바꾸는 수단이다.
  - 대표 링크: https://backstage.io/docs/frontend-system/architecture/utility-apis/

- override가 복잡해지면 app 안의 ad-hoc 코드로 두지 말고 별도 package로 끌어올리는 편이 ownership에 좋다.
  - 대표 링크: https://backstage.io/docs/frontend-system/architecture/plugins/

- hydration, state bootstrap, cross-cutting runtime도 platform plugin으로 감싸는 편이 application code를 단순하게 유지한다.
  - 대표 링크: https://fusionjs.com/docs/core-concepts/universal-framework/

정리:
- shell은 화면 조합만이 아니라 capability 조합도 담당한다
- plugin은 팀 경계와 설치 단위를 일치시키기 쉽다
- override도 package ownership 아래 두는 편이 낫다

## 8. 모노레포 / 거버넌스

- monorepo의 핵심은 shared code보다 policy, deterministic build, standard layout, ownership 규칙이다.
  - 대표 링크: https://rushstack.io/

- typed/linted manifest 같은 정적 계약은 수백 팀 환경에서 merge conflict와 hidden runtime knowledge를 줄인다.
  - 대표 링크: https://shopify.engineering/remixing-admin

- override, customization, shared package 변경도 release unit이 분명해야 한다.
  - 대표 링크: https://backstage.io/docs/frontend-system/architecture/plugins/

- Nx식 `feature`, `ui`, `data-access`, `util` 분리는 여전히 유효한 출발점이다.
  - 대표 링크: https://nx.dev/docs/concepts/decisions/project-dependency-rules

정리:
- monorepo는 저장소 통합보다 운영 모델이다
- 문서 규칙이 아니라 lintable contract가 중요하다
- shared package에는 승인과 owner가 따라야 한다

## 9. Remote Rendering / MFE / Extensibility

- MFE나 remote rendering은 독립 배포나 sandbox 같은 실제 요구가 있을 때만 도입하는 편이 맞다.
  - 대표 링크: https://nx.dev/docs/technologies/module-federation/concepts/micro-frontend-architecture
  - 대표 링크: https://github.com/Shopify/remote-dom

- sandbox 모델은 제한된 표현을 host가 받아 렌더하는 구조가 안전하다.
  - 대표 링크: https://github.com/Shopify/remote-dom

- module federation 모델은 host, remote, shared dependency contract, feature loader가 함께 설계되어야 한다.
  - 대표 링크: https://backstage.io/docs/frontend-system/building-apps/module-federation/

- cross-app communication과 shared library를 최소화하지 않으면 분리의 이점보다 coupling 비용이 커진다.
  - 대표 링크: https://martinfowler.com/articles/micro-frontends.html
  - 대표 링크: https://nx.dev/docs/technologies/module-federation/concepts/micro-frontend-architecture

정리:
- extension은 import 자유보다 boundary control이 먼저다
- MFE는 last resort에 가깝다
- host/remote/shared rule 없이는 운영이 금방 무너진다

## 10. 관측성 / 성능 / 운영

- operation, field, feature, route 단위 attribution이 있어야 병목을 ownership에 연결할 수 있다.
  - 대표 링크: https://viaduct.airbnb.tech/docs/service_engineers/observability/

- data requirement가 loader/query 단위로 명확해야 prefetch와 cache warming도 구조적으로 가능해진다.
  - 대표 링크: https://shopify.engineering/remixing-admin

- 성능은 render만의 문제가 아니라 data-access, cache policy, runtime placement의 합이다.
  - 대표 링크: https://shopify.engineering/high-performance-hydrogen-powered-storefronts

- INP, hydration cost, long task를 같이 보지 않으면 "초기 화면은 빠르지만 실제로 버벅이는 앱"을 놓치기 쉽다.
  - 대표 링크: https://web.dev/articles/optimize-inp
  - 대표 링크: https://web.dev/articles/rendering-on-the-web

정리:
- page metric만 보면 부족하다
- route, field, feature까지 내려가야 실제 개선이 가능하다
- 성능은 아키텍처 선택의 후행 결과가 아니라 제약조건이다

## 아키텍처 리뷰 체크리스트

### 도메인 / 스키마

- [ ] 주요 엔티티에 stable ID가 있는가
- [ ] 공개 contract와 내부 DTO를 구분하고 있는가
- [ ] 도메인 contract의 소유 팀이 명확한가
- [ ] 같은 도메인을 여러 feature가 복제 정의하고 있지 않은가

### 매핑

- [ ] DTO -> domain -> view 변환이 별도 레이어로 분리되어 있는가
- [ ] loader, component, resolver에 formatting/shaping 로직이 흩어져 있지 않은가
- [ ] remote or extension input을 바로 렌더하지 않고 allowlist/mapping을 거치는가

### 데이터 접근

- [ ] data requirement가 component effect가 아니라 query/loader 계층에 선언되는가
- [ ] server state와 client state를 구분하는가
- [ ] read/observe/update/invalidate 책임이 data layer에 모여 있는가
- [ ] server render 중 내부 API hop을 불필요하게 만들고 있지 않은가

### feature / route

- [ ] route metadata의 single source of truth가 있는가
- [ ] loader/action/validation/eligibility가 feature 단위로 묶여 있는가
- [ ] feature가 installable or overrideable ownership 단위인가
- [ ] 외부 시스템이 route 정보를 별도로 중복 관리하고 있지 않은가

### render / composition

- [ ] server/client/edge 결정을 page뿐 아니라 subtree 수준에서도 내리는가
- [ ] hydration/bootstrap이 app code 곳곳에 퍼져 있지 않은가
- [ ] below-the-fold나 non-critical UI를 지연 로딩할 수 있는가
- [ ] hydration 비용과 INP를 함께 추적하는가

### shared UI

- [ ] token/primitives/component 층위를 구분하는가
- [ ] 색상/spacing/typography를 의미 기반 token으로 관리하는가
- [ ] theme contract가 CSS variable or equivalent high-level contract로 정의되어 있는가
- [ ] hard-to-reach state를 story나 equivalent snapshot으로 남기고 있는가

### platform / shell

- [ ] app shell이 capability와 feature를 조합하는 루트인가
- [ ] identity, config, logging, API client가 replaceable contract인가
- [ ] override가 커질 때 별도 package ownership으로 올리고 있는가

### monorepo / governance

- [ ] import 경계가 lint나 build rule로 강제되는가
- [ ] shared package owner와 승인 규칙이 있는가
- [ ] route/feature metadata가 정적 분석 가능한 구조인가
- [ ] build/test/log 정책이 repo 차원에서 표준화되어 있는가

### remote rendering / MFE

- [ ] independent deployability 또는 sandbox 요구가 실제로 있는가
- [ ] shared dependency 규칙과 compatibility policy가 있는가
- [ ] cross-app communication을 최소화했는가
- [ ] untrusted UI를 직접 실행하지 않고 protocol/mapping을 거치는가

### observability / perf

- [ ] route, field, feature 단위 metric이 있는가
- [ ] prefetch와 cache warming이 contract 수준에서 가능하게 설계되어 있는가
- [ ] INP, hydration, long task를 릴리즈 가드레일에 포함하는가
- [ ] 병목을 팀이나 package ownership으로 연결할 수 있는가

## 짧은 결론

프론트엔드 아키텍처의 핵심은 프레임워크 선택보다 경계 설계다. 도메인, 매핑, 데이터 접근, feature, render를 분리하고, shared-ui, platform, observability를 횡단 계층으로 올리면 규모가 커져도 구조를 유지하기 쉽다.
