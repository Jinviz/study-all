# React Research Index

`.ref/react` 기반 리서치 목차. 실무 임팩트와 보강 순서를 함께 반영해 정렬.

문서 기준 버전: React 19.2 (`.ref/react/versions.md`)

## 주제 목록

| # | 주제 | 범위 | 상태 |
|---|---|---|---|
| 1 | Rendering Model | render-and-commit, state-as-snapshot, reconciliation 동작 원리 | 완료 |
| 2 | Hooks 심층 | useEffect lifecycle, useMemo/useCallback 판단 기준, you-might-not-need-an-effect | 완료 (2026-04-04) |
| 3 | State 설계 | choosing-the-state-structure, reducer+context 패턴, preserving/resetting state | 완료 |
| 4 | React Compiler | 컴파일러 동작, 설정, 디렉티브 | 완료 (2026-04-04) |
| 5 | RSC | server components vs client, server functions, 디렉티브 | 완료 |
| 6 | Concurrent Features | useTransition, useDeferredValue, Suspense, ViewTransition | 완료 (2026-04-04) |
| 7 | Rules of React | 순수성, hooks 규칙 | 완료 |
| 8 | Actions & Forms | `form action`, `useActionState`, `useFormStatus`, `useOptimistic` | 완료 (2026-04-04) |

## 원본 소스

- `.ref/react/learn/` — 튜토리얼, 개념 설명 (~48개)
- `.ref/react/reference/react/` — 코어 API, Hooks (~43개)
- `.ref/react/reference/react-dom/` — DOM API (client/server/static/hooks)
- `.ref/react/reference/rsc/` — Server Components, Server Functions (5개)
- `.ref/react/reference/react-compiler/` — React Compiler 설정/동작 (~9개)
- `.ref/react/reference/rules/` — React 규칙 (4개)
- `.ref/react/blog/` — 릴리스 노트, 발표 (2020~2026)
- `.ref/react/versions.md` — 현재 docs 기준 버전, 주요 릴리스 진입점
