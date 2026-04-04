# 함수 — 분석

## 1. 함수 타입 표현 (Function Type Expressions)

- 화살표 함수 문법과 유사: `(a: string) => void`
- 파라미터 이름은 **필수**. `(string) => void`는 "이름이 string인 any 파라미터"로 해석된다.
- type alias로 재사용: `type GreetFunction = (a: string) => void`
- 함수 타입에서 캡처된 변수(클로저)는 타입에 반영되지 않는다 — hidden state.
  - 출처: .ref/typescript/handbook-v2/More on Functions.md

## 2. Call Signatures & Construct Signatures

### Call Signature
- 함수가 프로퍼티도 가질 때 사용. function type expression으로는 프로퍼티를 표현할 수 없다.
- 객체 타입 안에서 선언: `(someArg: number): boolean` (화살표 `=>` 대신 콜론 `:` 사용).
  - 출처: .ref/typescript/handbook-v2/More on Functions.md

### Construct Signature
- `new` 키워드를 call signature 앞에 붙인다: `new (s: string): SomeObject`
- `Date`처럼 new 없이도 호출 가능한 객체는 call + construct signature를 합칠 수 있다.
  - 출처: .ref/typescript/handbook-v2/More on Functions.md

## 3. 제네릭 함수

### 기본
- 입력과 출력, 또는 두 입력 사이의 **타입 관계**를 표현할 때 사용.
- type parameter를 함수 시그니처에 선언: `function firstElement<Type>(arr: Type[]): Type | undefined`
- 호출 시 대부분 **추론(inference)**으로 타입 인수가 결정됨. 복잡한 경우 명시적 지정: `combine<string | number>(...)`.
  - 출처: .ref/typescript/handbook-v2/More on Functions.md

### 제약 (Constraints)
- `extends`로 type parameter를 제한: `<Type extends { length: number }>`
- **반환 타입 주의**: 제약 타입이 아닌 **원래 Type 그 자체**를 반환해야 한다. `{ length: minimum }`을 반환하면 에러 — 제약을 만족하지만 Type의 다른 멤버가 없을 수 있음.
  - 출처: .ref/typescript/handbook-v2/More on Functions.md

### 좋은 제네릭 작성 가이드라인
1. **Type parameter를 직접 사용하라** — `<Type>(arr: Type[])`이 `<Type extends any[]>(arr: Type)`보다 나음. 후자는 반환이 `any`로 풀림.
2. **Type parameter를 최소화하라** — 두 값을 관계짓지 않는 type parameter는 불필요한 복잡성.
3. **한 번만 등장하면 재고하라** — type parameter가 시그니처에서 1회만 쓰이면 관계를 표현하지 않으므로 제네릭이 아닌 구체 타입으로 충분.
  - 출처: .ref/typescript/handbook-v2/More on Functions.md

## 4. Optional / Default / Rest 파라미터

### Optional
- `?`로 선언. 실제 타입은 `T | undefined`.
- 기본값이 있으면 함수 본문에서 `undefined`가 대체되어 `T` 타입으로 사용.
- optional 파라미터는 required 파라미터 뒤에 와야 한다.
  - 출처: .ref/typescript/handbook-v1/Functions.md

### Default
- `= value`로 선언. 타입에서는 optional과 동일하게 보임 (`lastName?: string`).
- required 파라미터 앞에 올 수 있지만, 그 경우 호출 시 `undefined`를 명시적으로 전달해야 함.
  - 출처: .ref/typescript/handbook-v1/Functions.md

### Rest
- `...args: T[]` 형태. `Array<T>`, `T[]`, 또는 tuple 타입만 가능.
- spread로 인수 전달 시 배열이 가변 길이로 추론되어 에러 발생 가능 → `as const`로 해결.
  - 출처: .ref/typescript/handbook-v2/More on Functions.md

### 콜백의 optional 파라미터 주의
- 콜백 타입에서 `index?: number`는 "구현 시 index를 안 넘길 수도 있다"는 의미.
- **규칙**: 콜백 타입에 optional 파라미터를 쓰지 말 것 — 호출자가 적은 파라미터를 가진 콜백을 넘기는 것은 JS 특성상 항상 가능.
  - 출처: .ref/typescript/handbook-v2/More on Functions.md

## 5. 함수 오버로드

### 구조
- **overload signatures** (2개 이상) + **implementation signature** (1개, 외부에서 호출 불가).
- implementation signature는 모든 overload signature와 호환되어야 한다.
- 컴파일러는 overload list를 위에서 아래로 순회하여 첫 일치를 선택 → **구체적인 것을 먼저** 배치.
  - 출처: .ref/typescript/handbook-v2/More on Functions.md

### 핵심 제약
- implementation signature는 외부에서 보이지 않음. overload가 2개 있으면 호출 가능한 시그니처도 2개뿐.
- TS는 호출을 **단일 overload**로만 resolve — union 파라미터를 넘기면 어느 overload에도 안 맞을 수 있다.
  - 출처: .ref/typescript/handbook-v2/More on Functions.md

### 가이드라인
- **가능하면 union 파라미터를 선호** — overload 대비 호출이 유연하고 implementation이 단순.
- overload가 필요한 경우: 인자 수가 다르거나, 반환 타입이 인자에 따라 완전히 다를 때.
  - 출처: .ref/typescript/handbook-v2/More on Functions.md

## 6. this 파라미터

- JS에서 `this`는 호출 컨텍스트에 따라 결정. TS는 code flow로 추론하지만, 명시가 필요한 경우가 많다.
- 파라미터 목록 첫 번째에 `this: Type`으로 선언 (JS에서 this는 파라미터 이름으로 예약됨).
- 콜백 API에서 `this: void`로 선언하면 this 사용을 금지 — 화살표 함수 전달 강제.
- 화살표 함수는 this를 캡처하여 `this: void` 제약을 우회하지만, **인스턴스마다 함수 생성** (프로토타입 공유 안 됨).
  - 출처: .ref/typescript/handbook-v2/More on Functions.md, .ref/typescript/handbook-v1/Functions.md

## 7. void 반환 타입의 특수 동작

- **contextual void**: `type voidFunc = () => void`로 타입이 지정된 함수는 실제로 값을 반환해도 된다. 반환값은 `void`로 무시됨.
- 이 덕분에 `src.forEach((el) => dst.push(el))` 같은 코드가 동작 — `push`는 number를 반환하지만 `forEach` 콜백은 void 기대.
- **예외**: 함수 선언/표현식에서 직접 `: void`를 명시하면 값 반환 시 에러.
- `void !== undefined` — TS에서 서로 다른 타입.
  - 출처: .ref/typescript/handbook-v2/More on Functions.md

## 8. 함수 관련 특수 타입 정리

| 타입 | 함수 맥락에서의 의미 |
|------|---------------------|
| `void` | 반환값 없음 (contextual void는 반환값 무시) |
| `never` | 함수가 절대 정상 반환하지 않음 (throw / 무한루프) |
| `unknown` | 임의 값 수용, 사용 전 narrowing 필수 — `JSON.parse` 반환에 적합 |
| `object` | 비원시 타입. 함수 값도 object에 해당 |
| `Function` | bind/call/apply를 가진 모든 함수. 반환이 any — 사용 자제, `() => void` 선호 |

- 출처: .ref/typescript/handbook-v2/More on Functions.md
