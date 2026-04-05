# Collections & Special Types — 분석

## 1. Records

### 1-1. z.record(keySchema, valueSchema)

- `Record<K, V>` 타입 검증
- 키 스키마: `string | number | symbol`에 할당 가능한 모든 Zod 스키마
- `z.enum` 키 사용 시 **전수 검사**(exhaustive check) — 모든 enum 값이 키로 존재해야 함 (v4 변경)
- v4.2: `z.number()` 키 → "numeric string" 검증, 추가 수치 제약(min/max/step)도 적용
- 출처: .ref/zod/content/api.mdx#z.record

### 1-2. z.partialRecord(keySchema, valueSchema)

- `z.record`의 전수 검사를 건너뛰는 부분 레코드
- `z.enum`/`z.literal` 키 사용 시에도 모든 키가 존재할 필요 없음
- v3의 `z.record` 동작과 동일 (호환성)
- 출처: .ref/zod/content/api.mdx#z.partialRecord

### 1-3. z.looseRecord(keySchema, valueSchema)

- 키 스키마에 매칭되지 않는 키를 **에러 없이 통과** (passthrough)
- 용도: `z.object` + `z.looseRecord` 교차로 패턴 프로퍼티 모델링
- 출처: .ref/zod/content/api.mdx#z.looseRecord

## 2. Maps

- `z.map(keySchema, valueSchema)`: `Map<K, V>` 인스턴스 검증
- 출처: .ref/zod/content/api.mdx#Maps

## 3. Sets

- `z.set(schema)`: `Set<T>` 인스턴스 검증
- 크기 제약: `.min(n)`, `.max(n)`, `.size(n)` (Zod) / `.check(z.minSize(n))` 등 (Mini)
- 출처: .ref/zod/content/api.mdx#Sets

## 4. Files

- `z.file()`: `File` 인스턴스 검증
- `.min(bytes)` / `.max(bytes)`: 파일 크기 제한
- `.mime(type)` / `.mime([types])`: MIME 타입 제한
- 출처: .ref/zod/content/api.mdx#Files

## 5. Promises (deprecated)

- `z.promise(schema)`: v4에서 **deprecated**
- 권장: Promise가 의심되면 `await` 후 파싱
- 동작: 1) 동기적으로 Promise 인스턴스 확인, 2) `.then`으로 값 검증 부착
- 출처: .ref/zod/content/api.mdx#Promises

## 6. Instanceof

- `z.instanceof(Class)`: 클래스 인스턴스 검증 (`instanceof` 연산자)
- **z.property()**: 인스턴스의 특정 프로퍼티를 Zod 스키마로 추가 검증
  - `z.instanceof(URL).check(z.property("protocol", z.literal("https:")))`
  - 모든 데이터 타입에 사용 가능하지만, `z.instanceof`와 조합이 가장 유용
- 출처: .ref/zod/content/api.mdx#Instanceof

## 7. Optionals

- `z.optional(schema)` 또는 `schema.optional()` (Zod): `undefined` 허용
- `.unwrap()` (Zod) / `.def.innerType` (Mini)로 내부 스키마 추출
- 출처: .ref/zod/content/api.mdx#Optionals

## 8. Nullables

- `z.nullable(schema)` 또는 `schema.nullable()` (Zod): `null` 허용
- `.unwrap()` (Zod) / `.def.innerType` (Mini)로 내부 스키마 추출
- 출처: .ref/zod/content/api.mdx#Nullables

## 9. Nullish

- `z.nullish(schema)`: `null | undefined` 모두 허용 (optional + nullable)
- 출처: .ref/zod/content/api.mdx#Nullish

## 10. Unknown / Any / Never

- `z.unknown()`: 모든 값 허용, 추론 타입 `unknown`
- `z.any()`: 모든 값 허용, 추론 타입 `any`
- `z.never()`: 어떤 값도 통과하지 못함, 추론 타입 `never`
- 출처: .ref/zod/content/api.mdx#Unknown, #Never

## 11. JSON

- `z.json()`: JSON 인코딩 가능한 모든 값 검증
- 내부 구현: `z.lazy(() => z.union([z.string(), z.number(), z.boolean(), z.null(), z.array(jsonSchema), z.record(z.string(), jsonSchema)]))`
- 출처: .ref/zod/content/api.mdx#JSON
