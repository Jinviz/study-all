# Union, Intersection & Discrimination — 예제

## 1. Union 기본

```ts
const stringOrNumber = z.union([z.string(), z.number()]);

stringOrNumber.parse("foo"); // ✅
stringOrNumber.parse(14);    // ✅
stringOrNumber.parse(true);  // ❌

stringOrNumber.options; // [ZodString, ZodNumber]
```

- 출처: .ref/zod/content/api.mdx#Unions

## 2. Exclusive Union (XOR) — 기본

```ts
const schema = z.xor([z.string(), z.number()]);

schema.parse("hello"); // ✅ (string만 매칭)
schema.parse(42);      // ✅ (number만 매칭)
schema.parse(true);    // ❌ (0개 매칭)
```

- 출처: .ref/zod/content/api.mdx#Exclusive-unions-XOR

## 3. XOR — 상호 배타 보장

```ts
const payment = z.xor([
  z.object({ type: z.literal("card"), cardNumber: z.string() }),
  z.object({ type: z.literal("bank"), accountNumber: z.string() }),
]);

payment.parse({ type: "card", cardNumber: "1234" }); // ✅
```

- 출처: .ref/zod/content/api.mdx#Exclusive-unions-XOR

## 4. XOR — 다중 매칭 실패

```ts
const overlapping = z.xor([z.string(), z.any()]);
overlapping.parse("hello"); // ❌ (string과 any 둘 다 매칭 → 실패)
```

- 출처: .ref/zod/content/api.mdx#Exclusive-unions-XOR

## 5. Discriminated Union — 기본

```ts
const MyResult = z.discriminatedUnion("status", [
  z.object({ status: z.literal("success"), data: z.string() }),
  z.object({ status: z.literal("failed"), error: z.string() }),
]);

MyResult.parse({ status: "success", data: "ok" }); // ✅
MyResult.parse({ status: "failed", error: "err" }); // ✅
```

- 출처: .ref/zod/content/api.mdx#Discriminated-unions

## 6. Discriminated Union — 중첩

```ts
const BaseError = { status: z.literal("failed"), message: z.string() };

const MyErrors = z.discriminatedUnion("code", [
  z.object({ ...BaseError, code: z.literal(400) }),
  z.object({ ...BaseError, code: z.literal(401) }),
  z.object({ ...BaseError, code: z.literal(500) }),
]);

// 상위 레벨: status로 분기, 하위 레벨: code로 분기
const MyResult = z.discriminatedUnion("status", [
  z.object({ status: z.literal("success"), data: z.string() }),
  MyErrors,
]);
```

- 출처: .ref/zod/content/api.mdx#Discriminated-unions

## 7. Intersection — 타입 교차

```ts
const a = z.union([z.number(), z.string()]);
const b = z.union([z.number(), z.boolean()]);
const c = z.intersection(a, b);

type C = z.infer<typeof c>; // number (교집합)
```

- 출처: .ref/zod/content/api.mdx#Intersections

## 8. Intersection — 객체 합성

```ts
const Person = z.object({ name: z.string() });
const Employee = z.object({ role: z.string() });

const EmployedPerson = z.intersection(Person, Employee);
type EmployedPerson = z.infer<typeof EmployedPerson>;
// { name: string } & { role: string }

// ⚠️ 객체 합성 시에는 .extend() 또는 spread가 더 나음
// intersection은 pick/omit 등 object 메서드 사용 불가
const Better = Person.extend({ role: z.string() });
```

- 출처: .ref/zod/content/api.mdx#Intersections
