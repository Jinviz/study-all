# 선언 파일과 프로젝트 설정 — 분석

## 1. 선언 파일 (.d.ts) 개요

- `.d.ts` 파일은 JS 라이브러리의 타입 정보를 제공하는 선언 전용 파일. 런타임 코드 미포함.
- 가장 흔한 사용 사례: 타입 없는 npm 패키지에 타입 추가.
- 작성 워크플로우: (1) Library Structures로 라이브러리 형태 파악 → (2) 적절한 템플릿 선택 → (3) Do's and Don'ts 준수 → (4) 퍼블리싱.
  - 출처: .ref/typescript/declaration-files/Introduction.md

## 2. 라이브러리 구조 식별

### Modular Libraries
- `require`/`import`로 사용. Node.js 라이브러리 대부분 해당.
- 특징: `require`/`define` 호출, `exports`/`module.exports` 할당.
- 템플릿: `module.d.ts` (기본), `module-function.d.ts` (callable), `module-class.d.ts` (constructable), `module-plugin.d.ts` (다른 모듈 확장).

### Global Libraries
- 전역 스코프에서 접근. `<script>` 태그로 로드.
- 특징: top-level `var`/`function`, `window.someName` 할당. `require`/`define` 없음.
- 템플릿: `global.d.ts`. 네임 충돌 방지를 위해 `declare namespace` 사용 권장.

### UMD Libraries
- 모듈 + 전역 양방향 사용 가능. `typeof define`, `typeof module` 검사 패턴.
- 대부분의 인기 라이브러리(jQuery, Moment.js, lodash)가 UMD.
  - 출처: .ref/typescript/declaration-files/Library Structures.md

## 3. 의존성 관리 (선언 파일 내)

| 의존 대상 | 방법 |
|-----------|------|
| Global library | `/// <reference types="someLib" />` |
| Module | `import * as x from "x"` |
| UMD (from global) | `/// <reference types="moment" />` |
| UMD (from module) | `import` 사용. `/// <reference` 사용 금지 |

  - 출처: .ref/typescript/declaration-files/Library Structures.md

## 4. Do's and Don'ts

### 타입
- `Number`/`String`/`Boolean`/`Object` 사용 금지 → `number`/`string`/`boolean`/`object` 사용.
- 사용하지 않는 type parameter 금지.
- `any` 대신 `unknown` 사용 (마이그레이션 중 제외).

### 콜백
- 콜백 반환 타입에 `any` 금지 → `void` 사용.
- 콜백 파라미터를 optional로 만들지 말 것 (적은 인자의 콜백은 항상 전달 가능).
- 콜백 arity만 다른 오버로드 금지 → 최대 arity로 단일 시그니처.

### 오버로드
- **구체적 → 일반적 순서**. TS는 첫 번째 매칭 오버로드를 선택.
- 끝 파라미터만 다른 오버로드 → optional 파라미터로 통합 (반환 타입 동일 시).
- 한 위치의 타입만 다른 오버로드 → union 파라미터로 통합.
  - 출처: .ref/typescript/declaration-files/Do's and Don'ts.md

## 5. 퍼블리싱

### 방법 1: 패키지에 번들
- `package.json`의 `"types"` (또는 `"typings"`) 필드로 .d.ts 경로 지정.
- 소스 코드에서 타입 생성: `declaration` 컴파일러 옵션.
- 타입 의존성은 `"dependencies"`에 포함 (`"devDependencies"` 아님) — 소비자도 해당 타입 필요.

### 방법 2: @types (DefinitelyTyped)
- DefinitelyTyped에 PR 제출 → `@types/패키지명`으로 자동 퍼블리싱.

### typesVersions
- TS 버전별 다른 타입 파일 제공: `"typesVersions": { ">=3.1": { "*": ["ts3.1/*"] } }`.
- 폴더 리디렉트(`*`) 또는 파일 리디렉트(개별 파일). 순서 중요 — 구체적 범위 우선.

### Red Flags
- `/// <reference path="..." />` 사용 금지 → `/// <reference types="..." />` 사용.
- 의존 선언을 자기 패키지에 복사하지 말 것 → npm 타입 패키지에 의존.
  - 출처: .ref/typescript/declaration-files/Publishing.md

## 6. tsconfig.json

### 기본
- 디렉토리에 `tsconfig.json`이 있으면 TS 프로젝트 루트. 루트 파일과 컴파일러 옵션 지정.
- `jsconfig.json`은 JS 프로젝트용 — JS 관련 플래그 기본 활성화.
- 프로젝트 검색: `tsc` 실행 시 현재 디렉토리부터 상위로 탐색. `--project`(-p)로 경로 지정.

### 파일 포함 방식
- `files`: 개별 파일 목록 (명시적).
- `include`: glob 패턴 (`src/**/*`).
- `exclude`: include에서 제외할 패턴 (`**/*.spec.ts`).
- CLI에서 입력 파일 지정 시 tsconfig 무시.

### TSConfig Bases
- `"extends": "@tsconfig/node12/tsconfig.json"` — 런타임별 기본 설정 상속. 프로젝트 고유 설정만 추가.
  - 출처: .ref/typescript/project-config/tsconfig.json.md

## 7. Project References

### 문제
- 단일 tsconfig로 src/test를 관리하면: (1) 구현이 테스트를 import 가능, (2) src가 출력 경로에 포함, (3) 내부 변경 시 테스트도 재검사, (4) `tsc -w`가 다중 config 미지원.

### 해결
- `"references": [{ "path": "../src" }]` — 프로젝트를 분리하여 참조.
- 참조된 프로젝트의 출력 `.d.ts`를 통해 import. 빌드 모드가 자동으로 의존 프로젝트 빌드.

### composite 플래그
- 참조되는 프로젝트에 필수. 효과: (1) rootDir 기본값 = tsconfig 디렉토리, (2) 모든 구현 파일이 include/files에 매칭, (3) `declaration: true` 강제.

### declarationMap
- 프로젝트 경계를 넘어 "Go to Definition", Rename 등 에디터 기능 투명하게 동작.

### Build Mode (`tsc -b`)
- 참조된 프로젝트를 올바른 순서로 up-to-date 검사 후 빌드.
- 플래그: `--verbose`, `--dry`, `--clean`, `--force`, `--watch`.
- `noEmitOnError`가 사실상 강제 — 에러 있는 의존성을 한 번만 보는 문제 방지.

### 구조 가이드라인
- 공통 옵션은 base tsconfig에 `extends`로 중앙화.
- "solution" tsconfig: `files: []` + `references`만 — 모든 leaf 프로젝트 참조.
- 상대 모듈: 하위 디렉토리마다 tsconfig + references.
  - 출처: .ref/typescript/project-config/Project References.md
