# React Research Index

`.ref/react` 기반 리서치 목차. 실무 임팩트, 보강 순서, 2026-04-04 재검토 결과를 함께 반영해 정렬.

문서 기준 버전: React 19.2 (`.ref/react/versions.md`)
인덱스 재검토일: 2026-04-04

## 주제 목록

| # | 주제 | 범위 | 상태 |
|---|---|---|---|
| 1 | Rendering Model | render-and-commit, state-as-snapshot, reconciliation 동작 원리 | 완료 · 재검토 완료 (2026-04-04) |
| 2 | Hooks 심층 | useEffect lifecycle, useMemo/useCallback 판단 기준, you-might-not-need-an-effect | 완료 · 재검토 완료 (2026-04-04) |
| 3 | State 설계 | choosing-the-state-structure, reducer+context 패턴, preserving/resetting state | 완료 · 재검토 완료 (2026-04-04) |
| 4 | React Compiler | 컴파일러 동작, 설정, 디렉티브 | 완료 · 재검토 완료 (2026-04-04) |
| 5 | RSC | server components vs client, server functions, 디렉티브 | 완료 · 재검토 완료 (2026-04-04) |
| 6 | Concurrent Features | useTransition, useDeferredValue, Suspense, ViewTransition | 완료 · 재검토 완료 (2026-04-04) |
| 7 | Rules of React | 순수성, hooks 규칙 | 완료 · 재검토 완료 (2026-04-04) |
| 8 | Actions & Forms | `form action`, `useActionState`, `useFormStatus`, `useOptimistic` | 완료 · 재검토 완료 (2026-04-04) |
| 9 | React DOM SSR & Hydration | `createRoot`, `hydrateRoot`, streaming SSR, `prerender`/`resume`, root error handling | 완료 (2026-04-04) |
| 10 | Activity & Background UI | `<Activity>`, hidden/visible, state 보존, effect teardown, Transition 연계 | 완료 (2026-04-04) |
| 11 | Resource Hints & Asset Loading | `preload`, `preinit`, `preconnect`, `prefetchDNS`, `preloadModule`, `preinitModule` | 완료 (2026-04-04) |
| 12 | Server Cache & Async Resources | `cache`, `cacheSignal`, `use`, Promise streaming, abort/cancel semantics | 완료 (2026-04-04) |
| 13 | Hooks & API 전체 분석 | built-in Hooks 전체, component/API reference 전반, 용도별 분류와 연결 관계 | 완료 (2026-04-04) |
| 14 | React 19 Migration | ref as prop, `forwardRef` 변화, removed APIs, codemod, error reporting changes | 미착수 |

## 재검토 메모

- 기존 8개 주제는 2026-04-04 기준으로 다시 읽어 봤고, 현재 인덱스 기준 범위와 핵심 해석은 유지한다.
- `Hooks 심층`, `React Compiler`, `Concurrent Features`, `Actions & Forms`는 React 19.x 문서 흐름이 이미 충분히 반영되어 있어 상태를 그대로 유지했다.
- `Rendering Model`, `State 설계`, `RSC`, `Rules of React`는 내용은 여전히 유효하고, 이번에 문서 상단 기준일 메타데이터를 정리했다.
- 새로 추가한 6개 주제는 기존 문서의 바깥쪽 공백을 메우는 축이며, 특히 `react-dom` SSR/static API, `<Activity>`, `cache` 계열을 우선 보강한다.

## 원본 소스

- `.ref/react/learn/` — 튜토리얼, 개념 설명 (~48개)
- `.ref/react/reference/react/` — 코어 API, Hooks (~43개)
- `.ref/react/reference/react-dom/` — DOM API (client/server/static/hooks)
- `.ref/react/reference/rsc/` — Server Components, Server Functions (5개)
- `.ref/react/reference/react-compiler/` — React Compiler 설정/동작 (~9개)
- `.ref/react/reference/rules/` — React 규칙 (4개)
- `.ref/react/blog/` — 릴리스 노트, 발표 (2020~2026)
- `.ref/react/versions.md` — 현재 docs 기준 버전, 주요 릴리스 진입점
