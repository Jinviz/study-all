# Error Handling & Formatting — 분석

## 1. ZodError 구조

- `z.core.$ZodError`: 코어 에러 클래스, `.issues` 배열 보유
- `ZodError` (`zod` 패키지): `$ZodError`의 서브클래스, 편의 메서드 추가
- 각 issue: `code`, `path`, `message` + 코드별 추가 메타데이터
- 출처: .ref/zod/content/error-customization.mdx

## 2. error param — 스키마 레벨

- 모든 `z` 함수와 스키마 메서드에 `error` 파라미터 사용 가능
- **문자열**: `z.string("Not a string!")` 또는 `z.string({ error: "Bad!" })`
- **함수 (error map)**: `z.string({ error: (iss) => "..." })` — 파싱 시점에 실행
  - `iss.code`: 이슈 코드
  - `iss.input`: 입력 데이터
  - `iss.inst`: 이슈 발생 스키마/체크 인스턴스
  - `iss.path`: 에러 경로
  - 메서드별 추가 프로퍼티: `iss.minimum`, `iss.inclusive` 등
- `undefined` 반환 시 기본 메시지로 폴백 (선택적 커스터마이즈)
- v3의 `message` + `errorMap` 분리 → v4에서 `error`로 통합
- 출처: .ref/zod/content/error-customization.mdx

## 3. Per-parse error customization

- `.parse(data, { error: (iss) => "..." })`: 파싱 호출 단위로 에러 커스터마이즈
- 스키마 레벨 error보다 **낮은 우선순위**
- `iss`는 모든 이슈 타입의 discriminated union → `code`로 분기
- 출처: .ref/zod/content/error-customization.mdx

## 4. reportInput

- `.parse(data, { reportInput: true })`: 이슈에 `input` 필드 포함
- 기본적으로 민감 데이터 로깅 방지를 위해 input 미포함
- 출처: .ref/zod/content/error-customization.mdx

## 5. Global error customization

- `z.config({ customError: (iss) => "..." })`: 전역 에러 맵
- 스키마/per-parse보다 **낮은 우선순위**
- 출처: .ref/zod/content/error-customization.mdx

## 6. 에러 우선순위 (높음 → 낮음)

1. **Schema-level error** — 스키마에 하드코딩된 메시지
2. **Per-parse error** — `.parse()` 호출 시 전달한 에러 맵
3. **Global error map** — `z.config({ customError })` 
4. **Locale error map** — `z.config(z.locales.ko())`

- 출처: .ref/zod/content/error-customization.mdx

## 7. 국제화 (i18n)

- `z.config(locale())`: 빌트인 로케일 설정 (40+ 언어)
- `zod` 패키지는 `en` 자동 로드, `zod/mini`는 로케일 미로드 (기본 "Invalid input")
- 동적 로드: `await import("zod/v4/locales/${locale}.js")`
- `z.locales` 객체에서 직접 접근 가능 (번들러에 따라 트리셰이킹 불가)
- 한국어 포함: `ko`
- 출처: .ref/zod/content/error-customization.mdx

## 8. z.treeifyError()

- `z.treeifyError(error)`: ZodError를 스키마 구조를 반영한 **중첩 트리**로 변환
- 각 노드: `{ errors: string[], properties?: {...}, items?: [...] }`
- optional chaining으로 깊은 경로 접근: `tree.properties?.field?.errors`
- 출처: .ref/zod/content/error-formatting.mdx

## 9. z.prettifyError()

- `z.prettifyError(error)`: 사람이 읽기 쉬운 **문자열** 형태로 변환
- 각 이슈를 `✖ message → at path` 형태로 출력
- 디버깅/로깅 용도
- 출처: .ref/zod/content/error-formatting.mdx

## 10. z.flattenError()

- `z.flattenError(error)`: **1단계 깊이** 스키마용 평탄화
- 반환: `{ formErrors: string[], fieldErrors: { [key]: string[] } }`
- `formErrors`: 최상위 에러 (path가 `[]`)
- `fieldErrors`: 필드별 에러 배열
- 대부분의 폼 검증에 적합
- 출처: .ref/zod/content/error-formatting.mdx

## 11. z.formatError() (deprecated)

- `z.treeifyError()`로 대체됨
- `_errors` 키 기반 중첩 구조
- 출처: .ref/zod/content/error-formatting.mdx

## 12. 포맷팅 선택 기준

| 유틸 | 용도 | 형태 |
|------|------|------|
| `z.treeifyError()` | 중첩 스키마, 깊은 경로 접근 | 중첩 객체 |
| `z.flattenError()` | 1단계 폼 검증 | `{ formErrors, fieldErrors }` |
| `z.prettifyError()` | 디버깅, 로깅 | 문자열 |
