# Mocking Strategy — 핵심 분석

리서치 기준일: 2026-04-04

## 1. 기본 전략은 "mock first"가 아니라 fidelity 순서 결정이다

- Google Testing Blog는 의존성 대체 순서를 `real implementation -> fake -> mock`으로 제안한다.
- Testing Library의 guiding principles도 테스트가 실제 사용 방식과 닮을수록 confidence가 커진다고 본다.
- 따라서 mocking 전략의 핵심은 "어떻게 빨리 가짜를 만들까"가 아니라 "어디까지 실제 계약을 유지한 채 통제할까"다.

정리:

- mock은 기본값이 아니라 마지막 수단에 가깝다
- 빠르다는 이유만으로 낮은 fidelity를 택하면 회귀를 놓치기 쉽다
- real이나 fake로 충분히 통제 가능하면 그쪽을 우선 본다

## 2. network는 함수 내부보다 HTTP 경계에서 통제하는 편이 낫다

- MSW는 API mocking을 별도 계층으로 두고, 요청 `X`에 응답 `Y`를 주는 network behavior를 계약처럼 기술하라고 설명한다.
- Vitest도 network request mocking에는 애플리케이션 코드를 바꾸지 않는 MSW를 권장한다.
- Playwright는 아예 요청을 fulfill해서 완전히 막을 수도 있고, 실제 응답을 fetch한 뒤 일부만 patch할 수도 있다.
- [추론] 프론트엔드 앱 테스트에서 `fetchUsers()` 같은 내부 함수를 직접 mock하기보다, `/api/users` 경계에서 응답을 통제하는 쪽이 loading, error, parsing, retry, cache wiring까지 같이 검증할 수 있어 더 실전적이다.

정리:

- network mocking의 기본 위치는 HTTP boundary다
- component/integration에서는 공유 handler 기반 접근이 유지보수성이 높다
- e2e에서는 `page.route`나 HAR처럼 테스트 국소 제어가 더 맞는 경우가 있다

## 3. request 자체를 assert하기보다, 그 결과를 assert한다

- MSW는 intercepted request에 대한 직접 assertion을 기본적으로 권장하지 않는다.
- 대신 handler가 유효하지 않은 요청에는 400/500 등을 반환하게 만들어, 애플리케이션의 observable outcome으로 실패를 드러내라고 한다.
- 이 관점은 Testing Library의 "implementation detail보다 사용자가 보는 결과" 원칙과도 맞닿아 있다.
- 예외는 analytics, monitoring처럼 UI에 직접 드러나지 않는 one-way request다. 이때는 life-cycle events나 spy가 실용적일 수 있다.

정리:

- "어떤 요청이 갔는가"보다 "그 요청 때문에 화면/상태가 어떻게 바뀌는가"를 본다
- request validity는 handler 안의 분기와 error response로 모델링한다
- 직접 request assertion은 관찰 가능한 결과가 없는 부수효과에 한해 제한적으로 쓴다

## 4. network mock은 baseline + per-test override 구조가 안정적이다

- MSW는 `setupServer()`/`setupWorker()`의 initial handlers를 기본 네트워크 설명으로 두고, `server.use()`/`worker.use()`로 runtime override를 앞에 덧붙인다.
- `resetHandlers()`는 테스트 중 추가한 runtime handler를 제거해 다음 테스트로 누수가 가지 않게 한다.
- Vitest의 request mocking 가이드도 `beforeAll.listen -> afterEach.resetHandlers -> afterAll.close` 패턴과 `onUnhandledRequest: 'error'` 구성을 예시로 든다.
- MSW는 initial handlers 자체를 바꾸는 `resetHandlers(nextHandlers)`도 가능하지만, predictability를 해치므로 일반적인 테스트 기본값으로는 권하지 않는다.

정리:

- happy path나 공통 계약은 baseline handler에 둔다
- 에러, timeout, edge case는 개별 테스트에서 override한다
- unknown request는 조용히 통과시키지 말고 에러로 터뜨리는 편이 낫다

## 5. time mocking은 "기다림"이 아니라 "시계 제어"에 써야 한다

- Vitest는 fake timers와 `vi.setSystemTime`으로 timeout, interval, system date를 통제할 수 있게 한다.
- 같은 공식 문서는 mocked time이 자동으로 reset되지 않으므로 `vi.useRealTimers()` 같은 복구가 필요하다고 경고한다.
- 앞선 원칙 리서치에서 정리했듯이, 비동기 UI를 검증하려고 arbitrary sleep을 넣는 것은 anti-pattern이다.
- [추론] time mocking은 영업시간, TTL, debounce, poll interval, retry/backoff처럼 "시간 자체가 business rule"인 경우에 쓰는 것이 맞고, 단순 로딩 완료 대기에는 조건 기반 assertion이 더 적절하다.

정리:

- time mocking은 timer/date logic을 deterministic하게 만들 때 쓴다
- async UI 완료를 기다리려고 fake timer를 남용하지 않는다
- fake timer를 썼으면 매 테스트마다 반드시 복구한다

## 6. module mocking은 범위를 좁게 잡아야 한다

- Vitest는 `vi.mock`가 hoisted된다고 명시하고, `vi.spyOn`은 spy를 건 이후 호출만 추적할 수 있다고 설명한다.
- 완전 대체보다 observation만 필요하면 `vi.spyOn`이나 `{ spy: true }`가 더 낮은 침투 방식이다.
- Browser Mode에서는 native ESM 때문에 module namespace object를 재구성할 수 없어 `vi.spyOn`에 제약이 있고, `{ spy: true }` 같은 우회가 필요하다.
- 같은 문서는 "같은 파일 내부에서 직접 참조하는 함수 호출은 외부에서 mock해도 바뀌지 않는다"는 pitfall도 분명히 적는다.
- [추론] module mock이 깊어질수록 대개 설계가 아니라 import graph를 테스트하게 되므로, 이 경우는 dependency injection, adapter 추출, 또는 상위 integration test로 경계를 다시 잡아 보는 편이 낫다.

정리:

- module mock은 하드한 에러 분기, host API, side effect 차단 같은 좁은 목적에 쓴다
- 호출 관찰이면 full mock보다 spy를 먼저 본다
- hoisting, Browser Mode, same-file call pitfall을 모르면 거짓 confidence가 생긴다

## 7. file mocking은 수작업 stub보다 in-memory file system이 낫다

- Vitest는 file system mocking을 직접 제공하지 않으며, `fs`를 손으로 mock하는 대신 `memfs` 사용을 권장한다.
- 이유는 실제 디스크를 건드리지 않으면서도 읽기/쓰기와 오류 상황을 더 일관되게 재현할 수 있기 때문이다.
- 이 접근은 Node 쪽 file adapter, importer, cache writer, config loader처럼 `fs` 계약을 다루는 코드에 특히 잘 맞는다.
- [추론] 브라우저 코드의 업로드 플로우를 검증하는 경우라면, `fs`를 mock할 것이 아니라 `File`/`Blob`/input interaction을 브라우저 경계에서 테스트하는 편이 더 적절하다.

정리:

- Node-side file logic은 `memfs` 같은 fake file system으로 격리한다
- manual `vi.mock('fs')`는 유지보수 비용이 높다
- 파일 업로드 UI는 file system mock 문제가 아니라 browser interaction 문제로 본다

## 8. 범주별 권장 기본값

| 범주 | 기본 선택 | 주 용도 | 피해야 할 것 |
|---|---|---|---|
| Network | MSW handler / Playwright route | API 상태, 에러, timeout, edge case | API helper 함수 직접 mock |
| Time | fake timer, mocked date | debounce, retry, TTL, business hours | 로딩 완료 대기용 arbitrary time 제어 |
| Module | spy, partial mock, narrow full mock | host API 차단, hard-to-hit branch | import graph 전체를 덮는 deep mock |
| File | `memfs` 같은 in-memory fs | Node file adapter 검증 | 실제 디스크 의존, 수작업 fs stub |

## 9. 대표 anti-pattern

- `api.ts`의 export를 mock해서 네트워크 레이어 전체를 건너뛰는 패턴
- handler 호출 여부나 request body를 테스트 본문에서 직접 assert하는 패턴
- debounce나 poll 검증이 아닌데도 fake timer로 UI 완료를 억지로 진행시키는 패턴
- 같은 파일 내부 함수 호출이 바뀔 거라 기대하고 module mock을 거는 패턴
- `fs` 전체를 임의 객체로 흉내 내며 실제 계약과 어긋나기 시작하는 패턴

## 10. 실무용 체크리스트

- 이 의존성을 real implementation으로 둬도 test size와 결정성이 유지되는가
- fake나 boundary-level control로 충분한데 deep mock을 고르지는 않았는가
- assertion이 request 내부가 아니라 사용자/호출자에게 보이는 결과를 향하는가
- override, timer, mock state를 각 테스트 끝에서 복구하는가
- 이 mock이 설계를 가리는지, 아니면 정말 필요한 제어점인지 설명할 수 있는가

## Sources

- https://testing.googleblog.com/2024/02/increase-test-fidelity-by-avoiding-mocks.html
- https://testing-library.com/docs/guiding-principles/
- https://playwright.dev/docs/mock
- https://vitest.dev/guide/mocking
- https://vitest.dev/guide/mocking/requests
- https://vitest.dev/guide/mocking/modules
- https://vitest.dev/guide/mocking/dates
- https://vitest.dev/guide/mocking/timers
- https://vitest.dev/guide/mocking/file-system
- https://mswjs.io/docs/philosophy
- https://mswjs.io/docs/best-practices/avoid-request-assertions
- https://mswjs.io/docs/best-practices/network-behavior-overrides
- https://mswjs.io/docs/integrations/node
- https://mswjs.io/docs/integrations/browser
