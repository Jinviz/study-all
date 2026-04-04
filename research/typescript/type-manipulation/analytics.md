# 타입 조작 — 분석

## 1. keyof

- 객체 타입의 키를 string 또는 numeric literal union으로 추출: `keyof { x: number; y: number }` → `"x" | "y"`.
- **index signature가 있는 경우**: `{ [n: number]: unknown }` → `number`, `{ [k: string]: boolean }` → `string | number` (JS가 number 키를 string으로 변환하므로).
- mapped types, indexed access와 결합하여 타입 안전한 프로퍼티 접근 패턴의 핵심.
  - 출처: .ref/typescript/handbook-v2/Type Manipulation/Keyof Type Operator.md

## 2. typeof (타입 컨텍스트)

- JS의 `typeof`는 표현식 컨텍스트에서 런타임 문자열 반환. TS의 `typeof`는 **타입 컨텍스트**에서 변수/프로퍼티의 타입을 참조.
- `ReturnType<typeof f>` — 값(`f`)을 타입 위치에 사용하려면 `typeof` 필수. `ReturnType<f>`는 에러.
- **제한**: 식별자(변수명) 또는 그 프로퍼티에만 사용 가능. 함수 호출 등 임의 표현식 불가.
  - 출처: .ref/typescript/handbook-v2/Type Manipulation/Typeof Type Operator.md

## 3. Indexed Access Types

- `Type["key"]`로 특정 프���퍼티의 타입을 조회: `Person["age"]` → `number`.
- 인덱싱 타입 자체가 타입이므로 **union, keyof, 다른 타입** 모두 사용 가능:
  - `Person["age" | "name"]` → `number | string`
  - `Person[keyof Person]` → `number | string | boolean`
- **배열 원소 타입**: `typeof MyArray[number]` — 배열 리터럴의 원소 타입 캡처.
- 인덱싱에는 **타입만** 사용 가능. `const key = "age"; Person[key]`는 에러. `type key = "age"; Person[key]`는 OK.
  - 출처: .ref/typescript/handbook-v2/Type Manipulation/Indexed Access Types.md

## 4. Mapped Types

### 기본
- index signature 문법 기반: `{ [Property in keyof Type]: boolean }` — Type의 모든 키를 순회하며 새 타입 생성.
- `in` 키워드로 union을 순회. `keyof`로 생성된 union이 가장 흔하지만 임의 union도 가능.
  - 출처: .ref/typescript/handbook-v2/Type Manipulation/Mapped Types.md

### Mapping Modifiers
- `readonly`와 `?` modifier를 추가(`+`) 또는 제거(`-`) 가능. 접두사 없으면 `+` 기본.
- `{ -readonly [P in keyof T]: T[P] }` → readonly 제거 (CreateMutable).
- `{ [P in keyof T]-?: T[P] }` → optional 제거 (Concrete/Required).
  - 출처: .ref/typescript/handbook-v2/Type Manipulation/Mapped Types.md

### Key Remapping (`as`)
- TS 4.1+: `[P in keyof T as NewKey]: ...` — 키를 변환.
- template literal + Capitalize로 getter 이름 생성: `[P in keyof T as \`get${Capitalize<string & P>}\`]`.
- `as Exclude<P, "kind">`로 특정 키 필터링 (never 생산 시 해당 키 제거).
- **임의 union 매핑**: `[E in Events as E["kind"]]` — 객체 union의 특정 프로퍼티를 키로 사용.
  - 출처: .ref/typescript/handbook-v2/Type Manipulation/Mapped Types.md

### Conditional Type과 결합
- 값 타입에 conditional type 적용: `Type[P] extends { pii: true } ? true : false` — PII 필드 감지.
  - 출처: .ref/typescript/handbook-v2/Type Manipulation/Mapped Types.md

## 5. Template Literal Types

### 기본
- 문자열 리터럴 타입을 템플릿 문법으로 조합: `` `hello ${World}` `` → `"hello world"`.
- **union 크로스 곱**: 보간 위치마다 union 멤버를 곱한 모든 조합 생성.
  - `` `${EmailLocaleIDs | FooterLocaleIDs}_id` `` → 4개 문자열 union.
  - 다중 보간: `` `${Lang}_${AllLocaleIDs}` `` → `Lang` × `AllLocaleIDs` 조합.
- 대규모 union은 비효율 → ahead-of-time 생성 권장. 소규모에서 유용.
  - 출처: .ref/typescript/handbook-v2/Type Manipulation/Template Literal Types.md

### 패턴 매칭과 추론
- template literal + 제네릭으로 이벤트 이름에서 프로퍼티 이름 추론:
  - `on(eventName: \`${Key}Changed\`, callback: (newValue: Type[Key]) => void)` — `"firstNameChanged"`에서 `Key`를 `"firstName"`으로 추론, `Type[Key]`로 콜백 인자 타입 결���.
- 문자열을 분해하고 재구성하는 다양한 패턴 가능.
  - 출처: .ref/typescript/handbook-v2/Type Manipulation/Template Literal Types.md

### Intrinsic String Manipulation Types
- `Uppercase<S>`, `Lowercase<S>`, `Capitalize<S>`, `Uncapitalize<S>` — 컴파일러 내장, `.d.ts`에 없음.
- JS 런타임 문자열 함수 직접 사용 (locale-aware 아님).
  - 출처: .ref/typescript/handbook-v2/Type Manipulation/Template Literal Types.md

## 6. 타입 조작 연산자 조합 패턴

| 패턴 | 구성 |
|------|------|
| 타입 안전한 프로퍼티 접근 | `keyof T` + indexed access |
| 값에서 타입 추출 | `typeof value` + `ReturnType` |
| 배열 원소 타입 | `typeof arr[number]` |
| 전체 프로퍼티 변환 | mapped type + modifier(`-readonly`, `-?`) |
| 키 이름 변환 | mapped type + `as` + template literal |
| 특정 키 필터링 | mapped type + `as Exclude<P, K>` |
| 이벤트 시스템 타이핑 | template literal + indexed access + 제네릭 |
