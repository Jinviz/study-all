# Zustand Research Index

`.ref/zustand` 기반 리서치 목차. Learn/Reference 문서 구조를 그대로 존중하되, 실무 학습과 운영 리스크가 큰 축부터 다시 묶어 읽는다.

인덱스 작성일: 2026-04-05
문서 축: `.ref/zustand` (`learn` 21개, `reference` 20개, landing 1개)
소스 볼륨: 총 42개 Markdown 문서, 버전 경계는 v5 migration·v4 migration·v3 legacy API까지 포함

## 주제 목록

| # | 주제 | 예상 디렉터리 | 범위 | 상태 |
| --- | --- | --- | --- | --- |
| 1 | State Model & Tradeoffs | `state-model` | introduction, comparison, providerless module state, Redux/Jotai/Recoil/Valtio 대비 포지셔닝 | 완료 (2026-04-05) |
| 2 | Store Creation & Core APIs | `core-apis` | `create`, bound store, selector contract, `setState`/`getState`/`getInitialState`/`subscribe`, `replace` semantics | 완료 (2026-04-05) |
| 3 | State Updates & Immutable Semantics | `state-updates` | updating-state, shallow merge, primitives/objects/arrays, `Map`/`Set`, no-store-actions 패턴 | 완료 (2026-04-05) |
| 4 | Selectors, Equality & Render Optimization | `selectors-rendering` | `useShallow`, `shallow`, `createWithEqualityFn`, `useStoreWithEqualityFn`, stable selector outputs, rerender 제어 | 완료 (2026-04-05) |
| 5 | Vanilla Stores & External Integration | `vanilla-integration` | `createStore`, `useStore`, `subscribeWithSelector`, React 밖 read/subscribe, URL hash·외부 이벤트 연동 | 완료 (2026-04-05) |
| 6 | Store Composition & Boundaries | `store-architecture` | slices pattern, `combine`, flux-inspired practice, tic-tac-toe 튜토리얼, store boundary 설계 | 완료 (2026-04-05) |
| 7 | Middleware Stack | `middlewares` | `devtools`, `immer`, `redux`, third-party libraries, mutator composition, 도구 선택 기준 | 완료 (2026-04-05) |
| 8 | Persistence, Rehydration & Storage | `persist-hydration` | `persist`, partialize/version/migrate/merge, custom storage, async hydration, manual rehydrate, SSR 영향 | 완료 (2026-04-05) |
| 9 | TypeScript Patterns | `typescript` | beginner/advanced TS, middleware mutators, selector auto-generation, reusable store typings | 완료 (2026-04-05) |
| 10 | SSR, Next.js & Initialization | `ssr-nextjs` | per-request store, hydration invariants, App Router/RSC 제약, initialize state with props | 완료 (2026-04-05) |
| 11 | Testing & Operational Practices | `testing-operations` | testing guide, store reset/isolation, component/store test harness, pre-React 18 event caveat | 완료 (2026-04-05) |
| 12 | Migration & Legacy APIs | `migration` | v4→v5, v3→v4, `createContext` 제거, equality 분리, persist behavioral change, minimum version boundary | 미착수 |

## 주제 선정 메모

- `learn/`은 getting started → core concepts → performance → TypeScript → frameworks → testing 순으로, `reference/`는 APIs → hooks → middlewares → integrations → migrations 순으로 구성되어 있다. 인덱스는 이 둘을 합쳐 기초 모델 → 업데이트/렌더링 → 아키텍처 → 운영/마이그레이션 순서로 재배치한다.
- Zustand 문서는 "provider 없이 쓰는 module state"와 "React 밖에서도 쓰는 store"를 핵심 가치로 반복한다. 그래서 `core-apis`와 별도로 `vanilla-integration` 축을 둔다.
- v5 migration 문서가 equality 함수 분리, stable selector output 요구, persist 동작 변경을 모두 강조하므로 `selectors-rendering`, `persist-hydration`, `migration`을 분리해 두는 편이 실무 리스크 추적에 유리하다.
- `persist`와 `persisting-store-data`는 옵션 수가 많고 async hydration/SSR과 직접 연결되므로, 일반 middleware 축에 묻지 않고 별도 연구 주제로 둔다.
- TypeScript 문서는 beginner/advanced를 넘어 middleware mutator와 authoring까지 포함하므로, 단순 문법 보조가 아니라 독립 설계 축으로 다룬다.

## 주제 선정 기준으로 읽은 문서

- `.ref/zustand/index.md` — 제품 메시지와 핵심 가치
- `.ref/zustand/learn/index.md` — Learn 문서 분류 체계
- `.ref/zustand/reference/index.md` — Reference 문서 분류 체계
- `.ref/zustand/learn/getting-started/introduction.md` — hook-first store 모델, providerless 사용성
- `.ref/zustand/learn/getting-started/comparison.md` — Redux 등과의 비교 관점
- `.ref/zustand/reference/apis/create.md` — core API, selector 계약, `replace` semantics
- `.ref/zustand/learn/guides/nextjs.md` — per-request store, hydration, RSC 제약
- `.ref/zustand/reference/middlewares/persist.md` — persistence 옵션, storage, hydration
- `.ref/zustand/reference/migrations/migrating-to-v5.md` — v5 breaking changes, equality/stability 변화
- `.ref/zustand/learn/guides/advanced-typescript.md` — middleware/authoring 범위 확인
- `.ref/zustand/learn/guides/slices-pattern.md` — slices, middleware, TS 연결 범위 확인
- `.ref/zustand/learn/guides/testing.md` — 테스트 환경/패턴 범위 확인
- `.ref/zustand/reference/apis/create-store.md` — vanilla store와 비-React 사용 범위 확인
- `.ref/zustand/reference/hooks/use-shallow.md` — selector 안정화/useShallow 범위 확인
- `.ref/zustand/reference/integrations/persisting-store-data.md` — async storage/hydration/FAQ 범위 확인

## 원본 소스

- `.ref/zustand/index.md` — 홈 랜딩
- `.ref/zustand/learn/index.md` — 학습 경로 랜딩
- `.ref/zustand/learn/getting-started/` — introduction, comparison 2개
- `.ref/zustand/learn/guides/` — core patterns, performance, TypeScript, framework, testing 가이드 18개
- `.ref/zustand/reference/index.md` — API reference 랜딩
- `.ref/zustand/reference/apis/` — `create`, `createStore`, `createWithEqualityFn`, `shallow` 4개
- `.ref/zustand/reference/hooks/` — `useStore`, `useStoreWithEqualityFn`, `useShallow` 3개
- `.ref/zustand/reference/middlewares/` — `persist`, `devtools`, `redux`, `immer`, `combine`, `subscribeWithSelector` 6개
- `.ref/zustand/reference/integrations/` — persistence/Immer/third-party integration 3개
- `.ref/zustand/reference/migrations/` — v4, v5 migration 2개
- `.ref/zustand/reference/previous-versions/` — v3 `createContext` legacy 1개
