# Schema Primitives & Coercion — 예제

## 1. 원시 타입 기본

```ts
import * as z from "zod";

z.string().parse("hello");     // => "hello"
z.number().parse(42);          // => 42
z.boolean().parse(true);       // => true
z.bigint().parse(100n);        // => 100n
z.null().parse(null);          // => null
z.undefined().parse(undefined); // => undefined
```

- 출처: .ref/zod/content/api.mdx#Primitives

## 2. Coercion 기본

```ts
z.coerce.string().parse(42);        // => "42"
z.coerce.number().parse("3.14");    // => 3.14
z.coerce.bigint().parse("100");     // => 100n
z.coerce.date().parse("2024-01-01"); // => Date 객체
```

- 출처: .ref/zod/content/api.mdx#Coercion

## 3. Coercion — boolean 함정

```ts
const schema = z.coerce.boolean(); // Boolean(input)

schema.parse("tuna");   // => true  (truthy)
schema.parse("false");  // => true  (비어있지 않은 문자열 = truthy!)
schema.parse(1);        // => true
schema.parse(0);        // => false (falsy)
schema.parse("");       // => false
schema.parse(null);     // => false
```

- 출처: .ref/zod/content/api.mdx#Coercion

## 4. Coercion — 입력 타입 제한

```ts
const A = z.coerce.number();
type AInput = z.input<typeof A>; // unknown

const B = z.coerce.number<number>();
type BInput = z.input<typeof B>; // number (더 안전)
```

- 출처: .ref/zod/content/api.mdx#Coercion

## 5. 리터럴 — 단일 및 다중

```ts
const tuna = z.literal("tuna");
tuna.parse("tuna");  // => "tuna"
tuna.parse("salmon"); // ❌

// 다중 리터럴
const colors = z.literal(["red", "green", "blue"]);
colors.parse("green");  // ✅
colors.parse("yellow"); // ❌

colors.values; // => Set<"red" | "green" | "blue">
```

- 출처: .ref/zod/content/api.mdx#Literals

## 6. 문자열 검증

```ts
z.string().min(5).max(10).parse("hello");     // ✅
z.string().regex(/^[a-z]+$/).parse("abc");    // ✅
z.string().startsWith("http").parse("https"); // ✅
z.string().includes("@").parse("a@b");        // ✅
z.string().uppercase().parse("ABC");          // ✅ (검증)
```

- 출처: .ref/zod/content/api.mdx#Strings

## 7. 문자열 변환

```ts
z.string().trim().parse("  hello  ");           // => "hello"
z.string().toLowerCase().parse("HELLO");        // => "hello"
z.string().toUpperCase().parse("hello");        // => "HELLO"
z.string().normalize().parse("caf\u0065\u0301"); // => "cafe\u0301" (NFC 정규화)
```

- 출처: .ref/zod/content/api.mdx#Strings

## 8. 문자열 포맷 — 주요 빌트인

```ts
z.email().parse("user@example.com");           // ✅
z.uuid().parse("550e8400-e29b-41d4-a716-446655440000"); // ✅
z.uuidv4().parse("...");                       // UUID v4만 허용
z.url().parse("https://example.com");          // ✅
z.httpUrl().parse("https://example.com");      // ✅ (http/https만)
z.ipv4().parse("192.168.0.0");                 // ✅
z.jwt().parse("eyJhbG...");                    // ✅
z.hash("sha256").parse("a".repeat(64));        // ✅ (hex)
```

- 출처: .ref/zod/content/api.mdx#String-formats

## 9. 이메일 패턴 커스터마이즈

```ts
// 기본 (Gmail 수준)
z.email();

// 브라우저 input[type=email] 규칙
z.email({ pattern: z.regexes.html5Email });

// RFC 5322 전체
z.email({ pattern: z.regexes.rfc5322Email });

// 국제화 이메일 허용
z.email({ pattern: z.regexes.unicodeEmail });
```

- 출처: .ref/zod/content/api.mdx#Emails

## 10. URL 옵션

```ts
// 호스트명 제한
z.url({ hostname: /^example\.com$/ }).parse("https://example.com"); // ✅

// 프로토콜 제한
z.url({ protocol: /^https$/ }).parse("http://example.com"); // ❌

// 정규화
z.url({ normalize: true }).parse("HTTP://ExAmPle.com:80/./a/../b");
// => "http://example.com/b"
```

- 출처: .ref/zod/content/api.mdx#URLs

## 11. ISO datetime 옵션

```ts
// 기본: UTC(Z)만 허용
z.iso.datetime().parse("2020-01-01T06:15:00Z");          // ✅
z.iso.datetime().parse("2020-01-01T06:15:00+02:00");     // ❌

// 오프셋 허용
z.iso.datetime({ offset: true }).parse("2020-01-01T06:15:00+02:00"); // ✅

// 로컬 허용
z.iso.datetime({ local: true }).parse("2020-01-01T06:15:01"); // ✅

// 정밀도 제한
z.iso.datetime({ precision: 3 }).parse("2020-01-01T06:15:00.123Z"); // ✅ (밀리초만)
z.iso.datetime({ precision: 0 }).parse("2020-01-01T06:15:00.123Z"); // ❌ (초 단위만)
```

- 출처: .ref/zod/content/api.mdx#ISO-datetimes

## 12. MAC 주소 — delimiter 옵션

```ts
z.mac().parse("00:1A:2B:3C:4D:5E");          // ✅
z.mac().parse("00-1a-2b-3c-4d-5e");          // ❌ (기본은 콜론)

z.mac({ delimiter: "-" }).parse("00-1A-2B-3C-4D-5E"); // ✅
```

- 출처: .ref/zod/content/api.mdx#MAC-Addresses

## 13. 해시 — encoding 옵션

```ts
z.hash("sha256");                          // hex (64자)
z.hash("sha256", { enc: "base64" });       // base64 (44자, 패딩 포함)
z.hash("sha256", { enc: "base64url" });    // base64url (43자, 패딩 없음)
```

- 출처: .ref/zod/content/api.mdx#Hashes

## 14. 커스텀 문자열 포맷

```ts
const coolId = z.stringFormat("cool-id", (val) => {
  return val.length === 100 && val.startsWith("cool-");
});

// regex 방식도 가능
const coolId2 = z.stringFormat("cool-id", /^cool-[a-z0-9]{95}$/);

coolId.parse("invalid!");
// ZodError: [{ code: "invalid_format", format: "cool-id", message: "Invalid cool-id" }]
```

- 출처: .ref/zod/content/api.mdx#Custom-formats

## 15. 템플릿 리터럴

```ts
// 기본
z.templateLiteral(["hello, ", z.string(), "!"]);
// 타입: `hello, ${string}!`

// CSS 단위
z.templateLiteral([z.number(), z.enum(["px", "em", "rem"])]);
// 타입: `${number}px` | `${number}em` | `${number}rem`

// nullable 조합
z.templateLiteral([z.nullable(z.literal("grassy"))]);
// 타입: `grassy` | `null`
```

- 출처: .ref/zod/content/api.mdx#Template-literals

## 16. 숫자 검증

```ts
z.number().parse(3.14);      // ✅
z.number().parse(NaN);       // ❌
z.number().parse(Infinity);  // ❌

z.number().gt(5).parse(6);           // ✅
z.number().min(5).parse(5);          // ✅ (gte alias)
z.number().positive().parse(1);      // ✅
z.number().multipleOf(5).parse(15);  // ✅

z.nan().parse(NaN); // ✅ (NaN 전용)
```

- 출처: .ref/zod/content/api.mdx#Numbers

## 17. 정수

```ts
z.int().parse(42);      // ✅ (safe integer 범위)
z.int32().parse(42);    // ✅ (int32 범위)
z.int().parse(3.14);    // ❌
```

- 출처: .ref/zod/content/api.mdx#Integers

## 18. Date 인스턴스 검증

```ts
z.date().safeParse(new Date());                    // success: true
z.date().safeParse("2022-01-12T06:15:00.000Z");    // success: false (문자열 거부)

// 범위 제한
z.date().min(new Date("1900-01-01"), { error: "Too old!" });
z.date().max(new Date(), { error: "Too young!" });

// 문자열 → Date 변환은 coerce 사용
z.coerce.date().parse("2024-01-01"); // => Date 객체
```

- 출처: .ref/zod/content/api.mdx#Dates

## 19. Enum — 다양한 입력 형태

```ts
// 문자열 배열
const Fish = z.enum(["Salmon", "Tuna", "Trout"]);
Fish.parse("Salmon"); // ✅

// as const 필수 (변수 사용 시)
const fish = ["Salmon", "Tuna", "Trout"] as const;
const Fish2 = z.enum(fish);
type Fish2 = z.infer<typeof Fish2>; // "Salmon" | "Tuna" | "Trout"

// 객체 리터럴
const FishObj = z.enum({ Salmon: 0, Tuna: 1 } as const);
FishObj.parse(0); // ✅

// TS enum
enum FishEnum { Salmon = 0, Tuna = 1 }
z.enum(FishEnum).parse(FishEnum.Salmon); // ✅
```

- 출처: .ref/zod/content/api.mdx#Enums

## 20. Enum — exclude / extract

```ts
const Fish = z.enum(["Salmon", "Tuna", "Trout"]);

const NoSalmon = Fish.exclude(["Salmon"]);
// "Tuna" | "Trout"

const OnlyTuna = Fish.extract(["Tuna"]);
// "Tuna"
```

- 출처: .ref/zod/content/api.mdx#Enums

## 21. Stringbool — 환경변수 파싱

```ts
const strbool = z.stringbool();

strbool.parse("true");     // => true
strbool.parse("1");        // => true
strbool.parse("yes");      // => true
strbool.parse("false");    // => false
strbool.parse("0");        // => false
strbool.parse("no");       // => false
strbool.parse("invalid");  // ❌ ZodError

// 커스텀
z.stringbool({
  truthy: ["true", "1", "yes", "on", "y", "enabled"],
  falsy: ["false", "0", "no", "off", "n", "disabled"],
});

// 대소문자 구분
z.stringbool({ case: "sensitive" });
```

- 출처: .ref/zod/content/api.mdx#Stringbools
