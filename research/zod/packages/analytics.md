# Packages & Architecture — 분석

## 1. 패키지 3계층 구조

```
zod/v4/core ($ZodType)     ← 기반 클래스, 파서, 체크, 에러
  ├── zod (ZodType)         ← 메서드 체이닝 API (flagship)
  └── zod/mini (ZodMiniType) ← 함수형 tree-shakable API
```

- `zod/v4/core`: 직접 사용 X, 라이브러리 작성자/도구 빌더용
- `zod`: 대부분의 애플리케이션에 권장
- `zod/mini`: 번들 크기 제약이 엄격한 경우에만

- 출처: .ref/zod/content/packages/zod.mdx, mini.mdx, core.mdx

## 2. Zod (flagship)

- `import * as z from "zod"`
- DX 중심: 메서드 체이닝, autocomplete 친화적
- `ZodType` → `z.core.$ZodType` 상속
- 모든 스키마가 제공하는 메서드:
  - 파싱: `parse`, `safeParse`, `parseAsync`, `safeParseAsync`
  - Refinement: `refine`, `superRefine`, `overwrite`
  - 래퍼: `optional`, `nullable`, `nullish`, `default`, `array`, `or`, `transform`, `catch`, `pipe`, `readonly`
  - 메타: `register`, `describe`, `meta`
  - 유틸: `check`, `clone`, `brand`, `isOptional`, `isNullable`
- 출처: .ref/zod/content/packages/zod.mdx

## 3. Zod Mini

- `import * as z from "zod/mini"`
- **동일 기능, 다른 API**: 메서드 대신 탑레벨 함수 → 번들러가 tree-shake 가능
- Zod: `z.string().min(5).max(10).trim()`
- Mini: `z.string().check(z.minLength(5), z.maxLength(10), z.trim())`
- `ZodMiniType` → `z.core.$ZodType` 상속
- `.check()` 메서드에 체크 함수들을 전달하는 방식

### 3-1. 번들 크기 비교

| 스키마 | Zod | Mini | 감소율 |
|--------|-----|------|--------|
| `z.boolean().parse(true)` | 5.91kb | 2.12kb | 64% |
| object + 3필드 | 13.1kb | 4.0kb | 69% |

### 3-2. Mini를 쓰지 않아도 되는 경우

- 백엔드: 번들 크기 차이가 Lambda cold start에 ~0.6ms 영향
- 일반 프론트엔드: RTT(100-200ms)가 10kb 다운로드 시간을 압도
- DX 손실: autocomplete 약화, 메서드 체이닝 불가, verbose

### 3-3. Mini 기본 로케일

- Zod: `en` 로케일 자동 로드
- Mini: 로케일 미로드 → 기본 에러 메시지 "Invalid input"
- 수동 로드: `z.config(z.locales.en())`

- 출처: .ref/zod/content/packages/mini.mdx

## 4. Zod Core

- `import * as z from "zod/v4/core"`
- 직접 사용 대상 아님 — 확장용 기반
- 내보내기: `$ZodType`, `$ZodString`, `$ZodObject`, ..., `$ZodCheck`, `$ZodError`, `$ZodIssue`

### 4-1. _zod 내부 구조

- `schema._zod.def` — 스키마 정의 (JSON 직렬화 가능)
  - `.def.type` — 스키마 타입 문자열 (예: `"string"`, `"object"`)
  - `.def.checks` — 체크 배열
- `schema._zod.input` / `.output` — 추론 타입 (가상 프로퍼티)
- `schema._zod.run()` — 내부 파서 구현

### 4-2. 스키마 순회 (도구 빌더용)

- `$ZodTypes`로 캐스트 후 `def.type`으로 switch 분기
- 문자열 포맷: `$ZodStringFormatTypes` 별도 유니온
- 일부 포맷 클래스는 `$ZodType` + `$ZodCheck` 양쪽 인터페이스 구현 (타입이자 체크)

### 4-3. 상속 다이어그램 요약

- `$ZodType` 직계: $ZodString, $ZodNumber, $ZodBigInt, $ZodBoolean, $ZodDate, $ZodArray, $ZodObject, $ZodUnion, $ZodTuple, $ZodRecord, $ZodEnum, $ZodLiteral, $ZodPipe 등 30+ 클래스
- `$ZodPipe` → `$ZodCodec` (코덱은 파이프의 서브클래스)
- `$ZodUnion` → `$ZodDiscriminatedUnion`
- `$ZodString` → `$ZodStringFormat` → 22개 포맷 서브클래스

### 4-4. $ZodError

- `Error`를 상속하지 않음 (성능 이유) → `instanceof Error` = `false`
- `zod`: `ZodError` 서브클래스 (편의 메서드 추가)
- `zod/mini`: `$ZodError` 직접 사용

### 4-5. Issue 타입

- `$ZodIssueBase`: `code`, `input?`, `path`, `message`
- 서브타입 10종: InvalidType, TooBig, TooSmall, InvalidStringFormat, NotMultipleOf, UnrecognizedKeys, InvalidUnion, InvalidKey, InvalidElement, InvalidValue, Custom

- 출처: .ref/zod/content/packages/core.mdx
