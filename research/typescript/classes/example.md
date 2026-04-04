# 클래스 — 예제

## 1. 생성자 오버로드

```ts
class Point {
  x: number = 0;
  y: number = 0;

  constructor(x: number, y: number);
  constructor(xy: string);
  constructor(x: string | number, y: number = 0) {
    // ...
  }
}
```

생성자에는 type parameter와 반환 타입 어노테이션을 ���용할 수 없다.

- 출처: .ref/typescript/handbook-v2/Classes.md

## 2. Getter/Setter 비대칭 타입 (TS 4.3+)

```ts
class Thing {
  _size = 0;

  get size(): number {
    return this._size;
  }

  set size(value: string | number | boolean) {
    let num = Number(value);
    if (!Number.isFinite(num)) {
      this._size = 0;
      return;
    }
    this._size = num;
  }
}
```

setter는 다양한 타입을 수용하고, getter는 정규화된 타입을 반환.

- 출��: .ref/typescript/handbook-v2/Classes.md

## 3. implements는 타입을 변경하지 않는다

```ts
interface Checkable {
  check(name: string): boolean;
}

class NameChecker implements Checkable {
  check(s) {           // s는 any — string으로 추론되지 않음!
    return s.toLowerCase() === "ok";
  }
}
```

implements는 계약 충족 검사만 수행. 파라미터 타입 추론에 영향 없음.

- 출처: .ref/typescript/handbook-v2/Classes.md

## 4. 메서드 오버라이드 — 서브타입 강제

```ts
class Base {
  greet() {
    console.log("Hello, world!");
  }
}

class Derived extends Base {
  greet(name: string) { // Error: 필수 파라미터 추가 시 서브타입 아님
    console.log(`Hello, ${name.toUpperCase()}`);
  }
}

// 올바른 오버라이드:
class DerivedOK extends Base {
  greet(name?: string) { // optional이면 Base.greet()와 호환
    if (name === undefined) super.greet();
    else console.log(`Hello, ${name.toUpperCase()}`);
  }
}
```

기본 클래스 참조로 호출해도 크래시하지 않도록 서브타입 관계를 강제.

- 출처: .ref/typescript/handbook-v2/Classes.md

## 5. 초기화 순서 함정

```ts
class Base {
  name = "base";
  constructor() {
    console.log("My name is " + this.name);
  }
}

class Derived extends Base {
  name = "derived";
}

const d = new Derived(); // "My name is base" 출력
```

기본 클래스 생성자 실행 시점에 파생 클래스 필드는 아직 초기화되지 않음.

- 출처: .ref/typescript/handbook-v2/Classes.md

## 6. private vs `#` — soft vs hard

```ts
class MySafe {
  private secretKey = 12345;    // soft private
  #realSecret = "hidden";       // hard private
}

const s = new MySafe();
console.log(s["secretKey"]);    // OK — bracket notation으로 우회 가능
console.log(s.#realSecret);     // Error — 컴파일 후에도 접근 불가
```

런타임 비공개가 필요하면 `#`를 사용. TS `private`는 타입 검사 시점만 차단.

- 출처: .ref/typescript/handbook-v2/Classes.md

## 7. protected 노출과 형제 클래스 제한

```ts
class Base {
  protected x: number = 1;
}

class Derived1 extends Base {
  protected x: number = 5;
}

class Derived2 extends Base {
  f1(other: Derived2) { other.x = 10; } // OK — 같은 클래스 계열
  f2(other: Derived1) { other.x = 10; } // Error — 형제 클래스 접근 불가
}
```

protected는 자기 클래스 계열 내에서만 접근. 형제 클래스의 protected에 접근 불가.

- 출처: .ref/typescript/handbook-v2/Classes.md

## 8. this 타입과 this-based type guard

```ts
class Box<T> {
  value?: T;

  hasValue(): this is { value: T } {
    return this.value !== undefined;
  }
}

const box = new Box<string>();
box.value = "Gameboy";

box.value;  // string | undefined

if (box.hasValue()) {
  box.value; // string — undefined 제거됨
}
```

`this is Type` 반환으로 lazy validation 패턴 구현. undefined를 조건부로 제거.

- 출처: .ref/typescript/handbook-v2/Classes.md

## 9. Parameter Properties

```ts
class Params {
  constructor(
    public readonly x: number,
    protected y: number,
    private z: number
  ) {
    // 본문 불필요 — 자동으로 프로퍼티 생성+할당
  }
}

const a = new Params(1, 2, 3);
console.log(a.x); // OK — public readonly
console.log(a.z); // Error — private
```

visibility modifier를 생성자 파라미터에 붙이면 선언+할당 보일러플레이트 제거.

- 출처: .ref/typescript/handbook-v2/Classes.md

## 10. Abstract 클래스 + construct signature

```ts
abstract class Base {
  abstract getName(): string;
  printName() {
    console.log("Hello, " + this.getName());
  }
}

// typeof Base를 받으면 abstract 클래스 자체 전달 가능 → 에러
function greet(ctor: typeof Base) {
  const instance = new ctor(); // Error: abstract 클래스 인스턴스화 불가
}

// construct signature로 구체 클래스만 수용
function greetSafe(ctor: new () => Base) {
  const instance = new ctor();
  instance.printName();
}

class Derived extends Base {
  getName() { return "world"; }
}

greetSafe(Derived); // OK
greetSafe(Base);    // Error: abstract 클래스
```

abstract 클래스를 팩토리에서 사용할 때는 construct signature로 구체 클래스만 허용.

- 출처: .ref/typescript/handbook-v2/Classes.md

## 11. 구조적 클래스 호환 — 빈 클래스 함정

```ts
class Empty {}

function fn(x: Empty) {}

fn(window);  // OK
fn({});      // OK
fn(fn);      // OK — 빈 클래스는 모든 타입의 상위 타입
```

멤버가 없는 클래스는 모든 것과 호환. 사용하지 말 것.

- 출처: .ref/typescript/handbook-v2/Classes.md

## 12. Enum — const enum vs as const 객체

```ts
// const enum — 컴파일 시 인라인됨
const enum EDirection {
  Up, Down, Left, Right,
}
let d = EDirection.Up; // 컴파일 결과: let d = 0;

// as const 객체 — JS와 정렬
const ODirection = {
  Up: 0, Down: 1, Left: 2, Right: 3,
} as const;

type Direction = typeof ODirection[keyof typeof ODirection]; // 0 | 1 | 2 | 3
function run(dir: Direction) {}
run(ODirection.Right);
```

const enum은 .d.ts 공유 시 주의. as const 객체는 JS 생태계와 호환성 우수.

- 출처: .ref/typescript/reference/Enums.md

## 13. Enum 역매핑과 keyof typeof

```ts
enum LogLevel {
  ERROR, WARN, INFO, DEBUG,
}

// 키 union 추출
type LogLevelStrings = keyof typeof LogLevel; // "ERROR" | "WARN" | "INFO" | "DEBUG"

// 역매핑 (numeric enum만)
let a = LogLevel.ERROR;   // 0
let name = LogLevel[a];   // "ERROR"
```

`keyof typeof Enum`으로 enum 키를 문자열 union으로 추출. 역매핑은 numeric enum에서만 동작.

- 출처: .ref/typescript/reference/Enums.md
