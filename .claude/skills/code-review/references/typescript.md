# TypeScript Review Checklist

research/typescript/ 7개 주제에서 추출한 리뷰 기준.

## Table of Contents

1. [타입 시스템 기본](#타입-시스템-기본)
2. [함수 타입](#함수-타입)
3. [객체 타입](#객체-타입)
4. [클래스](#클래스)
5. [제네릭](#제네릭)
6. [타입 조작](#타입-조작)
7. [선언 & 설정](#선언--설정)

---

## 타입 시스템 기본

### CRITICAL

- **any 남용** — 마이그레이션이 아닌 코드에서 `any` 사용. 타입 체크 무력화. → `unknown`으로 받고 narrowing으로 좁힌다.
- **Function 타입 사용** — `Function`은 매개변수/반환 타입 정보가 없어 반환이 `any`로 전파됨. 사실상 타입 안전성 제거. → 구체적 함수 시그니처로 교체 (`(event: Event) => void`, `() => void` 등).
- **strictNullChecks 비활성화** — null/undefined 관련 버그 미탐지. `strictNullChecks` off 시 null/undefined가 모든 타입의 하위 타입이 되어 할당 에러 없음. → tsconfig에서 활성화 필수.
- **모순 가능한 상태 타입** — `isLoading: boolean`과 `isError: boolean`을 별도 필드로 정의하면 `isLoading=true, isError=true` 같은 불가능한 조합이 허용됨. → discriminated union으로 통합: `type State = { status: 'idle' } | { status: 'loading' } | { status: 'error'; error: Error } | { status: 'success'; data: T }`. 공통 discriminant(`status`) + 리터럴 값으로 분기.

### WARNING

- **exhaustiveness 미보장** — union 타입 분기에서 모든 case 미처리. 새 variant 추가 시 컴파일 에러 없음. → switch default에서 `const _exhaustive: never = value` 할당으로 미처리 case를 컴파일 에러로 강제.
- **non-null assertion(!) 남발** — `value!.prop` 형태. `null | undefined`를 타입에서 제거하지만 런타임 검증 없으므로 실제 null일 때 에러 은폐. → 조건 체크(`if (value)`) 후 접근 또는 optional chaining(`value?.prop`). `!`는 외부 라이브러리 초기화 등 확실한 경우에만 사용.
- **type assertion(as) 남용** — `value as SomeType`으로 타입 시스템 우회. → narrowing 5가지 기법으로 대체: (1) `typeof` (원시), (2) `instanceof` (클래스), (3) `in` (프로퍼티 존재), (4) discriminated union (리터럴 분기), (5) type predicate (`pet is Fish`).

### INFO

- **as const 미사용** — 상수 객체/배열이 넓은 타입으로 추론되어 리터럴 기반 API(`method: "GET"` 등)에 할당 불가, spread 시 가변 길이로 추론되어 에러. → `as const`로 literal + readonly 고정.

---

## 함수 타입

### WARNING

- **overload 대신 union parameter** — union parameter로 해결 가능한 경우에 overload 사용. 구현 복잡, 호출 유연성 감소. → union parameter 검토.
- **한 번만 쓰이는 type parameter** — 관계 표현 없이 제네릭 사용. 불필요한 복잡도. → 제거하고 직접 타입 명시.
- **callback 매개변수를 optional로** — JS는 항상 fewer args 허용. optional 표기 무의미. → required로 선언.

### INFO

- **overload 시그니처 순서** — 일반적 시그니처가 구체적 시그니처 앞에 위치. 컴파일러가 첫 매칭 선택하므로 구체적 overload 미도달. → 구체적 시그니처 먼저.

---

## 객체 타입

### WARNING

- **excess property check를 as로 우회** — object literal 직접 할당의 안전장치(`as` 단언) 무시. 오타/잉여 속성 미탐지, 타입 시스템이 잡아야 할 에러가 통과됨. → 타입 정의를 수정하거나 중간 변수 사용.
- **interface와 type alias 혼용 기준 부재** — 일관성 없이 섞어 사용. → 기본 `interface`(extends, 컴파일 성능), union/mapped type 필요 시 `type`.
- **도메인 모델과 뷰 모델 미분리** — API 응답 타입을 UI에 직접 사용. API 변경 시 UI 전체에 변경 전파. → DTO/domain/view 타입 분리.
- **Liskov Principle violation** — override 메서드에 필수 매개변수 추가. 기본 클래스 참조로 호출 시 런타임 크래시. → 추가 매개변수는 optional로.

### INFO

- **readonly 미적용** — 불변이어야 할 속성에 readonly 누락. → 의도적 불변 속성에 `readonly` 적용.

---

## 클래스

### WARNING

- **#field (hard private) 미사용** — `private`은 soft private으로 대괄호 접근(`s["key"]`) 가능, cross-instance 접근 허용. 런타임에서도 접근 가능. → 보안이 중요하면 `#field` 사용 (WeakMap 기반, 컴파일 후에도 비공개 유지).
- **static에서 클래스 type parameter 참조** — 컴파일 에러. 타입 소거로 런타임에 `Box.defaultValue`는 하나만 존재하여 인스턴스별 타입 구분 불가. → static 전용 제네릭 사용.

### INFO

- **parameter property 미사용** — constructor에서 필드 선언과 할당이 분리되어 중복. → `constructor(public readonly x: number, protected y: number)` 형태로 통합.

---

## 제네릭

### CRITICAL

- **타입 파라미터를 제약보다 넓게 반환** — `<T extends Foo>(...): T` 인데 실제로 Foo를 반환. 호출자가 구체 타입을 기대하지만 제약만 반환되어 타입 불일치. → 반환 타입을 구체 타입으로 명시하거나, 제약이 아닌 T 그 자체를 반환.

### WARNING

- **분배적 조건부 타입 의도치 않은 분배** — `T extends U ? X : Y`에서 union T가 각 멤버에 개별 적용 후 union으로 합산. `ToArray<string | number>` = `string[] | number[]`. → 분배 방지 필요 시 `[T] extends [U]`로 래핑.
- **infer 위치 오류** — `infer`를 조건부 타입 extends 절 밖에서 사용 시도. → `T extends Array<infer Item> ? Item : never` 형태. infer는 true 분기에서만 참조 가능.

### INFO

- **Utility Types 미활용** — `Pick`, `Omit`, `Partial`, `Required`, `Record`, `Exclude`, `Extract`, `NonNullable`, `ReturnType`, `Parameters` 등으로 해결 가능한 타입을 수동 정의. → 내장 utility type 활용.

---

## 타입 조작

### WARNING

- **typeof를 임의 표현식에 사용** — `typeof someFunc()` 불가. 식별자/속성에만 사용. → 반환값 타입이 필요하면 `ReturnType<typeof someFunc>`.
- **mapped type에서 키 필터링 미적용** — 불필요한 속성 포함. → `as Exclude<P, K>`로 키 필터링. never를 생산하면 해당 키 자동 제거.

### INFO

- **template literal type 미활용** — 이벤트 패턴(`` on${Event}Changed ``)을 string으로 처리. union cross-product, 제네릭 이벤트 추론 등 타입 안전성 누락. → template literal type으로 패턴 타입화.
- **조합 패턴 미활용** — `keyof` + indexed access, mapped type + conditional, template literal + 제네릭 등 조합으로 해결 가능한 타입을 복잡하게 수동 정의. → 조합 패턴 적용.

---

## 선언 & 설정

### WARNING

- **.d.ts에서 any 사용** — 라이브러리 타입이 any로 유출되어 소비자 코드의 타입 안전성 전파적으로 하락. → `unknown` 사용, 콜백 반환은 `void`.
- **/// reference path 사용** — deprecated 참조 방식. `path`는 파일 간 순서 의존성을 만듦. → `/// <reference types="..." />` 또는 `import`만 사용.
- **의존성 타입을 자기 타입에 복사** — 버전 불일치 리스크. → 의존성에서 직접 import.

### INFO

- **composite + references 미사용** — multi-project 빌드에서 증분 빌드 불가. → `composite: true` + `references` 설정.
- **typesVersions 미설정** — TS 버전별 타입 파일 분기 필요한데 단일 타입만 제공. → `typesVersions` 설정.
