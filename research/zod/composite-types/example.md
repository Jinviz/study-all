# Composite Types — 예제

## 1. Object 기본 — 정의 및 미인식 키 strip

```ts
const Person = z.object({
  name: z.string(),
  age: z.number(),
});

type Person = z.infer<typeof Person>;
// { name: string; age: number }

Person.parse({ name: "Kim", age: 30, extra: true });
// => { name: "Kim", age: 30 }  (extra 제거됨)
```

- 출처: .ref/zod/content/api.mdx#Objects

## 2. Optional 프로퍼티

```ts
const Dog = z.object({
  name: z.string(),
  age: z.number().optional(),
});

Dog.parse({ name: "Yeller" }); // ✅ age 없어도 통과
```

- 출처: .ref/zod/content/api.mdx#Objects

## 3. strictObject — 미인식 키 에러

```ts
const StrictDog = z.strictObject({
  name: z.string(),
});

StrictDog.parse({ name: "Yeller", extraKey: true });
// ❌ throws (미인식 키 거부)
```

- 출처: .ref/zod/content/api.mdx#z.strictObject

## 4. looseObject — 미인식 키 통과

```ts
const LooseDog = z.looseObject({
  name: z.string(),
});

LooseDog.parse({ name: "Yeller", extraKey: true });
// => { name: "Yeller", extraKey: true }
```

- 출처: .ref/zod/content/api.mdx#z.looseObject

## 5. Catchall — 미인식 키 검증

```ts
const DogWithStrings = z.object({
  name: z.string(),
  age: z.number().optional(),
}).catchall(z.string());

DogWithStrings.parse({ name: "Yeller", extraKey: "ok" });  // ✅
DogWithStrings.parse({ name: "Yeller", extraKey: 42 });    // ❌ (string 아님)
```

- 출처: .ref/zod/content/api.mdx#.catchall()

## 6. Shape 접근

```ts
Dog.shape.name;  // => ZodString
Dog.shape.age;   // => ZodOptional<ZodNumber>
```

- 출처: .ref/zod/content/api.mdx#.shape

## 7. Keyof — 키를 Enum으로

```ts
const keySchema = Dog.keyof();
// => ZodEnum<["name", "age"]>

keySchema.parse("name"); // ✅
keySchema.parse("foo");  // ❌
```

- 출처: .ref/zod/content/api.mdx#.keyof()

## 8. Extend — 필드 추가

```ts
const DogWithBreed = Dog.extend({
  breed: z.string(),
});
// { name: string; age?: number; breed: string }
```

- 출처: .ref/zod/content/api.mdx#.extend()

## 9. Extend — spread 대안 (권장)

```ts
// 여러 스키마 합성 + strictness 변경
const DogWithBreed = z.strictObject({
  ...Animal.shape,
  ...Pet.shape,
  breed: z.string(),
});
```

- 출처: .ref/zod/content/api.mdx#.extend()

## 10. SafeExtend — 타입 안전 확장

```ts
z.object({ a: z.string() }).safeExtend({ a: z.string().min(5) }); // ✅ (좁히기)
z.object({ a: z.string() }).safeExtend({ a: z.any() });           // ✅ (넓히기)
z.object({ a: z.string() }).safeExtend({ a: z.number() });        // ❌ 타입 에러
```

- 출처: .ref/zod/content/api.mdx#.safeExtend()

## 11. SafeExtend — refinement 상속

```ts
const Base = z.object({
  a: z.string(),
  b: z.string(),
}).refine(user => user.a === user.b);

// Extended는 Base의 refinement를 상속
const Extended = Base.safeExtend({
  a: z.string().min(10),
});
```

- 출처: .ref/zod/content/api.mdx#.safeExtend()

## 12. Pick / Omit

```ts
const Recipe = z.object({
  title: z.string(),
  description: z.string().optional(),
  ingredients: z.array(z.string()),
});

const JustTheTitle = Recipe.pick({ title: true });
// { title: string }

const NoDescription = Recipe.omit({ description: true });
// { title: string; ingredients: string[] }
```

- 출처: .ref/zod/content/api.mdx#.pick(), #.omit()

## 13. Partial — 전체 / 부분

```ts
// 전체 optional
const PartialRecipe = Recipe.partial();
// { title?: string; description?: string; ingredients?: string[] }

// 특정 키만 optional
const OptionalIngredients = Recipe.partial({ ingredients: true });
// { title: string; description?: string; ingredients?: string[] }
```

- 출처: .ref/zod/content/api.mdx#.partial()

## 14. Required — 전체 / 부분

```ts
// 전체 required
const RequiredRecipe = Recipe.required();
// { title: string; description: string; ingredients: string[] }

// 특정 키만 required
const RequiredDesc = Recipe.required({ description: true });
// { title: string; description: string; ingredients: string[] }
```

- 출처: .ref/zod/content/api.mdx#.required()

## 15. Recursive Objects — 자기 참조

```ts
const Category = z.object({
  name: z.string(),
  get subcategories() {
    return z.array(Category);
  },
});

type Category = z.infer<typeof Category>;
// { name: string; subcategories: Category[] }
```

- 출처: .ref/zod/content/api.mdx#Recursive-objects

## 16. Recursive Objects — 상호 재귀

```ts
const User = z.object({
  email: z.email(),
  get posts() {
    return z.array(Post);
  },
});

const Post = z.object({
  title: z.string(),
  get author() {
    return User;
  },
});
```

- 출처: .ref/zod/content/api.mdx#Recursive-objects

## 17. Circularity Error 해결 — 타입 어노테이션

```ts
// ❌ 에러 발생
const Activity = z.object({
  name: z.string(),
  get subactivities() { // implicitly has return type 'any'
    return z.nullable(z.array(Activity));
  },
});

// ✅ 명시적 반환 타입으로 해결
const Activity = z.object({
  name: z.string(),
  get subactivities(): z.ZodNullable<z.ZodArray<typeof Activity>> {
    return z.nullable(z.array(Activity));
  },
});
```

- 출처: .ref/zod/content/api.mdx#Circularity-errors

## 18. Array — 정의 및 검증

```ts
const stringArray = z.array(z.string());
// 또는
const stringArray2 = z.string().array(); // Zod만

stringArray.unwrap(); // => ZodString (요소 스키마)

z.array(z.string()).min(5);    // 5개 이상
z.array(z.string()).max(5);    // 5개 이하
z.array(z.string()).length(5); // 정확히 5개
```

- 출처: .ref/zod/content/api.mdx#Arrays

## 19. Tuple — 고정 길이 + variadic

```ts
// 고정 길이
const MyTuple = z.tuple([z.string(), z.number(), z.boolean()]);
type MyTuple = z.infer<typeof MyTuple>;
// [string, number, boolean]

// variadic rest
const variadicTuple = z.tuple([z.string()], z.number());
// [string, ...number[]]
```

- 출처: .ref/zod/content/api.mdx#Tuples
