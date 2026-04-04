# 객체 타입 — 분석

## 1. 객체 타입 표현 3가지

- **익명 객체 타입**: `{ name: string; age: number }` — 인라인 사용.
- **interface**: 선언 병합 가능, `extends`로 확장, 에러 메시지에 항상 이름 표시.
- **type alias**: union/intersection/mapped 등 조합 가능, 재선언 불가.
- 셋 모두 구조적 타입 시스템에서 동일하게 동작 — 형태(shape)만 맞으면 호환.
  - 출처: .ref/typescript/handbook-v2/Object Types.md

## 2. Property Modifiers

### Optional (`?`)
- `prop?: T`는 `prop: T | undefined`로 동작 (strictNullChecks 하에서).
- 구조분해 + 기본값으로 깔끔하게 처리: `{ shape, xPos = 0, yPos = 0 }: PaintOptions`
- 구조분해 내부에 타입 어노테이션 불가 — `shape: Shape`는 "shape을 Shape라는 변수로 재명명"이라는 JS 문법.
  - 출처: .ref/typescript/handbook-v2/Object Types.md

### readonly
- 프로퍼티 재할당 방지 (컴파일 타임). 내부 값 변경은 허용 (`home.resident.age++` OK, `home.resident = ...` Error).
- readonly는 호환성 검사에 영향 없음 — readonly 프로퍼티를 가진 타입과 mutable 타입은 상호 할당 가능. aliasing으로 우회 가능.
- 변수는 `const`, 프로퍼티는 `readonly`.
  - 출처: .ref/typescript/handbook-v2/Object Types.md, .ref/typescript/handbook-v1/Interfaces.md

### Index Signatures
- 미리 알 수 없는 프로퍼티 이름의 타입을 기술: `[index: string]: number`
- 허용 키 타입: `string`, `number`, `symbol`, template string 패턴, 이들의 union.
- number 인덱서의 반환 타입은 string 인덱서의 반환 타입의 하위 타입이어야 함 — JS가 number를 string으로 변환해서 인덱싱하기 때문.
- string index signature가 있으면 **모든 명시적 프로퍼티**도 해당 반환 타입과 호환되어야 함.
- template string index: `[key: \`x-${string}\`]: string` — 특정 패턴만 허용.
- `readonly` index signature로 인덱스 쓰기 방지 가능.
  - 출처: .ref/typescript/handbook-v2/Object Types.md

## 3. Excess Property Checks

- **object literal을 직접 할당**할 때만 작동 — 대상 타입에 없는 프로퍼티가 있으면 에러.
- 변수를 경유하면 구조적 호환 규칙만 적용 (excess check 없음). 단, 공통 프로퍼티가 하나도 없으면 에러.
- 우회 방법: (1) `as SquareConfig` 단언, (2) index signature 추가 `[propName: string]: unknown`, (3) 중간 변수 경유.
- 대부분의 excess property 에러는 실제 버그 — 우회보다 타입 선언 수정을 우선 고려.
  - 출처: .ref/typescript/handbook-v2/Object Types.md

## 4. Extending Types

### extends (interface)
- `interface B extends A` — A의 멤버를 복사 + 새 멤버 추가.
- 다중 확장 가능: `interface ColorfulCircle extends Colorful, Circle {}`
  - 출처: .ref/typescript/handbook-v2/Object Types.md

### Intersection (`&`)
- `type ColorfulCircle = Colorful & Circle` — 모든 멤버 결합.
- 함수 파라미터에서 인라인 사용 가능: `circle: Colorful & Circle`
  - 출처: .ref/typescript/handbook-v2/Object Types.md

### extends vs `&` — 충돌 처리 차이
- **interface 선언 병합**: 같은 이름의 프로퍼티가 호환 불가하면 **컴파일 에러**.
- **intersection**: 호환 불가한 프로퍼티가 합쳐지면 해당 프로퍼티가 **`never`**가 됨 (에러 없이 진행, 사용 시 문제).
- 성능: `extends`가 `&`보다 컴파일러 친화적.
  - 출처: .ref/typescript/handbook-v2/Object Types.md

## 5. Generic Object Types

- `interface Box<Type> { contents: Type }` — type parameter로 재사용 가능한 컨테이너.
- type alias도 제네릭 가능: `type Box<Type> = { contents: Type }`.
- type alias는 객체 외에도 `type OrNull<T> = T | null` 같은 헬퍼 표현 가능.
- `Array<T>`는 내장 제네릭 객체 타입. `number[]`는 `Array<number>`의 단축형.
  - 출처: .ref/typescript/handbook-v2/Object Types.md

### ReadonlyArray
- `ReadonlyArray<T>` / `readonly T[]` — 변형 메서드(push, pop 등) 제거.
- 생성자 없음 (`new ReadonlyArray(...)` 불가). 일반 배열에서 할당으로 생성.
- `readonly T[]` → `T[]` 할당 불가 (역방향 비호환).
  - 출처: .ref/typescript/handbook-v2/Object Types.md

## 6. Tuple Types

- 고정 길이 + 위치별 타입이 다른 배열: `[string, number]`
- 범위 밖 인덱스 접근 시 에러. 구조분해로 이름 부여 가능.
- **Optional 원소**: `[number, number, number?]` — 끝에만 가능, `length` 타입에 반영 (`2 | 3`).
- **Rest 원소**: `[string, ...boolean[], number]` — 가변 길이, rest 파라미터와 대응.
- **readonly tuple**: `readonly [string, number]`. `as const`로 생성된 배열 리터럴은 readonly tuple.
- readonly tuple ≠ mutable tuple — `readonly [3, 4]`를 `[number, number]`에 할당 불가 (변경 가능성 보장 불가).
  - 출처: .ref/typescript/handbook-v2/Object Types.md

## 7. Interface 고급 패턴

### implements
- 클래스가 인터페이스 계약을 충족하도록 강제. **인스턴스 측만 검사** — 생성자(static 측)는 미포함.
- 생성자 시그니처를 강제하려면 별도의 construct signature 인터페이스 + 팩토리 함수 패턴.
  - 출처: .ref/typescript/handbook-v1/Interfaces.md

### Hybrid Types
- 함수이면서 프로퍼티도 가진 객체: call signature + 일반 프로퍼티를 한 인터페이스에 결합.
- 3rd-party JS 라이브러리 타이핑에서 자주 사용.
  - 출처: .ref/typescript/handbook-v1/Interfaces.md

### Interface extending Class
- 인터페이스가 클래스를 extends하면 멤버(private/protected 포함)를 상속하되 구현은 미포함.
- private/protected 멤버가 포함된 인터페이스는 해당 클래스 또는 그 하위 클래스만 implement 가능.
  - 출처: .ref/typescript/handbook-v1/Interfaces.md
