# 클래스 — 분석

## 1. 클래스 멤버

### Fields
- 필드 선언은 public writable 프로퍼티 생성. 초기화 값으로 타입 추론 가능.
- `strictPropertyInitialization`: 생성자에서 초기화하지 않으면 에러. 외부 라이브러리 등으로 초기화되는 경우 `name!: string` (definite assignment assertion) 사용.
- TS는 생성자에서 호출한 메서드 내부의 초기화를 추적하지 않음 — 파생 클래스가 오버라이드할 수 있으므로.
  - 출처: .ref/typescript/handbook-v2/Classes.md

### readonly
- 생성자 외부에서 재할당 불가. 초기화는 선언 시 또는 생성자에서.
  - 출처: .ref/typescript/handbook-v2/Classes.md

### Constructors
- 함수와 동일한 타입 어노테이션, 기본값, 오버로드 지원.
- 함수와의 차이: (1) type parameter 불가 (외부 클래스 선언에 속함), (2) 반환 타입 어노테이션 불가 (항상 클래스 인스턴스).
- 파생 클래스 생성자에서 `this` 접근 전 `super()` 필수.
  - 출처: .ref/typescript/handbook-v2/Classes.md

### Getters / Setters
- get만 있으면 자동으로 `readonly`. setter 타입은 getter 반환 타입에서 추론.
- TS 4.3+: getter/setter에 다른 타입 가능 (`get size(): number`, `set size(value: string | number | boolean)`).
  - 출처: .ref/typescript/handbook-v2/Classes.md

## 2. Class Heritage

### implements
- 클래스가 인터페이스 계약을 충족하는지 검사. **다중 implements 가능** (`class C implements A, B`).
- **핵심 주의**: implements는 클래스 타입을 변경하지 않는다. 파라미터 타입이 추론되지 않음 (`check(s)` → s는 any).
- optional 프로퍼티를 implements해도 해당 프로퍼티가 자동 생성되지 않음.
  - 출처: .ref/typescript/handbook-v2/Classes.md

### extends
- 기본 클래스의 모든 프로퍼티/메서드 상속 + 추가 멤버 정의.
- **오버라이드**: 파생 클래스 메서드는 기본 클래스의 서브타입이어야 함. 필수 파라미터를 추가하면 에러 — 기본 클래스 참조로 호출 시 크래시.
- **초기화 순서**: 기본 클래스 필드 → 기본 클래스 생성자 → 파생 클래스 필드 → 파생 클래스 생성자. 기본 클래스 생성자에서 파생 필드 값은 아직 미초기화.
- **declare 필드**: `target >= ES2022` 또는 `useDefineForClassFields: true` 시, 상속 필드를 더 정확한 타입으로 재선언할 때 `declare` 사용 (런타임 효과 없음).
  - 출처: .ref/typescript/handbook-v2/Classes.md

## 3. Member Visibility

| 수정자 | 접근 범위 | 비고 |
|--------|-----------|------|
| `public` (기본) | 어디서나 | 명시 불필요 |
| `protected` | 선언 클래스 + 하위 클래스 | 하위 클래스에서 public으로 노출 가능. 형제 클래스 접근 불가 |
| `private` | 선언 클래스만 | soft private — 대괄호 접근(`s["secretKey"]`) 가능, 런타임에서 접근 가능 |
| `#` (ES private) | 선언 클래스만 | hard private — 컴파일 후에도 비공개 유지. WeakMap 기반 (ES2021 이하) |

- `private`는 같은 클래스의 다른 인스턴스 간 접근 허용 (cross-instance).
- `private` 멤버는 하위 클래스에서 가시성을 확장할 수 없음.
  - 출처: .ref/typescript/handbook-v2/Classes.md

## 4. Static Members

- `static` 프로퍼티/메서드는 인스턴스가 아닌 클래스 자체에 귀속. `public`/`protected`/`private` 적용 가능.
- static 멤버도 상속됨 (`Derived.getGreeting()` → `Base.getGreeting()`).
- **제약**: `name`, `length`, `call` 등 Function 프로토타입 프로퍼티는 static으로 선언 불가.
- **제네릭 클래스의 static 멤버**: type parameter 참조 불가 — 런타임에 `Box.defaultValue`는 하나뿐 (타입 소거).
- TS/JS에는 "static class"가 없음. 싱글 인스턴스는 일반 객체나 top-level 함수로 대체.
  - 출처: .ref/typescript/handbook-v2/Classes.md

## 5. Generic Classes

- `class Box<Type> { contents: Type }` — `new`로 인스턴스 생성 시 type parameter 추론.
- static 멤버에서 type parameter 사용 불가.
  - 출처: .ref/typescript/handbook-v2/Classes.md

## 6. this in Classes

### 문제
- JS에서 `this`는 호출 컨텍스트에 따라 결정. 메서드를 변수에 할당하면 this가 달라질 수 있음.

### 해결 1: 화살표 함수 프로퍼티
- `getName = () => { return this.name }` — this를 인스턴스에 바인딩.
- 트레이드오프: (1) 런타임 this 보장, (2) **인스턴스마다 함수 복사**, (3) `super.getName` 호출 불가.

### 해결 2: this 파라미터
- `getName(this: MyClass)` — 컴파일 시 올바른 컨텍스트 검사, 런타임에 제거.
- 트레이드오프: (1) JS 호출자는 여전히 잘못 사용 가능, (2) **클래스당 함수 1개** (프로토타입 공유), (3) `super` 호출 가능.
  - 출처: .ref/typescript/handbook-v2/Classes.md

## 7. this Types

- 클래스 내에서 `this` 타입은 현재 클래스를 동적으로 참조. 하위 클래스에서 자동으로 해당 하위 클래스 타입으로 좁혀짐.
- 파라미터에 `other: this`를 쓰면 같은 클래스(또는 하위) 인스턴스만 수용.
- **this-based type guard**: `this is Type`을 메서드 반환 타입에 사용하여 narrowing.
  - `hasValue(): this is { value: T }` — lazy validation 패턴.
  - 출처: .ref/typescript/handbook-v2/Classes.md

## 8. Parameter Properties

- 생성자 파라미터에 `public`/`protected`/`private`/`readonly`를 붙이면 같은 이름의 클래스 프로퍼티가 자동 생성+할당.
- `constructor(public readonly x: number, protected y: number, private z: number) {}` — 본문 불필요.
  - 출처: .ref/typescript/handbook-v2/Classes.md

## 9. Abstract Classes

- `abstract class`는 직접 인스턴스화 불가. abstract 메서드/필드는 구현 없이 선언만.
- 구체(concrete) 하위 클래스가 모든 abstract 멤버를 구현해야 함. 미구현 시 에러.
- **Abstract construct signature**: `typeof Base`를 파라미터로 받으면 abstract 클래스 자체 전달 가능 → 에러. `new () => Base`로 구체 클래스만 수용.
  - 출처: .ref/typescript/handbook-v2/Classes.md

## 10. 클래스 간 구조적 관계

- 클래스도 구조적으로 비교됨. 명시적 상속 없이도 같은 멤버를 가지면 호환.
- **빈 클래스는 모든 타입의 상위 타입** — 어떤 값이든 할당 가능. 사용하지 말 것.
  - 출처: .ref/typescript/handbook-v2/Classes.md

## 11. Enums

### Numeric Enum
- 기본값 0부터 자동 증가. 역매핑(reverse mapping) 지원: `Enum[value]` → name.

### String Enum
- 각 멤버를 문자열 리터럴로 초기화. 역매핑 없음. 디버깅 시 의미 있는 값.

### Computed vs Constant
- Constant: 리터럴, 이전 상수 참조, 상수 표현식. Computed: 그 외 (`"123".length`).
- 모든 멤버가 리터럴이면 **union enum** — 멤버 자체가 타입으로 사용 가능.

### const enum
- 컴파일 시 완전 제거, 사용처에 값이 인라인됨. computed 멤버 불가.
- **주의**: ambient const enum은 `isolatedModules`와 비호환. 버전 불일치 시 잘못된 분기. `.d.ts` 공유 시 `preserveConstEnums` 권장.

### Objects vs Enums
- `as const` 객체로 enum 대체 가능. JS 생태계와 정렬. `type Direction = typeof ODirection[keyof typeof ODirection]`으로 union 추출.
- `keyof typeof Enum`으로 enum 키의 union 타입 획득.
  - 출처: .ref/typescript/reference/Enums.md
