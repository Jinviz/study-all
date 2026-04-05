# v3→v4 Migration & Breaking Changes — 분석

## 1. 성능 개선

| 항목 | v3 → v4 | 배율 |
|------|---------|------|
| string 파싱 | 363µs → 24.7ns | 14.7x |
| array 파싱 | 147µs → 19.8ns | 7.4x |
| object 파싱 | 805µs → 124µs | 6.5x |
| tsc instantiations (object+extend) | 25,000+ → ~175 | ~100x |

- 출처: .ref/zod/content/v4/index.mdx

## 2. Error Customization 통합

- `message` → `error`로 통합 (message는 deprecated, 여전히 동작)
- `invalid_type_error` / `required_error` 삭제 → `error` 함수로 대체
- `errorMap` → `error`로 이름 변경, 반환값도 `string | undefined` 허용 (기존: `{ message }`)
- **우선순위 변경**: per-parse error가 schema-level보다 **낮아짐** (v3에서는 높았음)
- 출처: .ref/zod/content/v4/changelog.mdx

## 3. ZodError 변경

- Issue 타입 간소화: v3 16종 → v4 11종 (merge/삭제)
  - `ZodInvalidEnumValueIssue` → `$ZodIssueInvalidValue`로 합침
  - `ZodInvalidLiteralIssue` → `$ZodIssueInvalidValue`로 합침
  - `ZodInvalidDateIssue` → `invalid_type`으로 합침
  - 새로 추가: `$ZodIssueInvalidKey`, `$ZodIssueInvalidElement`
- `.format()` / `.flatten()` deprecated → `z.treeifyError()` / `z.flattenError()`
- `.formErrors` 삭제, `.addIssue()` / `.addIssues()` deprecated
- 출처: .ref/zod/content/v4/changelog.mdx

## 4. z.number() 변경

- `Infinity` / `-Infinity` 더 이상 유효하지 않음
- `.safe()` → `.int()`와 동일 동작 (float 불허)
- `.int()` → safe integer 범위만 허용
- 출처: .ref/zod/content/v4/changelog.mdx

## 5. z.string() 변경

- 포맷 메서드 → 탑레벨 함수로 이동: `z.string().email()` → `z.email()` (메서드는 deprecated)
- `.uuid()` 더 엄격 (RFC 9562 variant 비트 검증), 느슨한 검증은 `z.guid()`
- `.base64url()` 패딩 불허
- `.ip()` 삭제 → `z.ipv4()` / `z.ipv6()` 분리
- `.cidr()` 삭제 → `z.cidrv4()` / `z.cidrv6()` 분리
- `.ipv6()` 검증 강화 (`new URL()` 기반)
- 출처: .ref/zod/content/v4/changelog.mdx

## 6. z.coerce 변경

- 모든 `z.coerce` 스키마의 input 타입이 `unknown`으로 변경 (v3: 원래 타입)
- 출처: .ref/zod/content/v4/changelog.mdx

## 7. .default() 변경

- v3: 기본값이 **input 타입**, 파싱 실행
- v4: 기본값이 **output 타입**, short-circuit (파싱 건너뜀)
- v3 동작 재현: `.prefault()` 사용
- 출처: .ref/zod/content/v4/changelog.mdx

## 8. z.object() 변경

- optional 필드 내 default가 적용됨: `z.string().default("x").optional()` → `{ a: "x" }` (v3: `{}`)
- `.strict()` / `.passthrough()` deprecated → `z.strictObject()` / `z.looseObject()`
- `.strip()` deprecated, `.nonstrict()` 삭제
- `.deepPartial()` 삭제 (안티패턴)
- `.merge()` deprecated → `.extend()` 또는 spread 사용
- `z.unknown()` / `z.any()` 필드가 더 이상 optional이 아님
- 출처: .ref/zod/content/v4/changelog.mdx

## 9. z.nativeEnum() → z.enum() 통합

- `z.nativeEnum()` deprecated → `z.enum(TsEnum)` 직접 전달
- `.Enum`, `.Values` 삭제 → `.enum`만 사용
- 출처: .ref/zod/content/v4/changelog.mdx

## 10. z.array() 변경

- `.nonempty()` → `.min(1)`과 동일 (추론 타입 `string[]`, 더 이상 `[string, ...string[]]` 아님)
- 비어있지 않은 튜플은 `z.tuple([z.string()], z.string())` 사용
- 출처: .ref/zod/content/v4/changelog.mdx

## 11. z.record() 변경

- 단일 인자 사용 불가: `z.record(z.string())` ❌ → `z.record(z.string(), z.string())` ✅
- enum 키 → 전수 검사 강제 (v3: partial), 부분 레코드는 `z.partialRecord()` 사용
- 출처: .ref/zod/content/v4/changelog.mdx

## 12. 기타 변경

- `z.promise()` deprecated → `await` 후 파싱
- `z.function()` API 변경: `.args()/.returns()` → `{ input, output }` 객체, `.implementAsync()` 추가
- `.refine()`: type predicate 무시, `ctx.path` 삭제, 함수 두 번째 인자 삭제
- `z.ostring()` 등 편의 메서드 삭제
- `z.literal()`: symbol 지원 삭제
- `ZodType.create()` 정적 팩토리 삭제
- `z.intersection()`: merge 충돌 시 ZodError 대신 일반 Error throw
- 출처: .ref/zod/content/v4/changelog.mdx

## 13. 내부 구조 변경

- `ZodType` 제네릭: `<Output, Def, Input>` → `<Output, Input>` (Def 제거)
- `z.ZodTypeAny` 불필요 → `z.ZodType` 직접 사용
- `._def` → `._zod.def`
- `ZodEffects` 삭제 → refinement는 스키마 내부 checks 배열로, transform은 `ZodTransform` 클래스
- `ZodPreprocess` 삭제 → `ZodPipe` 사용
- `ZodBranded` 삭제 → 추론 타입 직접 수정
- 커뮤니티 codemod: `zod-v3-to-v4`
- 출처: .ref/zod/content/v4/changelog.mdx
