# Zod Review Checklist

research/zod/ 11개 주제에서 추출한 리뷰 기준. Zod v4 기준.
각 항목: severity + 탐지 패턴 + 위반 시 수정 방향.

## Table of Contents

1. [Schema 설계](#schema-설계)
2. [Object & Composite](#object--composite)
3. [Union & Discrimination](#union--discrimination)
4. [Validation & Refinement](#validation--refinement)
5. [Transform & Pipe & Codec](#transform--pipe--codec)
6. [Error Handling](#error-handling)
7. [Type System & Branding](#type-system--branding)
8. [JSON Schema & Metadata](#json-schema--metadata)

---

## Schema 설계

### CRITICAL

- **`z.coerce.boolean()`으로 문자열 "false" 변환 시도** — truthy/falsy 기반이므로 `"false"` -> `true`. 논리 버그. -> `z.stringbool()` 사용.
- **enum 배열을 변수로 선언 후 전달** — 타입 추론 실패. `z.enum(arr)`에서 `string` 유니온이 아닌 `string[]` 추론. -> 직접 전달 또는 `as const` 사용.

### WARNING

- **`z.string().email()` 등 deprecated 메서드 체이닝** — v4에서 deprecated. -> `z.email()`, `z.uuid()`, `z.url()` 등 탑레벨 함수 사용.
- **`z.nativeEnum()` 사용** — v4에서 deprecated. -> `z.enum(TsEnum)` 직접 전달.
- **`z.number()`에 Infinity 허용 기대** — v4에서 Infinity 거부. -> 범위 제약 재검토.
- **coercion 대신 transform 필요한 경우** — `z.coerce`는 JS 내장 생성자 기반. 정밀 변환이 필요하면 -> `z.transform()` 또는 `z.pipe()` 사용.

---

## Object & Composite

### CRITICAL

- **재귀 스키마에 순환 데이터 전달** — 무한 루프 발생. -> 데이터 전처리로 순환 참조 제거.
- **`z.record(z.string())` 단일 인자 사용 (v4)** — v4에서 불허. -> `z.record(z.string(), z.string())` 키+값 모두 지정.

### WARNING

- **`.extend()` 체이닝 반복 (대형 스키마)** — tsc 비용 2차 증가. -> spread 사용: `z.object({ ...A.shape, ...B.shape })`.
- **`.strict()`, `.passthrough()`, `.merge()`, `.deepPartial()` 사용** — v4 deprecated. -> `z.strictObject()`, `z.looseObject()`, `.extend()`/spread.
- **`.extend()` 사용 시 기존 키 덮어쓰기 무인지** — `.extend()`는 기존 키를 조용히 덮어씀. -> `.safeExtend()` 사용으로 타입 안전성 확보.
- **재귀 타입 TS 에러 방치** — `'key' implicitly has return type 'any'`. -> getter에 명시적 반환 타입 어노테이션 추가.
- **enum 키 record에서 부분 데이터 기대** — v4에서 enum 키 record는 전수 검사. -> `z.partialRecord()` 사용.

---

## Union & Discrimination

### WARNING

- **공통 판별 키가 있는데 `z.union()` 사용** — 순차 검사로 비효율. -> `z.discriminatedUnion()` 사용.
- **객체 합성에 `z.intersection()` 사용** — `ZodIntersection`은 pick/omit 등 object 메서드 불가. -> `.extend()` 또는 spread 사용.
- **`z.union()` 옵션 순서 무시** — 앞 옵션이 먼저 매칭되므로 결과에 영향. -> 좁은 타입을 앞에 배치.

---

## Validation & Refinement

### CRITICAL

- **`.refine()` 콜백에서 예외 throw** — Zod가 catch하지 않음. 앱 크래시. -> falsy 반환으로 실패 표현.
- **비동기 refinement + `.parse()` (동기)** — 에러 발생. -> `.parseAsync()` 사용 필수.

### WARNING

- **교차 필드 검증에서 `path` 미지정** — 에러가 최상위에 귀속되어 폼 필드 매핑 불가. -> `{ path: ["fieldName"] }` 지정.
- **`when` 옵션 남용** — refinement 내부에서 잡히지 않는 에러 위험. 파워 유저 기능. -> 관심 필드만 사전 검증하는 용도로 제한.
- **refinement 실행 순서 무시** — abort 이슈 발생 시 이후 refinement 스킵. -> 의존성 있는 체크의 순서와 abort 설정 확인.

### INFO

- **단순 검증에 `.superRefine()` / `.check()` 사용** — 불필요한 복잡도. -> 단일 true/false 검증은 `.refine()` 충분.

---

## Transform & Pipe & Codec

### CRITICAL

- **`z.transform()` 콜백에서 예외 throw** — Zod가 catch하지 않음. -> `ctx.issues.push()` + `z.NEVER` 반환.
- **Transform 스키마에서 `.encode()` 호출** — 런타임 에러 (ZodError 아님). -> codec으로 재구현하거나 encode 경로 제거.

### WARNING

- **`.default()`에서 파싱 실행 기대 (v4)** — v4에서 short-circuit. 변환/refinement 건너뜀. -> `.prefault()` 사용.
- **`.default(value)` 값이 output 타입과 불일치** — v4에서 기본값은 output 타입. -> 타입 확인.
- **Default/Prefault의 encode 동작 무시** — Default/Catch는 정방향만 동작. encode 시 undefined 거부. -> codec 경로에서 주의.

---

## Error Handling

### WARNING

- **`.format()` / `.flatten()` 인스턴스 메서드 사용** — v4 deprecated. -> `z.treeifyError()` / `z.flattenError()` 유틸 함수 사용.
- **`message` + `errorMap` 분리 패턴** — v4에서 `error`로 통합. -> `error` 단일 파라미터 사용.
- **`reportInput: true` 무분별 사용** — 민감 데이터가 이슈 객체에 포함. -> 디버깅 용도로만, 프로덕션 로깅 시 주의.
- **에러 우선순위 혼동** — v4: Schema-level > Per-parse > Global > Locale. v3에서 per-parse가 더 높았음. -> 우선순위 확인.

### INFO

- **로케일 미설정** — 기본 영문 에러. 한국어 UX 필요 시 -> `z.config(z.locales.ko())`.
- **중첩 스키마에 `z.flattenError()` 사용** — 1단계 깊이만 지원. -> `z.treeifyError()` 사용.

---

## Type System & Branding

### CRITICAL

- **`z.custom<T>()` 검증 함수 생략** — 모든 값이 허용됨. 타입 안전성 허상. -> 검증 함수 필수 제공.

### WARNING

- **`.meta()` 호출 후 이전 인스턴스 참조 사용** — Zod 메서드는 불변(새 인스턴스 반환). `.refine()` 등을 거치면 메타데이터 사라짐. -> 체이닝 순서 주의, 최종 인스턴스에 `.meta()`.
- **`.brand()` 런타임 효과 기대** — 정적 타입 전용. `.parse()` 결과는 동일. -> 런타임 검증이 필요하면 refinement 추가.

---

## JSON Schema & Metadata

### WARNING

- **변환 불가 타입 무시** — `z.bigint()`, `z.date()`, `z.transform()` 등은 JSON Schema 변환 불가. 기본 throw. -> `unrepresentable: "any"` + `override`로 커스텀 처리.
- **registry를 컴포넌트 내부에서 생성** — 매 렌더마다 새 인스턴스. -> module-level에서 생성.

### INFO

- **`.describe()` 대신 `.meta()` 권장** — `.describe()`는 v3 호환용. -> `.meta({ description: "..." })`.
- **`z.fromJSONSchema()` 프로덕션 사용** — 실험적 API, 향후 변경 가능. -> 안정성 확인 필요.
