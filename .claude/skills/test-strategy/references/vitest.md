# Vitest + MSW Patterns Reference

research/test/packages/vitest/, research/test/packages/msw/ 에서 추출.
Unit, Component, Integration 테스트 작성 시 참조.

## Table of Contents

1. [Vitest 설정](#vitest-설정)
2. [테스트 구조](#테스트-구조)
3. [Mocking](#mocking)
4. [MSW 핸들러](#msw-핸들러)
5. [Component 테스트](#component-테스트)
6. [테스트 실행](#테스트-실행)

---

## Vitest 설정

**DO:**
- Vite config를 상속한다 — 별도 빌드 설정 불필요.
- `projects`로 환경 분리: unit(node) / component(jsdom) / browser 각각 별도 프로젝트.
- `extends: true`로 공통 config 공유.
- 테스트마다 새 QueryClient 생성, `retry: false` 설정.

**DON'T:**
- 모든 테스트 유형을 하나의 config에 몰지 않는다.
- `@vitest-environment` 코멘트로 파일별 환경 설정하는 것보다 projects가 나음.

---

## 테스트 구조

**DO:**
- 라이프사이클 순서: `beforeAll → [beforeEach → test → afterEach]×N → afterAll`.
- Hook 중첩: 부모 `beforeEach` → 자식 `beforeEach` → test → 자식 `afterEach` → 부모 `afterEach`.
- 각 테스트는 `it.only`로 독립 통과 가능해야 함.
- setup file은 파일별 실행, global setup은 별도 스코프 (`provide`/`inject`로 데이터 공유).

**DON'T:**
- 테스트 간 상태 공유 금지.
- `sequence.hooks`를 변경하지 않는다 (기본값 유지).

---

## Mocking

**DO:**
- `vi.mock()`은 파일 최상단으로 hoist됨 — import보다 먼저 실행됨을 인지.
- `vi.spyOn`: 원본 유지하면서 호출 추적. `{ spy: true }`로 full tracking.
- `importOriginal`로 원본 모듈 일부만 override.
- time mock은 비즈니스 로직(debounce, TTL)에만 — 비동기 대기에 쓰지 않는다.

**DON'T:**
- 같은 파일 내 함수 간 호출은 mock이 안 됨 — DI 또는 파일 분리로 해결.
- factory 함수 안에서 외부 변수 사용 시 `vi.hoisted()`로 선언 필요.
- 스냅샷은 CI에서 기본 쓰기 금지 — `ci` 플래그 사용.

---

## MSW 핸들러

**DO:**
- `setupServer` (Node, vitest) / `setupWorker` (브라우저) — 같은 핸들러 공유.
- **baseline 핸들러**: `handlers.ts`에 success 상태 정의.
- **per-test override**: `server.use(http.get("/api/user", () => HttpResponse.json(null, { status: 404 })))`.
- `{ once: true }` 옵션으로 1회용 override.
- 핸들러 안에서 request 검증 → 잘못된 요청에 400/500 반환.
- 도메인별 그룹화: `handlers/user.ts`, `handlers/checkout.ts`, `handlers/index.ts`에서 합산.

**DON'T:**
- 테스트에서 request body를 직접 assert하지 않는다 → UI 결과를 검증.
- endpoint마다 파일 분리하지 않는다 → 도메인 단위로.
- `expect(handler).toHaveBeenCalledWith(...)` 패턴 금지.

**MSW setup 패턴 (vitest):**
```typescript
// test/setup.ts
import { server } from "./mocks/server";

beforeAll(() => server.listen({ onUnhandledRequest: "error" }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

---

## Component 테스트

**DO:**
- `@testing-library/react`의 `render` + `screen` + `userEvent` 조합.
- 시맨틱 쿼리 우선: `screen.getByRole("button", { name: "저장" })`.
- `userEvent.setup()` 먼저 호출 후 상호작용.
- `waitFor`/`findBy`로 비동기 상태 변화 대기.
- QueryClient를 테스트마다 새로 생성: `new QueryClient({ defaultOptions: { queries: { retry: false } } })`.

**DON'T:**
- `fireEvent` 대신 `userEvent` 사용 (실제 사용자 행동에 가까움).
- `container.querySelector` 금지 — 시맨틱 쿼리 사용.
- React Query 테스트에서 Jest 사용 시 `gcTime: Infinity` 필요 (타이머 hang 방지).

---

## 테스트 실행

**DO:**
- 파일 단위 병렬 실행 (기본), 파일 내 순차 (기본).
- `concurrent` 마킹은 async 테스트에만 효과.
- CI: `--shard=N/M` + `--merge-reports`로 분산 실행.
- watch 모드는 Global Setup을 다시 실행하지 않음 — 데이터 변경 시 수동 재시작 필요.
