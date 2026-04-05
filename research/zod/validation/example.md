# Validation & Refinement — 예제

## 1. refine — 기본

```ts
const myString = z.string().refine((val) => val.length <= 255);

myString.parse("hello"); // ✅
myString.parse("a".repeat(256)); // ❌ code: "custom"
```

- 출처: .ref/zod/content/api.mdx#.refine()

## 2. refine — error 메시지

```ts
const myString = z.string().refine((val) => val.length > 8, {
  error: "Too short!",
});
```

- 출처: .ref/zod/content/api.mdx#.refine()

## 3. refine — continuable (기본 동작)

```ts
const myString = z.string()
  .refine((val) => val.length > 8, { error: "Too short!" })
  .refine((val) => val === val.toLowerCase(), { error: "Must be lowercase" });

const result = myString.safeParse("OH NO");
result.error?.issues;
// [
//   { code: "custom", message: "Too short!" },
//   { code: "custom", message: "Must be lowercase" }
// ]
// → 두 에러 모두 수집됨
```

- 출처: .ref/zod/content/api.mdx#.refine()

## 4. refine — abort (즉시 중단)

```ts
const myString = z.string()
  .refine((val) => val.length > 8, { error: "Too short!", abort: true })
  .refine((val) => val === val.toLowerCase(), { error: "Must be lowercase" });

const result = myString.safeParse("OH NO");
result.error?.issues;
// [{ code: "custom", message: "Too short!" }]
// → 첫 번째 실패 후 중단, 두 번째 미실행
```

- 출처: .ref/zod/content/api.mdx#.refine()

## 5. refine — path (에러 귀속 필드 지정)

```ts
const passwordForm = z
  .object({
    password: z.string(),
    confirm: z.string(),
  })
  .refine((data) => data.password === data.confirm, {
    message: "Passwords don't match",
    path: ["confirm"],
  });

const result = passwordForm.safeParse({ password: "asdf", confirm: "qwer" });
result.error.issues;
// [{ code: "custom", path: ["confirm"], message: "Passwords don't match" }]
```

- 출처: .ref/zod/content/api.mdx#.refine()

## 6. refine — when (조건부 실행)

```ts
const schema = z
  .object({
    password: z.string().min(8),
    confirmPassword: z.string(),
    anotherField: z.string(),
  })
  .refine((data) => data.password === data.confirmPassword, {
    message: "Passwords do not match",
    path: ["confirmPassword"],
    // password와 confirmPassword가 유효할 때만 실행
    when(payload) {
      return schema
        .pick({ password: true, confirmPassword: true })
        .safeParse(payload.value).success;
    },
  });

// anotherField 에러가 있어도 비밀번호 확인 체크는 독립적으로 실행됨
schema.parse({
  password: "asdf",
  confirmPassword: "asdf",
  anotherField: 1234, // ❌ 이 에러가 password 체크를 차단하지 않음
});
```

- 출처: .ref/zod/content/api.mdx#.refine()

## 7. 비동기 refinement

```ts
const userId = z.string().refine(async (id) => {
  // DB에서 ID 존재 여부 확인
  return true;
});

// 반드시 parseAsync 사용
const result = await userId.parseAsync("abc123");
```

- 출처: .ref/zod/content/api.mdx#.refine()

## 8. superRefine — 다중 이슈 + 커스텀 코드

```ts
const UniqueStringArray = z.array(z.string()).superRefine((val, ctx) => {
  if (val.length > 3) {
    ctx.addIssue({
      code: "too_big",
      maximum: 3,
      origin: "array",
      inclusive: true,
      message: "Too many items",
      input: val,
    });
  }

  if (val.length !== new Set(val).size) {
    ctx.addIssue({
      code: "custom",
      message: "No duplicates allowed.",
      input: val,
    });
  }
});
```

- 출처: .ref/zod/content/api.mdx#.superRefine()

## 9. .check() — 저수준 API

```ts
const UniqueStringArray = z.array(z.string()).check((ctx) => {
  if (ctx.value.length > 3) {
    ctx.issues.push({
      code: "too_big",
      maximum: 3,
      origin: "array",
      inclusive: true,
      message: "Too many items",
      input: ctx.value,
    });
  }

  if (ctx.value.length !== new Set(ctx.value).size) {
    ctx.issues.push({
      code: "custom",
      message: "No duplicates allowed.",
      input: ctx.value,
      continue: true, // continuable로 설정 (기본: false)
    });
  }
});
```

- 출처: .ref/zod/content/api.mdx#.check()
