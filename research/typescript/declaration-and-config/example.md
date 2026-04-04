# 선언 파일과 프로젝트 설정 — 예제

## 1. 모듈 선언 파일 기본 구조

```ts
// module.d.ts
export function greet(name: string): string;
export interface Options {
  width: number;
  height: number;
}
export class Widget {
  constructor(options: Options);
  render(): void;
}
```

모듈 라이브러리의 기본 .d.ts — export로 공개 API 선언.

- 출처: .ref/typescript/declaration-files/Library Structures.md

## 2. Global 라이브러리 — namespace로 충돌 방지

```ts
// global.d.ts
declare namespace cats {
  interface KittySettings {
    weight: number;
    name: string;
  }
  function createCat(settings: KittySettings): void;
}

// 사용
cats.createCat({ weight: 5, name: "Mittens" });
```

전역 타입은 반드시 namespace로 감싸서 이름 충돌 방지. top-level `interface CatsKittySettings`는 금지.

- 출처: .ref/typescript/declaration-files/Library Structures.md

## 3. 콜백 Do's and Don'ts

```ts
// WRONG — 반��� 타입 any
function fn(x: () => any) { x(); }

// OK — 반환 타입 void
function fn(x: () => void) { x(); }

// WRONG — 콜백 파라미터를 optional로
interface Fetcher {
  getObject(done: (data: unknown, elapsedTime?: number) => void): void;
}

// OK — 파라미터를 non-optional로
interface Fetcher {
  getObject(done: (data: unknown, elapsedTime: number) => void): void;
}
```

콜백 반환은 `void`, 파라미터는 non-optional이 원칙. 적은 인자의 콜백은 JS 특성상 항상 전달 가능.

- 출처: .ref/typescript/declaration-files/Do's and Don'ts.md

## 4. 오버로드 순서 — 구체적 우선

```ts
// WRONG — 일반적 시그니처가 먼저
declare function fn(x: unknown): unknown;
declare function fn(x: HTMLElement): number;
declare function fn(x: HTMLDivElement): string;

var myElem: HTMLDivElement;
var x = fn(myElem); // x: unknown — 첫 번째 오버로드 매칭

// OK — 구체적 시그니처 우선
declare function fn(x: HTMLDivElement): string;
declare function fn(x: HTMLElement): number;
declare function fn(x: unknown): unknown;

var x = fn(myElem); // x: string
```

TS는 첫 번째 매칭 오버로드를 선택. 구체적 → 일반적 순서 필수.

- 출처: .ref/typescript/declaration-files/Do's and Don'ts.md

## 5. 오���로드 → union/optional 통합

```ts
// WRONG — 끝 파라미터만 다른 오버로드 (반환 타입 동일)
interface Example {
  diff(one: string): number;
  diff(one: string, two: string): number;
  diff(one: string, two: string, three: boolean): number;
}

// OK — optional 파라미터로 통합
interface Example {
  diff(one: string, two?: string, three?: boolean): number;
}

// WRONG — 한 위치의 타입만 다른 오버로드
interface Moment {
  utcOffset(): number;
  utcOffset(b: number): Moment;
  utcOffset(b: string): Moment;
}

// OK — union 파라미터
interface Moment {
  utcOffset(): number;
  utcOffset(b: number | string): Moment;
}
```

optional/union으로 통합하면 "pass-through" 호출과 strict null checking에서도 올바르게 동작.

- 출처: .ref/typescript/declaration-files/Do's and Don'ts.md

## 6. package.json — 타입 번들링

```json
{
  "name": "awesome",
  "version": "1.0.0",
  "main": "./lib/main.js",
  "types": "./lib/main.d.ts",
  "dependencies": {
    "browserify": "latest",
    "@types/browserify": "latest"
  }
}
```

`"types"` 필드로 .d.ts 경로 지정. 타입 의존��은 `dependencies`에 (devDependencies 아님).

- 출처: .ref/typescript/declaration-files/Publishing.md

## 7. typesVersions �� TS 버전별 타입

```json
{
  "name": "package-name",
  "version": "1.0.0",
  "types": "./index.d.ts",
  "typesVersions": {
    ">=3.2": { "*": ["ts3.2/*"] },
    ">=3.1": { "*": ["ts3.1/*"] }
  }
}
```

TS 3.2+는 `ts3.2/` 디렉토리, 3.1+는 `ts3.1/`, 그 외는 `./index.d.ts`. 구체적 범위를 먼저 배치.

- 출처: .ref/typescript/declaration-files/Publishing.md

## 8. tsconfig.json — 기본 구조와 extends

```json
{
  "extends": "@tsconfig/node12/tsconfig.json",
  "compilerOptions": {
    "strict": true,
    "outDir": "./dist"
  },
  "include": ["src/**/*"],
  "exclude": ["**/*.spec.ts"]
}
```

`extends`로 런타임별 base config 상속. 프로젝트 고유 옵션��� 오버라이드.

- 출처: .ref/typescript/project-config/tsconfig.json.md

## 9. Project References — 기본 구조

```
/
├── src/
│   ├── converter.ts
│   ├── units.ts
│   └── tsconfig.json    ← composite: true
├── test/
│   ├── converter-tests.ts
│   └── tsconfig.json    ← references: [{ "path": "../src" }]
└── tsconfig.json        ← solution: files: [], references to src & test
```

```json
// src/tsconfig.json
{
  "compilerOptions": {
    "composite": true,
    "outDir": "../dist/src",
    "declaration": true
  },
  "include": ["./**/*"]
}

// test/tsconfig.json
{
  "compilerOptions": {
    "outDir": "../dist/test"
  },
  "references": [{ "path": "../src" }],
  "include": ["./**/*"]
}

// root tsconfig.json (solution)
{
  "files": [],
  "references": [
    { "path": "./src" },
    { "path": "./test" }
  ]
}
```

`tsc -b`로 의존 순서대로 증분 빌드. solution tsconfig는 진입점 역할.

- 출처: .ref/typescript/project-config/Project References.md

## 10. Build Mode 사용

```sh
tsc -b                    # 현재 디렉토리의 tsconfig.json 사용
tsc -b src test           # src와 test 프로젝트 빌드
tsc -b --verbose          # 빌드 과정 출력
tsc -b --clean            # 빌드 출력물 삭제
tsc -b --force            # 모든 프로젝트를 강제 재빌드
tsc -b --watch            # 파일 변경 감시
```

`tsc -b`는 참조 프로젝트를 자동 정렬하여 올바른 순서로 빌드. up-to-date 검사로 불필요한 빌드 스킵.

- 출처: .ref/typescript/project-config/Project References.md
