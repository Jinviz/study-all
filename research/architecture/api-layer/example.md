```md
sources:

- https://www.rfc-editor.org/rfc/rfc9110
- https://spec.openapis.org/oas/latest
- https://learn.openapis.org/specification/structure.html
- https://graphql.org/learn/serving-over-http/
- https://graphql.org/learn/schema-design/
- https://graphql.org/learn/caching/
- https://trpc.io/docs/
- https://trpc.io/docs/server/validators
- https://trpc.io/docs/client/tanstack-react-query/usage
- https://trpc.io/docs/openapi
- https://zod.dev/json-schema
- https://zod.dev/metadata
- https://the-guild.dev/graphql/codegen/docs/getting-started
- https://the-guild.dev/graphql/codegen/plugins/typescript/typed-document-node

date: 2026.04.05
```

# API 계층 설계 예시 모음

이 문서는 REST/OpenAPI, GraphQL, tRPC를 어떤 경계에 두면 좋은지 예시 중심으로 재구성한 synthesis다.

## 1. 전체 boundary 맵 예시

보수적으로 시작하면 아래처럼 나누는 편이 가장 오래 버틴다.

```text
external boundary
  OpenAPI spec
  generated SDK
  partner/mobile/public consumers

product graph boundary
  GraphQL schema
  operation documents
  typed document/codegen

internal app boundary
  tRPC router
  Zod validators
  TanStack Query integration
```

앱 안에서는 이렇게 이어진다.

```text
feature
  -> data-access adapter
    -> contract client (REST SDK / GraphQL fetcher / tRPC proxy)
      -> mapper
        -> domain/view model
```

핵심:

- feature는 raw transport를 직접 모른다
- generated 타입은 adapter 안에만 둔다
- mapper가 boundary 오염을 막는다

## 2. 외부 공개 API는 OpenAPI-first 예시

디렉터리 구조 예시:

```text
src/
  api/
    openapi/
      public-api.yaml
    generated/
      public-client/
    adapters/
      billingApi.ts
    mappers/
      billingMapper.ts
  features/
    invoices/
```

OpenAPI 문서 최소 형태:

```yaml
openapi: 3.2.0
info:
  title: Billing API
  version: 1.4.0
paths:
  /v1/invoices/{invoiceId}:
    get:
      operationId: getInvoice
      parameters:
        - name: invoiceId
          in: path
          required: true
          schema:
            type: string
      responses:
        "200":
          description: Invoice detail
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Invoice"
components:
  schemas:
    Invoice:
      type: object
      required: [id, amount, currency, status]
      properties:
        id:
          type: string
        amount:
          type: integer
        currency:
          type: string
        status:
          type: string
```

앱에서는 generated client를 바로 UI에 주지 않고 한 번 감싼다.

```ts
import { client } from '@/api/generated/public-client';

export async function readInvoice(invoiceId: string): Promise<InvoiceSummary> {
  const response = await client.getInvoice({ path: { invoiceId } });
  return toInvoiceSummary(response.data);
}
```

이 구조가 의미하는 것:

- spec이 public contract
- SDK는 파생 산출물
- 앱 내부 모델은 mapper가 소유

## 3. 제품 read aggregation은 GraphQL BFF 예시

디렉터리 구조 예시:

```text
src/
  graphql/
    schema/
      schema.graphql
    operations/
      productDetail.graphql
    generated/
      gql/
  features/
    product-detail/
      ProductDetailPage.tsx
      fragments.ts
```

schema 예시:

```graphql
type Money {
  currency: String!
  amount: Int!
}

type Product {
  id: ID!
  legacyId: String
  name: String!
  price: Money!
  inventoryStatus: String!
}

type Query {
  product(id: ID!): Product
}
```

operation 예시:

```graphql
query ProductDetail($id: ID!) {
  product(id: $id) {
    id
    name
    price {
      currency
      amount
    }
    inventoryStatus
  }
}
```

codegen 설정 예시:

```ts
import type { CodegenConfig } from '@graphql-codegen/cli';

const config: CodegenConfig = {
  schema: 'http://localhost:4000/graphql',
  documents: ['src/graphql/operations/**/*.graphql'],
  generates: {
    './src/graphql/generated/': {
      preset: 'client',
    },
  },
};

export default config;
```

사용 예시:

```tsx
import { graphql } from '@/graphql/generated';

const ProductDetailDocument = graphql(/* GraphQL */ `
  query ProductDetail($id: ID!) {
    product(id: $id) {
      id
      name
      price {
        currency
        amount
      }
      inventoryStatus
    }
  }
`);
```

핵심:

- schema 전체보다 operation이 클라이언트 계약이다
- 각 화면은 필요한 필드만 선언한다
- `id` 같은 stable identifier가 캐시의 기준점이 된다

## 4. 내부 TypeScript 앱은 tRPC-first 예시

디렉터리 구조 예시:

```text
src/
  server/
    trpc/
      init.ts
      routers/
        orders.ts
        users.ts
  client/
    trpc.ts
    query-client.ts
  features/
    orders/
```

router 예시:

```ts
import { z } from 'zod';
import { t } from './init';

export const ordersRouter = t.router({
  detail: t.procedure
    .input(z.object({ orderId: z.string() }))
    .output(
      z.object({
        id: z.string(),
        status: z.string(),
        totalAmount: z.number(),
      }),
    )
    .query(async ({ input }) => {
      return readOrder(input.orderId);
    }),
});
```

클라이언트 사용 예시:

```tsx
import { useQuery } from '@tanstack/react-query';
import { useTRPC } from '@/client/trpc';

export function OrderDetail({ orderId }: { orderId: string }) {
  const trpc = useTRPC();
  const query = useQuery(
    trpc.orders.detail.queryOptions(
      { orderId },
      { staleTime: 30_000 },
    ),
  );

  if (!query.data) return null;

  return <div>{query.data.status}</div>;
}
```

이 구조가 좋은 경우:

- web/server가 같은 TypeScript 저장소에 있음
- 빠른 refactor가 중요함
- query key와 invalidation을 type-safe하게 유지하고 싶음

## 5. tRPC를 외부 계약으로 확장하는 예시

내부는 tRPC를 유지하고, 외부 계약만 OpenAPI로 내보낼 수 있다.

```ts
import { generateOpenAPIDocument } from '@trpc/openapi';

const doc = generateOpenAPIDocument('./src/server/router.ts', {
  exportName: 'AppRouter',
  title: 'My API',
  version: '1.0.0',
});
```

이 패턴이 의미하는 것:

- 내부 앱은 tRPC DX를 유지
- 외부 소비자는 OpenAPI 문서를 소비
- public versioning은 OpenAPI 쪽에서 관리

## 6. Zod schema를 transport DTO로 한정하는 예시

좋은 예:

```ts
import { z } from 'zod';

export const orderDtoSchema = z.object({
  id: z.string(),
  createdAt: z.iso.datetime(),
  status: z.enum(['pending', 'paid', 'cancelled']),
});
```

외부 계약으로 내보낼 때:

```ts
import * as z from 'zod';

const jsonSchema = z.toJSONSchema(orderDtoSchema, {
  target: 'openapi-3.0',
});
```

피해야 할 예:

```ts
const unsafeTransportSchema = z.object({
  createdAt: z.date(),
  amount: z.string().transform((value) => Number(value)),
});
```

이유:

- `z.date()`와 `transform()`은 JSON Schema/OpenAPI로 그대로 표현되지 않는다
- transport contract와 domain transform을 섞으면 export 결과가 흔들린다

권장 분리:

```ts
const orderDtoSchema = z.object({
  createdAt: z.iso.datetime(),
  amount: z.string(),
});

function toOrder(dto: z.infer<typeof orderDtoSchema>): Order {
  return {
    createdAt: new Date(dto.createdAt),
    amount: Number(dto.amount),
  };
}
```

## 7. 버전 관리 예시

### REST/OpenAPI

```yaml
paths:
  /v1/orders:
    get:
      deprecated: true
  /v2/orders:
    get:
      responses:
        "200":
          description: Orders list
```

의미:

- major break는 URL 경계로 분리
- v1은 `deprecated: true`로 예고
- 제거 전 migration 기간을 둔다

### GraphQL

```graphql
type Order {
  id: ID!
  totalPrice: Int! @deprecated(reason: "Use `pricing.totalAmount`.")
  pricing: OrderPricing!
}

type OrderPricing {
  totalAmount: Int!
}
```

의미:

- 새 field를 추가
- 기존 field는 deprecate
- client usage가 사라진 뒤 제거

### tRPC

```ts
export const appRouter = t.router({
  v1: legacyRouter,
  v2: currentRouter,
});
```

이건 최후 수단에 가깝다.

- 내부 계약이면 package/router refactor로 끝내는 편이 낫다
- 외부 공개가 필요하면 router namespace보다 OpenAPI facade version이 더 중요하다

## 8. 추천 혼합 구조 예시

```text
apps/web
  uses GraphQL for page reads
  uses tRPC for app-internal mutations

services/bff
  GraphQL schema + resolvers
  maps backend REST/OpenAPI services

services/public-api
  OpenAPI-first REST contract
  partner/mobile/public consumers
```

장점:

- 외부 계약은 안정적
- 제품 UI는 필요한 데이터만 읽음
- 내부 팀 생산성은 유지

핵심은 한 줄이다.

같은 경계에 REST와 GraphQL과 tRPC를 모두 얹는 것이 아니라, 경계마다 canonical contract를 하나씩만 두는 편이 맞다.
