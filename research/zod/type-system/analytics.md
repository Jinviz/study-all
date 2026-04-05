# Type Inference & Branding — 분석

## 1. 타입 추론 유틸리티

- `z.infer<typeof schema>`: 스키마의 **output** 타입 추출 (`z.output`과 동일)
- `z.input<typeof schema>`: 스키마의 **input** 타입 추출
- `z.output<typeof schema>`: 스키마의 **output** 타입 추출
- input ≠ output인 경우: transform, codec, default, optional 등 사용 시
- 출처: .ref/zod/content/basics.mdx, .ref/zod/content/api.mdx

## 2. Branded Types

- TS의 구조적 타입 시스템에서 **명목적 타입(nominal typing)** 시뮬레이션
- `schema.brand<"Tag">()`: output 타입에 브랜드 부착
- 추론 타입: `{ name: string } & z.$brand<"Cat">` — 구조적으로 동일해도 교차 할당 차단
- **런타임에 영향 없음** — 정적 타입 전용 (`.parse()` 결과는 동일)
- 브랜드 방향 (v4.2+):
  - `.brand<"T", "in">()`: output만 브랜드 (기본)
  - `.brand<"T", "out">()`: input만 브랜드
  - `.brand<"T", "inout">()`: 양쪽 모두 브랜드
- 브랜드 데이터를 얻으려면 반드시 `.parse()`를 통해야 함
- 출처: .ref/zod/content/api.mdx#Branded-types

## 3. Readonly

- `schema.readonly()` (Zod) / `z.readonly(schema)` (Mini)
- 추론 타입에 `Readonly<T>` / `readonly T[]` / `ReadonlyMap` / `ReadonlySet` 적용
- **런타임 동작**: `Object.freeze()`로 결과를 동결 — 수정 시 `TypeError` 발생
- 적용 대상: objects, arrays, tuples, Map, Set
- 출처: .ref/zod/content/api.mdx#Readonly

## 4. Functions

- `z.function({ input: [...schemas], output: schema })`: Zod 검증 함수 스키마
- `z.infer` → `(arg1: T1, arg2: T2) => R`
- `.implement(fn)`: 입출력 자동 검증 래퍼 함수 반환
- `.implementAsync(fn)`: async 버전
- output 생략 가능 (입력만 검증)
- 잘못된 입력 시 `ZodError` throw
- 출처: .ref/zod/content/api.mdx#Functions

## 5. Custom

- `z.custom<T>(validator?)`: 임의의 TS 타입에 대한 스키마 생성
- 제네릭으로 타입 지정, 검증 함수는 선택사항
- **검증 함수 미제공 시 모든 값 허용** (위험)
- 에러 메시지 커스터마이즈: 두 번째 인자 (`.refine()` params와 동일)
- 용도: Zod 빌트인에 없는 타입 (예: 템플릿 문자열 리터럴)
- 출처: .ref/zod/content/api.mdx#Custom

## 6. Apply

- `schema.apply(fn)`: 외부 함수를 Zod 메서드 체인에 편입
- 함수 시그니처: `(schema: T) => U` — 스키마를 받아 변환된 스키마 반환
- 재사용 가능한 체크 세트를 함수로 추출하여 여러 스키마에 적용
- 체이닝 흐름을 끊지 않고 합성 가능
- 출처: .ref/zod/content/api.mdx#Apply
