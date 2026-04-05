# Vite Research Index

`.ref/vite-v7`, `.ref/vite-v8` 기반 리서치 목차. 현재 기준 레퍼런스는 v8에 두고, v7은 비교와 마이그레이션 근거로 함께 본다.

인덱스 작성일: 2026-04-05
문서 범위:
- Vite 7 docs snapshot (`.ref/vite-v7`) + Vite 7 stable release post `2025-06-24`
- Vite 8 docs snapshot (`.ref/vite-v8`) + Vite 8 stable release post `2026-03-12`

## 범위 메모

- `.ref/vite-v8`를 현재 기준 문서 세트로 삼고, 기능 설명과 설정 레퍼런스는 기본적으로 v8을 우선 읽는다.
- `.ref/vite-v7`는 v7 고유 동작과 v8 전환 맥락을 확인하는 비교 기준으로 사용한다.
- v7에만 있는 `guide/rolldown.md`는 Rolldown 기술 프리뷰와 단계적 전환 경로를 읽는 핵심 source다.
- v8에서는 stable release post, `live.md`, `acknowledgements.md` 같은 현재 시점 문서가 추가되어 있어 최신 생태계 맥락을 보강한다.

## 주제 목록

| # | 주제 | 범위 | 상태 |
|---|---|---|---|
| 1 | Core Mental Model | why, philosophy, dev server와 build의 분리, native ESM 기반 개발 모델 | 완료 (2026-04-05) |
| 2 | CLI & Dev Server | `vite` CLI, dev server 시작 흐름, request 처리, HMR API, 문제 진단 포인트 | 완료 (2026-04-05) |
| 3 | Config Surface | shared/server/build/preview/worker/ssr/dep optimization 옵션 전반과 우선순위 | 완료 (2026-04-05) |
| 4 | Build Pipeline | `build.target`, app/library build, chunking, baseline target, 번들 산출물 제어 | 완료 (2026-04-05) |
| 5 | Assets, Env, Deploy | static asset 처리, `public`, env/mode, 정적 배포 패턴, backend integration 연결 | 완료 (2026-04-05) |
| 6 | Plugin API | plugin hook, hook timing, virtual modules, HTML transform, 플러그인 작성 패턴 | 완료 (2026-04-05) |
| 7 | Environment API | environments, runtimes, instances, frameworks, per-environment API와 실험적 성격 | 완료 (2026-04-05) |
| 8 | SSR & Runtime Integration | SSR 가이드, Module Runner 관련 변화, 서버 런타임과의 결합 방식 | 완료 (2026-04-05) |
| 9 | Performance & Dependency Optimization | dep pre-bundling, startup/HMR/perf 튜닝, optimizeDeps와 빌드 성능 판단 기준 | 완료 (2026-04-05) |
| 10 | Versioning & Migration | release policy, supported versions, deprecated feature 제거, v7 -> v8 전환 체크리스트 | 완료 (2026-04-05) |

## 원본 소스

- `.ref/vite-v7/guide/` — v7 가이드 26개, `guide/rolldown.md` 포함
- `.ref/vite-v7/config/` — v7 설정 레퍼런스 8개
- `.ref/vite-v7/changes/` — future flag, hook/환경 API 변경 메모 6개
- `.ref/vite-v7/blog/` — 릴리스 포스트 9개, Vite 7 stable과 Vite 8 beta 포함
- `.ref/vite-v7/releases.md` — 릴리스 사이클과 지원 정책
- `.ref/vite-v8/guide/` — v8 가이드 25개, 현재 기준 사용법/마이그레이션
- `.ref/vite-v8/config/` — v8 설정 레퍼런스 8개
- `.ref/vite-v8/changes/` — current future flag와 변경 메모 6개
- `.ref/vite-v8/blog/` — 릴리스 포스트 10개, Vite 8 stable 포함
- `.ref/vite-v8/releases.md` — 현재 지원 정책
- `.ref/vite-v8/live.md` — Vite 생태계 라이브/커뮤니티 맥락
- `.ref/vite-v8/acknowledgements.md` — 의존 생태계와 프로젝트 관계 참고
