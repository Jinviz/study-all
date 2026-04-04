# Vitest 핵심 분석

## 1. Test Runner

### 1.1 아키텍처 — Vite 기반 통합

- Vite의 config, transformer, resolver, plugin을 그대로 사용한다. 별도 빌드 설정이 필요 없다.
- `vitest.config.ts` 또는 `vite.config.ts`의 `test` 프로퍼티로 설정한다. 둘 다 있으면 `vitest.config.ts`가 우선.
- 출처: .ref/vitest/guide/index.md, .ref/vitest/guide/features.md

### 1.2 생명주기 — 7단계

| 단계 | 스코프 | 실행 빈도 |
|---|---|---|
| 1. Initialization | 메인 프로세스 | Vitest 실행당 1회 |
| 2. Global Setup | 메인 프로세스 | 1회 (테스트 큐 있을 때만) |
| 3. Worker Creation | 워커 | pool 설정에 따라 |
| 4. Setup Files | 워커 (테스트와 동일) | 테스트 파일마다 |
| 5. Test Collection & Execution | 워커 | 테스트 파일마다 |
| 6. Reporting | 메인 프로세스 | 지속적 |
| 7. Global Teardown | 메인 프로세스 | 1회 (역순 실행) |

- Global Setup은 테스트와 **다른 글로벌 스코프**에서 실행된다. 데이터 공유는 `provide`/`inject` 패턴을 사용한다.
- Setup Files는 테스트와 **같은 프로세스**에서 실행되며, isolation 꺼도 파일마다 재실행한다 (캐시된 모듈은 유지).
- Watch mode에서 Global Setup은 **재실행되지 않는다**. `project.onTestsRerun`으로 대응.
- 출처: .ref/vitest/guide/lifecycle.md

### 1.3 파일 내 실행 순서

```
파일 레벨 코드 → describe 수집 → aroundAll → beforeAll
→ [aroundEach → beforeEach → test → afterEach]×N → afterAll
```

- `aroundAll`/`aroundEach`는 wrapper 훅으로 `runSuite()`/`runTest()` 콜백을 호출해야 한다.
- 중첩 describe: 부모 aroundEach가 자식 aroundEach를 감싼다 (parent → child → test → child → parent).
- after 훅은 기본적으로 **역순(stack)** 실행. `sequence.hooks`로 변경 가능.
- `onTestFinished`: 항상 역순. `onTestFailed`: 실패 시에만 실행.
- 출처: .ref/vitest/guide/lifecycle.md

### 1.4 병렬화 전략

| 레벨 | 기본값 | 메커니즘 | 제어 |
|---|---|---|---|
| 파일 간 | 병렬 | forks(기본): child_process, threads: worker_threads | `maxWorkers`, `fileParallelism` |
| 테스트 간 | 순차 | Promise.all (concurrent일 때) | `test.concurrent`, `maxConcurrency` |

- `concurrent` 테스트는 **비동기 작업에서만** 실질적 성능 향상. 동기 테스트는 여전히 순차 실행.
- 파일 병렬을 끄려면 `fileParallelism: false`. 모든 테스트를 concurrent로 하려면 `sequence.concurrent: true`.
- 출처: .ref/vitest/guide/parallelism.md

### 1.5 성능 최적화

| 전략 | 효과 | 트레이드오프 |
|---|---|---|
| `isolate: false` | 워커 재사용으로 속도 향상 | 파일 간 상태 오염 가능 |
| `pool: 'threads'` | forks보다 빠름 | 일부 패키지 호환 문제 |
| `fileParallelism: false` | 스타트업 비용 감소 | 병렬화 포기 |
| `--shard=N/M` | CI에서 머신 분산 | 결과 merge 단계 필요 |
| `dir` 옵션 | 검색 범위 제한 | — |

- Sharding: `--reporter=blob`로 각 shard 결과 저장 → `--merge-reports`로 합산. GitHub Actions에서 matrix strategy와 함께 사용.
- 고 CPU 머신에서는 단일 Vite 서버가 병목. shard를 여러 프로세스로 나눠 Vite 서버 부하 분산 가능.
- 출처: .ref/vitest/guide/improving-performance.md

### 1.6 필터링

| 방법 | 예시 |
|---|---|
| CLI 파일명 | `vitest basic` |
| 파일:라인 | `vitest basic/foo.test.ts:10` |
| 테스트명 패턴 | `vitest -t "pattern"` |
| `.skip` / `.only` / `.todo` | 코드 내 선언 |
| 태그 필터 | `vitest --tags-filter=frontend` |

- `.only`는 `allowOnly: true`(기본값)일 때만 동작. CI에서 실수 방지용으로 false 설정 가능.
- 출처: .ref/vitest/guide/filtering.md

### 1.7 스냅샷

| 종류 | API | 저장 위치 |
|---|---|---|
| 파일 스냅샷 | `toMatchSnapshot()` | `__snapshots__/*.snap` |
| 인라인 스냅샷 | `toMatchInlineSnapshot()` | 테스트 파일 내 |
| 파일 지정 스냅샷 | `toMatchFileSnapshot(path)` | 지정 파일 |
| 스크린샷 | `toMatchScreenshot(name)` | browser mode 전용 |

- CI에서는 기본적으로 스냅샷을 **쓰지 않는다**. 불일치·누락·사용하지 않는 스냅샷은 실패 처리.
- `printBasicPrototype`이 기본 `false` (Jest는 `true`) — 더 깔끔한 출력.
- 커스텀 serializer: `expect.addSnapshotSerializer()` 또는 config의 `snapshotSerializers`.
- 출처: .ref/vitest/guide/snapshot.md

---

## 2. Environment

### 2.1 내장 환경

| 환경 | 설명 | 패키지 |
|---|---|---|
| `node` | 기본값. Node.js 그대로 | 없음 |
| `jsdom` | 브라우저 API 에뮬레이션 (W3C spec 기반) | `jsdom` |
| `happy-dom` | jsdom보다 빠르지만 일부 API 미지원 | `happy-dom` |
| `edge-runtime` | Vercel edge-runtime 에뮬레이션 | `@edge-runtime/vm` |

- "Environments"는 **Node.js에서 테스트 실행할 때만** 존재. `browser`는 environment가 아니라 별도 모드.

### 2.2 파일별 환경 지정

```ts
// @vitest-environment jsdom
```

- 컨트롤 코멘트로 파일 단위 환경 오버라이드. config의 `environment`보다 우선.

### 2.3 커스텀 환경

- 패키지명: `vitest-environment-${name}` 또는 파일 경로.
- `Environment` 인터페이스 구현: `name`, `viteEnvironment`(`ssr`|`client`), `setup()`, 선택적 `setupVM()`.
- `populateGlobal()` 유틸로 환경 객체를 globalThis에 복사 가능.
- 출처: .ref/vitest/guide/environment.md

---

## 3. Mocking

### 3.1 핵심 개념

| 용어 | 의미 |
|---|---|
| Mocked module | 모듈 전체가 대체된 상태 |
| Spied module | 원본 구현 유지 + 추적 가능 |
| `vi.fn()` | 새 mock 함수 생성 |
| `vi.spyOn()` | 기존 객체 메서드에 spy 부착 |
| `vi.mock()` | 모듈 전체를 mock/spy로 교체 |

### 3.2 모듈 모킹 메커니즘

- `vi.mock()`은 **파일 최상단으로 호이스팅**된다 (import보다 먼저 실행).
- factory 함수: `vi.mock(import('./mod'), () => ({ ... }))` — 동적 import로 타입 추론 지원.
- `importOriginal`: factory 내에서 원본 모듈 접근 (비동기, await 필수).
- `{ spy: true }` 옵션: 원본 구현 유지하면서 모든 export를 추적. 클래스 인스턴스도 프로토타입 수준에서 추적 가능.
- Auto-mock (`vi.mock(import('./mod'))`, factory 없음): `__mocks__/` 디렉토리에 파일 있으면 사용, 없으면 자동 생성 (배열→빈배열, 메서드→undefined, 원시값→유지).

### 3.3 모듈 모킹 동작 원리

| 환경 | 메커니즘 |
|---|---|
| jsdom/happy-dom/node | Module Runner가 ESM-like 환경에서 모듈 평가를 가로챔. `vi.spyOn` 가능. |
| Browser Mode | 네이티브 ESM 사용. fetch 요청 인터셉트(Playwright: `page.route`)로 변환된 코드 서빙. `vi.spyOn` 불가 → `{ spy: true }` 필요. |

### 3.4 모듈 모킹 함정

- **같은 파일 내 내부 호출은 mock되지 않는다.** `foo()`가 같은 파일의 `bar()`를 호출하면, `bar`를 mock해도 `foo` 내부 호출은 원본.
- 이유: 모듈 내부 참조는 외부 모듈 객체를 거치지 않기 때문.
- 해결: 의존성 주입 패턴이나 파일 분리.
- 출처: .ref/vitest/guide/mocking/modules.md

### 3.5 함수 모킹

- `vi.fn()`: 새 mock 함수. `mockImplementation`, `mockReturnValue`, `mockResolvedValue` 등.
- `vi.spyOn(obj, 'method')`: 기존 메서드에 spy 부착. 원본 동작 유지 + 호출 추적.
- `vi.spyOn(obj, 'prop', 'get')`: getter spy.
- 출처: .ref/vitest/guide/mocking/functions.md

### 3.6 타이머 모킹

- `vi.useFakeTimers()`: setTimeout, setInterval 등을 fake로 대체.
- `vi.runAllTimers()`: 모든 타이머 즉시 실행.
- `vi.advanceTimersByTime(ms)`: 지정 시간만큼 진행.
- `vi.advanceTimersToNextTimer()`: 다음 타이머까지 진행.
- `vi.setSystemTime(date)`: Date.now() 고정 (useFakeTimers 없이도 동작).
- 출처: .ref/vitest/guide/mocking/timers.md, .ref/vitest/guide/mocking/dates.md

### 3.7 글로벌 모킹

- `vi.stubGlobal('name', value)`: globalThis에 값 주입.
- `vi.stubEnv('VITE_ENV', 'staging')`: import.meta.env 값 변경.
- `unstubGlobals: true` / `unstubEnvs: true` 설정으로 매 테스트 후 자동 복원.
- 출처: .ref/vitest/guide/mocking/globals.md

### 3.8 네트워크 모킹

- Vitest는 네트워크 mock을 직접 제공하지 않음. **MSW(Mock Service Worker)** 권장.
- Node.js에서는 `@mswjs/interceptors`로 동작.
- Setup file에서 `setupServer()` → `beforeAll(server.listen)`, `afterEach(server.resetHandlers)`, `afterAll(server.close)`.
- 출처: .ref/vitest/guide/mocking/requests.md

### 3.9 파일시스템 모킹

- `memfs` 패키지 권장. `__mocks__/fs.cjs`와 `__mocks__/fs/promises.cjs` 생성 후 `vi.mock('fs')`.
- 출처: .ref/vitest/guide/mocking/file-system.md

### 3.10 Mock 정리 전략

| 설정 | 효과 |
|---|---|
| `clearMocks: true` | 매 테스트 후 `.mock.calls`, `.mock.results` 초기화 |
| `mockReset: true` | clearMocks + 구현을 `() => undefined`로 리셋 |
| `restoreMocks: true` | mockReset + 원본 구현 복원 |
| `unstubGlobals: true` | 전역 stub 자동 해제 |
| `unstubEnvs: true` | 환경변수 stub 자동 해제 |

- 출처: .ref/vitest/guide/mocking.md

---

## 4. Coverage

### 4.1 프로바이더 비교

| | v8 (기본) | istanbul |
|---|---|---|
| 메커니즘 | V8 엔진 런타임 수집 (node:inspector) | 소스코드 사전 계측 (Babel) |
| 속도 | 일반적으로 더 빠름 | 모듈 수 적으면 빠를 수 있음 |
| 메모리 | 낮음 | 높음 (계측 코드 크기 증가) |
| 정확도 | v3.2.0부터 AST 기반 리맵핑으로 istanbul과 동등 | 검증된 정확도 |
| 제한 | V8 미사용 환경(Firefox, Bun) 불가 | 사전 계측 필요 |

### 4.2 커버리지 설정

- `coverage.include`: 소스 파일 glob. 기본은 테스트에서 import된 파일만 포함.
- `coverage.exclude`: 제외 패턴.
- `coverage.reporter`: `text`, `html`, `lcov`, `json` 등. 커스텀 리포터 지원 (istanbul 인터페이스).
- `coverage.thresholds`: 커버리지 임계치 설정 가능.

### 4.3 코드 무시(ignore) 주석

| 프로바이더 | 주석 | TypeScript 사용 시 |
|---|---|---|
| v8 | `/* v8 ignore next */` | `/* v8 ignore next -- @preserve */` 필요 |
| istanbul | `/* istanbul ignore next */` | `/* istanbul ignore next -- @preserve */` 필요 |

- esbuild가 주석을 제거하므로 `@preserve` 키워드 필수. 단, 프로덕션 빌드에도 포함될 수 있음.
- `v8 ignore start/stop`, `v8 ignore if/else`, `v8 ignore file` 등 다양한 범위 지원.
- 출처: .ref/vitest/guide/coverage.md

---

## 5. Projects (Workspace)

### 5.1 핵심 개념

- `workspace`는 3.2부터 deprecated → `projects` 설정으로 대체 (기능 동일).
- 단일 Vitest 프로세스 내에서 **여러 프로젝트 설정** 실행. 모노레포 또는 환경별 분리에 유용.
- 루트 `vitest.config.ts`는 명시적으로 포함하지 않으면 **프로젝트로 취급되지 않음**. 글로벌 옵션(reporters, coverage)만 영향.

### 5.2 정의 방법

| 방법 | 예시 |
|---|---|
| glob 패턴 | `projects: ['packages/*']` |
| 파일 직접 지정 | `projects: ['packages/*/vitest.config.unit.ts']` |
| 인라인 설정 | `projects: [{ test: { name: 'unit', environment: 'node' } }]` |
| 혼합 | glob + 인라인 동시 가능 |

### 5.3 설정 상속

- 프로젝트는 루트 설정을 **상속하지 않는다** (기본).
- `extends: true`로 루트 설정 상속 가능 (plugins, pool 등).
- 프로젝트에서 지원하지 않는 옵션: `coverage`, `reporters`, `resolveSnapshotPath` 등.
- `defineProject()`로 타입 안전하게 프로젝트 설정.
- 출처: .ref/vitest/guide/projects.md

---

## 6. Browser Mode

### 6.1 동기 — 왜 브라우저 모드인가

- jsdom/happy-dom은 **시뮬레이션**. 실제 브라우저와 차이가 있어 false positive/negative 발생 가능.
- Browser Mode는 **네이티브 브라우저 환경**에서 테스트. CSS 렌더링, 실제 이벤트, 포커스 관리, 접근성까지 검증.
- 출처: .ref/vitest/guide/browser/why.md

### 6.2 프로바이더

| 프로바이더 | 패키지 | 지원 브라우저 | 특징 |
|---|---|---|---|
| Playwright | `@vitest/browser-playwright` | chromium, firefox, webkit | 병렬 실행, CDP, trace 지원. 권장. |
| WebdriverIO | `@vitest/browser-webdriverio` | chrome, firefox, edge, safari | WebDriver 프로토콜 |
| Preview | `@vitest/browser-preview` | — | 이벤트 시뮬레이션. 개발용 미리보기만. CI 부적합. |

### 6.3 핵심 API

| API | 출처 | 역할 |
|---|---|---|
| `page.getByRole/Text/Label/TestId()` | `vitest/browser` | 로케이터 (자동 retry) |
| `userEvent.click/fill/keyboard()` | `vitest/browser` | CDP/WebDriver 기반 실제 상호작용 |
| `expect.element(locator)` | `vitest/browser` | DOM assertion (자동 retry) |
| `render()` | `vitest-browser-{react,vue,svelte}` | 프레임워크별 컴포넌트 렌더링 |

- `@testing-library/user-event`는 이벤트를 **시뮬레이션**하므로 비권장. `vitest/browser`의 `userEvent`는 CDP 사용.

### 6.4 프로젝트와 결합

- Node 테스트와 브라우저 테스트를 `projects` 설정으로 **같은 프로세스에서 분리 실행**.
- `browser.instances`로 **멀티 브라우저/뷰포트** 설정. 같은 Vite 서버 공유로 캐시 효율적.

### 6.5 제한사항

| 제한 | 이유 | 대안 |
|---|---|---|
| `alert()`/`confirm()` 사용 불가 | 스레드 블로킹으로 Vitest 통신 중단 | Vitest가 기본 mock 제공 |
| `vi.spyOn(module, 'method')` 불가 | 네이티브 ESM 모듈 객체 sealed | `vi.mock('./mod', { spy: true })` |
| export 변수 직접 mock 불가 | ESM binding 제한 | 값을 변경하는 함수를 export |

### 6.6 컴포넌트 테스트 원칙

- **행동(behavior)과 사용자 경험**을 테스트. 구현 세부(상태 변수, private 메서드, CSS 클래스)는 테스트하지 않는다.
- 우선순위: 핵심 사용자 경로 → 에러 처리 → 엣지 케이스 → 접근성 → 성능.
- `await expect.element(...)`: 자동 retry로 비동기 렌더링 대기. 명시적 `waitFor` 불필요.
- 출처: .ref/vitest/guide/browser/component-testing.md
