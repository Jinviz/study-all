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

**환경 선택 기준:**
- `node` (기본): 순수 로직, server-side helper. DOM 불필요, 가장 빠름.
- `jsdom`: component/integration 기본값. DOM contract(text, role, label, error) 검증에 적합.
- `browser mode`: 별도 mode/project. focus, keyboard, file input, CSS layout, a11y semantics 등 real browser semantics가 필요할 때. `environment` 옵션이 아니라 별도 browser project로 설정.
- `window`/`document`가 필요한 코드를 node에서 억지로 맞추지 않는다.
- `happy-dom`은 jsdom보다 빠를 수 있지만 일부 API 부족 — confidence 우선이면 `jsdom`이 기본값.

**DON'T:**
- 모든 테스트 유형을 하나의 config에 몰지 않는다.
- `@vitest-environment` 코멘트로 파일별 환경 설정하는 것보다 projects가 나음.
- browser mode를 `environment` 옵션 하나로 켤 수 있다고 오해하지 않는다.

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

**병렬화 & Shard:**
- shard는 test file 단위로 분할 — 큰 spec 파일이 몇 개이면 특정 shard가 병목. 파일 크기를 고르게 유지.
- `fileParallelism: false`는 `maxWorkers`를 사실상 1로 만듦 — race 줄이는 대신 속도 하락.
- 병렬화를 올릴수록 필요한 것은 더 많은 retry가 아니라 worker 간 데이터 분리와 실행 topology 관리.

**Pool 선택:**
- 기본 `pool: 'forks'`는 호환성 우선. `threads`는 더 빠를 수 있지만 `fetch`나 native module과 엮일 때 hanging/segfault 가능.

**Retry:**
- `retry.count`, `retry.delay`, `retry.condition`으로 특정 에러 패턴에만 제한적 retry.
- GitHub Actions reporter는 retry가 필요했던 flaky tests를 job summary에 따로 표시.
- 디버깅 시 `--no-file-parallelism` + 필요하면 `--inspect-brk` 사용.

**MSW resetHandlers 주의:**
- `server.resetHandlers()`는 인자 없이 호출해 baseline으로 복원한다.
- `server.resetHandlers(nextHandlers)` — 인자를 넘기면 baseline 핸들러가 사라지고 넘긴 핸들러만 남는다. per-test override는 반드시 `server.use()`를 쓴다.
