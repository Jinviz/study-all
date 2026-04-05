# Collections & Special Types — 예제

## 1. Record — 기본

```ts
const IdCache = z.record(z.string(), z.string());
type IdCache = z.infer<typeof IdCache>; // Record<string, string>

IdCache.parse({
  carlotta: "77d2586b-...",
  jimmie: "77d2586b-...",
}); // ✅
```

- 출처: .ref/zod/content/api.mdx#z.record

## 2. Record — enum 키 (전수 검사)

```ts
const Keys = z.enum(["id", "name", "email"]);
const Person = z.record(Keys, z.string());
// { id: string; name: string; email: string }

Person.parse({ id: "1", name: "Kim" }); // ❌ email 누락
Person.parse({ id: "1", name: "Kim", email: "a@b.c" }); // ✅
```

- 출처: .ref/zod/content/api.mdx#z.record

## 3. Record — 숫자 키 (v4.2)

```ts
const numberKeys = z.record(z.number(), z.string());
numberKeys.parse({
  1: "one",      // ✅
  "1.5": "ok",   // ✅
  abc: "one",    // ❌
});

// 수치 제약도 가능
const intKeys = z.record(z.int().min(0).max(10), z.string());
intKeys.parse({ 0: "zero", 12: "twelve" }); // 12 ❌
```

- 출처: .ref/zod/content/api.mdx#z.record

## 4. partialRecord — 부분 레코드

```ts
const Keys = z.enum(["id", "name", "email"]);
const Person = z.partialRecord(Keys, z.string());
// { id?: string; name?: string; email?: string }

Person.parse({ id: "1" }); // ✅ (나머지 키 없어도 통과)
```

- 출처: .ref/zod/content/api.mdx#z.partialRecord

## 5. looseRecord — 패턴 프로퍼티 모델링

```ts
const schema = z
  .object({ name: z.string() })
  .and(z.looseRecord(z.string().regex(/_phone$/), z.e164()));

schema.parse({
  name: "John",
  home_phone: "+12345678900",  // ✅ _phone 패턴 매칭 → e164 검증
  work_phone: "+12345678900",  // ✅
});
```

- 출처: .ref/zod/content/api.mdx#z.looseRecord

## 6. Map

```ts
const StringNumberMap = z.map(z.string(), z.number());
type StringNumberMap = z.infer<typeof StringNumberMap>; // Map<string, number>

const myMap = new Map([["one", 1], ["two", 2]]);
StringNumberMap.parse(myMap); // ✅
```

- 출처: .ref/zod/content/api.mdx#Maps

## 7. Set — 크기 제약

```ts
const NumberSet = z.set(z.number());

const mySet = new Set([1, 2, 3]);
NumberSet.parse(mySet); // ✅

z.set(z.string()).min(5);  // 5개 이상
z.set(z.string()).max(5);  // 5개 이하
z.set(z.string()).size(5); // 정확히 5개
```

- 출처: .ref/zod/content/api.mdx#Sets

## 8. File — 크기·MIME 제한

```ts
const fileSchema = z.file();

fileSchema.min(10_000);                         // 최소 10KB
fileSchema.max(1_000_000);                      // 최대 1MB
fileSchema.mime("image/png");                   // PNG만
fileSchema.mime(["image/png", "image/jpeg"]);   // PNG 또는 JPEG
```

- 출처: .ref/zod/content/api.mdx#Files

## 9. Instanceof + property

```ts
class Test { name: string = "test"; }

z.instanceof(Test).parse(new Test());    // ✅
z.instanceof(Test).parse("whatever");   // ❌

// 프로퍼티 추가 검증
const httpsUrl = z.instanceof(URL).check(
  z.property("protocol", z.literal("https:" as string, "Only HTTPS allowed"))
);

httpsUrl.parse(new URL("https://example.com")); // ✅
httpsUrl.parse(new URL("http://example.com"));  // ❌
```

- 출처: .ref/zod/content/api.mdx#Instanceof

## 10. Optional / Nullable / Nullish

```ts
// optional: undefined 허용
const opt = z.string().optional();     // string | undefined
opt.unwrap(); // ZodString

// nullable: null 허용
const nul = z.string().nullable();     // string | null
nul.unwrap(); // ZodString

// nullish: null | undefined 모두
const ns = z.nullish(z.string());      // string | null | undefined
```

- 출처: .ref/zod/content/api.mdx#Optionals, #Nullables, #Nullish

## 11. Unknown / Any / Never

```ts
z.unknown().parse("anything");   // ✅ 타입: unknown
z.any().parse("anything");       // ✅ 타입: any
z.never().parse("anything");     // ❌ 항상 실패
```

- 출처: .ref/zod/content/api.mdx#Unknown, #Never

## 12. JSON

```ts
const jsonSchema = z.json();

jsonSchema.parse("hello");                          // ✅
jsonSchema.parse(42);                               // ✅
jsonSchema.parse({ a: [1, "two", null, true] });    // ✅
jsonSchema.parse(undefined);                        // ❌
jsonSchema.parse(new Date());                       // ❌
```

- 출처: .ref/zod/content/api.mdx#JSON
