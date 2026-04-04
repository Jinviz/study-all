# 제네릭 심층 — 분석

## 1. 제네릭 타입

### 함수/인터페이스/클래스
- 제네릭 함수 타입: `<Type>(arg: Type) => Type` 또는 call signature `{ <Type>(arg: Type): Type }`.
- **인터페이스 레벨 type parameter** vs **call signature 레벨 type parameter**: 전자(`GenericIdentityFn<number>`)는 인터페이스 전체에 타입을 고정, 후자(`GenericIdentityFn`)는 호출마다 다른 타입 가능.
- 제네릭 enum, namespace는 불가.
  - 출처: .ref/typescript/handbook-v2/Type Manipulation/Generics.md

### type parameter 제약 간 참조
- `<Type, Key extends keyof Type>` — type parameter가 다른 type parameter를 제약으로 사용 가능. 존재하지 않는 프로퍼티 접근을 방지.
  - 출처: .ref/typescript/handbook-v2/Type Manipulation/Generics.md

### 제네릭 기본값 (Generic Parameter Defaults)
- `<T extends HTMLElement = HTMLDivElement>` — 기본값이 있으면 optional. 추론 실패 시 기본 타입 사용.
- 규칙: (1) optional type parameter 뒤에 required 올 수 없음, (2) 기본 타입은 제약을 만족해야 함, (3) 명시 시 required만 필수.
  - 출처: .ref/typescript/handbook-v2/Type Manipulation/Generics.md

### 클래스 팩토리 패턴
- `function create<Type>(c: { new(): Type }): Type` — construct signature + 제네릭으로 팩토리 구현.
- 상속 관계 제약: `function createInstance<A extends Animal>(c: new () => A): A`
  - 출처: .ref/typescript/handbook-v2/Type Manipulation/Generics.md

## 2. Conditional Types

### 기본 구조
- `SomeType extends OtherType ? TrueType : FalseType` — 타입 레벨 if문.
- 제네릭과 결합 시 강력: 오버로드 3개를 `NameOrId<T extends number | string>` 하나로 대체.
  - 출처: .ref/typescript/handbook-v2/Type Manipulation/Conditional Types.md

### Conditional Type Constraints
- true 분기에서 타입이 좁혀짐: `T extends { message: unknown } ? T["message"] : never` — message 프로퍼티가 있으면 추출, 없으면 never.
- 배열 평탄화: `T extends any[] ? T[number] : T`
  - 출처: .ref/typescript/handbook-v2/Type Manipulation/Conditional Types.md

### infer 키워드
- true 분기에서 새 type variable을 선언적으로 도입: `Type extends Array<infer Item> ? Item : Type`.
- 함수 반환 타입 추출: `Type extends (...args: never[]) => infer Return ? Return : never`.
- 오버로드 함수에서 **마지막 시그니처**로부터 추론.
  - 출처: .ref/typescript/handbook-v2/Type Manipulation/Conditional Types.md

### 분산 조건부 타입 (Distributive Conditional Types)
- 제네릭 type parameter에 **union**이 전달되면 각 멤버에 개별 적용 후 union으로 합산.
- `ToArray<string | number>` → `string[] | number[]` (not `(string | number)[]`).
- **분산 방지**: `[Type] extends [any]`로 양쪽을 대괄호로 감싸면 union이 한 덩어리로 처리.
  - 출처: .ref/typescript/handbook-v2/Type Manipulation/Conditional Types.md

## 3. Variance (공변/반변)

### 개념
- **공변(covariant)**: `Producer<Cat>` → `Producer<Animal>` OK. T가 출력(반환) 위치.
- **반변(contravariant)**: `Consumer<Animal>` → `Consumer<Cat>` OK. T가 입력(파라미터) 위치.
- **불변(invariant)**: T가 입출력 양쪽에 사용되면 양방향 모두 불가.

### Variance Annotations
- `in T` (반변), `out T` (공변), `in out T` (불변) — 극히 드문 순환 타입에서만 필요.
- TS는 구조적으로 variance를 자동 추론. annotation은 인스턴스 비교 시에만 적용, 구조적 비교에는 무영향.
- **절대 구조적 동작과 다르게 작성하지 말 것.**
  - 출처: .ref/typescript/handbook-v2/Type Manipulation/Generics.md

## 4. 유틸리티 타입

### 객체 변환
| 타입 | 동작 |
|------|------|
| `Partial<T>` | 모든 프로퍼티를 optional로 |
| `Required<T>` | 모든 프로퍼티를 required로 |
| `Readonly<T>` | 모든 프로퍼티를 readonly로 |
| `Record<K, T>` | 키 K, 값 T인 객체 타입 |
| `Pick<T, K>` | T에서 K에 해당하는 프로퍼티만 선택 |
| `Omit<T, K>` | T에서 K에 해당하는 프로퍼티 제거 |

### Union 필터링
| 타입 | 동작 |
|------|------|
| `Exclude<U, E>` | union U에서 E에 할당 가능한 멤버 제거 |
| `Extract<T, U>` | T에서 U에 할당 가능한 멤버만 추출 |
| `NonNullable<T>` | null, undefined 제거 |

### 함수/클래스 관련
| 타입 | 동작 |
|------|------|
| `Parameters<T>` | 함수 파라미터 타입을 tuple로 추출 |
| `ConstructorParameters<T>` | 생성자 파라미터 tuple |
| `ReturnType<T>` | 함수 반환 타입 |
| `InstanceType<T>` | 생성자의 인스턴스 타입 |

### this 관련
| 타입 | 동작 |
|------|------|
| `ThisParameterType<T>` | this 파라미터 타입 추출 |
| `OmitThisParameter<T>` | this 파라미터 제거된 함수 타입 |
| `ThisType<T>` | 객체 리터럴 메서드의 this 컨텍스트 마커 |

### 기타
| 타입 | 동작 |
|------|------|
| `Awaited<T>` | Promise를 재귀적으로 unwrap |
| `NoInfer<T>` | 추론 차단 (TS 5.4+) |

### 문자열 조작 (Intrinsic)
- `Uppercase<S>`, `Lowercase<S>`, `Capitalize<S>`, `Uncapitalize<S>`

  - 출처: .ref/typescript/reference/Utility Types.md
