# Zod Research Index

`.ref/zod` 기반 리서치 목차. Zod v4 공식 문서를 중심으로 정리한다.

인덱스 작성일: 2026-04-05
문서 축: `.ref/zod/content/` (14개 문서)
소스 볼륨: basics·api·error-customization·error-formatting·codecs·metadata·json-schema·library-authors·ecosystem·packages 3개·v4 release notes·changelog 등 14개

## 주제 목록

| #   | 주제                                  | 예상 디렉터리            | 범위                                                                                                                 | 상태 |
| --- | ------------------------------------- | ------------------------ | -------------------------------------------------------------------------------------------------------------------- | ---- |
| 1   | Schema Primitives & Coercion          | `primitives`             | primitives, coercion, literals, strings, string formats, template literals, numbers, integers, bigints, booleans, dates, enums, stringbools | 완료 (2026-04-05) |
| 2   | Composite Types                       | `composite-types`        | objects (strict/loose/catchall), shape/keyof/extend/safeExtend/pick/omit/partial/required, recursive objects, arrays, tuples | 완료 (2026-04-05) |
| 3   | Union, Intersection & Discrimination  | `unions-intersections`   | unions, exclusive unions (XOR), discriminated unions, intersections                                                   | 완료 (2026-04-05) |
| 4   | Collections & Special Types           | `collections`            | records (record/partialRecord/looseRecord), maps, sets, files, promises, instanceof, optionals, nullables, nullish, unknown, never, JSON | 완료 (2026-04-05) |
| 5   | Validation & Refinement               | `validation`             | .refine(), .superRefine(), .check(), custom checks, async refinements, error path customization                      | 완료 (2026-04-05) |
| 6   | Transform, Pipe & Codec               | `transforms`             | .transform(), .preprocess(), pipes, codecs (encode/decode), defaults, prefaults, catch                               | 완료 (2026-04-05) |
| 7   | Error Handling & Formatting           | `errors`                 | ZodError/$ZodError, issues 구조, error customization (error param), error formatting (flatten/format/prettify)        | 완료 (2026-04-05) |
| 8   | Type Inference & Branding             | `type-system`            | z.infer, z.input, z.output, branded types, readonly, functions, custom schemas, apply                                | 완료 (2026-04-05) |
| 9   | Metadata, Registry & JSON Schema      | `metadata-jsonschema`    | registries, metadata 부착, z.toJSONSchema(), z.fromJSONSchema(), OpenAPI/AI structured output 연동                    | 완료 (2026-04-05) |
| 10  | Packages & Architecture               | `packages`               | zod (flagship), zod/mini (tree-shakable, functional API), zod/v4/core (base classes), 패키지 선택 기준               | 완료 (2026-04-05) |
| 11  | v3→v4 Migration & Breaking Changes    | `migration`              | error param 통일, .entries() 제거, .deepPartial() 제거, 성능 벤치마크, 버전 전략, codemod                            | 완료 (2026-04-05) |
| 12  | Ecosystem & Library Integration       | `ecosystem`              | tRPC, React Hook Form, form integrations, API libraries, Zod-to-X, X-to-Zod, library authors 가이드, peer dependency 설정 | -    |

## 주제 선정 메모

- v4 문서가 Basics → Defining schemas (api.mdx) → Error customization → Error formatting → Codecs → Metadata → JSON Schema → Packages → Library Authors → Ecosystem 순서로 구성되어 있으므로, 이 흐름을 존중하되 학습 효율을 위해 스키마 정의(#1~#4) → 검증/변환(#5~#6) → 에러(#7) → 타입 시스템(#8) → 고급 기능(#9) → 아키텍처(#10~#12) 순으로 재배치한다.
- api.mdx가 3,100줄 이상의 대형 문서이므로 스키마 타입 관련 주제를 4개(#1~#4)로 분할하여 소화 가능한 단위로 나눈다.
- Codecs는 v4.1에서 추가된 신기능이므로 Transform/Pipe와 묶어 양방향 변환이라는 하나의 맥락으로 정리한다.
- Metadata/Registry와 JSON Schema는 AI structured output, OpenAPI 등 실무 연동 맥락이 강하므로 하나의 주제로 합친다.

## 주제 선정 기준으로 읽은 문서

- `.ref/zod/content/index.mdx` — 소개, 기능 목록, 설치
- `.ref/zod/content/basics.mdx` — 기본 사용법 (schema 정의, parse, safeParse, 에러 처리, 타입 추론)
- `.ref/zod/content/api.mdx` — 전체 스키마 API (headings 80개+, 3,100줄+)
- `.ref/zod/content/error-customization.mdx` — ZodError, issues, error param
- `.ref/zod/content/error-formatting.mdx` — flatten, format, prettify 유틸
- `.ref/zod/content/codecs.mdx` — encode/decode 양방향 변환 (v4.1 신기능)
- `.ref/zod/content/metadata.mdx` — registries, 메타데이터 부착
- `.ref/zod/content/json-schema.mdx` — toJSONSchema, fromJSONSchema
- `.ref/zod/content/library-authors.mdx` — 라이브러리 작성자 가이드, peer dependency
- `.ref/zod/content/ecosystem.mdx` — 에코시스템 목록
- `.ref/zod/content/packages/zod.mdx` — flagship 패키지
- `.ref/zod/content/packages/mini.mdx` — tree-shakable 경량 패키지
- `.ref/zod/content/packages/core.mdx` — 내부 코어 클래스
- `.ref/zod/content/v4/index.mdx` — v4 릴리스 노트, 벤치마크
- `.ref/zod/content/v4/changelog.mdx` — v3→v4 마이그레이션 가이드

## 원본 소스

- `.ref/zod/content/basics.mdx` — 기본 사용법
- `.ref/zod/content/api.mdx` — 전체 스키마 API reference (3,100줄+)
- `.ref/zod/content/error-customization.mdx` — 에러 커스터마이즈
- `.ref/zod/content/error-formatting.mdx` — 에러 포맷팅 유틸
- `.ref/zod/content/codecs.mdx` — 양방향 코덱 (v4.1)
- `.ref/zod/content/metadata.mdx` — 레지스트리·메타데이터
- `.ref/zod/content/json-schema.mdx` — JSON Schema 변환
- `.ref/zod/content/library-authors.mdx` — 라이브러리 작성자 가이드
- `.ref/zod/content/ecosystem.mdx` — 에코시스템
- `.ref/zod/content/packages/` — zod, mini, core 패키지 3개
- `.ref/zod/content/v4/index.mdx` — v4 릴리스 노트·벤치마크
- `.ref/zod/content/v4/changelog.mdx` — v3→v4 마이그레이션 가이드
