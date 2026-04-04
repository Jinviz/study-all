# Architecture Research Index

웹 리서치 기반. 프론트엔드 아키텍처 설계 원칙과 레이어 구조 정리.

인덱스 작성일: 2026-04-04

## 주제 목록

| # | 주제 | 디렉터리 | 범위 | 상태 |
|---|---|---|---|---|
| 1 | Frontend Architecture | `frontend` | 레이어 맵(도메인→매핑→데이터접근→feature→render), shared-ui, platform, observability 횡단 계층 | 완료 (2026-04-04) |
| 2 | State Management 설계 | `state-management` | client state 아키텍처(atomic/store/machine/signal), 상태 배치 판단 기준, server state와의 경계 | 완료 (2026-04-05) |
| 3 | Error & Loading 아키텍처 | `error-loading` | Error Boundary 배치 전략, Suspense boundary 설계, retry/fallback/graceful degradation, 레이어별 에러 흐름 | 완료 (2026-04-05) |
| 4 | API 계층 설계 | `api-layer` | REST vs GraphQL vs tRPC, contract-first 설계, 타입 생성 파이프라인(codegen/zod/OpenAPI), schema 버전 관리 | 완료 (2026-04-05) |
| 5 | 인증/인가 아키텍처 | `auth` | 토큰 관리, 세션 전략, route guard, middleware 배치, RSC 환경 auth 흐름, 횡단 관심사로서의 설계 | 완료 (2026-04-05) |

## 원본 소스

- 웹 리서치 — Airbnb Viaduct 등 대규모 프론트엔드 아키텍처 사례
