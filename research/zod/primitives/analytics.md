# Schema Primitives & Coercion — 분석

## 1. 원시 타입 (Primitives)

- Zod가 제공하는 기본 원시 스키마: `z.string()`, `z.number()`, `z.bigint()`, `z.boolean()`, `z.symbol()`, `z.undefined()`, `z.null()`
- 각 스키마는 해당 JS 타입만 허용하며, 불일치 시 `invalid_type` 이슈 발생
- `z.void()`는 `z.undefined()`와 동일
- 출처: .ref/zod/content/api.mdx#Primitives

## 2. 강제 변환 (Coercion)

- `z.coerce.<type>()`으로 입력을 JS 내장 생성자로 변환 후 검증
  - `z.coerce.string()` → `String(value)`
  - `z.coerce.number()` → `Number(value)`
  - `z.coerce.boolean()` → `Boolean(value)`
  - `z.coerce.bigint()` → `BigInt(value)`
  - `z.coerce.date()` → `new Date(value)`
- **boolean coercion 주의**: truthy/falsy 기반이므로 `"false"` → `true`, `""` → `false`
- 입력 타입은 기본 `unknown`이며, 제네릭으로 제한 가능: `z.coerce.number<number>()`
- 정밀한 변환이 필요하면 `z.transform()` 또는 `z.pipe()` 사용
- 출처: .ref/zod/content/api.mdx#Coercion

## 3. 리터럴 (Literals)

- `z.literal(value)`: 단일 리터럴 타입 (`"tuna"`, `12`, `2n`, `true`)
- `z.literal([...values])`: 다중 리터럴 (유니온처럼 동작)
- `z.null()`, `z.undefined()`, `z.void()`: JS 리터럴 `null`/`undefined` 표현
- `.values` 속성으로 허용 값 집합 추출 (Zod만, Mini에는 없음)
- 출처: .ref/zod/content/api.mdx#Literals

## 4. 문자열 (Strings)

### 4-1. 검증 메서드 (Zod 방식)

- 길이: `.min(n)`, `.max(n)`, `.length(n)`
- 패턴: `.regex(re)`, `.startsWith(s)`, `.endsWith(s)`, `.includes(s)`
- 케이스: `.uppercase()`, `.lowercase()` (검증)
- 모든 메서드에 `{ error: ... }` 파라미터로 에러 메시지 커스터마이즈 가능

### 4-2. 검증 (Zod Mini 방식)

- `.check(z.minLength(n))`, `.check(z.regex(re))` 등 함수형 API
- Zod의 메서드 체이닝과 기능 동일, 트리셰이킹 최적화

### 4-3. 변환 메서드

- `.trim()`: 공백 제거
- `.toLowerCase()` / `.toUpperCase()`: 케이스 변환
- `.normalize()`: 유니코드 정규화
- 이들은 출력값을 변경하는 **transform**이므로 input ≠ output

- 출처: .ref/zod/content/api.mdx#Strings

## 5. 문자열 포맷 (String Formats)

### 5-1. 빌트인 포맷 — 탑레벨 함수

| 함수 | 용도 |
|------|------|
| `z.email()` | 이메일 (기본: Gmail 수준 엄격 regex) |
| `z.uuid()` / `z.uuidv4()` / `z.uuidv7()` | UUID (RFC 9562/4122, 버전 지정 가능) |
| `z.guid()` | UUID-like (variant 비트 제약 없음) |
| `z.url()` / `z.httpUrl()` | URL (WHATWG `new URL()` 기반) |
| `z.hostname()` | 호스트명 |
| `z.emoji()` | 단일 이모지 문자 |
| `z.base64()` / `z.base64url()` / `z.hex()` | 인코딩 포맷 |
| `z.jwt()` | JWT (alg 옵션) |
| `z.nanoid()` / `z.cuid()` / `z.cuid2()` / `z.ulid()` | ID 포맷 |
| `z.ipv4()` / `z.ipv6()` | IP 주소 |
| `z.cidrv4()` / `z.cidrv6()` | CIDR 블록 |
| `z.mac()` | MAC 주소 (delimiter 옵션) |
| `z.hash(alg)` | 해시값 (md5/sha1/sha256/sha384/sha512, enc 옵션) |
| `z.iso.date()` / `z.iso.time()` / `z.iso.datetime()` / `z.iso.duration()` | ISO 8601 날짜/시간 |

### 5-2. 이메일 패턴 옵션

- `z.email()` 기본: `z.regexes.email` (Gmail 수준)
- `z.regexes.html5Email`: 브라우저 `input[type=email]` 규칙
- `z.regexes.rfc5322Email`: RFC 5322 전체
- `z.regexes.unicodeEmail`: 국제화 이메일 허용
- `pattern` 파라미터로 커스텀 regex 전달 가능

### 5-3. URL 옵션

- `hostname`: 호스트명 제한 regex
- `protocol`: 프로토콜 제한 regex (예: `/^https?$/`)
- `normalize`: `true`면 `new URL().href`로 정규화
- `z.httpUrl()`: http/https + 도메인 호스트명 제한 편의 함수
- `z.regexes.domain`: 도메인명 검증 regex

### 5-4. ISO datetime 옵션

- `offset: true` → 타임존 오프셋 허용 (`+02:00`)
- `local: true` → 타임존 없는 로컬 시간 허용
- `precision: n` → 소수점 자릿수 제한 (`-1`=분, `0`=초, `3`=밀리초)

### 5-5. MAC 주소

- 기본 구분자: 콜론 (`:`)
- `delimiter` 옵션으로 변경 가능 (예: `"-"`)
- 대소문자 혼용 불가

### 5-6. 해시 encoding

- `enc: "hex"` (기본), `"base64"`, `"base64url"`
- 알고리즘별 예상 길이가 다름

### 5-7. 커스텀 포맷

- `z.stringFormat(name, validator)`: 이름 + 검증 함수 또는 regex
- 실패 시 `invalid_format` 이슈 (code, format, message 포함)
- refinement보다 구체적인 에러 정보 제공

- 출처: .ref/zod/content/api.mdx#String-formats ~ #Custom-formats

## 6. 템플릿 리터럴 (Template Literals)

- v4 신기능: `z.templateLiteral([...parts])`
- 문자열 리터럴과 스키마를 조합하여 TS 템플릿 리터럴 타입 생성
- `string | number | bigint | boolean | null | undefined`에 할당 가능한 스키마만 사용 가능
- 복합 패턴 표현 가능: `z.templateLiteral([z.number(), z.enum(["px","em","rem"])])` → `` `${number}px` | `${number}em` | `${number}rem` ``
- 출처: .ref/zod/content/api.mdx#Template-literals

## 7. 숫자 (Numbers)

- `z.number()`: 유한한 숫자만 허용 (`NaN`, `Infinity` 거부)
- 비교: `.gt(n)`, `.gte(n)` (=`.min(n)`), `.lt(n)`, `.lte(n)` (=`.max(n)`)
- 부호: `.positive()`, `.nonnegative()`, `.negative()`, `.nonpositive()`
- 배수: `.multipleOf(n)` (=`.step(n)`)
- `z.nan()`: NaN만 허용하는 별도 스키마
- 출처: .ref/zod/content/api.mdx#Numbers

## 8. 정수 (Integers)

- `z.int()`: safe integer 범위 내 정수
- `z.int32()`: int32 범위 제한
- 출처: .ref/zod/content/api.mdx#Integers

## 9. BigInt

- `z.bigint()`: BigInt 타입 검증
- 숫자와 동일한 비교/부호/배수 체크 지원 (값은 `5n` 형태)
- 출처: .ref/zod/content/api.mdx#BigInts

## 10. Boolean

- `z.boolean()`: `true`/`false`만 허용
- 문자열 "true"/"false"를 boolean으로 파싱하려면 `z.stringbool()` 사용
- 출처: .ref/zod/content/api.mdx#Booleans

## 11. Date

- `z.date()`: `Date` 인스턴스만 허용 (문자열 거부)
- `.min(date)`, `.max(date)` 범위 제한
- 에러 커스터마이즈: `z.date({ error: issue => ... })`
- 문자열 날짜 파싱은 `z.coerce.date()` 또는 `z.iso.datetime()` + transform 사용
- 출처: .ref/zod/content/api.mdx#Dates

## 12. Enum

- `z.enum([...strings])`: 문자열 배열로 정의 (직접 전달 또는 `as const`)
- `z.enum(obj)`: 객체 리터럴 지원 (`{ Salmon: 0, Tuna: 1 } as const`)
- `z.enum(TsEnum)`: TypeScript enum 직접 전달 (v4에서 `z.nativeEnum` 대체)
- `.enum`: 허용 값을 enum-like 객체로 추출
- `.exclude([...])`: 특정 값 제외한 새 스키마 (Zod만)
- `.extract([...])`: 특정 값만 추출한 새 스키마 (Zod만)
- **주의**: 배열을 변수로 선언하면 타입 추론 실패 → 직접 전달 또는 `as const` 필수
- 출처: .ref/zod/content/api.mdx#Enums

## 13. Stringbool

- v4 신기능: `z.stringbool()` — 문자열 "true"/"1"/"yes"/"on"/"y"/"enabled" 등을 `boolean`으로 변환
- 기본 truthy: `["true", "1", "yes", "on", "y", "enabled"]`
- 기본 falsy: `["false", "0", "no", "off", "n", "disabled"]`
- 기본 대소문자 무시, `case: "sensitive"`로 변경 가능
- 환경변수 파싱에 유용
- 출처: .ref/zod/content/api.mdx#Stringbools
