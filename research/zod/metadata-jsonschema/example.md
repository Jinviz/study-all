# Metadata, Registry & JSON Schema — 예제

## 1. Registry — 기본 CRUD

```ts
const myRegistry = z.registry<{ description: string }>();
const mySchema = z.string();

myRegistry.add(mySchema, { description: "A cool schema!" });
myRegistry.has(mySchema);  // => true
myRegistry.get(mySchema);  // => { description: "A cool schema!" }
myRegistry.remove(mySchema);
myRegistry.clear();
```

- 출처: .ref/zod/content/metadata.mdx

## 2. .register() — 인라인 메타데이터

```ts
const mySchema = z.object({
  name: z.string().register(myRegistry, { description: "The user's name" }),
  age: z.number().register(myRegistry, { description: "The user's age" }),
});
```

- 출처: .ref/zod/content/metadata.mdx

## 3. .meta() — globalRegistry 편의 메서드

```ts
const emailSchema = z.email().meta({
  id: "email_address",
  title: "Email address",
  description: "Please enter a valid email address",
});

emailSchema.meta();
// => { id: "email_address", title: "Email address", ... }
```

- 출처: .ref/zod/content/metadata.mdx

## 4. .meta() — 인스턴스 주의

```ts
const A = z.string().meta({ description: "A cool string" });
A.meta(); // => { description: "A cool string" }

const B = A.refine(_ => true);
B.meta(); // => undefined  (새 인스턴스이므로 메타데이터 사라짐)
```

- 출처: .ref/zod/content/metadata.mdx

## 5. GlobalMeta 확장 (declaration merging)

```ts
// zod.d.ts
declare module "zod" {
  interface GlobalMeta {
    examples?: unknown[];
  }
}
export {}

// 사용
z.email().register(z.globalRegistry, {
  id: "email",
  examples: ["first.last@example.com"],
});
```

- 출처: .ref/zod/content/metadata.mdx

## 6. 커스텀 Registry — 추론 타입 참조

```ts
type MyMeta = { examples: z.$output[] };
const myRegistry = z.registry<MyMeta>();

myRegistry.add(z.string(), { examples: ["hello", "world"] }); // ✅
myRegistry.add(z.number(), { examples: [1, 2, 3] });          // ✅
myRegistry.add(z.number(), { examples: ["oops"] });            // ❌ 타입 에러
```

- 출처: .ref/zod/content/metadata.mdx

## 7. 커스텀 Registry — 스키마 타입 제한

```ts
const stringOnly = z.registry<{ description: string }, z.ZodString>();

stringOnly.add(z.string(), { description: "OK" });  // ✅
stringOnly.add(z.number(), { description: "Nope" }); // ❌ ZodNumber 불가
```

- 출처: .ref/zod/content/metadata.mdx

## 8. z.toJSONSchema() — 기본

```ts
const schema = z.object({ name: z.string(), age: z.number() });

z.toJSONSchema(schema);
// => {
//   type: 'object',
//   properties: { name: { type: 'string' }, age: { type: 'number' } },
//   required: ['name', 'age'],
//   additionalProperties: false,
// }
```

- 출처: .ref/zod/content/json-schema.mdx

## 9. z.toJSONSchema() — io 옵션

```ts
const mySchema = z.string().transform(val => val.length).pipe(z.number());

z.toJSONSchema(mySchema);                   // => { type: "number" } (output)
z.toJSONSchema(mySchema, { io: "input" });  // => { type: "string" } (input)
```

- 출처: .ref/zod/content/json-schema.mdx

## 10. z.toJSONSchema() — metadata + meta()

```ts
const emailSchema = z.string().meta({
  title: "Email address",
  description: "Your email address",
});

z.toJSONSchema(emailSchema);
// => { type: "string", title: "Email address", description: "Your email address" }
```

- 출처: .ref/zod/content/json-schema.mdx

## 11. z.toJSONSchema() — unrepresentable + override

```ts
// z.date()를 ISO datetime string으로 변환
z.toJSONSchema(z.date(), {
  unrepresentable: "any",
  override: (ctx) => {
    if (ctx.zodSchema._zod.def.type === "date") {
      ctx.jsonSchema.type = "string";
      ctx.jsonSchema.format = "date-time";
    }
  },
});
// => { type: "string", format: "date-time" }
```

- 출처: .ref/zod/content/json-schema.mdx

## 12. z.toJSONSchema() — 순환 참조

```ts
const User = z.object({
  name: z.string(),
  get friend() { return User; },
});

z.toJSONSchema(User);
// => {
//   type: 'object',
//   properties: { name: { type: 'string' }, friend: { '$ref': '#' } },
//   required: ['name', 'friend'],
//   additionalProperties: false,
// }
```

- 출처: .ref/zod/content/json-schema.mdx

## 13. Registry 기반 다중 스키마 → JSON Schema

```ts
z.globalRegistry.add(User, { id: "User" });
z.globalRegistry.add(Post, { id: "Post" });

z.toJSONSchema(z.globalRegistry);
// => {
//   schemas: {
//     User: { id: 'User', type: 'object', properties: { ..., posts: { type: 'array', items: { '$ref': 'Post' } } }, ... },
//     Post: { id: 'Post', type: 'object', properties: { ..., author: { '$ref': 'User' } }, ... },
//   }
// }

// 절대 URI 생성
z.toJSONSchema(z.globalRegistry, {
  uri: (id) => `https://example.com/${id}.json`,
});
// posts.items.$ref → "https://example.com/Post.json"
```

- 출처: .ref/zod/content/json-schema.mdx

## 14. z.fromJSONSchema() — JSON Schema → Zod (실험적)

```ts
const jsonSchema = {
  type: "object",
  properties: { name: { type: "string" }, age: { type: "number" } },
  required: ["name", "age"],
};

const zodSchema = z.fromJSONSchema(jsonSchema);
zodSchema.parse({ name: "Kim", age: 30 }); // ✅
```

- 출처: .ref/zod/content/json-schema.mdx
