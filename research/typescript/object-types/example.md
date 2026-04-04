# 객체 타입 — 예제

## 1. readonly의 얕은 보호

```ts
interface Home {
  readonly resident: { name: string; age: number };
}

function visitForBirthday(home: Home) {
  home.resident.age++;            // OK — 내부 값 변경은 허용
}

function evict(home: Home) {
  home.resident = {               // Error — 프로퍼티 자체 재할당은 불가
    name: "Victor",
    age: 42,
  };
}
```

readonly는 프로퍼티 참조의 재할당만 막는다. 깊은 불변성은 보장하지 않는다.

- 출처: .ref/typescript/handbook-v2/Object Types.md

## 2. readonly aliasing 우회

```ts
interface Person {
  name: string;
  age: number;
}
interface ReadonlyPerson {
  readonly name: string;
  readonly age: number;
}

let writable: Person = { name: "Alice", age: 42 };
let readonlyRef: ReadonlyPerson = writable; // OK — 호환됨

writable.age++;
console.log(readonlyRef.age); // 43 — aliasing으로 값이 변경됨
```

readonly는 호환성 검사에 영향 없음. mutable 참조가 살아 있으면 변경 가능.

- 출처: .ref/typescript/handbook-v2/Object Types.md

## 3. Index Signature — number/string 인덱서 관계

```ts
interface Animal { name: string }
interface Dog extends Animal { breed: string }

// Error: number 인덱서 반환이 string 인덱서 반환의 하위 타입이 아님
interface NotOkay {
  [x: number]: Animal;  // number → Animal
  [x: string]: Dog;     // string → Dog (Animal의 하위)
}
// 올바른 방향: string → Animal, number → Dog (Dog extends Animal)
```

JS가 number를 string으로 변환해서 인덱싱하므로, `obj[0]`과 `obj["0"]`은 같은 프로퍼티.

- 출처: .ref/typescript/handbook-v2/Object Types.md

## 4. Template String Index Signature

```ts
interface HeadersResponse {
  "content-type": string;
  date: string;
  [headerName: `x-${string}`]: string;  // x- 프리픽스만 허용
}

function handle(r: HeadersResponse) {
  const type = r["content-type"];   // OK
  const custom = r["x-powered-by"]; // OK
  const origin = r.origin;          // Error: 알 수 없는 프로퍼티
}
```

template string 패턴으로 특정 형식의 키만 허용하는 유연한 인덱스 시그니처.

- 출처: .ref/typescript/handbook-v1/Interfaces.md

## 5. Excess Property Check

```ts
interface SquareConfig {
  color?: string;
  width?: number;
}

// Error — object literal 직접 전달 시 excess check
createSquare({ colour: "red", width: 100 });

// OK — 중간 변수 경유 시 구조적 호환만 체크
let opts = { colour: "red", width: 100 };
createSquare(opts); // width가 공통이므로 OK

// OK — index signature로 추가 프로퍼티 허용
interface FlexSquareConfig {
  color?: string;
  width?: number;
  [propName: string]: unknown;
}
```

object literal에만 적용되는 특별 검사. 대부분 실제 버그(오타 등)를 잡아준다.

- 출처: .ref/typescript/handbook-v2/Object Types.md

## 6. extends vs Intersection — 충돌 처리

```ts
// interface 선언 병합 — 충돌 시 에러
interface Person { name: string }
interface Person { name: number } // Error: 'name'이 호환 불가

// intersection — 충돌 시 never
interface P1 { name: string }
interface P2 { name: number }
type Staff = P1 & P2;

declare const s: Staff;
s.name; // type: never (string & number)
```

interface는 충돌을 즉시 에러로 잡고, intersection은 never로 조용히 합성된다.

- 출처: .ref/typescript/handbook-v2/Object Types.md

## 7. Generic Object Type

```ts
interface Box<Type> {
  contents: Type;
}

let stringBox: Box<string> = { contents: "hello" };
let numberBox: Box<number> = { contents: 42 };

// 제네릭 함수와 결합 — overload 불필요
function setContents<Type>(box: Box<Type>, newContents: Type) {
  box.contents = newContents;
}

// type alias도 가능 + 객체 외 표현
type OrNull<Type> = Type | null;
type OneOrMany<Type> = Type | Type[];
```

type parameter로 컨테이너를 재사용. 타입별 인터페이스/오버로드 폭발을 방지.

- 출처: .ref/typescript/handbook-v2/Object Types.md

## 8. ReadonlyArray — 양방향 할당 비대칭

```ts
let x: readonly string[] = [];
let y: string[] = [];

x = y; // OK — mutable을 readonly에 할당
y = x; // Error — readonly를 mutable에 할당 불가
```

`readonly T[]`는 `T[]`의 상위 타입처럼 동작. 변경 메서드가 없으므로 역할당 불가.

- 출처: .ref/typescript/handbook-v2/Object Types.md

## 9. Tuple — rest 원소와 함수 파라미터 대응

```ts
type StringNumberBooleans = [string, number, ...boolean[]];

// rest parameter와 동일하게 동작
function readInput(...args: [string, number, ...boolean[]]) {
  const [name, version, ...flags] = args;
}

// 위와 동일:
function readInput2(name: string, version: number, ...flags: boolean[]) {}
```

tuple + rest 원소로 가변 인자의 최소 개수를 보장하면서 타입 안전성을 유지.

- 출처: .ref/typescript/handbook-v2/Object Types.md

## 10. readonly Tuple과 as const

```ts
let point = [3, 4] as const; // readonly [3, 4]

function distanceFromOrigin([x, y]: [number, number]) {
  return Math.sqrt(x ** 2 + y ** 2);
}

distanceFromOrigin(point); // Error: readonly [3, 4]는 mutable [number, number]에 할당 불가
```

`as const`는 readonly tuple을 생성. mutable tuple을 기대하는 곳에 전달 불가.

- 출처: .ref/typescript/handbook-v2/Object Types.md

## 11. Interface로 생성자 타이핑 — 팩토리 패턴

```ts
interface ClockConstructor {
  new (hour: number, minute: number): ClockInterface;
}
interface ClockInterface {
  tick(): void;
}

function createClock(ctor: ClockConstructor, h: number, m: number): ClockInterface {
  return new ctor(h, m);
}

class DigitalClock implements ClockInterface {
  constructor(h: number, m: number) {}
  tick() { console.log("beep beep"); }
}

let digital = createClock(DigitalClock, 12, 17);
```

`implements`는 인스턴스 측만 검사. 생성자 시그니처는 별도 인터페이스 + 팩토리로 강제.

- 출처: .ref/typescript/handbook-v1/Interfaces.md

## 12. Interface extending Class — private 멤버 제한

```ts
class Control {
  private state: any;
}

interface SelectableControl extends Control {
  select(): void;
}

class Button extends Control implements SelectableControl {
  select() {} // OK — Control의 하위 클래스
}

class ImageControl implements SelectableControl {
  private state: any;
  select() {} // Error — Control에서 유래한 state가 아님
}
```

private 멤버를 가진 인터페이스는 해당 클래스의 하위 클래스만 구현 가능.

- 출처: .ref/typescript/handbook-v1/Interfaces.md
