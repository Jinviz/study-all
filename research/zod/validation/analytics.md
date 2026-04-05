# Validation & Refinement — 분석

## 1. Refinement 개요

- 모든 Zod 스키마는 refinement 배열을 가짐
- Zod 빌트인 검증으로 부족할 때 커스텀 로직을 추가하는 메커니즘
- 3단계 API: `.refine()` (단순) → `.superRefine()` (다중 이슈) → `.check()` (저수준)
- 출처: .ref/zod/content/api.mdx#Refinements

## 2. .refine()

- `schema.refine(val => boolean, options?)`: 가장 기본적인 커스텀 검증
- **반환값이 falsy면 실패** — 예외를 던지면 안 됨 (Zod가 catch하지 않음)
- Mini: `schema.check(z.refine(val => boolean, options?))`
- 실패 시 `code: "custom"` 이슈 1개 생성
- 출처: .ref/zod/content/api.mdx#.refine()

## 3. .refine() 옵션

### 3-1. error

- `{ error: "메시지" }`: 에러 메시지 커스터마이즈
- 출처: .ref/zod/content/api.mdx#.refine()

### 3-2. abort

- 기본 동작: 검증 이슈는 **continuable** — 하나가 실패해도 나머지 체크 계속 실행 (모든 에러 한번에 수집)
- `{ abort: true }`: 해당 체크 실패 시 **즉시 중단** — 이후 체크 미실행
- 출처: .ref/zod/content/api.mdx#.refine()

### 3-3. path

- `{ path: ["fieldName"] }`: 에러를 특정 필드에 귀속
- 주로 object 스키마의 교차 필드 검증에서 사용 (예: 비밀번호 확인)
- 출처: .ref/zod/content/api.mdx#.refine()

### 3-4. when

- `{ when(payload) { return boolean } }`: refinement 실행 조건을 세밀하게 제어
- 기본 동작: 비연속 이슈(non-continuable)가 이미 발생하면 refinement 스킵
- 문제: 무관한 필드의 에러가 교차 필드 검증을 차단할 수 있음
- `when`으로 관심 필드만 사전 검증하여 독립적으로 실행 가능
- **파워 유저 기능** — 남용 시 refinement 내부에서 잡히지 않는 에러 위험
- 출처: .ref/zod/content/api.mdx#.refine()

## 4. 비동기 Refinement

- `schema.refine(async (val) => { ... })`: async 함수 전달
- **필수**: `.parseAsync()` / `z.parseAsync()` 사용해야 함 (동기 parse 시 에러)
- 출처: .ref/zod/content/api.mdx#.refine()

## 5. .superRefine()

- `schema.superRefine((val, ctx) => { ... })`: ctx 객체를 통해 **다중 이슈 생성**
- `ctx.addIssue({ code, message, ... })`: Zod 내부 이슈 타입 사용 가능 (custom, too_big 등)
- `.refine()`와 달리 이슈 코드/구조를 완전히 제어 가능
- Mini: `schema.check(z.superRefine((val, ctx) => { ... }))`
- 출처: .ref/zod/content/api.mdx#.superRefine()

## 6. .check() — 저수준 API

- `schema.check((ctx) => { ... })`: 가장 저수준, `.refine()`의 기반 API
- `ctx.value`: 현재 값, `ctx.issues`: 이슈 배열 (직접 push)
- 이슈에 `continue: true` 플래그로 continuable 여부 설정 (기본: false)
- `.superRefine()`보다 verbose하지만, 성능 민감한 경로에서 더 빠를 수 있음
- 출처: .ref/zod/content/api.mdx#.check()

## 7. 실행 순서 정리

1. 스키마 기본 검증 (타입 체크, 빌트인 제약)
2. 기본 검증에서 **비연속 이슈**(abort) 발생 시 → refinement 스킵
3. refinement들이 선언 순서대로 실행
4. 각 refinement에서 abort 이슈 발생 시 → 이후 refinement 스킵
5. `when` 옵션이 있으면, when 결과에 따라 실행 여부 결정

## 8. 선택 기준

| API | 용도 | 이슈 수 | 이슈 코드 |
|-----|------|--------|----------|
| `.refine()` | 단순 true/false 검증 | 1개 | `custom` 고정 |
| `.superRefine()` | 다중 이슈, 커스텀 코드 | 다수 | 자유 |
| `.check()` | 최대 제어, 성능 최적화 | 다수 | 자유 + continue 플래그 |
