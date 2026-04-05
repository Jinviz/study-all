# Metadata, Registry & JSON Schema — 분석

## 1. Registry 개념

- 메타데이터를 스키마에 부착하는 메커니즘
- `z.registry<MetaType>()`: 강타입 메타데이터를 가진 스키마 컬렉션
- 메서드: `.add(schema, meta)`, `.has(schema)`, `.get(schema)`, `.remove(schema)`, `.clear()`
- `id` 프로퍼티는 특별 취급 — 동일 id로 중복 등록 시 Error
- 출처: .ref/zod/content/metadata.mdx

## 2. .register() 메서드

- `schema.register(registry, meta)`: 편의 메서드, **원본 스키마를 그대로 반환** (새 인스턴스 아님)
- 인라인 정의 가능: `z.string().register(myRegistry, { description: "..." })`
- 유일하게 원본을 반환하는 Zod 메서드 (`.meta()`, `.describe()`는 새 인스턴스 반환)
- 출처: .ref/zod/content/metadata.mdx

## 3. z.globalRegistry

- Zod 제공 전역 레지스트리, JSON Schema 생성 등에 활용
- 기본 메타 타입: `{ id?, title?, description?, deprecated?, [k: string]: unknown }`
- declaration merging으로 `GlobalMeta` 확장 가능 (예: `examples` 필드 추가)
- 출처: .ref/zod/content/metadata.mdx

## 4. .meta() / .describe()

- `.meta(data)`: `z.globalRegistry`에 등록하는 편의 메서드 (새 인스턴스 반환)
- `.meta()` (인자 없음): 등록된 메타데이터 조회
- **인스턴스 주의**: Zod 메서드는 불변(새 인스턴스) → `.refine()` 등을 거치면 메타데이터가 사라짐
- `.describe("...")`: `.meta({ description: "..." })` 축약 (v3 호환, `.meta()` 권장)
- 출처: .ref/zod/content/metadata.mdx

## 5. 커스텀 Registry 고급 패턴

### 5-1. 추론 타입 참조

- `z.$output` / `z.$input`: 메타 타입에서 스키마 추론 타입 참조
- 예: `z.registry<{ examples: z.$output[] }>()` → 스키마 output 타입에 맞는 예시만 허용

### 5-2. 스키마 타입 제한

- `z.registry<Meta, SchemaType>()`: 특정 스키마 타입만 등록 허용
- 예: `z.registry<{ description: string }, z.ZodString>()` → ZodString만

- 출처: .ref/zod/content/metadata.mdx

## 6. z.toJSONSchema() — Zod → JSON Schema

- `z.toJSONSchema(schema, options?)`: Zod 스키마를 JSON Schema로 변환
- v4 신기능, OpenAPI/AI structured output 연동에 핵심

### 6-1. 옵션

| 옵션 | 기본값 | 설명 |
|------|--------|------|
| `target` | `"draft-2020-12"` | JSON Schema 버전 (`draft-04`, `draft-07`, `openapi-3.0` 등) |
| `io` | `"output"` | input/output 중 어느 타입을 변환할지 |
| `unrepresentable` | `"throw"` | 변환 불가 타입 처리 (`"any"` → `{}`) |
| `cycles` | `"ref"` | 순환 참조 처리 (`$ref` 또는 throw) |
| `reused` | `"inline"` | 재사용 스키마 처리 (inline 또는 `$defs` 추출) |
| `uri` | `(id) => id` | id → URI 변환 함수 |
| `override` | - | 커스텀 변환 로직 (ctx.jsonSchema 직접 수정) |
| `metadata` | - | 메타데이터 조회용 레지스트리 |

### 6-2. 변환 불가 타입

- `z.bigint()`, `z.symbol()`, `z.undefined()`, `z.date()`, `z.map()`, `z.set()`, `z.transform()`, `z.nan()`, `z.custom()` 등
- `unrepresentable: "any"` + `override`로 커스텀 처리 가능 (예: `z.date()` → `{ type: "string", format: "date-time" }`)

### 6-3. 문자열 포맷 변환

- `format` 사용: email, date-time, date, time, duration, ipv4, ipv6, uuid, uri
- `contentEncoding` 사용: base64
- `pattern` 사용: 나머지 포맷 (base64url, cuid, emoji 등)

### 6-4. Object 변환

- `z.object()`: `additionalProperties: false` (기본, strip 동작 반영)
- `z.looseObject()`: `additionalProperties` 미설정
- `z.strictObject()`: `additionalProperties: false` 항상
- `io: "input"` 모드: `additionalProperties` 미설정

- 출처: .ref/zod/content/json-schema.mdx

## 7. z.fromJSONSchema() — JSON Schema → Zod

- `z.fromJSONSchema(jsonSchema)`: JSON Schema를 Zod 스키마로 변환
- **실험적 API** — 안정 API가 아니며 향후 변경 가능
- 출처: .ref/zod/content/json-schema.mdx

## 8. Registry 기반 다중 스키마 변환

- `z.toJSONSchema(registry)`: 레지스트리의 모든 스키마를 상호 참조하는 JSON Schema 세트로 변환
- 각 스키마에 `id` 필수 → `$ref`로 상호 참조
- `uri` 옵션으로 절대 URI 생성: `(id) => \`https://example.com/${id}.json\``
- 출처: .ref/zod/content/json-schema.mdx
