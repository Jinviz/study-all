# API 계층 설계 핵심 포인트

리서치 기준일: 2026-04-05

## 1. 먼저 boundary를 세 종류로 나눠야 한다

API 계층 설계의 핵심은 프로토콜 취향이 아니라 경계의 종류다.

- 외부 공개/파트너/폴리글랏 경계: HTTP + 명시적 계약이 우선이다.
- 여러 클라이언트가 서로 다른 데이터 shape를 요구하는 제품 경계: GraphQL이 강하다.
- 같은 TypeScript 코드베이스 안의 내부 앱 경계: tRPC가 가장 빠르다.

판단:

- 아래 비교는 RFC 9110, OpenAPI, GraphQL, tRPC 공식 문서를 종합한 synthesis다.
- 같은 API 계층 안에 세 방식을 섞을 수는 있지만, 같은 경계에 두 개의 canonical contract를 두면 운영비가 급격히 커진다.

## 2. REST/OpenAPI는 외부 HTTP 계약의 기본값이다

HTTP는 resource에 대한 uniform interface를 제공하고, GET/HEAD 같은 safe method와 PUT/DELETE 같은 idempotent method 의미가 명확하다. OpenAPI는 그 HTTP API를 언어 중립적인 설명 형식으로 고정해 문서, 코드 생성, 테스트, 라우팅 같은 여러 툴에 태울 수 있다.

실무 해석:

- 외부 공개 API, 모바일 앱, 제3자 파트너, 백오피스 통합처럼 소비자가 여러 언어와 런타임에 흩어져 있으면 REST/OpenAPI를 기본값으로 두는 편이 맞다.
- CDN/브라우저/프록시 캐시, 상태 코드, 헤더, idempotency 같은 HTTP 기본기를 그대로 활용하기 쉽다.
- contract review, diff, SDK 배포, changelog 운영이 상대적으로 단순하다.

주의:

- 화면별로 필요한 데이터가 조금씩 다르면 endpoint 수가 늘고 over-fetch/under-fetch가 커지기 쉽다.
- DTO가 화면 요구를 직접 따라가기 시작하면 같은 자원을 여러 route에서 서로 다르게 재정의하게 된다.

## 3. GraphQL은 "제품용 읽기 그래프"에 강하다

GraphQL 공식 문서는 HTTP 위에서 보통 단일 endpoint로 운영되고, 클라이언트가 필요한 필드만 명시적으로 요청한다고 설명한다. 그래서 새 필드/타입 추가를 additive하게 진행하기 쉽고, 공식 best practice도 versionless schema 진화를 강하게 권장한다.

실무 해석:

- 하나의 제품 안에서 web, app, admin, widget처럼 소비자가 많고 각 화면이 조금씩 다른 read model을 요구하면 GraphQL이 강하다.
- BFF 또는 product graph로 두면 backend 모델과 화면 모델 사이에서 composition 지점을 만들기 좋다.
- introspection과 codegen 덕분에 schema-driven tooling이 강하다.

주의:

- HTTP URL 자체가 object identity가 아니므로 캐시 전략을 별도로 설계해야 한다. 공식 문서도 global ID 노출을 권장한다.
- 단일 endpoint라서 HTTP semantics가 사라지는 것은 아니지만, REST처럼 URL/verb만으로 운영 규칙이 드러나지는 않는다.
- query complexity, authorization, persisted query, schema governance 없이는 "유연함"이 금방 운영 리스크가 된다.

## 4. tRPC는 "같은 TS 코드베이스 안의 내부 계약"에 강하다

tRPC 공식 문서는 full-stack TypeScript에서 schema/codegen 없이 타입 안전한 API를 만들고, TanStack Query와 얇고 타입 안전한 factory로 통합한다고 설명한다. 반대로 React Server Components는 tRPC가 풀던 문제 일부를 이미 해결하므로 필요 자체를 다시 따져야 한다고도 명시한다.

실무 해석:

- monorepo, 단일 팀, web + server가 모두 TypeScript, 빠른 refactor와 DX가 최우선이면 tRPC가 가장 생산적이다.
- query key, query options, invalidation까지 type-safe하게 연결되므로 frontend data-access layer를 얇게 유지하기 쉽다.
- Zod validator를 함께 쓰면 input/output validation과 타입 추론을 같은 정의에서 해결할 수 있다.

주의:

- tRPC의 canonical contract는 기본적으로 TypeScript 타입과 router 구조다. 외부 소비자나 비-TS 환경에는 바로 좋은 public contract가 되지 않는다.
- RSC 중심 앱에서는 "server component + server action이면 충분한가?"를 먼저 따져야 한다.
- public API로 바로 노출하기보다, 필요하면 OpenAPI를 생성해 별도 facade로 내보내는 편이 안전하다.

## 5. 선택 기준은 "누가 소비하느냐"가 먼저다

| 질문 | 우선 선택 | 이유 |
|---|---|---|
| 외부 고객/파트너/모바일 SDK까지 지원해야 하는가 | REST + OpenAPI | 언어 중립 계약, 문서/SDK/tooling이 가장 강하다 |
| 여러 화면이 서로 다른 read shape를 자주 요구하는가 | GraphQL | selection set 기반으로 화면별 데이터 요구를 정확히 선언하기 쉽다 |
| frontend와 backend가 같은 TS 코드베이스인가 | tRPC | codegen 없이 end-to-end type safety를 얻기 쉽다 |
| CDN/브라우저 cache, status code, idempotency를 직접 활용해야 하는가 | REST + OpenAPI | HTTP semantics를 가장 자연스럽게 드러낸다 |
| schema introspection과 operation-level codegen이 중요한가 | GraphQL | schema와 operation이 tooling의 핵심 입력이 된다 |
| public contract는 필요하지만 내부 DX도 챙기고 싶은가 | tRPC 내부 + OpenAPI 외부 | 내부 계약과 외부 계약을 분리할 수 있다 |

운영 원칙:

- 외부 경계는 REST/OpenAPI를 기본값으로 둔다.
- 제품 read graph가 복잡하면 GraphQL BFF를 둔다.
- 같은 저장소 안의 내부 mutation/query는 tRPC를 우선 검토한다.

## 6. contract-first의 핵심은 "contract artifact 하나"다

contract-first는 문서를 먼저 쓰는 형식주의가 아니다. boundary마다 하나의 canonical artifact를 정하고, 구현과 클라이언트 생성이 그 산출물에 종속되게 만드는 운영 방식이다.

권장 artifact:

- REST: OpenAPI Description
- GraphQL: schema + client operation documents
- tRPC: router + validator schema

핵심 원칙:

- feature는 raw fetch를 직접 알지 않고 operation/procedure contract를 의존한다.
- transport DTO와 화면 props 사이에는 mapping/anti-corruption layer를 둔다.
- generated client는 data-access 안에만 가둔다.
- contract owner, review rule, diff rule, deprecation rule을 artifact 기준으로 둔다.

## 7. 타입 생성 파이프라인은 boundary마다 달라야 한다

### OpenAPI-first

흐름:

`OpenAPI spec -> lint/diff -> generated client/sdk -> data-access adapter -> mapper -> feature`

잘 맞는 경우:

- 외부 API
- 다른 언어 SDK 배포
- mock/test/document portal을 같은 spec에서 뽑아야 하는 경우

운영 원칙:

- generated 코드는 직접 수정하지 않는다.
- path/query/body DTO는 generated type로 받고, 앱 내부 domain model로 한 번 매핑한다.
- spec diff를 CI에 걸어 breaking change를 막는다.

### GraphQL operation-first

흐름:

`GraphQL schema + operation documents -> codegen -> TypedDocumentNode / typed hooks -> fetcher -> feature`

잘 맞는 경우:

- 화면별 selection set이 자주 달라지는 경우
- fragment 중심 UI 조합이 중요한 경우
- schema introspection 기반 tooling을 활용하는 경우

운영 원칙:

- schema type 전체를 클라이언트에 들고 오기보다 operation 단위 타입을 생성한다.
- component는 가능한 한 fragment나 operation contract를 기준으로 설계한다.
- persisted query나 safelist가 필요하면 operation registry를 함께 운영한다.

### Zod / validator-first

흐름:

`Zod schema -> runtime validation -> router/service -> (optional) JSON Schema/OpenAPI export -> client`

잘 맞는 경우:

- TypeScript 우선 내부 앱
- validation과 타입 추론을 한 소스에서 관리하고 싶은 경우
- form, mutation input, internal RPC 계약을 빠르게 굴려야 하는 경우

운영 원칙:

- transport schema는 가능한 한 JSON-serializable 영역에 가깝게 유지한다.
- `transform`, `Date`, `Map`, `Set` 같은 표현은 transport contract보다 mapper/service 경계로 밀어낸다.
- external contract가 필요해지면 Zod만 믿지 말고 실제 export 결과(JSON Schema/OpenAPI)를 검증한다.

## 8. Zod를 canonical transport contract로 쓸 때는 ceiling이 있다

Zod 4는 JSON Schema 변환과 OpenAPI 3.0 target을 지원하지만, 공식 문서도 `transform`, `date`, `map`, `set`, `custom` 같은 일부 타입은 그대로 표현할 수 없다고 명시한다. 즉 validator-first가 강하긴 해도 public HTTP contract의 완전한 대체재는 아니다.

실무 해석:

- 내부 계약에서는 Zod가 매우 강하다.
- 외부 계약에서는 "Zod source + generated OpenAPI"를 검증 대상으로 삼아야 한다.
- 직렬화 규칙이 복잡한 타입은 DTO schema와 domain model을 분리하는 편이 낫다.

## 9. schema version 관리는 프로토콜마다 다르게 가져가야 한다

### REST/OpenAPI

- major breaking change는 경로(`/v1`)나 별도 base URL 같은 명시적 경계로 끊는 편이 안전하다.
- `info.version`은 OAS 버전이 아니라 API description 버전이다.
- operation, parameter, schema에 `deprecated`를 표시할 수 있으므로 제거 전 예고 단계를 만들 수 있다.

권장:

- major만 URL 또는 host로 분리
- minor/patch는 additive change + `info.version` 갱신
- spec diff + changelog + SDK 릴리즈를 같이 묶음

### GraphQL

- 공식 권장은 versionless schema 진화다.
- 새 필드/타입 추가는 additive로 하고, 제거는 `@deprecated(reason: ...)`와 usage telemetry 이후에 한다.
- breaking rewrite가 불가피하면 graph 전체 versioning보다 새 field/namespace/subgraph를 추가하고 점진 이전하는 편이 보통 낫다.

### tRPC

- 외부에 노출하지 않는 내부 계약이면 router namespace나 package version으로 관리하면 충분하다.
- 외부로 노출되는 순간 tRPC type 자체보다 HTTP facade/OpenAPI 문서의 versioning이 중요해진다.
- 즉 public version은 tRPC가 아니라 facade가 가져야 한다.

## 10. 추천 조합

실무에서 가장 무난한 조합은 아래에 가깝다.

- 외부/파트너 API: REST + OpenAPI
- 제품 read aggregation/BFF: GraphQL
- 제품 내부 web-app mutation/query: tRPC
- validation/source schema: Zod
- generated 코드는 boundary 안쪽 adapter에만 한정

핵심은 "계약은 한 번만 정하고, 매핑은 한 번만 한다"다.

## 11. 아키텍처 리뷰 체크리스트

- [ ] 이 API boundary의 소비자가 external/polyglot인지 internal/TS-only인지 먼저 구분했는가
- [ ] 같은 경계에 canonical contract artifact가 하나로 정해져 있는가
- [ ] generated client가 feature/UI까지 새지 않고 data-access 안에 갇혀 있는가
- [ ] DTO -> domain -> view model 매핑이 분리되어 있는가
- [ ] GraphQL이라면 global ID, query governance, deprecation 정책이 있는가
- [ ] tRPC라면 public API로 오용되지 않도록 boundary가 분명한가
- [ ] Zod export를 쓴다면 JSON/OpenAPI로 표현 불가능한 타입이 transport schema에 섞이지 않는가
- [ ] REST/OpenAPI라면 spec diff와 deprecation workflow가 CI에 포함되는가

## 짧은 결론

API 계층 설계의 핵심은 REST, GraphQL, tRPC 중 하나를 절대 기준으로 삼는 것이 아니라 경계별 canonical contract를 정하는 것이다. 외부 경계는 OpenAPI, 제품 그래프는 GraphQL, 내부 TS 경계는 tRPC로 분리하고, generated type은 adapter 안에 가두는 구조가 가장 오래 버틴다.

## sources

- https://www.rfc-editor.org/rfc/rfc9110
- https://spec.openapis.org/oas/latest
- https://learn.openapis.org/specification/structure.html
- https://learn.openapis.org/specification/components.html
- https://graphql.org/learn/serving-over-http/
- https://graphql.org/learn/schema-design/
- https://graphql.org/learn/introspection/
- https://graphql.org/learn/caching/
- https://trpc.io/docs/
- https://trpc.io/docs/server/validators
- https://trpc.io/docs/client/tanstack-react-query/usage
- https://trpc.io/docs/client/tanstack-react-query/server-components
- https://trpc.io/docs/server/metadata
- https://trpc.io/docs/openapi
- https://zod.dev/json-schema
- https://zod.dev/metadata
- https://the-guild.dev/graphql/codegen/docs/getting-started
- https://the-guild.dev/graphql/codegen/plugins/typescript/typed-document-node
