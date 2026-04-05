# Error Handling & Formatting — 예제

## 1. ZodError 기본 구조

```ts
const result = z.string().safeParse(12);
result.error.issues;
// [
//   {
//     expected: 'string',
//     code: 'invalid_type',
//     path: [],
//     message: 'Invalid input: expected string, received number'
//   }
// ]
```

- 출처: .ref/zod/content/error-customization.mdx

## 2. error param — 문자열

```ts
z.string("Not a string!").parse(12);
// ZodError: [{ message: 'Not a string!', code: 'invalid_type', ... }]

z.string().min(5, "Too short!");
z.uuid("Bad UUID!");
z.array(z.string(), "Not an array!");
```

- 출처: .ref/zod/content/error-customization.mdx

## 3. error param — 함수 (error map)

```ts
z.string({
  error: (iss) => iss.input === undefined
    ? "Field is required."
    : "Invalid input."
});

// 메서드별 추가 프로퍼티 활용
z.string().min(5, {
  error: (iss) => `Password must have ${iss.minimum} characters or more`,
});
```

- 출처: .ref/zod/content/error-customization.mdx

## 4. error map — 선택적 커스터마이즈

```ts
z.int64({
  error: (issue) => {
    if (issue.code === "too_big") {
      return { message: `Value must be <${issue.maximum}` };
    }
    return undefined; // 나머지는 기본 메시지 사용
  },
});
```

- 출처: .ref/zod/content/error-customization.mdx

## 5. Per-parse error customization

```ts
const schema = z.string();

schema.parse(12, {
  error: (iss) => {
    if (iss.code === "invalid_type") {
      return `invalid type, expected ${iss.expected}`;
    }
    if (iss.code === "too_small") {
      return `minimum is ${iss.minimum}`;
    }
  },
});
```

- 출처: .ref/zod/content/error-customization.mdx

## 6. 에러 우선순위 확인

```ts
const schema = z.string({ error: "highest priority" });

const result = schema.safeParse(12, {
  error: (iss) => "lower priority",
});

result.error.issues;
// [{ message: "highest priority", ... }]
// → 스키마 레벨이 per-parse보다 우선
```

- 출처: .ref/zod/content/error-customization.mdx

## 7. reportInput — 이슈에 입력값 포함

```ts
z.string().parse(12, { reportInput: true });
// ZodError: [{ code: "invalid_type", input: 12, ... }]
//                                     ^^^^^^^^ 포함됨
```

- 출처: .ref/zod/content/error-customization.mdx

## 8. Global error map

```ts
z.config({
  customError: (iss) => {
    if (iss.code === "invalid_type") {
      return `invalid type, expected ${iss.expected}`;
    }
  },
});
```

- 출처: .ref/zod/content/error-customization.mdx

## 9. 국제화 — 로케일 설정

```ts
import * as z from "zod";
import { ko } from "zod/locales";

z.config(ko()); // 한국어 에러 메시지

// 동적 로드
async function loadLocale(locale: string) {
  const { default: loc } = await import(`zod/v4/locales/${locale}.js`);
  z.config(loc());
}
await loadLocale("fr");
```

- 출처: .ref/zod/content/error-customization.mdx

## 10. z.treeifyError() — 중첩 트리

```ts
const schema = z.strictObject({
  username: z.string(),
  favoriteNumbers: z.array(z.number()),
});

const result = schema.safeParse({
  username: 1234,
  favoriteNumbers: [1234, "4567"],
  extraKey: 1234,
});

const tree = z.treeifyError(result.error);
// {
//   errors: ['Unrecognized key: "extraKey"'],
//   properties: {
//     username: { errors: ['Invalid input: expected string, received number'] },
//     favoriteNumbers: {
//       errors: [],
//       items: [undefined, { errors: ['Invalid input: expected number, received string'] }]
//     }
//   }
// }

tree.properties?.username?.errors;
// => ["Invalid input: expected string, received number"]

tree.properties?.favoriteNumbers?.items?.[1]?.errors;
// => ["Invalid input: expected number, received string"]
```

- 출처: .ref/zod/content/error-formatting.mdx

## 11. z.prettifyError() — 읽기 쉬운 문자열

```ts
const pretty = z.prettifyError(result.error);
// ✖ Unrecognized key: "extraKey"
// ✖ Invalid input: expected string, received number
//   → at username
// ✖ Invalid input: expected number, received string
//   → at favoriteNumbers[1]
```

- 출처: .ref/zod/content/error-formatting.mdx

## 12. z.flattenError() — 폼 검증용 평탄화

```ts
const flattened = z.flattenError(result.error);
// {
//   formErrors: ['Unrecognized key: "extraKey"'],
//   fieldErrors: {
//     username: ['Invalid input: expected string, received number'],
//     favoriteNumbers: ['Invalid input: expected number, received string']
//   }
// }

flattened.fieldErrors.username;
// => ['Invalid input: expected string, received number']
```

- 출처: .ref/zod/content/error-formatting.mdx
