# Transform, Pipe & Codec — 예제

## 1. Transform — 기본

```ts
const castToString = z.transform((val) => String(val));

castToString.parse("asdf"); // => "asdf"
castToString.parse(123);    // => "123"
castToString.parse(true);   // => "true"
```

- 출처: .ref/zod/content/api.mdx#Transforms

## 2. Transform — 검증 + z.NEVER

```ts
const coercedInt = z.transform((val, ctx) => {
  try {
    return Number.parseInt(String(val));
  } catch (e) {
    ctx.issues.push({
      code: "custom",
      message: "Not a number",
      input: val,
    });
    return z.NEVER; // 타입 추론에 영향 없이 종료
  }
});
```

- 출처: .ref/zod/content/api.mdx#Transforms

## 3. Pipe + Transform

```ts
// 검증 후 변환
const stringToLength = z.string().pipe(z.transform(val => val.length));
stringToLength.parse("hello"); // => 5
```

- 출처: .ref/zod/content/api.mdx#Pipes

## 4. .transform() 편의 메서드 (Zod만)

```ts
const stringToLength = z.string().transform(val => val.length);
stringToLength.parse("hello"); // => 5

// async도 가능
const idToUser = z.string().transform(async (id) => {
  return db.getUserById(id);
});
const user = await idToUser.parseAsync("abc123");
```

- 출처: .ref/zod/content/api.mdx#.transform()

## 5. .preprocess() — 전처리 후 검증

```ts
const coercedInt = z.preprocess((val) => {
  if (typeof val === "string") return Number.parseInt(val);
  return val;
}, z.int());

coercedInt.parse("42"); // => 42
coercedInt.parse(42);   // => 42
```

- 출처: .ref/zod/content/api.mdx#.preprocess()

## 6. Codec — 기본 (양방향)

```ts
const stringToDate = z.codec(
  z.iso.datetime(),  // input schema
  z.date(),          // output schema
  {
    decode: (isoString) => new Date(isoString),
    encode: (date) => date.toISOString(),
  }
);

// 정방향
stringToDate.parse("2024-01-15T10:30:00.000Z");   // => Date (unknown 입력)
stringToDate.decode("2024-01-15T10:30:00.000Z");   // => Date (강타입 입력)

// 역방향
stringToDate.encode(new Date("2024-01-15"));       // => "2024-01-15T00:00:00.000Z"
```

- 출처: .ref/zod/content/codecs.mdx

## 7. Codec — parse vs decode 타입 차이

```ts
stringToDate.parse(12345);
// TS 에러 없음 (unknown 입력) → 런타임 실패

stringToDate.decode(12345);
// ❌ TS 에러: number는 string에 할당 불가

stringToDate.encode(12345);
// ❌ TS 에러: number는 Date에 할당 불가
```

- 출처: .ref/zod/content/codecs.mdx

## 8. Codec — 중첩 (composability)

```ts
const payloadSchema = z.object({
  startDate: stringToDate,
});

payloadSchema.decode({ startDate: "2024-01-15T10:30:00.000Z" });
// => { startDate: Date }

payloadSchema.encode({ startDate: new Date() });
// => { startDate: "2024-..." }
```

- 출처: .ref/zod/content/codecs.mdx

## 9. Codec — refinement는 양방향 실행

```ts
const schema = stringToDate.refine(
  (date) => date.getFullYear() >= 2000,
  "Must be this millennium"
);

schema.encode(new Date("2000-01-01")); // ✅
schema.encode(new Date("1999-01-01")); // ❌ "Must be this millennium"
```

- 출처: .ref/zod/content/codecs.mdx

## 10. Codec — stringbool 양방향

```ts
const strbool = z.stringbool();

strbool.decode("true");   // => true
strbool.decode("false");  // => false
strbool.encode(true);     // => "true"
strbool.encode(false);    // => "false"

// 커스텀 truthy/falsy → 첫 번째 요소가 encode 값
const custom = z.stringbool({ truthy: ["yes", "y"], falsy: ["no", "n"] });
custom.encode(true);   // => "yes"
custom.encode(false);  // => "no"
```

- 출처: .ref/zod/content/codecs.mdx

## 11. Transform은 encode 불가

```ts
const schema = z.string().transform(val => val.length);

schema.encode(1234);
// ❌ Error: Encountered unidirectional transform during encode: ZodTransform
// (ZodError가 아닌 일반 Error)
```

- 출처: .ref/zod/content/codecs.mdx

## 12. Default — 기본값

```ts
const defaultTuna = z.string().default("tuna");
defaultTuna.parse(undefined); // => "tuna" (short-circuit)

// 함수 전달: 매번 새로 실행
const randomDefault = z.number().default(Math.random);
randomDefault.parse(undefined); // => 0.441...
randomDefault.parse(undefined); // => 0.187...
```

- 출처: .ref/zod/content/api.mdx#Defaults

## 13. Prefault — 입력 타입 기본값

```ts
// prefault: 변환이 실행됨
const a = z.string().trim().toUpperCase().prefault("  tuna  ");
a.parse(undefined); // => "TUNA"

// default: short-circuit (변환 미실행)
const b = z.string().trim().toUpperCase().default("  tuna  ");
b.parse(undefined); // => "  tuna  "
```

- 출처: .ref/zod/content/api.mdx#Prefaults

## 14. Catch — 폴백값

```ts
const numberWithCatch = z.number().catch(42);

numberWithCatch.parse(5);      // => 5
numberWithCatch.parse("tuna"); // => 42 (검증 실패 → 폴백)

// 함수로 동적 폴백 + 에러 접근
const dynamicCatch = z.number().catch((ctx) => {
  ctx.error; // ZodError
  return Math.random();
});
```

- 출처: .ref/zod/content/api.mdx#Catch

## 15. Codec 레시피 — isoDatetimeToDate

```ts
const isoDatetimeToDate = z.codec(z.iso.datetime(), z.date(), {
  decode: (isoString) => new Date(isoString),
  encode: (date) => date.toISOString(),
});

isoDatetimeToDate.decode("2024-01-15T10:30:00.000Z"); // => Date
isoDatetimeToDate.encode(new Date("2024-01-15"));     // => "2024-01-15T00:00:00.000Z"
```

- 출처: .ref/zod/content/codecs.mdx

## 16. Codec 레시피 — jsonCodec

```ts
const jsonCodec = <T extends z.core.$ZodType>(schema: T) =>
  z.codec(z.string(), schema, {
    decode: (jsonString, ctx) => {
      try { return JSON.parse(jsonString); }
      catch (err: any) {
        ctx.issues.push({ code: "invalid_format", format: "json", input: jsonString, message: err.message });
        return z.NEVER;
      }
    },
    encode: (value) => JSON.stringify(value),
  });

const jsonToObj = jsonCodec(z.object({ name: z.string() }));
jsonToObj.decode('{"name":"Alice"}');  // => { name: "Alice" }
jsonToObj.encode({ name: "Bob" });     // => '{"name":"Bob"}'
```

- 출처: .ref/zod/content/codecs.mdx
