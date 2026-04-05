# Packages & Architecture — 예제

## 1. Zod vs Mini — API 비교

```ts
// Zod (메서드 체이닝)
import * as z from "zod";
z.string().min(5).max(10).trim().toLowerCase();

// Mini (함수형)
import * as z from "zod/mini";
z.string().check(
  z.minLength(5),
  z.maxLength(10),
  z.trim(),
  z.toLowerCase()
);
```

- 출처: .ref/zod/content/packages/mini.mdx

## 2. Zod vs Mini — optional/nullable

```ts
// Zod
z.string().optional().nullable();

// Mini
z.nullable(z.optional(z.string()));
```

- 출처: .ref/zod/content/packages/mini.mdx

## 3. ZodType 공통 메서드 (Zod)

```ts
const mySchema = z.string();

// 파싱
mySchema.parse(data);
mySchema.safeParse(data);
await mySchema.parseAsync(data);

// 래퍼
mySchema.optional();
mySchema.nullable();
mySchema.default("fallback");
mySchema.array();
mySchema.or(z.number());
mySchema.transform(val => val.length);
mySchema.catch("fallback");
mySchema.pipe(z.number());
mySchema.readonly();

// 메타
mySchema.register(registry, metadata);
mySchema.meta({ description: "..." });
mySchema.brand<"MyBrand">();
```

- 출처: .ref/zod/content/packages/zod.mdx

## 4. Mini — .check()에 전달 가능한 체크 목록

```ts
import * as z from "zod/mini";

z.string().check(
  z.minLength(5),
  z.maxLength(10),
  z.regex(/^[a-z]+$/),
  z.includes("@"),
  z.startsWith("a"),
  z.endsWith("z"),
  z.lowercase(),
  z.trim(),
  z.refine(val => val.length > 0),
);

z.number().check(
  z.gt(0),
  z.lte(100),
  z.positive(),
  z.multipleOf(5),
);

z.file().check(
  z.minSize(1000),
  z.maxSize(1_000_000),
  z.mime("image/png"),
);
```

- 출처: .ref/zod/content/packages/mini.mdx

## 5. Mini — 로케일 수동 로드

```ts
import * as z from "zod/mini";

// 기본: 모든 에러 "Invalid input"
z.string().safeParse(12).error?.issues[0].message;
// => "Invalid input"

// en 로케일 로드
z.config(z.locales.en());
z.string().safeParse(12).error?.issues[0].message;
// => "Invalid input: expected string, received number"
```

- 출처: .ref/zod/content/packages/mini.mdx

## 6. Core — 스키마 순회 (도구 빌더)

```ts
import * as z from "zod/v4/core";

function walk(_schema: z.$ZodType) {
  const schema = _schema as z.$ZodTypes;
  const def = schema._zod.def;

  switch (def.type) {
    case "string":
      // string 처리
      break;
    case "object":
      // object 처리, def.shape 접근
      break;
    case "array":
      // array 처리, def.element 접근
      break;
  }
}
```

- 출처: .ref/zod/content/packages/core.mdx

## 7. Core — 체크 순회

```ts
import * as z from "zod/v4/core";

const check = {} as z.$ZodChecks;
const def = check._zod.def;

switch (def.check) {
  case "less_than":
  case "greater_than":
    // 수치 비교 체크
    break;
  case "string_format":
    // 문자열 포맷 체크 (중첩 switch)
    const formatCheck = check as z.$ZodStringFormatChecks;
    switch (formatCheck._zod.def.format) {
      case "email":
      case "url":
        break;
    }
    break;
}
```

- 출처: .ref/zod/content/packages/core.mdx

## 8. Core — 문자열 포맷의 이중 역할

```ts
// 타입으로 사용 (독립 스키마)
z.email().parse("user@example.com");

// 체크로 사용 (기존 스키마에 부착)
z.string().check(z.email()).parse("user@example.com");

// 둘 다 동일하게 동작 — 포맷 클래스가 $ZodType + $ZodCheck 양쪽 구현
```

- 출처: .ref/zod/content/packages/core.mdx
