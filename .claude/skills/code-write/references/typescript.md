# TypeScript Patterns Reference

research/typescript/ 7개 주제에서 추출한 코드 작성 패턴.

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

**DO:**
- `unknown`으로 받고 narrowing으로 좁힌다 (`any` 대신).
- discriminated union + `never` exhaustiveness checking으로 안전한 분기.
- `as const`로 객체/배열을 literal + readonly로 고정.
- `strictNullChecks` 활성화 필수.

**DON'T:**
- `any`는 마이그레이션 외에 사용하지 않는다.
- `null`/`undefined` 강제 변환에 의존하지 않는다.

**Narrowing 기법:**
- 내장: `typeof`, `instanceof`, truthiness, `===`, `in`, assignment
- 사용자 정의: type predicate (`pet is Fish`), assertion function
- 판별 유니온: 공통 literal 속성으로 exhaustiveness 보장

---

## 함수 타입

**DO:**
- union parameter > function overload (구현 단순, 호출 유연).
- type parameter는 관계를 표현할 때만 (단일 사용 위치면 제거).
- callback `this: void`로 arrow function 강제. 메서드는 `this: ClassName`.

**DON'T:**
- callback 매개변수를 optional로 만들지 않는다 (JS는 항상 fewer args 허용).
- `void` 반환 컨텍스트: 변수 타입 `() => void`는 값 반환 가능하지만, 직접 `: void` 표기는 금지.

**Overload 작성:**
- 구체적 시그니처 먼저, 일반적 시그니처 나중 (컴파일러가 첫 매칭 선택).
- arity만 다른 overload는 optional parameter로 통합.

---

## 객체 타입

**DO:**
- 도메인 모델 ↔ 뷰 모델 분리. excess property check를 타입 수정 신호로 활용.
- `readonly`는 속성에, `const`는 변수에.
- index signature + 명시적 속성: 반환 타입 호환 필수.

**DON'T:**
- excess property check를 `as` 단언으로 우회하지 않는다.
- `readonly` 튜플과 mutable 튜플은 호환되지 않음 주의.

**Interface vs Type:**
- 기본: `interface` (extends, 컴파일러 친화적).
- union, mapped type 필요 시: `type`.

---

## 클래스

**DO:**
- parameter property(`public x: number` in constructor)로 필드 선언+할당 통합.
- `#field` (hard private): 진정한 캡슐화. `private`는 cross-instance 접근 가능.
- abstract construct signature: `new () => Base`로 concrete 서브클래스만 허용.

**DON'T:**
- override 메서드에 필수 매개변수 추가 금지 (Liskov 위반).
- static 멤버에서 클래스 type parameter 참조 불가.
- prototype 공유가 필요하면 arrow property 대신 `this` parameter 사용.

---

## 제네릭

**DO:**
- `<T extends SomeType>`으로 제약 걸어 멤버 안전 접근.
- 조건부 타입으로 type-safe overload 대체: `T extends number ? A : B`.
- `infer`로 중첩 타입 추출: `Array<infer Item>`.
- distributive conditional이 union에 자동 분배됨. 차단하려면 `[T]`로 래핑.

**DON'T:**
- 한 번만 쓰이는 type parameter를 만들지 않는다.
- 타입 파라미터를 제약보다 넓게 반환하지 않는다 (반환은 제약이 아니라 구체 타입).

---

## 타입 조작

**DO:**
- `keyof T` + indexed access(`T[K]`)로 type-safe 속성 선택.
- template literal type으로 이벤트 패턴: `` `${Key}Changed` ``.
- mapped type에서 `as Exclude<P, K>`로 키 필터링. `+readonly` / `-?`로 modifier 제어.
- `Record<K, T>`: 객체 생성. `Pick<T, K>` / `Omit<T, K>`: 선택적 복사.

**DON'T:**
- `typeof`는 식별자/속성에만 사용. 임의 표현식 불가.

---

## 선언 & 설정

**DO:**
- `declaration: true`로 `.d.ts` 자동 생성. `package.json` `"types"` 필드로 발행.
- `.d.ts`에서 `unknown` > `any`, callback 반환은 `void` > `any`.
- `composite: true` + `references`로 multi-project 빌드.
- `typesVersions`로 TS 버전별 타입 파일 분기.

**DON'T:**
- `.d.ts`에 `/// <reference path="..." />` 사용 금지. `types`만 사용.
- 의존성 타입을 자기 타입에 복사하지 않는다.
