```md
sources:
- /research/architecture/frontend/links.md
- https://shopify.engineering/remixing-admin
- https://viaduct.airbnb.tech/
- https://viaduct.airbnb.tech/docs/getting_started/starwars/architecture/schemas/
- https://viaduct.airbnb.tech/docs/getting_started/starwars/directives/backing_data/
- https://relay.dev/docs/v17.0.0/principles-and-architecture/runtime-architecture/
- https://shopify.engineering/high-performance-hydrogen-powered-storefronts
- https://github.com/Shopify/remote-dom
- https://backstage.io/docs/frontend-system/architecture/plugins/
- https://backstage.io/docs/frontend-system/architecture/utility-apis/
- https://backstage.io/docs/frontend-system/building-apps/module-federation/
- https://primer.style/product/primitives/
- https://rushstack.io/
date: 2026.04.03
```

# 프론트엔드 아키텍처 예시 모음

이 문서는 [links.md](/Users/kimyounghoon/Downloads/@work/study-all/research/architecture/frontend/links.md)를 바탕으로, 대규모 프론트엔드에서 레이어를 실제로 어떻게 자를 수 있는지 예시 중심으로 정리한 문서다. 아래 예시는 특정 회사 코드를 그대로 옮긴 것이 아니라 공통 패턴을 재구성한 synthesis다.

## 1. 전체 레이어 구조 예시

가장 먼저 잡을 수 있는 기본 골격은 아래와 같다.

```text
apps/
  web/
    app-shell/
    routes/

packages/
  domain/
  mapping/
  data-access/
  features/
  render/
  ui/
  platform/
  observability/
```

의미:
- `domain`: 개체, 식별자, 공개 contract
- `mapping`: DTO <-> domain <-> view 변환
- `data-access`: loader, query, cache, client
- `features`: route와 workflow
- `render`: server/client/hydration/remote composition
- `ui`: tokens, primitives, components
- `platform`: plugins, utility APIs, config, analytics, auth
- `observability`: route/loader/feature metrics

권장 의존 방향:

```text
domain <- mapping <- data-access <- features <- render/app-shell
ui <- features/render
platform <- data-access/features/render
observability <- all
```

## 2. 도메인 / 스키마 패키지 예시

Airbnb Viaduct와 Relay 관점으로 보면 domain은 화면별 type 모음이 아니라 엔티티와 identity의 계약이다.

```text
packages/domain/
  catalog/
    product.ts
    collection.ts
    ids.ts
  checkout/
    cart.ts
    order.ts
    ids.ts
  account/
    customer.ts
    address.ts
```

예시:

```ts
// packages/domain/catalog/product.ts
export type ProductId = string;

export interface Product {
  id: ProductId;
  title: string;
  featuredImageUrl: string | null;
  price: Money;
  inventoryState: 'in_stock' | 'low_stock' | 'out_of_stock';
}
```

좋은 신호:
- `id`와 공개 필드가 먼저 정의됨
- 화면 전용 label/formatting은 없음
- 같은 Product를 여러 feature가 재정의하지 않음

나쁜 신호:
- `ProductCardData`, `ProductPageData`, `SearchProductData`가 각각 제멋대로 존재
- API 응답 shape가 그대로 domain type 역할을 함

## 3. 매핑 레이어 예시

매핑은 loader나 component에서 슬쩍 처리할 게 아니라 별도 계층으로 빼는 편이 좋다.

```text
packages/mapping/
  catalog-mappers/
    mapProductDto.ts
    mapProductToCardView.ts
  checkout-mappers/
    mapCartDto.ts
    mapCartToSummaryView.ts
```

예시:

```ts
// DTO -> domain
export function mapProductDto(dto: ProductDto): Product {
  return {
    id: dto.id,
    title: dto.name.trim(),
    featuredImageUrl: dto.media?.primary?.url ?? null,
    price: mapMoney(dto.price),
    inventoryState: mapInventory(dto.inventory),
  };
}

// domain -> view
export function mapProductToCardView(product: Product): ProductCardView {
  return {
    id: product.id,
    title: product.title,
    priceLabel: formatMoney(product.price),
    imageUrl: product.featuredImageUrl,
    badgeTone: toInventoryBadgeTone(product.inventoryState),
  };
}
```

핵심:
- API 응답 정리와 UI 표현 준비를 분리
- format/normalize/coerce를 중앙화
- remote or extension 입력도 같은 매핑 계층을 거침

## 4. 데이터 접근 / Loader 구조 예시

Shopify와 Relay 패턴을 합치면, data-access는 route가 직접 호출할 수 있는 contract layer가 된다.

```text
packages/data-access/
  catalog-api/
    client.ts
    queries.ts
    loaders.ts
    cache.ts
  checkout-api/
    client.ts
    actions.ts
    loaders.ts
```

예시:

```ts
// packages/data-access/catalog-api/loaders.ts
export async function loadProductPage(productId: ProductId) {
  const dto = await catalogClient.getProduct(productId);
  const product = mapProductDto(dto);

  return {
    product,
    recommendations: await loadRecommendations(productId),
  };
}
```

좋은 구조:
- route loader가 필요한 데이터를 한 번에 선언
- 내부에서 mapper와 client를 사용
- prefetch와 cache warming 포인트가 분명함

피해야 할 구조:

```text
Page component
-> useEffect fetch A
-> child component useEffect fetch B
-> modal component useEffect fetch C
```

이 구조는 waterfall과 duplicate request를 만들기 쉽다.

## 5. Route Manifest + Feature 패키지 예시

Shopify Admin이 보여 준 핵심은 route metadata를 정적 계약으로 승격하는 것이다.

```text
apps/web/routes/
  products/
    route.manifest.ts
    loader.ts
    action.ts
    page.tsx

packages/features/
  feature-product-list/
    ProductListPage.tsx
    ProductListFilters.tsx
    ProductListTable.tsx
  feature-product-detail/
    ProductDetailPage.tsx
    ProductOverview.tsx
    ProductActions.tsx
```

`route.manifest.ts` 예시:

```ts
export const productListRoute = {
  id: 'products.index',
  path: '/products',
  title: 'Products',
  searchKeywords: ['catalog', 'inventory', 'products'],
  featureFlag: 'catalog-enabled',
  loader: loadProductListRoute,
  action: updateProductListFilters,
};
```

효과:
- navigation, search, AI assistant, analytics가 같은 route metadata를 참조
- feature ownership이 route와 함께 묶임
- build 시점 정적 분석이 가능함

## 6. Render / Composition 구조 예시

render 레이어는 page 단위 렌더 방식보다 더 세밀하게 잘라야 한다.

```text
packages/render/
  server-entry/
  client-entry/
  hydration/
  remote-rendering/
```

예시:

```text
ProductDetailRoute
- server: 상품 기본 정보, 가격, SEO 메타
- client island: 장바구니 버튼, 위시리스트 토글
- deferred: 추천 상품, 후기 섹션
- edge cache: 공용 콘텐츠
- no-cache server fetch: 개인화 재고/가격
```

좋은 신호:
- critical path와 non-critical path를 나눔
- hydration이 필요한 부분만 client boundary로 남김
- component/subtree 단위 캐시 정책이 있음

나쁜 신호:
- 페이지 전체가 무거운 client bundle로 hydrate됨
- personalized field 하나 때문에 전체 페이지가 no-cache SSR이 됨

## 7. Shared UI / Tokens / Primitives 예시

Primer, Fluent UI, Storybook 패턴을 합치면 shared UI는 최소 3층으로 보는 편이 좋다.

```text
packages/ui/
  tokens/
    color.css
    spacing.css
    typography.css
  primitives/
    Box.tsx
    Text.tsx
    Stack.tsx
  components/
    Button.tsx
    ProductCard.tsx
    EmptyState.tsx
```

token 사용 예시:

```css
:root {
  --space-200: 0.5rem;
  --fg-default: #24292f;
}

[data-color-mode='dark'] {
  --fg-default: #e6edf3;
}
```

story 예시:

```text
ProductCard.stories.tsx
- default
- loading
- out-of-stock
- discounted
- long-title
- image-missing
```

핵심:
- 값 하드코딩보다 token 이름을 사용
- primitive 위에 component를 쌓음
- docs와 regression은 story를 기준으로 삼음

## 8. App Shell / Plugin / Utility API 예시

Backstage 관점에서는 app shell이 feature를 직접 import만 하는 곳이 아니라 capability와 feature를 설치하는 루트가 된다.

```text
apps/web/app-shell/
  app.tsx
  feature-loader.ts
  utility-apis.ts

packages/platform/
  plugins/
    catalog-plugin/
    search-plugin/
  utility-apis/
    identityApi.ts
    analyticsApi.ts
    catalogApiRef.ts
```

예시:

```ts
// app-shell/app.tsx
createApp({
  features: [
    catalogPlugin,
    searchPlugin,
    remoteFeatureLoader,
  ],
  apis: [
    identityApiImpl,
    analyticsApiImpl,
    catalogApiImpl,
  ],
});
```

효과:
- feature 설치 지점이 명확함
- API 구현을 app 차원에서 교체 가능
- 조직별 override를 별도 package로 끌어올리기 쉬움

## 9. Remote Rendering / Extension 예시

Shopify Remote DOM이나 Module Federation은 확장 surface가 필요한 경우의 구조 예시다.

### sandbox형 remote rendering

```text
partner extension
-> sandbox iframe or worker
-> remote element tree
-> host receiver
-> allowlisted host components
```

장점:
- untrusted code 격리
- host가 표현 계층을 통제
- framework-neutral extension 가능

### host/remote형 module federation

```text
app host
-> remote manifest
-> shared dependency resolution
-> feature loader
-> remote plugin mount
```

장점:
- 독립 배포 가능
- installable feature 구조와 잘 맞음

주의:
- shared dependency policy가 없으면 금방 깨짐
- cross-app communication을 최소화해야 함

## 10. 관측성 구조 예시

아키텍처가 커질수록 metric도 page level에서 끝나면 안 된다.

```text
packages/observability/
  route-metrics/
  loader-metrics/
  feature-metrics/
  ui-metrics/
```

예시:

```text
route metric
- route id
- loader duration
- action duration
- success/failure

feature metric
- feature name
- component render cost
- user interaction latency

data metric
- query key
- cache hit ratio
- prefetch hit ratio
```

좋은 구조:
- 병목을 route, loader, field, feature ownership으로 연결 가능
- prefetch가 실제로 이득이 있는지 측정 가능
- INP와 hydration cost를 배포 가드레일로 볼 수 있음

## 11. 작은 팀 / 큰 팀 예시 비교

### 작은 팀

```text
domain
mapping
data-access
features
ui/tokens
```

보통 이 정도로도 충분하다.

### 중간 규모 팀

```text
+ route manifest
+ utility API
+ feature metadata
+ loader prefetch
+ route/feature metrics
```

이 시점부터 외부 시스템과의 계약을 정적으로 올리는 편이 좋다.

### 큰 조직

```text
+ app shell + plugin installation
+ override packages
+ repo policy + typed manifest
+ remote extension or module federation
+ field/feature attribution observability
```

이 시점부터는 코드 구조보다 ownership과 운영 모델이 더 중요하다.

## 12. 종합 예시

아래는 위 레이어를 한 번에 묶은 구조 예시다.

```text
apps/web/
  app-shell/
  routes/
    products/
      route.manifest.ts
      loader.ts
      page.tsx

packages/domain/catalog/
  product.ts

packages/mapping/catalog-mappers/
  mapProductDto.ts
  mapProductToCardView.ts

packages/data-access/catalog-api/
  client.ts
  loaders.ts

packages/features/feature-product-detail/
  ProductDetailPage.tsx
  ProductOverview.tsx
  AddToCartButton.tsx

packages/render/
  server-entry/
  hydration/

packages/ui/
  tokens/
  primitives/
  components/

packages/platform/
  plugins/
  utility-apis/

packages/observability/
  route-metrics/
  feature-metrics/
```

실행 흐름:

```text
route manifest
-> loader
-> DTO fetch
-> mapper
-> domain model
-> feature page
-> render composition
-> metrics emit
```

이 흐름이 명확하면, 코드베이스가 커져도 어디서 무엇을 바꿔야 하는지 추적하기 쉬워진다.

## 짧은 결론

좋은 프론트엔드 구조 예시는 "컴포넌트를 어떻게 나눴는가"보다 "도메인, 매핑, 데이터 접근, feature, render를 어디서 끊었는가"가 분명하다. 이번 심화 리서치의 공통점도 그 방향에 가깝다.
