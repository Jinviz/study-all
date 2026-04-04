# 타입 시스템 기초 — 예제

## 1. any vs unknown — 안전성 차이

```ts
let looselyTyped: any = 4;
looselyTyped.ifItExists(); // OK — 존재하지 않는 메서드도 허용
looselyTyped.toFixed();    // OK — 검사 없음

let strictlyTyped: unknown = 4;
strictlyTyped.toFixed();   // Error — unknown은 사용 전 narrowing 필수

if (typeof strictlyTyped === "number") {
  strictlyTyped.toFixed(); // OK — narrowing 후 사용
}
```

any는 타입 검사를 꺼버리고 전파된다. unknown은 할당은 자유롭지만 사용하려면 반드시 좁혀야 한다.

- 출처: .ref/typescript/handbook-v1/Basic Types.md

## 2. Literal Inference 문제와 as const

```ts
declare function handleRequest(url: string, method: "GET" | "POST"): void;

// 문제: req.method는 string으로 추론됨
const req = { url: "https://example.com", method: "GET" };
handleRequest(req.url, req.method); // Error: string은 "GET" | "POST"에 할당 불가

// 해결 1: 개별 단언
handleRequest(req.url, req.method as "GET");

// 해결 2: as const — 전체 객체를 readonly 리터럴로
const req2 = { url: "https://example.com", method: "GET" } as const;
handleRequest(req2.url, req2.method); // OK
```

객체 프로퍼티는 변경 가능성 때문에 리터럴이 아닌 일반 타입으로 추론된다. `as const`가 가장 깔끔한 해결책.

- 출처: .ref/typescript/handbook-v2/Everyday Types.md

## 3. typeof guard — null 함정

```ts
function printAll(strs: string | string[] | null) {
  if (typeof strs === "object") {
    // strs는 string[] | null — typeof null === "object" 때문
    for (const s of strs) {} // Error: null일 수 있음
  }
}

// 수정: truthiness check 추가
function printAllFixed(strs: string | string[] | null) {
  if (strs && typeof strs === "object") {
    for (const s of strs) {
      console.log(s); // OK
    }
  }
}
```

`typeof null === "object"`는 JS의 역사적 버그. TS가 이를 인지하여 `string[] | null`로 좁힌다.

- 출처: .ref/typescript/handbook-v2/Narrowing.md

## 4. Equality narrowing — == null 트릭

```ts
interface Container {
  value: number | null | undefined;
}

function multiplyValue(container: Container, factor: number) {
  if (container.value != null) {
    // null과 undefined 동시 제거
    console.log(container.value); // number
    container.value *= factor;
  }
}
```

`!= null`은 `null`과 `undefined`를 동시에 걸러낸다. `!== null`보다 간결.

- 출처: .ref/typescript/handbook-v2/Narrowing.md

## 5. Discriminated Union + Exhaustiveness

```ts
interface Circle {
  kind: "circle";
  radius: number;
}
interface Square {
  kind: "square";
  sideLength: number;
}
type Shape = Circle | Square;

function getArea(shape: Shape) {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2; // shape: Circle
    case "square":
      return shape.sideLength ** 2;       // shape: Square
    default:
      const _exhaustiveCheck: never = shape;
      return _exhaustiveCheck;
  }
}

// Triangle 추가 시 → default에서 never 할당 에러 발생 → 새 case 강제
```

공통 리터럴 프로퍼티 `kind`가 discriminant 역할. `never` 할당으로 미처리 케이스를 컴파일 타임에 잡는다.

- 출처: .ref/typescript/handbook-v2/Narrowing.md

## 6. Type Predicate

```ts
type Fish = { swim: () => void };
type Bird = { fly: () => void };

function isFish(pet: Fish | Bird): pet is Fish {
  return (pet as Fish).swim !== undefined;
}

const pet = getSmallPet();
if (isFish(pet)) {
  pet.swim(); // OK — pet: Fish
} else {
  pet.fly();  // OK — pet: Bird (자동 추론)
}

// 배열 필터링에도 사용
const fish: Fish[] = zoo.filter(isFish);
```

`pet is Fish` 반환 타입이 true면 인자를 해당 타입으로 좁힌다. filter 등에서 타입 안전한 필터링 가능.

- 출처: .ref/typescript/handbook-v2/Narrowing.md

## 7. 구조적 타입 호환 — 함수 파라미터

```ts
let x = (a: number) => 0;
let y = (b: number, s: string) => 0;

y = x; // OK — x의 파라미터가 y의 부분집합
x = y; // Error — y에 필요한 두 번째 파라미터가 x에 없음
```

파라미터가 적은 함수는 많은 함수에 할당 가능. `forEach((item) => ...)` 패턴이 동작하는 이유.

- 출처: .ref/typescript/reference/Type Compatibility.md

## 8. Contextual Typing (역방향 추론)

```ts
window.onmousedown = function (mouseEvent) {
  console.log(mouseEvent.button);   // OK — MouseEvent로 추론
  console.log(mouseEvent.kangaroo); // Error — MouseEvent에 없는 프로퍼티
};

// 위치에서 벗어나면 추론 불가
const handler = function (uiEvent) {
  console.log(uiEvent.button); // noImplicitAny 없으면 OK (any), 있으면 Error
};
```

함수가 사용되는 위치의 타입 정보로 파라미터 타입을 역추론한다.

- 출처: .ref/typescript/reference/Type Inference.md

## 9. Intersection Type — 관심사 결합

```ts
interface ErrorHandling {
  success: boolean;
  error?: { message: string };
}
interface ArtworksData {
  artworks: { title: string }[];
}

type ArtworksResponse = ArtworksData & ErrorHandling;

const handleResponse = (response: ArtworksResponse) => {
  if (response.error) {
    console.error(response.error.message);
    return;
  }
  console.log(response.artworks);
};
```

`&`로 독립적인 타입을 합성한다. API 응답 + 공통 에러 처리 패턴에 자주 사용.

- 출처: .ref/typescript/handbook-v1/Unions and Intersections.md

## 10. Excess Property Check

```ts
interface Pet {
  name: string;
}

// 변수 경유 — OK (구조적 호환)
let dog = { name: "Lassie", owner: "Rudd" };
let pet: Pet = dog;

// 직접 리터럴 — Error (excess property check)
let pet2: Pet = { name: "Lassie", owner: "Rudd" }; // Error: 'owner' does not exist in type 'Pet'
```

object literal 직접 할당 시에만 초과 프로퍼티 검사가 작동한다. 변수를 경유하면 구조적 호환 규칙만 적용.

- 출처: .ref/typescript/reference/Type Compatibility.md
