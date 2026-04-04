# TypeScript Research Index

`.ref/typescript` 기반 리서치 목차. 타입 시스템 핵심부터 프로젝트 설정까지 실무 순서로 정렬.

문서 기준: TypeScript 5.x Handbook v2 + Reference (`.ref/typescript/`)

## 주제 목록

| # | 주제 | 범위 | 상태 |
|---|---|---|---|
| 1 | 타입 시스템 기초 | primitives, literal types, union/intersection, narrowing, type inference, type compatibility | 완료 (2026-04-04) |
| 2 | 함수 | 함수 타입 표현, call/construct signatures, 오버로드, 제네릭 함수, this 파라미터 | 완료 (2026-04-04) |
| 3 | 객체 타입 | object types, interfaces vs type aliases, index signatures, excess property checks, extends | 완료 (2026-04-04) |
| 4 | 클래스 | 멤버, 상속, 접근 제한자, abstract, implements, static, generic classes, enums | 완료 (2026-04-04) |
| 5 | 제네릭 심층 | 제네릭 타입/함수/클래스, constraints, 분산 조건부 타입, infer, 유틸리티 타입 | 완료 (2026-04-04) |
| 6 | 타입 조작 | keyof, typeof, indexed access, conditional types, mapped types, template literal types | 완료 (2026-04-04) |
| 7 | 모듈 시스템 | ESM/CJS 이론, module resolution, namespace, ESM-CJS interop, 컴파일러 옵션 선택 | |
| 8 | 선언 파일과 프로젝트 설정 | .d.ts 작성/퍼블리싱, tsconfig, project references, 빌드 도구 통합 | 완료 (2026-04-04) |

## 원본 소스

- `.ref/typescript/handbook-v2/` — 핵심 핸드북 (Basics ~ Modules, Type Manipulation 7개)
- `.ref/typescript/handbook-v1/` — v1 핸드북 보충 (Basic Types, Interfaces, Generics 등 7개)
- `.ref/typescript/reference/` — 고급 레퍼런스 (Utility Types, Decorators, Enums 등 15개)
- `.ref/typescript/modules-reference/` — 모듈 시스템 심층 (Theory, Reference, ESM-CJS Interop)
- `.ref/typescript/declaration-files/` — 선언 파일 작성 가이드 (8개 + 템플릿 7개)
- `.ref/typescript/project-config/` — 프로젝트 설정 (tsconfig, Project References 등 6개)
- `.ref/typescript/release-notes/` — 릴리스 노트 (1.1 ~ 6.0, 47개)
