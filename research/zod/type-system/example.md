# Type Inference & Branding — 예제

## 1. 타입 추론 — infer / input / output

```ts
const schema = z.string().transform(val => val.length);

type Input = z.input<typeof schema>;   // string
type Output = z.output<typeof schema>; // number
type Infer = z.infer<typeof schema>;   // number (= output)
```

- 출처: .ref/zod/content/api.mdx

## 2. Branded Types — 기본

```ts
type Cat = { name: string };
type Dog = { name: string };
const pluto: Dog = { name: "pluto" };
const simba: Cat = pluto; // ✅ 구조적 타입: 동일 구조면 할당 가능

// 브랜드로 차단
const CatSchema = z.object({ name: z.string() }).brand<"Cat">();
const DogSchema = z.object({ name: z.string() }).brand<"Dog">();

type BrandedCat = z.infer<typeof CatSchema>; // { name: string } & z.$brand<"Cat">
type BrandedDog = z.infer<typeof DogSchema>; // { name: string } & z.$brand<"Dog">

const dog = DogSchema.parse({ name: "pluto" });
const cat: BrandedCat = dog; // ❌ 할당 불가
```

- 출처: .ref/zod/content/api.mdx#Branded-types

## 3. Branded Types — 방향 제어 (v4.2+)

```ts
const USD = z.string().brand<"USD">();
type USDOutput = z.output<typeof USD>; // string & z.$brand<"USD">
type USDInput = z.input<typeof USD>;   // string (브랜드 없음)

// 방향 지정
z.string().brand<"Cat", "in">();    // output만 브랜드 (기본)
z.string().brand<"Cat", "out">();   // input만 브랜드
z.string().brand<"Cat", "inout">(); // 양쪽 모두 브랜드
```

- 출처: .ref/zod/content/api.mdx#Branded-types

## 4. Readonly — 불변 객체

```ts
const ReadonlyUser = z.object({ name: z.string() }).readonly();
type ReadonlyUser = z.infer<typeof ReadonlyUser>;
// Readonly<{ name: string }>

const result = ReadonlyUser.parse({ name: "fido" });
result.name = "simba"; // ❌ TypeError (Object.freeze)
```

- 출처: .ref/zod/content/api.mdx#Readonly

## 5. Readonly — 다양한 타입

```ts
z.object({ name: z.string() }).readonly();          // { readonly name: string }
z.array(z.string()).readonly();                      // readonly string[]
z.tuple([z.string(), z.number()]).readonly();        // readonly [string, number]
z.map(z.string(), z.date()).readonly();              // ReadonlyMap<string, Date>
z.set(z.string()).readonly();                        // ReadonlySet<string>
```

- 출처: .ref/zod/content/api.mdx#Readonly

## 6. Functions — 검증 함수 스키마

```ts
const MyFunction = z.function({
  input: [z.string()],
  output: z.number(),
});

type MyFunction = z.infer<typeof MyFunction>;
// (input: string) => number

const computeTrimmedLength = MyFunction.implement((input) => {
  return input.trim().length;
});

computeTrimmedLength("sandwich"); // => 8
computeTrimmedLength(42);         // ❌ ZodError
```

- 출처: .ref/zod/content/api.mdx#Functions

## 7. Functions — async 구현

```ts
const MyFunction = z.function({ input: [z.string()] });

const asyncFn = MyFunction.implementAsync(async (input) => {
  return input.trim().length;
});

await asyncFn("sandwich"); // => Promise<8>
```

- 출처: .ref/zod/content/api.mdx#Functions

## 8. Custom — 임의 타입 스키마

```ts
const px = z.custom<`${number}px`>((val) => {
  return typeof val === "string" ? /^\d+px$/.test(val) : false;
});

type px = z.infer<typeof px>; // `${number}px`

px.parse("42px"); // ✅ "42px"
px.parse("42vw"); // ❌ throws

// ⚠️ 검증 함수 미제공 시 모든 값 허용
z.custom<{ arg: string }>(); // 위험!
```

- 출처: .ref/zod/content/api.mdx#Custom

## 9. Apply — 재사용 가능한 체크 합성

```ts
function setCommonNumberChecks<T extends z.ZodNumber>(schema: T) {
  return schema.min(0).max(100);
}

const schema = z.number()
  .apply(setCommonNumberChecks)
  .nullable();

schema.parse(0);    // => 0
schema.parse(-1);   // ❌
schema.parse(101);  // ❌
schema.parse(null); // => null
```

- 출처: .ref/zod/content/api.mdx#Apply
