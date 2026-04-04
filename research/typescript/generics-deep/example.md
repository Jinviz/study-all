# 제네릭 심층 — 예제

## 1. 인터페이스 레벨 vs call signature 레벨 type parameter

```ts
// call signature에 type parameter → 호출마다 다른 타입
interface GenericIdentityFn {
  <Type>(arg: Type): Type;
}
let id1: GenericIdentityFn = identity;
id1("hello"); // Type = string
id1(42);      // Type = number

// 인터페이스에 type parameter → 사용 시 타입 고정
interface GenericIdentityFn2<Type> {
  (arg: Type): Type;
}
let id2: GenericIdentityFn2<number> = identity;
id2(42);      // OK
id2("hello"); // Error
```

type parameter 위치에 따라 타입이 호출마다 결정되는지, 선언 시 고정되는지 달라진다.

- 출처: .ref/typescript/handbook-v2/Type Manipulation/Generics.md

## 2. Type parameter 간 제약 — keyof

```ts
function getProperty<Type, Key extends keyof Type>(obj: Type, key: Key) {
  return obj[key];
}

let x = { a: 1, b: 2, c: 3 };

getProperty(x, "a"); // OK
getProperty(x, "m"); // Error: "m"은 "a" | "b" | "c"에 없음
```

`Key extends keyof Type`으로 존재하는 키만 허용. 타입 안전한 프로퍼티 접근.

- 출처: .ref/typescript/handbook-v2/Type Manipulation/Generics.md

## 3. 제네릭 기본값으로 오버로드 줄이기

```ts
// 기본값 없이 — 오버로드 3개
declare function create(): Container<HTMLDivElement, HTMLDivElement[]>;
declare function create<T extends HTMLElement>(element: T): Container<T, T[]>;
declare function create<T extends HTMLElement, U extends HTMLElement>(
  element: T, children: U[]
): Container<T, U[]>;

// 기본값으로 — 시그니처 1개
declare function create<
  T extends HTMLElement = HTMLDivElement,
  U extends HTMLElement[] = T[]
>(element?: T, children?: U): Container<T, U>;

const div = create();                           // Container<HTMLDivElement, HTMLDivElement[]>
const p = create(new HTMLParagraphElement());    // Container<HTMLParagraphElement, ...>
```

기본값이 추론 실패 시 폴백으로 동작. required type parameter 뒤에 optional 배치.

- 출처: .ref/typescript/handbook-v2/Type Manipulation/Generics.md

## 4. 클래스 팩토리 — construct signature + 제네릭

```ts
class Animal { numLegs = 4; }
class Bee extends Animal { keeper = new BeeKeeper(); }
class Lion extends Animal { keeper = new ZooKeeper(); }

function createInstance<A extends Animal>(c: new () => A): A {
  return new c();
}

createInstance(Lion).keeper.nametag;  // ZooKeeper
createInstance(Bee).keeper.hasMask;   // BeeKeeper
```

construct signature로 구체 클래스만 수용하면서 인스턴스 타입을 정확히 추론.

- 출처: .ref/typescript/handbook-v2/Type Manipulation/Generics.md

## 5. Conditional Type으로 오버로드 대체

```ts
type NameOrId<T extends number | string> = T extends number ? IdLabel : NameLabel;

function createLabel<T extends number | string>(idOrName: T): NameOrId<T> {
  throw "unimplemented";
}

let a = createLabel("typescript"); // NameLabel
let b = createLabel(2.8);          // IdLabel
let c = createLabel(Math.random() ? "hello" : 42); // NameLabel | IdLabel
```

오버로드 3개를 conditional type 1개로 대체. union 인자도 자연스럽게 처리.

- 출처: .ref/typescript/handbook-v2/Type Manipulation/Conditional Types.md

## 6. infer — 타입 내부에서 추출

```ts
// 배열 원소 타입 추출
type Flatten<Type> = Type extends Array<infer Item> ? Item : Type;

type Str = Flatten<string[]>; // string
type Num = Flatten<number>;   // number

// 함수 반환 타입 추출
type GetReturnType<Type> = Type extends (...args: never[]) => infer Return
  ? Return
  : never;

type N = GetReturnType<() => number>;                     // number
type S = GetReturnType<(x: string) => string>;            // string
type B = GetReturnType<(a: boolean, b: boolean) => boolean[]>; // boolean[]
```

`infer`로 구조 내부의 타입을 선언적으로 캡처. 수동 인덱스 접근보다 유연.

- 출처: .ref/typescript/handbook-v2/Type Manipulation/Conditional Types.md

## 7. 분산 조건부 타입 — 분산과 방지

```ts
type ToArray<Type> = Type extends any ? Type[] : never;
type Result = ToArray<string | number>; // string[] | number[]

// 분산 방지 — 대괄호로 감싸기
type ToArrayNonDist<Type> = [Type] extends [any] ? Type[] : never;
type Result2 = ToArrayNonDist<string | number>; // (string | number)[]
```

제네릭 + union → 각 멤버에 개별 적용(분산). `[T] extends [any]`로 분산 차단.

- 출처: .ref/typescript/handbook-v2/Type Manipulation/Conditional Types.md

## 8. Conditional Type Constraint — message 추출

```ts
type MessageOf<T> = T extends { message: unknown } ? T["message"] : never;

interface Email { message: string; }
interface Dog { bark(): void; }

type EmailMsg = MessageOf<Email>; // string
type DogMsg = MessageOf<Dog>;     // never
```

true 분기에서 T가 `{ message: unknown }`으로 좁혀져 안전하게 indexed access 가능.

- 출처: .ref/typescript/handbook-v2/Type Manipulation/Conditional Types.md

## 9. NoInfer — 추론 차단 (TS 5.4+)

```ts
function createStreetLight<C extends string>(
  colors: C[],
  defaultColor?: NoInfer<C>,
) {}

createStreetLight(["red", "yellow", "green"], "red");  // OK
createStreetLight(["red", "yellow", "green"], "blue"); // Error
```

`NoInfer`가 없으면 `"blue"`가 C에 포함되어 에러가 안 남. NoInfer로 추론 원천 차단.

- 출처: .ref/typescript/reference/Utility Types.md

## 10. 유틸리티 타입 실전 조합

```ts
interface Todo {
  title: string;
  description: string;
  completed: boolean;
}

// 부분 업데이트
function updateTodo(todo: Todo, fields: Partial<Todo>): Todo {
  return { ...todo, ...fields };
}

// 특정 필드만 선택
type TodoPreview = Pick<Todo, "title" | "completed">;

// 특정 필드 제거
type TodoInfo = Omit<Todo, "completed">;

// 딕셔너리
type CatName = "miffy" | "boris";
const cats: Record<CatName, { age: number }> = {
  miffy: { age: 10 },
  boris: { age: 5 },
};

// union 필터링
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "square"; x: number };

type OnlyCircle = Extract<Shape, { kind: "circle" }>; // { kind: "circle"; radius: number }
type NoCircle = Exclude<Shape, { kind: "circle" }>;   // { kind: "square"; x: number }
```

유틸리티 타입 조합으로 기존 타입에서 새 타입을 파생. 수동 재정의 불필요.

- 출처: .ref/typescript/reference/Utility Types.md

## 11. ThisType — 객체 리터럴 메서드의 this 컨텍스트

```ts
type ObjectDescriptor<D, M> = {
  data?: D;
  methods?: M & ThisType<D & M>;
};

function makeObject<D, M>(desc: ObjectDescriptor<D, M>): D & M {
  let data: object = desc.data || {};
  let methods: object = desc.methods || {};
  return { ...data, ...methods } as D & M;
}

let obj = makeObject({
  data: { x: 0, y: 0 },
  methods: {
    moveBy(dx: number, dy: number) {
      this.x += dx; // this: { x: number; y: number } & { moveBy(...): void }
      this.y += dy;
    },
  },
});
```

`ThisType<D & M>`으로 메서드 내부의 this를 data + methods 합성 타입으로 지정.

- 출처: .ref/typescript/reference/Utility Types.md
