# 타입 시스템 기초 — 분석

## 1. TypeScript의 본질

- **정적 타입 검사기**: 코드 실행 전에 타입 오류를 발견한다. 타입 어노테이션은 컴파일 시 완전히 지워지며(erased types) 런타임에 영향을 주지 않는다.
  - 출처: .ref/typescript/handbook-v2/Basics.md

- **구조적 타입 시스템 (Structural Typing)**: 타입 호환성을 이름(nominal)이 아닌 구조(멤버)로 판단한다. `Dog`가 `Pet` 인터페이스의 멤버를 모두 가지면, 명시적 `implements` 없이도 호환된다.
  - 출처: .ref/typescript/reference/Type Compatibility.md

- **의도적 비건전성 (Unsoundness)**: 함수 파라미터 bivariance, optional 파라미터 처리 등 일부 영역에서 안전성을 의도적으로 포기한다. JS 생태계 호환을 위한 설계 결정.
  - 출처: .ref/typescript/reference/Type Compatibility.md

## 2. 기본 타입

### Primitives
- `string`, `number`, `boolean` — JS의 3대 원시 타입. 대문자 `String`/`Number`/`Boolean`은 래퍼 객체이므로 사용하지 않는다.
- `bigint` (ES2020), `symbol` — 추가 원시 타입.
  - 출처: .ref/typescript/handbook-v2/Everyday Types.md

### 배열과 튜플
- 배열: `number[]` 또는 `Array<number>`. 동일한 의미.
- 튜플: `[string, number]` — 고정 길이 + 위치별 타입이 다른 배열. 범위 밖 접근 시 에러.
  - 출처: .ref/typescript/handbook-v1/Basic Types.md

### 특수 타입 계층

| 타입 | 역할 | 핵심 규칙 |
|------|------|-----------|
| `any` | 타입 검사 비활성화 | 모든 연산 허용, 타입 전파됨 |
| `unknown` | 안전한 any | 할당은 자유, **사용 전 narrowing 필수** |
| `void` | 반환값 없음 | 함수 반환 타입에 주로 사용 |
| `never` | 절대 발생 불가 | bottom type — 모든 타입에 할당 가능, 어떤 타입도 never에 할당 불가 |
| `object` | 비원시 타입 | number/string/boolean/bigint/symbol/null/undefined 제외 |
| `null` / `undefined` | 부재 표현 | `strictNullChecks` off 시 모든 타입의 하위 타입, on 시 별도 처리 필요 |

- 출처: .ref/typescript/handbook-v1/Basic Types.md, .ref/typescript/reference/Type Compatibility.md

### Assignability 핵심 관계
- `unknown`과 `never`는 역관계: 모든 것이 unknown에 할당 가능, never는 모든 것에 할당 가능. 반대 방향은 불가.
- `any`는 `never`를 제외한 모든 타입에 할당 가능하며, 모든 타입이 `any`에 할당 가능하다.
  - 출처: .ref/typescript/reference/Type Compatibility.md

## 3. 리터럴 타입

- `const`로 선언하면 리터럴 타입(`"hello"`, `42`), `let`으로 선언하면 확장된 타입(`string`, `number`).
- 리터럴 타입 + union으로 enum 대용: `"left" | "right" | "center"`
- `boolean`은 사실상 `true | false` union의 별칭이다.
  - 출처: .ref/typescript/handbook-v2/Everyday Types.md

### Literal Inference 문제
- 객체 프로퍼티는 변경 가능성 때문에 리터럴이 아닌 일반 타입으로 추론된다 (`"GET"` → `string`).
- 해결: (1) `as "GET"` 단언, (2) `as const`로 전체 객체를 readonly 리터럴로 변환.
  - 출처: .ref/typescript/handbook-v2/Everyday Types.md

## 4. Union & Intersection

### Union (`|`)
- 멤버 중 하나의 값. 공통 멤버에만 직접 접근 가능.
- union 값에 특정 멤버 접근 시 → narrowing 필요.
- 이름은 "union"이지만 접근 가능한 프로퍼티는 intersection — 타입 이론에서 값의 합집합을 다루기 때문.
  - 출처: .ref/typescript/handbook-v2/Everyday Types.md

### Intersection (`&`)
- 모든 타입의 멤버를 결합한 단일 타입. API 응답 + 에러 핸들링처럼 독립적인 관심사를 합칠 때 유용.
  - 출처: .ref/typescript/handbook-v1/Unions and Intersections.md

## 5. Type Alias vs Interface

| 관점 | `interface` | `type` |
|------|-------------|--------|
| 확장 | `extends` | `&` (intersection) |
| 선언 병합 | O (같은 이름 재선언 시 병합) | X (중복 에러) |
| 표현력 | 객체 형태만 | union, intersection, mapped 등 조합 가능 |
| 성능 | `extends`가 `&`보다 컴파일러 친화적 | 복잡한 intersection은 느릴 수 있음 |
| 에러 메시지 | 항상 이름 표시 | 4.2 미만에서 때때로 익명 표시 |

- 휴리스틱: `interface`를 기본으로 쓰고, `type`만의 기능(union 등)이 필요할 때 전환.
  - 출처: .ref/typescript/handbook-v2/Everyday Types.md

## 6. Type Assertion

- `as` 구문(JSX 호환) 또는 `<Type>` 구문(angle-bracket). 런타임 영향 없음.
- 더 구체적이거나 덜 구체적인 타입으로만 변환 가능. 불가능한 변환은 `as any as T` 이중 단언.
- Non-null assertion (`!`): `null | undefined`를 제거. 확실한 경우에만 사용.
  - 출처: .ref/typescript/handbook-v2/Everyday Types.md

## 7. 타입 추론 (Type Inference)

### Best Common Type
- 여러 표현식(예: 배열 원소)에서 공통 상위 타입을 계산한다. 후보 중 모든 다른 후보와 호환되는 타입을 선택.
- 공통 상위 타입이 후보에 없으면 union 타입으로 추론 (`(Rhino | Elephant | Snake)[]`).
  - 출처: .ref/typescript/reference/Type Inference.md

### Contextual Typing (역방향 추론)
- 표현식의 위치로부터 타입을 추론한다. 이벤트 핸들러, 콜백 파라미터 등.
- `window.onmousedown = function(mouseEvent) { ... }` → `mouseEvent`가 자동으로 `MouseEvent`로 추론.
- 적용 위치: 함수 인수, 할당 우변, type assertion, 객체/배열 리터럴, return문.
  - 출처: .ref/typescript/reference/Type Inference.md

## 8. Narrowing (타입 좁히기)

### 내장 가드
| 가드 | 대상 | 주의점 |
|------|------|--------|
| `typeof x === "string"` | 원시 타입 | `typeof null === "object"` 함정 |
| truthiness (`if (x)`) | falsy 제거 | 빈 문자열 `""`, `0`, `0n` 도 falsy |
| `===` / `!==` | 리터럴 비교 | `== null`은 `null | undefined` 동시 제거 |
| `"prop" in obj` | 프로퍼티 존재 | optional 프로퍼티는 양쪽 분기 모두 포함 |
| `x instanceof Foo` | 클래스/생성자 | prototype chain 기반 |
| 할당 | 변수 타입 갱신 | 선언된 타입(declared type) 범위 내에서만 |

- 출처: .ref/typescript/handbook-v2/Narrowing.md

### Control Flow Analysis
- if/else, switch, return, throw 등의 분기를 따라 변수 타입을 지점별로 추적한다.
- early return 이후 나머지 코드에서 해당 타입이 제거된다.
  - 출처: .ref/typescript/handbook-v2/Narrowing.md

### 사용자 정의 가드
- **Type predicate**: `function isFish(pet: Fish | Bird): pet is Fish` — 반환값이 true면 인자가 해당 타입으로 좁혀짐.
- **Assertion function**: TS 3.7+에서 단언 기반 narrowing.
  - 출처: .ref/typescript/handbook-v2/Narrowing.md

### Discriminated Union
- union 멤버가 공통 리터럴 프로퍼티(discriminant)를 가지면, 해당 프로퍼티로 분기하여 각 멤버를 구분할 수 있다.
- switch + `never`를 이용한 exhaustiveness checking: 새 멤버 추가 시 컴파일 에러 유도.
  - 출처: .ref/typescript/handbook-v2/Narrowing.md

## 9. 타입 호환성 (Type Compatibility)

### 객체 호환
- 대상(target) 타입의 모든 멤버를 소스(source)가 가지면 호환. 추가 멤버는 무시.
- 단, **object literal**은 excess property check 적용 — 알려지지 않은 프로퍼티 불허.
  - 출처: .ref/typescript/reference/Type Compatibility.md

### 함수 호환
- **파라미터**: 소스의 각 파라미터가 타겟에 대응되면 OK. 초과 파라미터 무시 (forEach 콜백 패턴).
- **반환값**: 소스 반환 타입이 타겟 반환 타입의 서브타입이어야 함.
- **파라미터 bivariance**: 기본적으로 양방향 허용 (unsound). `strictFunctionTypes`로 반변성 강제 가능.
  - 출처: .ref/typescript/reference/Type Compatibility.md

### 클래스 호환
- 인스턴스 멤버만 비교. static 멤버와 생성자는 무시.
- `private`/`protected` 멤버는 같은 클래스에서 유래해야 호환.
  - 출처: .ref/typescript/reference/Type Compatibility.md

### 제네릭 호환
- 타입 인수가 구조에 영향을 줄 때만 차이 발생. `Empty<number>`와 `Empty<string>`은 호환 (멤버가 T를 사용하지 않으므로).
  - 출처: .ref/typescript/reference/Type Compatibility.md
