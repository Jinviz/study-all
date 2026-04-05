# Zod Patterns Reference

research/zod/ 11개 주제에서 추출한 코드 작성 패턴. Zod v4 기준.

## Table of Contents

1. [Schema 설계](#schema-설계)
2. [Object & Composite](#object--composite)
3. [Union & Discrimination](#union--discrimination)
4. [Validation & Refinement](#validation--refinement)
5. [Transform & Pipe & Codec](#transform--pipe--codec)
6. [Error Handling](#error-handling)
7. [Type System & Branding](#type-system--branding)
8. [JSON Schema & Metadata](#json-schema--metadata)
9. [Packages & Architecture](#packages--architecture)
10. [v3 to v4 Migration](#v3-to-v4-migration)

---

## Schema 설계

**DO:**
- 문자열 포맷 검증은 탑레벨 함수 사용: `z.email()`, `z.uuid()`, `z.url()` 등 (v4).
- boolean 강제 변환이 필요하면 `z.coerce.boolean()` 대신 `z.stringbool()` 사용. truthy/falsy 기반 변환의 오류(`"false"` -> `true`) 방지.
- 정밀한 변환이 필요하면 `z.coerce` 대신 `z.transform()` 또는 `z.pipe()` 사용.
- enum 정의 시 배열을 직접 전달하거나 `as const` 사용: `z.enum(["a", "b"])` 또는 `z.enum(arr as const)`.
- TS enum은 `z.enum(TsEnum)` 직접 전달 (v4에서 `z.nativeEnum` 대체).
- `z.int()`로 safe integer 범위 내 정수 검증. `z.int32()`로 int32 범위 제한.
- 커스텀 문자열 포맷은 `z.stringFormat(name, validator)` 사용. refinement보다 구체적인 에러 정보 제공.
- 타입 안전 템플릿 문자열은 `z.templateLiteral([...parts])` 사용: `z.templateLiteral([z.number(), "px"])` → `` `${number}px` ``. CSS 단위, 접두사 패턴 등에 유용.
- enum에서 특정 값을 제외/추출: `.exclude(["a"])` / `.extract(["b", "c"])` 사용 (Zod만, Mini 미지원).

**DON'T:**
- `z.string().email()` 형태를 쓰지 않는다 (v4 deprecated). `z.email()` 사용.
- `z.coerce.boolean()`으로 문자열 "false"를 false로 변환하려 하지 않는다. truthy/falsy 기반이므로 `"false"` -> `true`.
- enum 배열을 변수로 선언하면 타입 추론 실패. 직접 전달 또는 `as const` 필수.
- `z.number()`에 `Infinity`/`-Infinity`를 유효값으로 기대하지 않는다 (v4 거부).
- `z.templateLiteral()`에 `string | number | bigint | boolean | null | undefined`에 할당 불가한 스키마를 넣지 않는다.

---

## Object & Composite

**DO:**
- 외부 입력 정제: `z.object()` (기본, 미인식 키 strip).
- 엄격한 API 검증: `z.strictObject()` (미인식 키 에러).
- 프록시/포워딩: `z.looseObject()` (미인식 키 통과).
- 대형 스키마 합성은 spread 사용: `z.object({ ...A.shape, ...B.shape })`. tsc 효율적.
- `.safeExtend()` 사용: 기존 키를 비할당 타입으로 덮어쓰기 방지 + refinement 유지.
- 재귀 스키마는 getter 기반으로 정의: `get subcategories() { return z.array(Category) }`.
- 재귀 타입에서 TS 에러 발생 시 getter에 명시적 반환 타입 어노테이션 추가.
- enum 키 record는 전수 검사가 기본. 부분 레코드는 `z.partialRecord()` 사용.

**DON'T:**
- `.extend()` 체이닝을 대형 스키마에서 반복하지 않는다. tsc 비용 2차 증가.
- `z.record(z.string())`처럼 단일 인자를 쓰지 않는다 (v4). `z.record(z.string(), z.string())` 필수.
- 재귀 스키마에 순환 데이터를 전달하지 않는다. 무한 루프 발생.
- `.strict()`, `.passthrough()`, `.strip()`, `.merge()`, `.deepPartial()`을 쓰지 않는다 (v4 deprecated).

---

## Union & Discrimination

**DO:**
- 공통 판별 키가 있는 객체 유니온에 `z.discriminatedUnion()` 사용. 일반 union보다 파싱 효율적.
- 상호 배타적 옵션은 `z.xor()` 사용 (정확히 하나만 매칭).
- 객체 필드 합성은 `.extend()` 또는 spread 사용. `z.intersection()`보다 권장.

**DON'T:**
- 객체 합성에 `z.intersection()` 남용하지 않는다. `ZodIntersection` 인스턴스는 `pick`, `omit` 등 object 메서드 사용 불가.
- `z.union()` 옵션 순서를 무시하지 않는다. 순서 의존적 — 앞의 옵션이 먼저 매칭.

---

## Validation & Refinement

**DO:**
- 단순 true/false 검증: `.refine()`.
- 다중 이슈, 커스텀 코드: `.superRefine()`.
- 최대 제어, 성능 최적화: `.check()`.
- 비동기 refinement 사용 시 `.parseAsync()` / `z.parseAsync()` 필수.
- 교차 필드 검증에서 `path` 옵션으로 에러를 특정 필드에 귀속.
- `abort: true`로 해당 체크 실패 시 이후 체크 즉시 중단.

**DON'T:**
- `.refine()` 콜백에서 예외를 던지지 않는다. Zod가 catch하지 않음. falsy 반환으로 실패를 알린다.
- `when` 옵션을 남용하지 않는다. refinement 내부에서 잡히지 않는 에러 위험.
- 비동기 refinement를 `.parse()`(동기)에서 쓰지 않는다. 에러 발생.

---

## Transform & Pipe & Codec

**DO:**
- 검증 -> 변환 체인: `schema.transform(val => ...)` 또는 `schema.pipe(z.transform(...))`.
- 양방향 변환(직렬화/역직렬화): `z.codec(inputSchema, outputSchema, { decode, encode })`.
- `undefined` 입력 기본값: `.default(value)` (output 타입, short-circuit).
- 기본값도 파싱해야 하면: `.prefault(value)` (input 타입, 파싱 실행).
- 검증 실패 폴백: `.catch(value)`.
- 빌트인 codec 레시피 활용: `stringToNumber`, `isoDatetimeToDate`, `jsonCodec` 등.

**DON'T:**
- `z.transform()` 콜백에서 예외를 던지지 않는다. `ctx.issues.push()` 후 `z.NEVER` 반환.
- Transform이 포함된 스키마에서 `.encode()`를 쓰지 않는다. 런타임 에러 (ZodError 아님).
- `.default()`가 파싱을 건너뛴다는 것을 잊지 않는다. 변환이 필요하면 `.prefault()` 사용.

---

## Error Handling

**DO:**
- 스키마 레벨 에러 커스터마이즈: `z.string({ error: "Bad!" })` 또는 함수: `{ error: (iss) => "..." }`.
- 폼 검증: `z.flattenError(error)` -> `{ formErrors, fieldErrors }`.
- 중첩 스키마: `z.treeifyError(error)` -> 트리 구조.
- 디버깅/로깅: `z.prettifyError(error)`.
- 한국어 로케일: `z.config(z.locales.ko())`.
- 에러 우선순위: Schema-level > Per-parse > Global > Locale.

**DON'T:**
- `.format()` / `.flatten()`을 쓰지 않는다 (v4 deprecated). `z.treeifyError()` / `z.flattenError()` 사용.
- `.parse()` 시 민감 데이터가 이슈에 노출되지 않도록 주의. `reportInput: true`는 명시적 선택.

---

## Type System & Branding

**DO:**
- output 타입 추출: `z.infer<typeof schema>` 또는 `z.output<typeof schema>`.
- input 타입 추출: `z.input<typeof schema>` (transform/default 등 input != output일 때).
- 명목적 타입이 필요하면 `.brand<"Tag">()` 사용. 런타임 영향 없음, 정적 타입 전용.
- 브랜드 방향 제어 (v4.2+): `.brand<"T", "in">()` (output만, 기본), `.brand<"T", "out">()` (input만), `.brand<"T", "inout">()` (양쪽). codec/transform에서 input/output 브랜드를 독립 제어할 때 사용.
- 불변 결과가 필요하면 `.readonly()` 사용 (`Object.freeze()` 적용, `Readonly<T>` 추론).
- 재사용 가능한 체크 세트는 `.apply(fn)`으로 합성.

**DON'T:**
- `z.custom<T>()`에 검증 함수를 생략하지 않는다. 모든 값이 허용되어 위험.
- `.meta()` 등 불변 메서드를 거친 후 이전 인스턴스 참조를 사용하지 않는다. 새 인스턴스 반환.

---

## JSON Schema & Metadata

**DO:**
- `z.toJSONSchema(schema)` 로 JSON Schema 변환 (OpenAPI/AI structured output 연동).
- 메타데이터 부착: `.meta({ description: "..." })` (globalRegistry) 또는 커스텀 `z.registry<Meta>()`.
- 다중 스키마 JSON Schema 생성: `z.toJSONSchema(registry)` + 각 스키마에 id 필수.
- 변환 불가 타입 처리: `unrepresentable: "any"` + `override`로 커스텀.

**DON'T:**
- `.describe()`보다 `.meta()` 사용 권장 (v4). `.describe()`는 v3 호환용.
- 컴포넌트 내부에서 `z.registry()` 인스턴스를 생성하지 않는다. module-level에서.

---

## Packages & Architecture

**DO:**
- 대부분 애플리케이션: `import * as z from "zod"` (flagship, 메서드 체이닝).
- 번들 크기 극한 최적화 필요 시: `import * as z from "zod/mini"` (함수형 tree-shakable).
- Mini 사용 시 로케일 수동 로드: `z.config(z.locales.en())`.

**DON'T:**
- `zod/v4/core`를 직접 사용하지 않는다. 라이브러리 작성자/도구 빌더 전용.
- 백엔드나 일반 프론트엔드에서 번들 크기만으로 Mini를 선택하지 않는다. DX 손실 대비 이점 미미.

---

## v3 to v4 Migration

**DO:**
- `z.nativeEnum()` -> `z.enum(TsEnum)` 직접 전달.
- `z.string().email()` -> `z.email()` 탑레벨 함수.
- `.strict()` -> `z.strictObject()`, `.passthrough()` -> `z.looseObject()`.
- `.format()` -> `z.treeifyError()`, `.flatten()` -> `z.flattenError()`.
- `.default()`가 short-circuit으로 변경됨. 파싱 필요 시 `.prefault()`.
- `.nonempty()` -> `.min(1)`. 비어있지 않은 튜플은 `z.tuple([schema], restSchema)`.
- 커뮤니티 codemod: `zod-v3-to-v4` 활용.

**DON'T:**
- `.safe()` -> `.int()`와 동일 동작 (float 불허). 주의.
- v3의 `z.record(z.string())` 단일 인자 사용 불가. 키+값 모두 지정 필수.
- `message` + `errorMap` 분리 패턴을 쓰지 않는다. `error`로 통합.
