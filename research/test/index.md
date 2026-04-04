# Test Research Index

`research/test` 리서치 목차. 패키지 문서는 `.ref` 기반으로, 테스트 원칙과 경계 판단 문서는 웹/공식문서 기반으로 분리해서 진행한다.

인덱스 작성일: 2026-04-04
패키지 소스 축: `.ref/vitest`, `.ref/playwright`, `.ref/msw`

## 주제 목록

| # | 주제 | 예상 디렉터리 | 범위 | 소스 전략 | 상태 |
|---|---|---|---|---|---|
| 1 | Testing Principles | `principles` | 좋은 테스트의 기준, confidence, determinism, isolation, maintainability, fast feedback | 웹 + 공식 문서 | 완료 · 2026-04-04 |
| 2 | Frontend Test Boundaries | `frontend-boundaries` | unit/integration/component/e2e 경계, 구현 세부와 사용자 행위의 구분, DOM/JSDOM/브라우저 경계 | 웹 + 공식 문서 | 완료 · 2026-04-04 |
| 3 | Test Portfolio | `portfolio` | test pyramid, trophy, modern portfolio 모델 비교와 프론트엔드 팀 적용 기준 | 웹 + 공식 문서 | 완료 · 2026-04-04 |
| 4 | Runtime & Environment | `runtime-environments` | Node, JSDOM, browser mode, real browser 환경 차이와 검증 배치 기준 | 웹 + 공식 문서 + 패키지 문서 | 완료 · 2026-04-04 |
| 5 | Mocking Strategy | `mocking-strategy` | network, time, module, file mocking 원칙과 mock 범위 판단 기준 | 웹 + 공식 문서 + 패키지 문서 | 완료 · 2026-04-04 |
| 6 | Reliability & Flake Control | `reliability` | async waiting, selector 안정성, retries, trace, CI 병렬화와 flaky test 대응 | 웹 + 공식 문서 + 패키지 문서 | 완료 · 2026-04-04 |
| 7 | Accessibility Assertions | `accessibility` | semantic query, a11y assertion 범위, 자동화 테스트로 잡을 수 있는 접근성 리스크 | 웹 + 공식 문서 | 완료 · 2026-04-04 |
| 8 | Package: Vitest | `packages/vitest` | test runner, environment, mocking, coverage, projects, browser mode | `.ref/vitest` | 완료 · 2026-04-04 |
| 9 | Package: Playwright | `packages/playwright` | e2e, component, API testing, locators, fixtures, auth, retries, trace, CI | `.ref/playwright` | 완료 · 2026-04-04 |
| 10 | Package: MSW | `packages/msw` | network mocking 모델, handler composition, browser/node 사용 패턴 | `.ref/msw` | 완료 · 2026-04-04 |

## 정리 메모

- 패키지 문서는 먼저 `.ref`를 source of truth로 보고 정리한다.
- 원칙, 경계, 전략 문서는 특정 도구 사용법보다 판단 기준을 먼저 정리한 뒤 패키지 문서와 교차 검증한다.
- 초기 우선순위는 `Testing Principles`, `Frontend Test Boundaries`, `Runtime & Environment`다. 이 셋이 잡혀야 패키지별 문서를 읽을 때 해석 기준이 선다.
- 각 주제는 완료 시 해당 디렉터리에 `analytics.md`와 `example.md`를 둔다. 수집 단계에서는 `links.md`를 임시로 사용한다.

## 원본 소스 계획

- `.ref/vitest/` — Vitest 공식 문서 미러
- `.ref/playwright/` — Playwright 공식 문서 미러
- `.ref/msw/` — MSW 공식 사이트/문서 소스
- 웹 리서치 대상 — 테스트 원칙, 프론트엔드 테스트 경계, 포트폴리오 모델, 접근성 검증 원칙
