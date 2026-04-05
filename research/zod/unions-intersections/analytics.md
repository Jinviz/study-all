# Union, Intersection & Discrimination — 분석

## 1. Union (OR)

- `z.union([schemaA, schemaB, ...])`: 논리적 OR, 입력을 순서대로 검증하여 **처음 통과한 옵션** 반환
- `.options` (Zod) / `.def.options` (Mini)로 내부 옵션 스키마 배열 접근
- 순서 의존적: 앞의 옵션이 먼저 매칭되므로 배치 순서가 결과에 영향
- 출처: .ref/zod/content/api.mdx#Unions

## 2. Exclusive Union — XOR

- `z.xor([schemaA, schemaB, ...])`: **정확히 하나만** 매칭되어야 통과
- 0개 매칭: 실패, 2개 이상 매칭: 실패
- 용도: 옵션 간 상호 배타성 보장 (예: 결제 수단 중 하나만 선택)
- `z.xor([z.string(), z.any()])` → `"hello"` 전달 시 실패 (둘 다 매칭)
- 출처: .ref/zod/content/api.mdx#Exclusive-unions-XOR

## 3. Discriminated Union

- `z.discriminatedUnion(discriminatorKey, [option1, option2, ...])`
- 모든 옵션이 **공통 판별 키**(discriminator)를 가진 object 스키마여야 함
- 판별 키 값으로 바로 분기하므로 **일반 union보다 파싱 효율적** (순차 검사 불필요)
- 판별 키의 값: `z.literal()`, `z.enum()`, `z.null()`, `z.undefined()` 등 리터럴 계열
- **중첩 가능**: discriminatedUnion 내부에 또 다른 discriminatedUnion을 넣을 수 있음 — Zod가 각 레벨의 최적 파싱 전략을 자동 결정
- 출처: .ref/zod/content/api.mdx#Discriminated-unions

## 4. Intersection (AND)

- `z.intersection(schemaA, schemaB)`: 논리적 AND, 두 스키마를 모두 만족해야 통과
- 타입 추론: `z.infer` → `A & B`
- 객체 합성 시 **`.extend()` 권장**: intersection은 `ZodIntersection` 인스턴스를 반환하여 `pick`, `omit` 등 object 메서드 사용 불가
- 출처: .ref/zod/content/api.mdx#Intersections

## 5. 선택 기준 정리

| 상황 | 사용 API |
|------|---------|
| A 또는 B (첫 매칭) | `z.union()` |
| 정확히 하나만 (상호 배타) | `z.xor()` |
| 공통 판별 키가 있는 객체 유니온 | `z.discriminatedUnion()` |
| A이면서 B (양쪽 모두 만족) | `z.intersection()` |
| 객체 필드 합성 | `.extend()` / spread (intersection보다 권장) |
