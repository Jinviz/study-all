# 함수 — 예제

## 1. Function Type Expression과 Type Alias

```ts
// 인라인
function greeter(fn: (a: string) => void) {
  fn("Hello, World");
}

// type alias로 재사용
type GreetFunction = (a: string) => void;
function greeter2(fn: GreetFunction) {
  fn("Hello");
}
```

파라미터 이름(`a`)은 필수. `(string) => void`는 "이름이 string인 any 파라미터"가 된다.

- 출처: .ref/typescript/handbook-v2/More on Functions.md

## 2. Call Signature — 프로퍼티를 가진 함수

```ts
type DescribableFunction = {
  description: string;
  (someArg: number): boolean;  // `:` 사용 (화살표 아님)
};

function doSomething(fn: DescribableFunction) {
  console.log(fn.description + " returned " + fn(6));
}

function myFunc(someArg: number) {
  return someArg > 3;
}
myFunc.description = "default description";

doSomething(myFunc);
```

function type expression으로는 프로퍼티를 표현할 수 없다. 객체 타입 + call signature를 사용.

- 출처: .ref/typescript/handbook-v2/More on Functions.md

## 3. Construct Signature — new 호출 가능 타입

```ts
type SomeConstructor = {
  new (s: string): SomeObject;
};

function fn(ctor: SomeConstructor) {
  return new ctor("hello");
}

// call + construct 동시 지원 (Date 같은 경우)
interface CallOrConstruct {
  (n?: number): string;
  new (s: string): Date;
}
```

`new` 키워드를 call signature 앞에 붙이면 construct signature.

- 출처: .ref/typescript/handbook-v2/More on Functions.md

## 4. 제네릭 함수 — 추론과 다중 type parameter

```ts
function map<Input, Output>(arr: Input[], func: (arg: Input) => Output): Output[] {
  return arr.map(func);
}

// Input = string, Output = number (모두 추론)
const parsed = map(["1", "2", "3"], (n) => parseInt(n));
```

두 type parameter가 각각 입력과 출력 타입을 연결한다. 호출 시 명시 불필요.

- 출처: .ref/typescript/handbook-v2/More on Functions.md

## 5. 제네릭 제약 — extends로 타입 제한

```ts
function longest<Type extends { length: number }>(a: Type, b: Type) {
  if (a.length >= b.length) return a;
  else return b;
}

const longerArray = longest([1, 2], [1, 2, 3]);    // number[]
const longerString = longest("alice", "bob");       // "alice" | "bob"
const notOK = longest(10, 100);                     // Error: number에 length 없음
```

`extends`로 `.length` 접근을 보장. 반환 타입은 **제약이 아닌 Type 자체**.

- 출처: .ref/typescript/handbook-v2/More on Functions.md

## 6. 제약된 값 반환 실수

```ts
function minimumLength<Type extends { length: number }>(
  obj: Type,
  minimum: number
): Type {
  if (obj.length >= minimum) return obj;
  else return { length: minimum }; // Error!
}

// 만약 허용됐다면:
const arr = minimumLength([1, 2, 3], 6);
arr.slice(0); // 런타임 크래시 — { length: 6 }에는 slice가 없다
```

제약을 만족하는 객체 ≠ Type. "같은 종류의 객체"를 반환해야 한다.

- 출처: .ref/typescript/handbook-v2/More on Functions.md

## 7. 제네릭 가이드라인 — type parameter를 직접 사용

```ts
// Good — 반환 타입이 Type으로 추론
function firstElement1<Type>(arr: Type[]) {
  return arr[0];
}
const a = firstElement1([1, 2, 3]); // number

// Bad — 반환 타입이 any로 풀림
function firstElement2<Type extends any[]>(arr: Type) {
  return arr[0];
}
const b = firstElement2([1, 2, 3]); // any
```

제약에 묶인 type parameter 대신, type parameter를 직접 사용해야 추론이 정확하다.

- 출처: .ref/typescript/handbook-v2/More on Functions.md

## 8. 오버로드 — 기본 구조

```ts
function makeDate(timestamp: number): Date;               // overload 1
function makeDate(m: number, d: number, y: number): Date;  // overload 2
function makeDate(mOrTimestamp: number, d?: number, y?: number): Date { // implementation
  if (d !== undefined && y !== undefined) {
    return new Date(y, mOrTimestamp, d);
  } else {
    return new Date(mOrTimestamp);
  }
}

const d1 = makeDate(12345678);   // OK — overload 1
const d2 = makeDate(5, 5, 5);    // OK — overload 2
const d3 = makeDate(1, 3);       // Error — 2개 파라미터 overload 없음
```

implementation signature는 외부에서 호출 불가. overload 목록만 호출 가능한 시그니처.

- 출처: .ref/typescript/handbook-v2/More on Functions.md

## 9. 오버로드 대신 union 선호

```ts
// 오버로드 — union 값으로 호출 불가
function len(s: string): number;
function len(arr: any[]): number;
function len(x: any) { return x.length; }

len(Math.random() > 0.5 ? "hello" : [0]); // Error: 단일 overload로 resolve 불가

// union 파라미터 — 모든 경우 동작
function len2(x: any[] | string) { return x.length; }
len2(Math.random() > 0.5 ? "hello" : [0]); // OK
```

같은 인자 수 + 같은 반환 타입이면 overload 대신 union이 낫다.

- 출처: .ref/typescript/handbook-v2/More on Functions.md

## 10. this 파라미터 — 콜백에서의 활용

```ts
interface DB {
  filterUsers(filter: (this: User) => boolean): User[];
}

// function 키워드 필수 (화살표 함수는 this 캡처)
const admins = db.filterUsers(function (this: User) {
  return this.admin;
});

// 화살표 함수는 this 파라미터를 사용할 수 없음
const admins2 = db.filterUsers(() => this.admin); // Error
```

콜백 API에서 `this: Type`으로 호출 컨텍스트를 명시. 화살표 함수는 외부 this를 캡처하므로 불가.

- 출처: .ref/typescript/handbook-v2/More on Functions.md

## 11. void 반환의 contextual 동작

```ts
type voidFunc = () => void;

const f1: voidFunc = () => true;    // OK — 반환값이 void로 무시됨
const v1 = f1();                     // v1: void (true가 아님)

// 이 덕분에 동작하는 코드:
const src = [1, 2, 3];
const dst = [0];
src.forEach((el) => dst.push(el));  // push는 number 반환, forEach는 void 기대 — OK

// 하지만 직접 void 명시 시에는 에러:
function f2(): void {
  return true; // Error
}
```

contextual void 타입은 반환값을 허용하되 무시한다. 직접 명시한 void는 반환 금지.

- 출처: .ref/typescript/handbook-v2/More on Functions.md

## 12. Rest 파라미터 + as const

```ts
function multiply(n: number, ...m: number[]) {
  return m.map((x) => n * x);
}
const a = multiply(10, 1, 2, 3, 4); // [10, 20, 30, 40]

// spread 시 주의
const args = [8, 5];                // number[] (가변 길이)
const angle = Math.atan2(...args);  // Error: 2개 인자 필요한데 number[] 전달

const args2 = [8, 5] as const;     // readonly [8, 5] (2-length tuple)
const angle2 = Math.atan2(...args2); // OK
```

spread로 인수를 전달할 때 배열이 가변 길이로 추론되면 에러. `as const`로 tuple화.

- 출처: .ref/typescript/handbook-v2/More on Functions.md
