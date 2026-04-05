# Transform, Pipe & Codec — 분석

## 1. Transform — 단방향 변환

- `z.transform(val => ...)`: 입력을 받아 다른 형태로 변환하는 스키마
- 입력 타입은 `unknown`, 출력 타입은 함수 반환값에서 추론
- **예외를 던지면 안 됨** — Zod가 catch하지 않음
- 검증 로직이 필요하면 `ctx.issues.push(...)` 후 `z.NEVER` 반환
- async transform 지원 → `.parseAsync()` 필수
- 출처: .ref/zod/content/api.mdx#Transforms

## 2. .transform() 편의 메서드

- `schema.transform(val => ...)`: `schema.pipe(z.transform(...))` 축약 (Zod만, Mini 미지원)
- 검증 → 변환을 하나의 체인으로 연결
- 출처: .ref/zod/content/api.mdx#.transform()

## 3. Pipe — 스키마 체이닝

- `schema.pipe(nextSchema)` (Zod) / `z.pipe(a, b)` (Mini)
- 앞 스키마의 출력을 뒤 스키마의 입력으로 전달
- transform과 조합이 주 용도: 검증 → 변환 → 추가 검증
- 출처: .ref/zod/content/api.mdx#Pipes

## 4. .preprocess() — 전처리

- `z.preprocess(fn, schema)`: transform → schema 순서 (pipe의 반대 방향 축약)
- 입력을 전처리한 뒤 스키마로 검증
- 출처: .ref/zod/content/api.mdx#.preprocess()

## 5. Codec — 양방향 변환 (v4.1)

- `z.codec(inputSchema, outputSchema, { decode, encode })`: 두 스키마 사이의 **양방향** 변환
- **decode** (정방향): Input → Output (`.parse()`, `.decode()`)
- **encode** (역방향): Output → Input (`.encode()`)
- 내부적으로 pipe의 서브클래스로 구현됨
- 출처: .ref/zod/content/codecs.mdx, .ref/zod/content/api.mdx#Codecs

## 6. parse vs decode vs encode 차이

| 메서드 | 방향 | 입력 타입 | 동작 |
|--------|------|----------|------|
| `.parse()` | 정방향 | `unknown` | 검증 + decode |
| `.decode()` | 정방향 | **강타입** (Input) | 검증 + decode |
| `.encode()` | 역방향 | **강타입** (Output) | 검증 + encode |

- `.decode()`/`.encode()`는 타입 안전 — 컴파일 타임에 입력 타입 오류 감지
- 네트워크 경계에서 단일 스키마로 직렬화/역직렬화에 유용
- 출처: .ref/zod/content/codecs.mdx

## 7. Codec 조합성

- 다른 스키마 안에 중첩 가능: `z.object({ date: stringToDate })`
- 중첩된 코덱도 `.decode()`/`.encode()` 시 자동으로 양방향 변환
- 출처: .ref/zod/content/codecs.mdx

## 8. encode 시 동작 규칙

| 스키마 | encode 동작 |
|--------|------------|
| Codec | encode 함수 실행 |
| Pipe | 역순 실행 (B → A) |
| Refinement | 양방향 모두 실행 |
| Default/Prefault | **정방향만** (encode 시 undefined 거부) |
| Catch | **정방향만** (encode 시 에러 발생) |
| Transform | **encode 불가** — 런타임 에러 (ZodError 아님) |
| Stringbool | 내부적으로 codec으로 재구현됨 → encode 지원 |

- 출처: .ref/zod/content/codecs.mdx

## 9. Default

- `.default(value)` / `.default(fn)`: `undefined` 입력 시 기본값 반환
- **short-circuit**: 파싱 과정을 건너뛰고 즉시 반환
- 기본값은 **output 타입**에 할당 가능해야 함
- 함수 전달 시 매번 새로 실행됨 (예: `Math.random`)
- 출처: .ref/zod/content/api.mdx#Defaults

## 10. Prefault

- `.prefault(value)`: "pre-parse default" — `undefined` 입력 시 value를 **입력으로 파싱**
- 파싱 과정을 **건너뛰지 않음** — transform/refinement 모두 실행
- 기본값은 **input 타입**에 할당 가능해야 함
- default vs prefault 핵심 차이:
  - `z.string().trim().toUpperCase().prefault("  tuna  ")` → `"TUNA"` (변환 실행)
  - `z.string().trim().toUpperCase().default("  tuna  ")` → `"  tuna  "` (short-circuit)
- 출처: .ref/zod/content/api.mdx#Prefaults

## 11. Catch

- `.catch(value)` / `.catch(fn)`: 검증 실패 시 폴백값 반환 (에러 대신)
- 함수 전달 시 `ctx.error`(Zod) / `ctx.issues`(Mini)로 원래 에러 접근 가능
- 출처: .ref/zod/content/api.mdx#Catch

## 12. 빌트인 Codec 레시피

| 이름 | 입력 → 출력 |
|------|------------|
| `stringToNumber` | string → number (`parseFloat`) |
| `stringToInt` | string → int (`parseInt`) |
| `stringToBigInt` | string → bigint |
| `numberToBigInt` | int → bigint |
| `isoDatetimeToDate` | ISO string → Date |
| `epochSecondsToDate` | unix seconds → Date |
| `epochMillisToDate` | unix millis → Date |
| `jsonCodec(schema)` | JSON string → 구조화 데이터 |
| `utf8ToBytes` / `bytesToUtf8` | string ↔ Uint8Array |
| `base64ToBytes` / `base64urlToBytes` / `hexToBytes` | 인코딩 문자열 → Uint8Array |
| `stringToURL` / `stringToHttpURL` | URL string → URL 객체 |
| `uriComponent` | encoded string ↔ decoded string |

- 이들은 Zod 빌트인이 아님 — copy/paste하여 커스터마이즈
- 출처: .ref/zod/content/codecs.mdx
