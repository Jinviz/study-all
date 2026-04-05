# Composite Types — 분석

## 1. Object 기본

- `z.object({ ... })`: 모든 프로퍼티 기본 required
- optional 프로퍼티: `z.number().optional()` (Zod) / `z.optional(z.number())` (Mini)
- **미인식 키 처리 (기본: strip)**: 선언하지 않은 키는 파싱 결과에서 제거됨
- 출처: .ref/zod/content/api.mdx#Objects

## 2. Object 변형 3종

| 함수 | 미인식 키 동작 | 용도 |
|------|---------------|------|
| `z.object()` | strip (제거) | 기본값, 외부 입력 정제 |
| `z.strictObject()` | throw (에러) | 엄격한 API 입력 검증 |
| `z.looseObject()` | passthrough (통과) | 프록시/포워딩, 알 수 없는 키 보존 |

- 출처: .ref/zod/content/api.mdx#z.strictObject, #z.looseObject

## 3. Catchall

- `.catchall(schema)`: 선언되지 않은 모든 키에 대해 지정한 스키마로 검증
- 통과한 키-값 쌍은 결과에 포함됨 (looseObject + 검증)
- Zod: 메서드 체이닝, Mini: `z.catchall(objSchema, valSchema)` 함수
- 출처: .ref/zod/content/api.mdx#.catchall()

## 4. Shape 접근

- Zod: `schema.shape.name` — 내부 스키마 직접 접근
- Mini: `schema.def.shape.name`
- 출처: .ref/zod/content/api.mdx#.shape

## 5. Keyof

- `.keyof()` (Zod) / `z.keyof(schema)` (Mini): 객체의 키를 `ZodEnum`으로 추출
- TS의 `keyof` 연산자와 대응
- 출처: .ref/zod/content/api.mdx#.keyof()

## 6. Extend

- `.extend({ ... })` (Zod) / `z.extend(schema, { ... })` (Mini)
- 새 필드 추가, **기존 키 덮어쓰기 가능** (주의)
- **spread 대안 권장**: `z.object({ ...A.shape, ...B.shape, newKey: z.string() })`
  - 장점: 언어 수준 문법, Zod/Mini 공용, tsc 효율적, strictness 변경 가능
  - `.extend()` 체이닝은 대형 스키마에서 tsc 비용 2차 증가 (TS 제한)
- 출처: .ref/zod/content/api.mdx#.extend()

## 7. SafeExtend

- `.safeExtend({ ... })` (Zod) / `z.safeExtend(schema, { ... })` (Mini)
- **기존 키를 비할당 타입으로 덮어쓸 수 없음** (타입 안전)
  - `{ a: z.string() }.safeExtend({ a: z.string().min(5) })` ✅ (좁히기)
  - `{ a: z.string() }.safeExtend({ a: z.number() })` ❌ (타입 불일치)
- **refinement 상속**: `.extend()`는 refinement가 있는 스키마에서 에러 발생, `.safeExtend()`는 refinement 유지
- 출처: .ref/zod/content/api.mdx#.safeExtend()

## 8. Pick / Omit

- `.pick({ key: true })` / `.omit({ key: true })`: TS `Pick`/`Omit` 대응
- 객체 형식으로 키 지정 (배열 아님)
- Zod: 메서드, Mini: `z.pick(schema, { ... })` / `z.omit(schema, { ... })`
- 출처: .ref/zod/content/api.mdx#.pick(), #.omit()

## 9. Partial / Required

- `.partial()`: 전체 프로퍼티 optional (TS `Partial`)
- `.partial({ key: true })`: 특정 키만 optional
- `.required()`: 전체 프로퍼티 required (TS `Required`)
- `.required({ key: true })`: 특정 키만 required
- Mini: `z.partial(schema)` / `z.required(schema)` 함수
- 출처: .ref/zod/content/api.mdx#.partial(), #.required()

## 10. Recursive Objects

- **getter 기반**: `get subcategories() { return z.array(Category) }` — JS 런타임에서 순환 참조 해결
- 상호 재귀도 가능: User → Post[], Post → User
- 모든 object API (pick/omit/partial 등) 재귀 스키마에서 정상 동작
- **주의**: 순환 데이터를 전달하면 무한 루프 발생
- 출처: .ref/zod/content/api.mdx#Recursive-objects

## 11. Circularity Errors 해결

- 복잡한 재귀 타입에서 TS 에러 발생: `'key' implicitly has return type 'any'`
- **해결**: getter에 명시적 반환 타입 어노테이션 추가
  - 예: `get subactivities(): z.ZodNullable<z.ZodArray<typeof Activity>>`
- 원인: TS의 재귀 타입 추론은 제한적이며, 특히 `z.nullable()`, `z.union()` 등 함수 호출을 중첩하면 추론 실패
- 출처: .ref/zod/content/api.mdx#Circularity-errors

## 12. Arrays

- `z.array(schema)` 또는 `schema.array()` (Zod만)
- `.unwrap()` (Zod) / `.def.element` (Mini): 내부 요소 스키마 접근
- 길이 검증: `.min(n)`, `.max(n)`, `.length(n)` (Zod) / `.check(z.minLength(n))` (Mini)
- 출처: .ref/zod/content/api.mdx#Arrays

## 13. Tuples

- `z.tuple([schema1, schema2, ...])`: 고정 길이, 각 인덱스별 다른 스키마
- variadic rest: `z.tuple([z.string()], z.number())` → `[string, ...number[]]`
- 출처: .ref/zod/content/api.mdx#Tuples
