# v3→v4 Migration & Breaking Changes — 예제

## 1. Error customization — message → error

```ts
// v3
z.string().min(5, { message: "Too short." });

// v4
z.string().min(5, { error: "Too short." });
```

- 출처: .ref/zod/content/v4/changelog.mdx

## 2. Error customization — required/invalid_type 대체

```ts
// v3
z.string({
  required_error: "This field is required",
  invalid_type_error: "Not a string",
});

// v4
z.string({
  error: (issue) => issue.input === undefined
    ? "This field is required"
    : "Not a string",
});
```

- 출처: .ref/zod/content/v4/changelog.mdx

## 3. Error customization — errorMap → error

```ts
// v3
z.string({
  errorMap: (issue, ctx) => {
    if (issue.code === "too_small") {
      return { message: `Value must be >${issue.minimum}` };
    }
    return { message: ctx.defaultError };
  },
});

// v4
z.string().min(5, {
  error: (issue) => {
    if (issue.code === "too_small") {
      return `Value must be >${issue.minimum}`;
    }
  },
});
```

- 출처: .ref/zod/content/v4/changelog.mdx

## 4. 우선순위 변경

```ts
const schema = z.string({ error: () => "Schema-level" });

// v3: "Contextual error" (per-parse가 높음)
// v4: "Schema-level" (schema-level이 높음)
schema.parse(12, { error: () => "Contextual error" });
```

- 출처: .ref/zod/content/v4/changelog.mdx

## 5. String 포맷 — 메서드 → 탑레벨 함수

```ts
// v3
z.string().email();
z.string().uuid();
z.string().ip();

// v4
z.email();
z.uuid();         // 더 엄격 (RFC 9562)
z.guid();         // 느슨한 UUID-like
z.ipv4();         // ip() 분리
z.ipv6();
```

- 출처: .ref/zod/content/v4/changelog.mdx

## 6. .default() 동작 변경

```ts
// v3: input 타입 기본값, 파싱 실행
z.string().transform(val => val.length).default("tuna");
// parse(undefined) => 4

// v4: output 타입 기본값, short-circuit
z.string().transform(val => val.length).default(0);
// parse(undefined) => 0

// v4에서 v3 동작 재현
z.string().transform(val => val.length).prefault("tuna");
// parse(undefined) => 4
```

- 출처: .ref/zod/content/v4/changelog.mdx

## 7. z.object() — optional 내 default 적용

```ts
const schema = z.object({
  a: z.string().default("tuna").optional(),
});

schema.parse({});
// v3: {}
// v4: { a: "tuna" }
```

- 출처: .ref/zod/content/v4/changelog.mdx

## 8. z.object() — strict/passthrough → 탑레벨

```ts
// v3
z.object({ name: z.string() }).strict();
z.object({ name: z.string() }).passthrough();

// v4
z.strictObject({ name: z.string() });
z.looseObject({ name: z.string() });
```

- 출처: .ref/zod/content/v4/changelog.mdx

## 9. z.nativeEnum() → z.enum()

```ts
enum Color { Red = "red", Green = "green" }

// v3
z.nativeEnum(Color);

// v4
z.enum(Color);
```

- 출처: .ref/zod/content/v4/changelog.mdx

## 10. z.record() — 단일 인자 삭제 + enum 전수 검사

```ts
// v3
z.record(z.string());                              // ✅
z.record(z.enum(["a", "b"]), z.number());           // { a?: number; b?: number }

// v4
z.record(z.string());                              // ❌
z.record(z.string(), z.string());                   // ✅
z.record(z.enum(["a", "b"]), z.number());           // { a: number; b: number } (전수 검사)
z.partialRecord(z.enum(["a", "b"]), z.number());    // { a?: number; b?: number }
```

- 출처: .ref/zod/content/v4/changelog.mdx

## 11. z.function() API 변경

```ts
// v3
z.function()
  .args(z.object({ name: z.string() }))
  .returns(z.string())
  .implement(input => `Hello ${input.name}`);

// v4
z.function({
  input: [z.object({ name: z.string() })],
  output: z.string(),
}).implement(input => `Hello ${input.name}`);
```

- 출처: .ref/zod/content/v4/changelog.mdx

## 12. .refine() — type predicate 무시

```ts
const schema = z.unknown().refine((val): val is string => typeof val === "string");

type T = z.infer<typeof schema>;
// v3: string
// v4: unknown (type predicate 무시)
```

- 출처: .ref/zod/content/v4/changelog.mdx

## 13. 내부 — ZodType 제네릭 간소화

```ts
// v3
class ZodType<Output, Def extends z.ZodTypeDef, Input = Output> {}

// v4
class ZodType<Output = unknown, Input = unknown> {}

// ZodTypeAny 불필요
function inferSchema<T extends z.ZodType>(schema: T): T {
  return schema;
}
inferSchema(z.string()); // z.ZodString
```

- 출처: .ref/zod/content/v4/changelog.mdx
