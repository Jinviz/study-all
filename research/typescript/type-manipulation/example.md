# 타입 조작 — 예제

## 1. keyof — index signature와의 상호작용

```ts
type Point = { x: number; y: number };
type P = keyof Point; // "x" | "y"

type Arrayish = { [n: number]: unknown };
type A = keyof Arrayish; // number

type Mapish = { [k: string]: boolean };
type M = keyof Mapish; // string | number (obj[0] === obj["0"])
```

string index signature의 keyof는 `string | number` — JS가 number를 string으로 변환하기 때문.

- 출처: .ref/typescript/handbook-v2/Type Manipulation/Keyof Type Operator.md

## 2. typeof — 값에서 타입 추출

```ts
function f() {
  return { x: 10, y: 3 };
}

type P = ReturnType<typeof f>; // { x: number; y: number }

// ReturnType<f>는 에러 — f는 값이지 타입이 아님
```

`typeof`는 식별자와 그 프로퍼티에만 사용 가능. 함수 호출 등 임의 표현식은 불가.

- 출처: .ref/typescript/handbook-v2/Type Manipulation/Typeof Type Operator.md

## 3. Indexed Access — union과 keyof 조합

```ts
type Person = { age: number; name: string; alive: boolean };

type Age = Person["age"];                 // number
type AgeOrName = Person["age" | "name"];  // number | string
type All = Person[keyof Person];          // number | string | boolean
```

인덱싱 타입에 union, keyof를 사용하여 여러 프로퍼티 타입을 한 번에 추출.

- 출처: .ref/typescript/handbook-v2/Type Manipulation/Indexed Access Types.md

## 4. typeof + 배열[number] — 배열 원소 타입 캡처

```ts
const MyArray = [
  { name: "Alice", age: 15 },
  { name: "Bob", age: 23 },
  { name: "Eve", age: 38 },
];

type Person = typeof MyArray[number];
// { name: string; age: number }

type Age = typeof MyArray[number]["age"];
// number
```

`typeof`로 값의 타입을 가져온 뒤 `[number]`��� 원소 타입 추출. 배열 리터럴에서 타입 파생 시 유용.

- 출처: .ref/typescript/handbook-v2/Type Manipulation/Indexed Access Types.md

## 5. Mapped Type 기본 — 모든 프로퍼티 변환

```ts
type OptionsFlags<Type> = {
  [Property in keyof Type]: boolean;
};

type Features = {
  darkMode: () => void;
  newUserProfile: () => void;
};

type FeatureOptions = OptionsFlags<Features>;
// { darkMode: boolean; newUserProfile: boolean }
```

`in keyof Type`으로 모든 키를 순회하며 값 타입을 변환.

- 출처: .ref/typescript/handbook-v2/Type Manipulation/Mapped Types.md

## 6. Mapping Modifiers — readonly/optional 제거

```ts
// readonly 제거
type CreateMutable<Type> = {
  -readonly [Property in keyof Type]: Type[Property];
};

type LockedAccount = { readonly id: string; readonly name: string };
type UnlockedAccount = CreateMutable<LockedAccount>;
// { id: string; name: string }

// optional 제거
type Concrete<Type> = {
  [Property in keyof Type]-?: Type[Property];
};

type MaybeUser = { id: string; name?: string; age?: number };
type User = Concrete<MaybeUser>;
// { id: string; name: string; age: number }
```

`-readonly`, `-?`로 modifier 제거. Partial/Required/Readonly 유틸리티의 내부 원리.

- 출처: .ref/typescript/handbook-v2/Type Manipulation/Mapped Types.md

## 7. Key Remapping (as) — getter 이름 생성

```ts
type Getters<Type> = {
  [Property in keyof Type as `get${Capitalize<string & Property>}`]: () => Type[Property]
};

interface Person {
  name: string;
  age: number;
  location: string;
}

type LazyPerson = Getters<Person>;
// { getName: () => string; getAge: () => number; getLocation: () => string }
```

`as` + template literal + `Capitalize`로 키를 변환. `string & Property`로 symbol 키 제외.

- 출처: .ref/typescript/handbook-v2/Type Manipulation/Mapped Types.md

## 8. Key Remapping — 키 필터링과 이벤트 매핑

```ts
// 특정 키 제거
type RemoveKindField<Type> = {
  [Property in keyof Type as Exclude<Property, "kind">]: Type[Property]
};

interface Circle { kind: "circle"; radius: number }
type KindlessCircle = RemoveKindField<Circle>;
// { radius: number }

// 임의 union을 키로 매핑
type SquareEvent = { kind: "square"; x: number; y: number };
type CircleEvent = { kind: "circle"; radius: number };

type EventConfig<Events extends { kind: string }> = {
  [E in Events as E["kind"]]: (event: E) => void;
};

type Config = EventConfig<SquareEvent | CircleEvent>;
// { square: (event: SquareEvent) => void; circle: (event: CircleEvent) => void }
```

`as Exclude`로 never 생산 시 키 제거. 객체 union의 프로퍼티를 키로 사용하여 이벤트 핸들러 맵 생성.

- 출처: .ref/typescript/handbook-v2/Type Manipulation/Mapped Types.md

## 9. Template Literal — union 크로스 곱

```ts
type EmailLocaleIDs = "welcome_email" | "email_heading";
type FooterLocaleIDs = "footer_title" | "footer_sendoff";
type Lang = "en" | "ja" | "pt";

type AllLocaleIDs = `${EmailLocaleIDs | FooterLocaleIDs}_id`;
// "welcome_email_id" | "email_heading_id" | "footer_title_id" | "footer_sendoff_id"

type LocaleMessageIDs = `${Lang}_${AllLocaleIDs}`;
// 3 × 4 = 12개 조합
```

보간 위치마다 union이 곱해져 모든 조합의 문자열 union 생성.

- 출처: .ref/typescript/handbook-v2/Type Manipulation/Template Literal Types.md

## 10. Template Literal + 제네릭 — 이벤트 시스템 타이핑

```ts
type PropEventSource<Type> = {
  on<Key extends string & keyof Type>(
    eventName: `${Key}Changed`,
    callback: (newValue: Type[Key]) => void
  ): void;
};

declare function makeWatchedObject<Type>(obj: Type): Type & PropEventSource<Type>;

const person = makeWatchedObject({
  firstName: "Saoirse",
  lastName: "Ronan",
  age: 26,
});

person.on("firstNameChanged", (newName) => {
  // newName: string — "firstName"에서 Key 추론 → Type["firstName"] = string
  console.log(`new name is ${newName.toUpperCase()}`);
});

person.on("ageChanged", (newAge) => {
  // newAge: number
  if (newAge < 0) console.warn("warning! negative age");
});
```

`"firstNameChanged"`에서 Key를 `"firstName"`으로 추론 → `Type[Key]`로 콜백 인자 타입까지 연결.

- 출처: .ref/typescript/handbook-v2/Type Manipulation/Template Literal Types.md

## 11. Mapped Type + Conditional Type — PII 필드 감지

```ts
type ExtractPII<Type> = {
  [Property in keyof Type]: Type[Property] extends { pii: true } ? true : false;
};

type DBFields = {
  id: { format: "incrementing" };
  name: { type: string; pii: true };
};

type ObjectsNeedingGDPRDeletion = ExtractPII<DBFields>;
// { id: false; name: true }
```

mapped type의 값 위치에 conditional type을 적용하여 프로퍼티별 조건 판단.

- 출처: .ref/typescript/handbook-v2/Type Manipulation/Mapped Types.md
